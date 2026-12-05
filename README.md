# GAMS CI/CD Pipeline

## Courtney Macgregor

### Related repositories:

- Backend: [https://github.com/c-joss/DEV1004_cicd_backend_GAMS](https://github.com/c-joss/DEV1004_cicd_backend_GAMS)
- Frontend: [https://github.com/c-joss/DEV1004_cicd_frontend_GAMS](https://github.com/c-joss/DEV1004_cicd_frontend_GAMS)

### Live deployments:

- Frontend (Netlify): https://gams-cicd-frontend.netlify.app
- Backend API (Render): https://gams-cicd-backend.onrender.com

## Project Overview

I started this project with fresh clones of the two repos for the Guild Availability Management System (GAMS), a MERN app my team and I built for earlier assessments. The backend already had a Dockerfile. I removed its hard-coded LABEL and added src/tests to .dockerignore, but most of my work was setting up how changes to each service get tested and deployed.

GitHub Actions runs lint and tests in both repos without waiting for approval. The backend runs as a container on Render, while the frontend is served as static files on Netlify. For the backend, the pipeline builds the Docker image, tags it with the commit SHA and version, and pushes it to Docker Hub. For the frontend, CI saves the Vite build so the deploy workflow can publish those same files without rebuilding them.

Both deploy workflows pause for my approval. Render deploys the image with the chosen SHA tag, so I can roll back to an earlier version without building another image. After each backend deployment, a smoke test sends a request to /items without a login token. A 401 with "Access denied" counts as a pass: it shows the server is running and the protected route is rejecting unauthenticated requests as it should, without needing a real login.

The application code and workflow files live in the two repos linked above. This repo holds the diagrams, screenshots, and documentation that show how the pipeline fits together.

## Table of Contents

1. [Technologies](#1-technologies)
2. [Pipeline Architecture](#2-pipeline-architecture)
3. [Repository Structure](#3-repository-structure)
4. [Workflow Triggers](#4-workflow-triggers)
5. [Continuous Integration: Lint & Test](#5-continuous-integration-lint--test)
6. [Continuous Deployment](#6-continuous-deployment)
7. [Environment Variables & Secrets](#7-environment-variables--secrets)
8. [Optimisation & DRY](#8-optimisation--dry)
9. [Deployment Revisions & Rollback](#9-deployment-revisions--rollback)
10. [Tool Choices & Alternatives](#10-tool-choices--alternatives)
11. [Problems Solved Along the Way](#11-problems-solved-along-the-way)
12. [Getting Started](#12-getting-started)
13. [Conclusion](#13-conclusion)
14. [References](#14-references)

---

## 1. Technologies

| Technology                         | Purpose in this project                                                                                      |
| :--------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| **GitHub Actions**                 | Runs lint and tests automatically on push, PR, schedule and manual triggers                                  |
| **MongoDB (service container)**    | Temporary, password-protected test database created for each test job, then deleted                          |
| **Docker**                         | Packages the backend into an image so it runs the same in CI and on Render                                   |
| **Docker Hub**                     | Stores the backend images built by GitHub Actions (`courtney90/gams-cicd-backend`)                           |
| **Render**                         | Hosts the backend container (free web service, Singapore region)                                             |
| **Netlify**                        | Hosts the frontend's static production build                                                                 |
| **MongoDB Atlas**                  | Cloud-hosted production database (free M0 cluster, its own project `GAMS-CICD`)                              |
| **GitHub Secrets & Environments**  | Store credentials securely; the `production` environment requires my approval before deploying               |
| **Jest / Supertest**               | Backend test suite (37 tests: auth, items, contracts, watchlist) that sends real requests to the Express app |
| **Vitest / React Testing Library** | Frontend test suite (37 tests across 11 files) that renders components in a simulated browser                |
| **jest-junit**                     | Saves backend test results as an XML file that other tools can read                                          |
| **dorny/test-reporter**            | Turns the XML results into a readable test report on the run page                                            |

## 2. Pipeline Architecture

Solid arrows show the main flow, while dashed arrows show where an artifact is passed along, a workflow is reused, or there’s an optional path. Cylinders show stored data, diamonds mark approval gates, and a dashed border marks a temporary environment.

### Pipeline Flow

![Pipeline flow diagram](diagrams/pipeline-flow.png)

A push to `main` or a pull request into `main` runs lint and tests in the repo that changed, and the frontend also builds its static files. When CI finishes on `main`, `workflow_run` triggers the deploy workflow, but a release only goes ahead if CI passed and I approve it: the frontend goes to Netlify, while the backend goes to Render and gets a smoke test against the live API.

### Service View

![Service view diagram](diagrams/service-view.png)

Changes in the repos trigger the workflows, but GitHub Actions does the work: it publishes the frontend to Netlify, pushes the backend image to Docker Hub, and calls Render’s deploy hook with the `sha-` tag to pull. Once the app is live, GitHub Actions is out of the picture: the browser loads the site from Netlify and calls the API on Render directly.

### Environments View

![Environments view diagram](diagrams/environments-view.png)

The backend tests never touch production data: they use their own secrets and a temporary MongoDB database that’s deleted after each run. Passing CI doesn’t put a change live on its own; both deploy workflows still wait for my approval.

## 3. Repository Structure

```
DEV1004_cicd_GAMS/
├── README.md
├── diagrams/
├── screenshots/
├── DEV1004_cicd_backend_GAMS/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       ├── deploy.yml
│   │       ├── reusable-node-check.yml
│   │       └── smoke-test.yml
│   ├── .nvmrc
│   ├── Dockerfile
│   ├── .dockerignore
│   └── src/
└── DEV1004_cicd_frontend_GAMS/
    ├── .github/
    │   └── workflows/
    │       ├── ci.yml
    │       └── deploy.yml
    ├── public/
    │   └── _redirects
    ├── .nvmrc
    └── src/
```

## 4. Workflow Triggers

| Trigger                        | Workflow                | Condition / filter                                                    | Why it's there                                                                                                |
| :----------------------------- | :---------------------- | :-------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------ |
| `push`                         | ci.yml                  | main only; `paths-ignore` skips `.md` files and `img/`                | Checks every change that lands on main; no wasted runs for doc-only edits                                     |
| `pull_request`                 | ci.yml                  | PRs into main                                                         | Catches problems before code is merged                                                                        |
| `schedule`                     | ci.yml                  | `0 18 * * 0` (18:00 UTC Sun = 4am Mon Brisbane)                       | Weekly run catches breakage from environment changes (runner, Mongo image) even with no pushes; cron uses UTC |
| `workflow_dispatch`            | ci.yml                  | Manual "Run workflow" button                                          | Rerun on demand, e.g. after changing secrets                                                                  |
| `needs`                        | ci.yml                  | `test` needs `lint`                                                   | No point running slower tests if code fails lint                                                              |
| `workflow_call`                | reusable-node-check.yml | Called by the lint job in both repos (frontend calls it across repos) | One definition of "set up Node, install, run a check" shared by the whole project                             |
| `workflow_run`                 | backend deploy.yml      | After "Backend CI" completes on `main`, and only if it succeeded      | Deploy only ever runs on code that has passed lint and tests                                                  |
| `if:` conditions               | ci.yml                  | `if: always()` on upload and report steps                             | Logs and report are still saved when tests fail, which is when they're most needed                            |
| `workflow_run`                 | frontend deploy.yml     | After "Frontend CI" completes on `main`, and only if it succeeded     | Frontend only deploys builds that passed lint, tests and build                                                |
| `workflow_dispatch` + `inputs` | backend deploy.yml      | Optional `image_tag` input                                            | Leave blank to deploy the latest main; enter an old `sha-` tag to roll back                                   |
| `workflow_run`                 | smoke-test.yml          | After "Backend Deploy" completes on `main`, and only if it succeeded  | Checks the live API after every deploy, including rollbacks                                                   |
| `workflow_dispatch`            | smoke-test.yml          | Manual "Run workflow" button                                          | Check the live API on demand                                                                                  |

**Notes**

## 5. Continuous Integration: Lint & Test

### Backend

**Notes**

- Lint runs ESLint on every push and PR
- Tests only run if lint passes
- A temporary MongoDB is created for each test run, then deleted
- The test database has a username and password stored in GitHub secrets
- Secrets are hidden as `***` in the logs
- Tests never touch the real database
- Each test run writes a custom log with a header: commit, branch, trigger, run link and date
- Results are also saved as XML (`jest-junit`)
- Logs are uploaded as an artifact called `backend-test-logs`, kept for 90 days
- A test report on the run page lists every test suite with pass counts and times

![Lint passing](screenshots/backend-ci-lint-passing.png)
![Tests passing against the MongoDB service container](screenshots/backend-ci-tests-passing.png)
![Test database credentials masked in the logs](screenshots/backend-ci-test-db-credentials-masked.png)
![Test logs saved as an artifact](screenshots/backend-ci-artifacts.png)
![Custom test log file](screenshots/backend-ci-test-log-file.png)
![Test report](screenshots/backend-ci-test-report.png)

### Frontend

**Notes**

- Same lint → test pattern as the backend
- No database needed, since components are tested in a simulated browser (jsdom)
- Vitest has a built-in JUnit reporter, so no extra package was needed
- Custom log and XML results uploaded as `frontend-test-logs`, kept for 90 days
- Test report shows all 11 test files with pass counts and times
- Build job runs only after lint and tests pass (Lint → Test → Build)
- `NODE_ENV=production` is set on the build step only, so `npm ci` still installs Vite (a devDependency)
- Production build saved as `frontend-dist` artifact (7 days) for the deploy workflow to reuse

![Frontend lint passing](screenshots/frontend-ci-lint-passing.png)
![Frontend test report](screenshots/frontend-ci-test-report.png)
![Frontend test logs saved as an artifact](screenshots/frontend-ci-artifacts.png)

## 6. Continuous Deployment

**Notes**

- Continuous delivery, not fully automatic deployment: the `production` environment pauses deploys until I approve them

### Backend (Docker Hub → Render)

**Notes**

- Separate `deploy.yml` workflow starts automatically when CI passes on `main`
- Checks out the exact commit CI tested, not just the newest one
- Builds the Docker image and pushes it to Docker Hub with three tags: `sha-xxxxxxx`, `1.0.0-prod`, `latest`
- Deploy job waits for my approval (production environment), then calls Render's deploy hook with the exact `sha-` tag
- Each deploy writes a summary on the run page: image tag and live URL
- Live API responds with "Access denied. No token provided.", which shows the app is running and auth is working
- Smoke test workflow runs after every deploy: retries up to 10 times, 30 seconds apart (Render can take time to switch images or wake up), and passes when the live API returns 401 "Access denied"
- 401 proves the app is running and auth is working, without storing a real user's password in CI
- Limitation: the previous version also returns 401, so the smoke test confirms the API is up, not which version is live
- Full chain: CI → Deploy (approval) → Smoke Test, all linked by `workflow_run`

![Deploy workflow triggered by CI](screenshots/backend-deploy-workflow-run.png)
![First image on Docker Hub](screenshots/dockerhub-first-image-tags.png)
![Deploy waiting for approval](screenshots/backend-deploy-waiting-approval.png)
![Deploy succeeded](screenshots/backend-deploy-success.png)
![Render deployed the sha tag](screenshots/render-deploy-sha-tag.png)
![Render logs: MongoDB connected, service live](screenshots/render-logs-live.png)
![Live API response](screenshots/render-api-response.png)
![Workflow chain: CI, Deploy, Smoke Test](screenshots/backend-workflow-chain.png)
![Smoke test passed](screenshots/backend-smoke-test-passed.png)

### Frontend (Netlify)

**Notes**

- Frontend `deploy.yml` starts automatically when Frontend CI passes on `main`
- Doesn't rebuild: downloads the `frontend-dist` artifact CI already built and tested, so the approved build is exactly what CI produced
- Only checks out `.nvmrc` (sparse checkout), so Node still comes from one file
- Waits for my approval (production environment), then deploys with the Netlify CLI (`--prod --no-build`)
- Each Netlify deploy is labelled with the commit and GitHub run ID
- `public/_redirects` sends every path to `index.html`, so refreshing a React Router page doesn't 404
- `VITE_API_URL` is set at build time, so the live frontend calls the Render backend
- Live test: registered, logged in, and refreshed `/contracts`; network requests go to `onrender.com` with CORS allowed

![Netlify site created](screenshots/netlify-site-overview.png)
![Frontend deploy succeeded](screenshots/frontend-deploy-success.png)
![Netlify deploys list](screenshots/netlify-deploys-list.png)
![Live app on Netlify](screenshots/live-app-working.png)
![Requests from Netlify to Render](screenshots/live-app-network-requests.png)

## 7. Environment Variables & Secrets

| Variable / Secret        | Stored in                              | Used by                  | Purpose                                                               |
| :----------------------- | :------------------------------------- | :----------------------- | :-------------------------------------------------------------------- |
| `NODE_ENV`               | ci.yml (workflow `env`)                | All jobs                 | Tells the app it's running in test mode                               |
| `TEST_DB_USER`           | GitHub repo secret                     | Mongo service + test job | Username for the test database                                        |
| `TEST_DB_PASSWORD`       | GitHub repo secret                     | Mongo service + test job | Password for the test database (random hex)                           |
| `TEST_JWT_SECRET`        | GitHub repo secret                     | Test job                 | Signs login tokens during tests; separate from production secret      |
| `MONGODB_URI`            | Render environment                     | Live backend             | Atlas connection string for the production database                   |
| `JWT_SECRET`             | Render environment                     | Live backend             | Signs login tokens in production, different from the test secret      |
| `VITE_API_URL`           | GitHub repo variable (frontend)        | Build job                | Backend URL baked into the frontend at build time                     |
| `DOCKERHUB_USERNAME`     | GitHub repo variable                   | Deploy workflow          | Docker Hub account to push to (public info, so a variable)            |
| `DOCKERHUB_REPO`         | GitHub repo variable                   | Deploy workflow          | Docker Hub repository name (public info, so a variable)               |
| `DOCKERHUB_TOKEN`        | GitHub repo secret                     | Deploy workflow          | Logs in to Docker Hub; Read & Write only, expires after 90 days       |
| `RENDER_DEPLOY_HOOK_URL` | GitHub `production` environment secret | Deploy job               | Tells Render to deploy a specific image; only readable after approval |
| `BACKEND_URL`            | GitHub repo variable                   | Deploy job               | Live backend URL, written once and reused                             |
| `NETLIFY_AUTH_TOKEN`     | GitHub `production` environment secret | Deploy job               | Lets the workflow deploy to Netlify; only readable after approval     |
| `NETLIFY_SITE_ID`        | GitHub repo variable (frontend)        | Deploy job               | Which Netlify site to deploy to (not sensitive on its own)            |
| `FRONTEND_URL`           | GitHub repo variable (frontend)        | Deploy job               | Live frontend URL, written once and reused                            |

![Render environment variables (values hidden)](screenshots/render-env-vars.png)

**Notes**

- Workflow `permissions` limited to `contents: read` and `checks: write`, only what it needs
- Public values (username, repo name) are variables; anything that grants access is a secret
- Docker Hub login uses an access token, not my password, so it can be limited and revoked
- Production database is in its own Atlas project, separate from earlier assessments
- App database user `gams_prod_user` only has read/write access, not admin
- Atlas allows `0.0.0.0/0` because Render's free tier has no fixed IP; the database is still protected by username and password
- `production` environment on both repos: deploys wait for my approval, and only `main` can deploy
- Admin bypass turned off, so the approval step can't be skipped
- Frontend deploy also has `actions: read`, only so it can download the build artifact from the CI run

## 8. Optimisation & DRY

**Notes**

- `.nvmrc` pins Node 22; CI reads it with `node-version-file`, so local and CI use the same version
- `concurrency` stops old runs when I push again
- `cache: npm` makes installs faster
- `NODE_ENV` is set once and shared by all jobs
- `IMAGE` name built once at workflow level from two variables
- Build job passes the image tag to the deploy job with `outputs`
- Docker layer cache (`type=gha`): first build 51s, later build 8s with 47% cached
- Frontend deploy reuses CI's `frontend-dist` artifact instead of building twice
- Reusable workflow `reusable-node-check.yml` (`workflow_call`) holds the checkout → Node → install → command steps once
- Backend lint calls it with `./.github/workflows/...`; frontend lint calls the same file from the backend repo (`c-joss/DEV1004_cicd_backend_GAMS/...@main`)
- Command passed in with `inputs`, then through `env`, which is GitHub's safe pattern for using inputs in `run`
- Workflow-level `env` isn't passed to called workflows; only `with:` inputs are
- Trade-off: `@main` means changes to the shared file affect both repos straight away; a larger project would pin a tag or commit SHA

![Backend lint via reusable workflow](screenshots/backend-reusable-workflow-lint.png)
![Frontend lint via reusable workflow](screenshots/frontend-reusable-workflow-lint.png)
![Frontend using the backend's workflow file](screenshots/frontend-reusable-workflow-source.png)

## 9. Deployment Revisions & Rollback

**Notes**

- Every image is kept on Docker Hub with a unique `sha-` tag matching its commit
- Render's events list shows which `sha-` tag each deploy used
- Netlify keeps every deploy, labelled with its commit; any older one can be republished
- Rollback: Run workflow with an old tag (e.g. `sha-d6b7d64`); the build is skipped and that exact image is redeployed
- A "Check image exists" step (`docker manifest inspect`) stops typos before Render is touched
- Rollbacks still go through the production approval gate
- Summary labels each deploy "Rollback" or "Release"
- Tested: rolled back to `sha-d6b7d64`, then forward to `sha-d9c6f5d`; Render showed both
- Rolling back and forward are the same action with a different tag, and take seconds because nothing is rebuilt

![Rollback: entering an old image tag](screenshots/backend-rollback-run-input.png)
![Rollback run: build skipped, waiting for approval](screenshots/backend-rollback-waiting.png)
![Rollback succeeded](screenshots/backend-rollback-success.png)
![Render showing the rollback](screenshots/render-rollback-event.png)

## 10. Tool Choices & Alternatives

### CI/CD platform

| Criteria          | GitHub Actions                                                             | Jenkins                                                             | GitLab CI                                                                                                                   | CircleCI                                                                                                         |
| :---------------- | :------------------------------------------------------------------------- | :------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| Cost              | Standard GitHub-hosted runners are free for public repos (GitHub, n.d.-b). | Free, open-source software; I’d still need somewhere to run it.     | Free includes 400 compute minutes per top-level group per month (GitLab, n.d.-a).                                           | Free includes 30,000 credits per month. How many build minutes that buys depends on the runner (CircleCI, n.d.). |
| Hosting and setup | GitHub hosts the runners; no CI server to install.                         | I’d install, update and maintain the server and its plugins.        | GitLab.com hosts the service and offers runners.                                                                            | CircleCI hosts the service and connects to GitHub.                                                               |
| Fit with my repos | Workflows, PR checks and deployment approvals sit alongside the code.      | GitHub integration takes extra setup, such as a plugin and webhook. | I could import the repos; GitLab’s built-in CI/CD integration for external GitHub repos is a paid feature (GitLab, n.d.-b). | The code can stay on GitHub, but I’d be configuring another service.                                             |

I chose GitHub Actions because both GAMS repos are already public on GitHub, so I could run CI without paying for standard runner time or maintaining a server. It also let me write the Node setup and lint steps once in the backend repo and call that same workflow from the frontend. The trade-off is that the frontend points to `@main`: that keeps both repos in step, but a change to the shared workflow affects both straight away.

### Backend hosting

| Criteria                | Render                                                                                                 | Google Cloud Run                                                                                                                              | Heroku                                                                                                            |
| :---------------------- | :----------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------- |
| Free option             | Free web service, subject to usage limits (Render, n.d.-b).                                            | Monthly free allowance, including two million requests under request-based billing; compute has separate limits (Google Cloud, n.d.-b).       | No ongoing free web dyno. Eco costs US$5 per month for 1,000 dyno hours shared across the account (Heroku, 2024). |
| When the API is idle    | Spins down after 15 minutes without incoming traffic; waking up takes about a minute (Render, n.d.-b). | With the default request-based billing, instances are only charged while handling requests, starting or shutting down (Google Cloud, n.d.-a). | Eco web dynos sleep after inactivity (Heroku, 2024).                                                              |
| Deploying the image     | Pass the chosen image tag to a deploy hook with `imgURL`.                                              | Deploy the chosen image with `gcloud run deploy --image` (Google Cloud, n.d.-a).                                                              | Push the image to Heroku’s container registry, then release it (Heroku, 2026).                                    |
| What I’d need to set up | An image-backed web service and a deploy hook.                                                         | A Google Cloud project linked to a billing account; the free tier is applied per billing account (Google Cloud, n.d.-b).                      | A Heroku app, a dyno plan and registry login from CI (Heroku, 2026).                                              |

I chose Render because GitHub Actions can tell it exactly which Docker Hub image to run after I approve the deployment. The free service can be asleep when the smoke test hits `/items`, so the check makes up to 10 attempts, 30 seconds apart, rather than treating the first slow response as a failed release. Render’s built-in rollback on a free web service only reaches the two most recent previous deploys (Render, n.d.-b). My workflow instead checks that the requested `sha-` tag still exists on Docker Hub and redeploys it, so I can go back further without rebuilding the image.

### Frontend hosting

| Criteria                  | Netlify                                                                                                     | Vercel                                                                                                                 | GitHub Pages                                                                                                      |
| :------------------------ | :---------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------- |
| Free option               | The credit-based Free plan includes 300 credits per month (Netlify, n.d.-a).                                | Free Hobby plan for personal, non-commercial projects (Vercel, n.d.-c).                                                | Free for public repos on GitHub Free (GitHub, n.d.-a).                                                            |
| Limit that matters here   | Each successful production deploy uses 15 credits; traffic draws from the same allowance (Netlify, n.d.-b). | Hobby’s use restriction matters if the app becomes commercial.                                                         | A request for a path with no matching file gets a 404 rather than falling back to the React app (GitHub, n.d.-a). |
| Refreshing /contracts     | A rule in `public/_redirects` serves `index.html` so React Router can handle the path.                      | A rewrite in `vercel.json` can serve `index.html` for frontend routes (Vercel, n.d.-a).                                | Keeping clean URLs like `/contracts` needs a workaround, such as a custom `404.html`.                             |
| Deploying a build from CI | The Netlify CLI publishes the downloaded `dist/` folder with `--prod --no-build`.                           | `vercel deploy --prebuilt` expects Vercel’s `.vercel/output` layout, not a plain Vite `dist/` folder (Vercel, n.d.-b). | A Pages workflow can upload the static files as an artifact and deploy them.                                      |

I chose Netlify because the deploy workflow can publish the `frontend-dist` artifact that CI already built, and one `_redirects` rule means refreshing `/contracts` works without changing the app’s URLs. The trade-off is the credit allowance: 300 credits would cover at most 20 successful production deploys if nothing else used credits that month. Keeping approval on the deploy job rather than on CI means I can still lint, test and build a change without spending credits to publish it.

### Container registry

| Criteria                | Docker Hub                                                                                                                    | GitHub Container Registry                                                                                |
| :---------------------- | :---------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------- |
| Cost                    | A free Docker Personal account covers this public image.                                                                      | Public packages are free (GitHub, n.d.-c).                                                               |
| Pull limits             | Per six hours: 100 unauthenticated pulls per IPv4 address or IPv6 /64, or 200 authenticated pulls on Personal (Docker, n.d.). | Public images can be pulled anonymously. GitHub’s registry docs don’t give a comparable six-hour figure. |
| Publishing from Actions | The workflow logs in with `DOCKERHUB_USERNAME` and a separate `DOCKERHUB_TOKEN` secret.                                       | The workflow can publish its repo’s image with the built-in `GITHUB_TOKEN` (GitHub, n.d.-d).             |
| Fit with Render         | Render can pull the public image by tag without a registry login.                                                             | Render also supports public GHCR images, so this wasn’t a Docker Hub-only advantage (Render, n.d.-a).    |

I chose Docker Hub because I’d used it in earlier work and already knew how to check which tags had been pushed. That gave me a straightforward way to follow a release: the `sha-` tag in the GitHub Actions summary is the same one I can look up on Docker Hub and pass to Render for a rollback. GHCR would have worked too, and it would have meant one less secret to manage. With Docker Hub, I used a separate read/write token with an expiry date instead of putting my account password in CI.

## 11. Problems Solved Along the Way

| Problem                                                                                     | Cause                                                                                     | Fix                                                                                                                                |
| :------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------- |
| Frontend build failed with "Cannot find native binding"                                     | Local Node 20.17 too old for Vite 8 (needs 20.19+ / 22.12+)                               | Switched to Node 22 with nvm; pinned it in `.nvmrc` so local and CI match                                                          |
| GitHub rejected the workflow: "Invalid workflow file"                                       | `test:` job indented outside `jobs:`                                                      | Lined `test:` up with `lint:` (2 spaces)                                                                                           |
| Tests failed in CI with "Invalid scheme" and timeouts                                       | No database in CI, so `MONGODB_URI` was empty                                             | Added a MongoDB service container and set `MONGODB_URI` to point at it                                                             |
| Test log showed `Branch: 2/merge` instead of my branch                                      | On pull requests, `GITHUB_REF_NAME` is the PR's merge ref                                 | Used `${GITHUB_HEAD_REF:-$GITHUB_REF_NAME}` to show the real branch, falling back for pushes                                       |
| Warning: Node.js 20 is deprecated                                                           | `dorny/test-reporter@v2` was built for Node 20                                            | Upgraded to `@v3`, which runs on Node 24                                                                                           |
| Couldn't create a free Atlas cluster                                                        | Atlas only allows one free cluster per project, and my existing project already had one   | Created a new project (`GAMS-CICD`) for this pipeline, which also keeps production data separate                                   |
| Atlas auto-created a database user with Atlas Admin access                                  | Quick setup gives the first user full admin rights                                        | Deleted it and created `gams_prod_user` with read/write access only                                                                |
| Render deploy failed: "Invalid scheme, expected connection string to start with mongodb://" | The `MONGODB_URI` value in Render wasn't pasted in the correct format                     | Re-entered the connection string exactly, starting with `mongodb+srv://` and nothing before it                                     |
| Render deploy failed: "bad auth : authentication failed"                                    | The password in the connection string didn't match the `gams_prod_user` password in Atlas | Reset the user's password in the GAMS-CICD Atlas project and updated `MONGODB_URI` in Render; logs then showed "MongoDB connected" |

## 12. Getting Started

### Prerequisites

| Account / Software                       | Purpose                                                               |
| :--------------------------------------- | :-------------------------------------------------------------------- |
| **Git** and a **GitHub** account         | Clone the repos; host the code and run the GitHub Actions workflows   |
| **Node.js 22** (via **nvm**) and **npm** | Run lint, tests and builds locally; the version is pinned in `.nvmrc` |
| **MongoDB Atlas** account                | Production database (free M0 cluster)                                 |
| **Docker Hub** account                   | Stores the backend images; needs a Read & Write access token for CI   |
| **Render** account                       | Runs the backend container as an image-backed web service             |
| **Netlify** account                      | Hosts the frontend; needs a personal access token for the Netlify CLI |

Docker doesn't need to be installed locally. GitHub Actions builds and pushes the image.

### Run the app locally

1. Clone both app repos and switch to the pinned Node version:

   ```bash
   git clone https://github.com/c-joss/DEV1004_cicd_backend_GAMS.git
   git clone https://github.com/c-joss/DEV1004_cicd_frontend_GAMS.git
   cd DEV1004_cicd_backend_GAMS
   nvm install && nvm use
   ```

2. **Backend:** copy the example env file, then set `MONGODB_URI` (a local or test database, never production) and `JWT_SECRET`. `PORT` defaults to 5000.

   ```bash
   cp .env.example .env
   npm ci
   npm run lint
   npm test
   npm run seed    # optional: adds sample data
   npm run dev
   ```

   The API runs on `http://localhost:5000`.

3. **Frontend:** in a second terminal:

   ```bash
   cd DEV1004_cicd_frontend_GAMS
   nvm use
   cp .env.example .env    # sets VITE_API_URL=http://localhost:5000
   npm ci
   npm run lint
   npm test -- --run
   npm run dev
   ```

### Set up the pipeline

To run the pipeline in your own copies of the repos:

1. **Atlas:** create a project and a free cluster, a database user with read/write access only, and network access for Render. Copy the connection string into a private note, not the repo.
2. **Render:** create a web service from an existing image (`docker.io/<username>/<repo>:latest`), add `MONGODB_URI`, `JWT_SECRET` and `NODE_ENV=production` as environment variables, and copy the deploy hook URL.
3. **Netlify:** create a site and a personal access token, and note the site ID.
4. **GitHub, both repos:** add the secrets and variables listed in [Section 7](#7-environment-variables--secrets). Create a `production` environment with yourself as required reviewer, limited to the `main` branch, and put `RENDER_DEPLOY_HOOK_URL` (backend) and `NETLIFY_AUTH_TOKEN` (frontend) in it as environment secrets.
5. **Frontend reusable workflow:** in the frontend `ci.yml`, change `c-joss/DEV1004_cicd_backend_GAMS` to your own backend repo.

### Using the pipeline

- **Release:** push or merge to `main`. CI runs, then the deploy workflow waits under **Actions** until you click **Review deployments → Approve and deploy**. For the backend, the smoke test runs automatically afterwards.
- **Roll back the backend:** go to **Actions → Backend Deploy → Run workflow** and enter an earlier tag, for example `sha-d6b7d64`. The build is skipped, and that image is redeployed after approval.
- **Run checks on demand:** use **Run workflow** on Backend CI, Frontend CI or Backend Smoke Test.

## 13. Conclusion

I started with a working app split across two repos. What I added was a way to check a change in a pull request, then deploy it after it’s merged into `main`. GitHub Actions runs the checks, then waits for my approval before deploying the frontend build to Netlify or the tagged backend image to Render. I also tested the rollback by deploying an older backend image and then moving forward again, without rebuilding either version.

One thing I learned was the difference between knowing the API is running and knowing which version is running. The smoke test gets a `401` with “Access denied” when it calls `/items` without a token. That’s the response I want, but the previous version gives the same answer. The check tells me the API is responding and rejecting the request as expected, not that Render has finished switching to the image I just deployed.

The next change I’d make is to add a `/version` endpoint that returns the commit SHA the backend image was built from. I would keep the existing auth check and have the smoke test confirm that the SHA from `/version` starts with the short SHA in the image tag I chose. That way, whether I’m releasing a new version or rolling back to an older one, the check only passes once the version I chose is actually serving requests.

## 14. References

- CircleCI (n.d.) _Pricing_. Available at: https://circleci.com/pricing/ (Accessed: 5 December 2026).
- Docker (n.d.) _Docker Hub pull usage and limits_. Available at: https://docs.docker.com/docker-hub/usage/pulls/ (Accessed: 5 December 2026).
- GitHub (n.d.-a) _Creating a custom 404 page for your GitHub Pages site_. Available at: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-custom-404-page-for-your-github-pages-site (Accessed: 5 December 2026).
- GitHub (n.d.-b) _How use of GitHub Actions is measured_. Available at: https://docs.github.com/en/billing/concepts/product-billing/github-actions (Accessed: 5 December 2026).
- GitHub (n.d.-c) _How use of GitHub Packages is measured_. Available at: https://docs.github.com/en/billing/concepts/product-billing/github-packages (Accessed: 5 December 2026).
- GitHub (n.d.-d) _Working with the Container registry_. Available at: https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry (Accessed: 5 December 2026).
- GitLab (n.d.-a) _Compute minutes_. Available at: https://docs.gitlab.com/ci/pipelines/compute_minutes/ (Accessed: 5 December 2026).
- GitLab (n.d.-b) _GitLab CI/CD for external repositories_. Available at: https://docs.gitlab.com/ci/ci_cd_for_external_repos/ (Accessed: 5 December 2026).
- Google Cloud (n.d.-a) _Billing settings for services_. Available at: https://docs.cloud.google.com/run/docs/configuring/billing-settings (Accessed: 5 December 2026).
- Google Cloud (n.d.-b) _Cloud Run pricing_. Available at: https://cloud.google.com/run/pricing (Accessed: 5 December 2026).
- Heroku (2024) _Eco dyno hours_. Available at: https://devcenter.heroku.com/articles/eco-dyno-hours (Accessed: 5 December 2026).
- Heroku (2026) _Container Registry & Runtime (Docker Deploys)_. Available at: https://devcenter.heroku.com/articles/docker (Accessed: 5 December 2026).
- Netlify (n.d.-a) _Credit-based pricing plans_. Available at: https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/credit-based-pricing-plans/ (Accessed: 5 December 2026).
- Netlify (n.d.-b) _How credits work_. Available at: https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/how-credits-work/ (Accessed: 5 December 2026).
- Render (n.d.-a) _Deploy a prebuilt Docker image_. Available at: https://render.com/docs/deploy-an-image (Accessed: 5 December 2026).
- Render (n.d.-b) _Deploy for free_. Available at: https://render.com/docs/free (Accessed: 5 December 2026).
- Vercel (n.d.-a) _Rewrites on Vercel_. Available at: https://vercel.com/docs/routing/rewrites (Accessed: 5 December 2026).
- Vercel (n.d.-b) _vercel deploy_. Available at: https://vercel.com/docs/cli/deploy (Accessed: 5 December 2026).
- Vercel (n.d.-c) _Vercel Hobby plan_. Available at: https://vercel.com/docs/plans/hobby (Accessed: 5 December 2026).
