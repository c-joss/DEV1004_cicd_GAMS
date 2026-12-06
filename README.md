# GAMS CI/CD Pipeline

## Courtney Macgregor

### Related repositories:

- Backend: [https://github.com/c-joss/DEV1004_cicd_backend_GAMS](https://github.com/c-joss/DEV1004_cicd_backend_GAMS)
- Frontend: [https://github.com/c-joss/DEV1004_cicd_frontend_GAMS](https://github.com/c-joss/DEV1004_cicd_frontend_GAMS)

### Live deployments:

- Frontend (Netlify): https://gams-cicd-frontend.netlify.app
- Backend API (Render): https://gams-cicd-backend.onrender.com

## Project Overview

I started this project with fresh clones of the two repos for the Guild Availability Management System (GAMS), a MERN app my team and I built for earlier assessments. The backend already had a Dockerfile. I removed its hard-coded `LABEL` and added `src/tests` to `.dockerignore`, but most of my work was setting up how changes to each service get tested and deployed.

GitHub Actions runs lint and tests in both repos without waiting for approval. The backend runs as a container on Render, while the frontend is served as static files on Netlify. For the backend, the pipeline builds the Docker image, tags it with the commit SHA and version, and pushes it to Docker Hub. For the frontend, CI saves the Vite build so the deploy workflow can publish those same files without rebuilding them.

Both deploy workflows pause for my approval. Render deploys the image with the chosen SHA tag, so I can roll back to an earlier version without building another image. After each backend deployment, a smoke test sends a request to `/items` without a login token. A `401` with "Access denied" counts as a pass: it shows the server is running and the protected route is rejecting unauthenticated requests as it should, without needing a real login.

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

| Technology                         | Purpose in this project                                                                                                                                                                          |
| :--------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **GitHub Actions**                 | Runs lint and tests, and builds the frontend, on pushes, PRs, a schedule or a manual run. After I approve, it deploys to Render or Netlify and smoke-tests the backend after each Render deploy. |
| **MongoDB (service container)**    | Temporary, password-protected test database created for each test job, then deleted                                                                                                              |
| **Docker**                         | Packages the backend into an image so it runs the same in CI and on Render                                                                                                                       |
| **Docker Hub**                     | Stores the backend images built by GitHub Actions (`courtney90/gams-cicd-backend`)                                                                                                               |
| **Render**                         | Hosts the backend container (free web service, Singapore region)                                                                                                                                 |
| **Netlify**                        | Hosts the frontend's static production build                                                                                                                                                     |
| **MongoDB Atlas**                  | Cloud-hosted production database (free M0 cluster, its own project `GAMS-CICD`)                                                                                                                  |
| **GitHub Secrets & Environments**  | Store credentials securely; the `production` environment requires my approval before deploying                                                                                                   |
| **Jest / Supertest**               | Backend test suite (37 tests: auth, items, contracts, watchlist) that sends real requests to the Express app                                                                                     |
| **Vitest / React Testing Library** | Frontend test suite (37 tests across 11 files) that renders components in a simulated browser                                                                                                    |
| **jest-junit**                     | Saves backend test results as an XML file that other tools can read                                                                                                                              |
| **dorny/test-reporter**            | Turns the XML results into a readable test report on the run page                                                                                                                                |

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
├── .gitignore
├── diagrams/
├── screenshots/
├── DEV1004_cicd_backend_GAMS/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       ├── deploy.yml
│   │       ├── reusable-node-check.yml
│   │       └── smoke-test.yml
│   ├── .env.example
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
    ├── .env.example
    ├── .nvmrc
    └── src/
```

The two app repos are cloned into this folder for the submission zip only. On GitHub they're separate repos (linked at the top of this README), and this repo's `.gitignore` excludes them.

## 4. Workflow Triggers

| Trigger or rule                   | Workflow                                 | Condition / filter                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Why it's there                                                                                                                                                            |
| :-------------------------------- | :--------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `push`                            | `ci.yml`                                 | Pushes to `main` only. Both repos use `paths-ignore` for `.md` files; only the backend also ignores `img/`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Runs CI when code lands on `main`, but skips a push if all its changes are in ignored paths.                                                                              |
| `pull_request`                    | `ci.yml`                                 | Pull requests into `main`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Checks the proposed change before I merge it.                                                                                                                             |
| `schedule`                        | `ci.yml`                                 | `0 18 * * 0`: Sunday at 18:00 UTC, which is Monday at 4 am in Brisbane.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Runs CI once a week so I can catch problems even when I haven’t pushed any code.                                                                                          |
| `workflow_dispatch`               | `ci.yml`                                 | I select **Run workflow** in GitHub Actions.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Lets me rerun the checks without making a commit, for example after updating a test secret.                                                                               |
| `workflow_call`                   | `reusable-node-check.yml`                | The lint job in each repo calls the same workflow. The frontend calls it from the backend repo.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | I only maintain one set of steps to set up Node, install dependencies and run lint.                                                                                       |
| `needs`                           | `ci.yml`, `deploy.yml`                   | In both repos, `test` needs `lint`. The frontend `build` also needs `test`. In the backend deploy workflow, `deploy` needs `build-push`, which passes the new image tag through a job output.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Tests only run if lint passes, and the frontend only builds if its tests pass. On a normal backend release, the deploy job gets the tag of the image that was just built. |
| `workflow_run`                    | Backend `deploy.yml`                     | Starts when **Backend CI** finishes on `main`. The `build-push` job checks that CI succeeded.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Builds the backend image from the commit that passed CI.                                                                                                                  |
| `workflow_run`                    | Frontend `deploy.yml`                    | Starts when **Frontend CI** finishes on `main`. The deploy job checks that CI succeeded.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Publishes the `frontend-dist` artifact from that CI run instead of rebuilding the frontend.                                                                               |
| `workflow_dispatch` with `inputs` | Backend `deploy.yml`                     | `image_tag` is optional. I leave it blank on `main` to build a new image, or enter an existing `sha-` tag to skip the build.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Lets me roll back to a known image without rebuilding it. The deployment still needs my approval.                                                                         |
| `workflow_run`                    | `smoke-test.yml`                         | Starts when **Backend Deploy** finishes on `main`. The smoke test runs only if the deploy succeeded.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Checks the live API after a backend release or rollback.                                                                                                                  |
| `workflow_dispatch`               | `smoke-test.yml`                         | I select **Run workflow** to start the smoke test directly.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Lets me check the live API without deploying anything.                                                                                                                    |
| `if:` conditions                  | `ci.yml`, `deploy.yml`, `smoke-test.yml` | In CI, `always()` lets the log upload and report steps run even if tests fail. In the backend deploy workflow, `build-push` runs if `github.event.workflow_run.conclusion == 'success'` or if I start a manual run without an `image_tag`. The deploy job uses `!cancelled()` with a check that `build-push` succeeded or an `image_tag` was entered, so a rollback can go ahead when the build was skipped. A failed CI run won't trigger an automatic release, but if I start Backend Deploy manually with the tag blank, it builds a new image from `main` without checking CI, and it still needs my approval. The smoke test runs on a manual request or after a successful deploy. | I can still read the report when tests fail, and skipping the build for a rollback doesn’t stop me from deploying the image I chose.                                      |

When CI finishes on `main`, `workflow_run` starts the deploy workflow, but a normal release only goes ahead if CI passed and I approve it. After a successful backend deploy, another `workflow_run` starts the smoke test against the live API.

## 5. Continuous Integration: Lint & Test

### Backend

Backend CI runs ESLint first and only starts the tests if lint passes. Each test job gets its own password-protected MongoDB database. The username and password come from GitHub secrets and show up as `***` in the logs. The database is deleted when the job finishes, and the tests never touch production data.

Each run writes a test log with the commit, branch, trigger, run link and date in the header, so I can tell which run it came from. `jest-junit` saves the results as XML. CI stores the test log and XML file together as the `backend-test-logs` artifact, so they persist after the runner shuts down and I can download both from the run page. I set it to keep them for 90 days, the longest GitHub allows for a public repo (GitHub, n.d.-f). I can also see the pass counts and timings for each test suite on the run page without downloading the files.

![Lint passing](screenshots/backend-ci-lint-passing.png)

_Backend lint job passing._

![Tests passing against the MongoDB service container](screenshots/backend-ci-tests-passing.png)

_All 37 backend tests pass against the temporary MongoDB database._

![Test database credentials masked in the logs](screenshots/backend-ci-test-db-credentials-masked.png)

_The test database username and password show up as `***` in the CI log._

![Test logs saved as an artifact](screenshots/backend-ci-artifacts.png)

_CI saves the test log and XML results together as `backend-test-logs`._

![Custom test log file](screenshots/backend-ci-test-log-file.png)

_The log header shows the commit and trigger. This run was before the branch fix in Section 11, so it still shows `2/merge`._

![Test report](screenshots/backend-ci-test-report.png)

_I can see how many tests passed in each suite and how long each suite took._

![Artifact and log retention setting](screenshots/github-artifact-retention.png)

_My repo's artifact and log retention is set to 90 days, the maximum GitHub allows for a public repo._

### Frontend

Frontend CI also runs lint before tests, but there’s no database to set up because the component tests run in a simulated browser (`jsdom`). Vitest has a built-in JUnit reporter, so I didn’t need an extra package to get the XML results. CI saves those results and the custom log as `frontend-test-logs`, and the run page shows the results for all 11 test files.

The build only runs after the tests pass. I set `NODE_ENV=production` on the build step only so `npm ci` still installs Vite, which is a dev dependency. CI keeps the finished build as `frontend-dist` for seven days so the deploy workflow can publish those same files without rebuilding them.

![Frontend lint passing](screenshots/frontend-ci-lint-passing.png)

_Frontend lint passing._

![Frontend test report](screenshots/frontend-ci-test-report.png)

_All 37 frontend tests pass across 11 test files._

![Frontend test logs saved as an artifact](screenshots/frontend-ci-artifacts.png)

_The test log and Vitest XML results are saved as `frontend-test-logs`._

![Frontend CI with the build job](screenshots/frontend-ci-build-pipeline.png)

_Lint, test and build run in order, and CI saves the build as `frontend-dist`._

## 6. Continuous Deployment

This is continuous delivery rather than continuous deployment. GitHub Actions automates the checks, build and release steps, but the `production` environment pauses each deploy until I approve it.

### Backend (Docker Hub → Render)

When Backend CI finishes on `main`, `workflow_run` starts `deploy.yml`. If CI passed, the workflow checks out the exact commit CI tested, builds the Docker image and pushes it to Docker Hub with three tags: `sha-xxxxxxx` (the short commit SHA), `1.0.0-prod` and `latest`. After I approve the deploy, the workflow calls Render’s deploy hook with the `sha-` tag, not `latest`. It writes the image tag and live URL to the run summary so I can see exactly what I asked Render to deploy.

After a successful deploy, the smoke test calls `/items` without a login token. A `401` with “Access denied” counts as a pass: the API is responding and the protected route is rejecting the request, without me needing to store a real user’s password in CI. The test makes up to 10 attempts, 30 seconds apart, to give Render time to switch images or wake up. The previous version can return the same `401`, so a pass doesn’t tell me which version is live.

![Deploy workflow triggered by CI](screenshots/backend-deploy-workflow-run.png)

_Backend Deploy starts after Backend CI passes on `main`. This first build had nothing cached and took 51 seconds._

![First image on Docker Hub](screenshots/dockerhub-first-image-tags.png)

_My first backend image on Docker Hub, tagged with the short commit SHA, `1.0.0-prod` and `latest`._

![Deploy waiting for approval](screenshots/backend-deploy-waiting-approval.png)

_The image is on Docker Hub, but the deploy job is waiting for my approval._

![Deploy succeeded](screenshots/backend-deploy-success.png)

_The deploy job finished after I approved it. The run summary records the tag sent to Render, and this build was 47% cached and took 8 seconds._

![Render deployed the sha tag](screenshots/render-deploy-sha-tag.png)

_Render’s deploy event shows the `sha-` tag it used, rather than `latest`._

![Render logs: MongoDB connected, service live](screenshots/render-logs-live.png)

_Render’s logs show the backend connected to MongoDB and the service went live. The earlier errors are the two Render problems in Section 11._

![Live API response](screenshots/render-api-response.png)

_The response I got when I opened `/contracts` on the live API without a token._

![Workflow chain: CI, Deploy, Smoke Test](screenshots/backend-workflow-chain.png)

_The three backend runs in order: CI, deploy, then smoke test (newest at the top)._

![Smoke test passed](screenshots/backend-smoke-test-passed.png)

_The smoke test passed: `/items` returned `401` with “Access denied” when called without a token._

### Frontend (Netlify)

When Frontend CI passes on `main`, the deploy workflow uses the `frontend-dist` artifact from that run, so what I approve is exactly what CI built. A sparse checkout fetches only `.nvmrc` to select the Node version. After I approve the deploy, the Netlify CLI publishes the downloaded files with `--prod --no-build` and labels the deploy with its commit and GitHub run ID.

The `public/_redirects` rule serves `index.html` when I refresh a React Router page, and `VITE_API_URL` is set at build time so the live frontend calls the API on Render. I checked this on the live site by registering, logging in and refreshing `/contracts`: the page still loaded, and the browser’s Network panel showed that the requests went to Render and were allowed by CORS.

![Netlify site created](screenshots/netlify-site-overview.png)

_The Netlify site I set up for the GAMS frontend. I created it with a manual upload, then GitHub Actions took over the deploys._

![Frontend deploy succeeded](screenshots/frontend-deploy-success.png)

_The deploy job published to Netlify after I approved it._

![Netlify deploys list](screenshots/netlify-deploys-list.png)

_Each deploy from my workflow is labelled with its commit and GitHub run ID._

![Live app on Netlify](screenshots/live-app-working.png)

_The GAMS frontend running at its Netlify URL._

![Requests from Netlify to Render](screenshots/live-app-network-requests.png)

_The browser’s Network panel shows the live frontend calling the API on Render, with CORS allowed._

## 7. Environment Variables & Secrets

| Variable / Secret        | Stored in                                                          | Used by                                  | Purpose                                                                                                   |
| :----------------------- | :----------------------------------------------------------------- | :--------------------------------------- | :-------------------------------------------------------------------------------------------------------- |
| `NODE_ENV`               | `ci.yml` (workflow `env`); frontend build step; Render environment | CI jobs, frontend build and live backend | `test` in CI so the app runs in test mode; `production` for the frontend build and the live backend.      |
| `TEST_DB_USER`           | GitHub repo secret                                                 | MongoDB service and backend test job     | Username for the temporary test database.                                                                 |
| `TEST_DB_PASSWORD`       | GitHub repo secret                                                 | MongoDB service and backend test job     | Password for the temporary test database.                                                                 |
| `TEST_JWT_SECRET`        | GitHub repo secret                                                 | Backend test job                         | Signs login tokens during tests without using the production secret.                                      |
| `MONGODB_URI`            | Render environment                                                 | Live backend                             | Connects the backend to the production Atlas database.                                                    |
| `JWT_SECRET`             | Render environment                                                 | Live backend                             | Signs login tokens in production.                                                                         |
| `VITE_API_URL`           | GitHub repo variable (frontend)                                    | Frontend build                           | Sets the API URL at build time so the live frontend calls Render.                                         |
| `DOCKERHUB_USERNAME`     | GitHub repo variable                                               | Backend deploy workflow                  | Identifies the Docker Hub account for login and forms part of the image name used to push and check tags. |
| `DOCKERHUB_REPO`         | GitHub repo variable                                               | Backend deploy workflow                  | Names the Docker Hub repository that holds the backend images.                                            |
| `DOCKERHUB_TOKEN`        | GitHub repo secret                                                 | Backend `build-push` job                 | Logs in to Docker Hub with a read/write token that expires after 90 days.                                 |
| `RENDER_DEPLOY_HOOK_URL` | GitHub `production` environment secret                             | Backend deploy job                       | Tells Render to deploy the image with the chosen `sha-` tag.                                              |
| `BACKEND_URL`            | GitHub repo variable (backend)                                     | Deploy job and smoke test                | Records the live API URL in the deploy summary and tells the smoke test which API to check.               |
| `NETLIFY_AUTH_TOKEN`     | GitHub `production` environment secret                             | Frontend deploy job                      | Authorises the Netlify CLI to publish the frontend.                                                       |
| `NETLIFY_SITE_ID`        | GitHub repo variable (frontend)                                    | Frontend deploy job                      | Identifies which Netlify site to publish to.                                                              |
| `FRONTEND_URL`           | GitHub repo variable (frontend)                                    | Frontend deploy job                      | Records the live site URL in the deploy summary.                                                          |

![Render environment variables (values hidden)](screenshots/render-env-vars.png)

_The backend’s production variables in Render, with their values hidden._

![Atlas database user](screenshots/atlas-database-user.png)

_`gams_prod_user` has the `readWriteAnyDatabase` role, not admin access._

I gave each workflow only the permissions it needs: `contents: read` to check out the code, `checks: write` to publish test reports, and `actions: read` only on the frontend deploy so it can download the build from CI. I used variables for public values like site URLs and secrets for anything that grants access. For Docker Hub, I used a token I can revoke instead of my password. In both repos, only `main` can deploy to `production`. The Render hook and Netlify token are environment secrets, so each deploy job can only read its secret after I approve it. I also turned off admin bypass so I can’t skip that approval as repo admin.

I put the production database in its own Atlas project and gave `gams_prod_user` the `readWriteAnyDatabase` role. That gives it read/write access beyond the GAMS database, but not admin access. I could narrow that to the GAMS database alone. Render’s free service uses shared regional IP ranges, and dedicated outbound IPs need a paid Pro workspace or higher. I allowed `0.0.0.0/0` in Atlas, so any IPv4 address can try to connect, but the database still requires a valid username and password. I could restrict that rule to Render’s regional ranges, though those addresses would still be shared with other Render users.

## 8. Optimisation & DRY

I used `cache: npm` so later CI runs can reuse package downloads. In CI, `cancel-in-progress: true` cancels an older run when I push again. Deploys use `cancel-in-progress: false` instead, so a second deploy waits rather than cutting the first one off halfway. With Docker’s layer cache (`type=gha`), a later backend build took 8 seconds instead of 51, with 47% cached. CI exports the frontend build as the `frontend-dist` artifact. The separate frontend `deploy.yml` workflow uses the CI run ID to download and publish that same build, so it doesn’t build the frontend twice. CI also exports the test logs as artifacts I can download from the run page.

I pinned Node 22 in `.nvmrc` and used `node-version-file` in CI so it reads the same version I use locally. Each CI workflow sets `NODE_ENV` to `test` once for its jobs. Only the frontend build step changes it to `production`. The backend deploy workflow builds the `IMAGE` name once from `DOCKERHUB_USERNAME` and `DOCKERHUB_REPO`. The build job then passes the exact image tag to the deploy job through `outputs`, so the deploy job doesn’t have to work it out again.

Both lint jobs call `reusable-node-check.yml`, so I only maintain the steps that check out the code, set up Node, install dependencies and run the check in one place. The backend calls the file locally; the frontend calls the same file from the backend repo at `@main`. Workflow-level `env` values don’t carry over to a called workflow, so I pass the command in as an input. Inside the reusable workflow, I use one of GitHub’s recommended practices for reducing the risk of script injection: I read the input through `env` instead of inserting `${{ inputs.command }}` directly into `run` (GitHub, n.d.-d). Using `@main` means a change to the shared file affects both repos straight away.

![Backend lint via reusable workflow](screenshots/backend-reusable-workflow-lint.png)

_The backend lint job running through its local `reusable-node-check.yml`._

![Frontend lint via reusable workflow](screenshots/frontend-reusable-workflow-lint.png)

_The frontend lint job using the same Node setup and lint steps._

![Frontend using the backend's workflow file](screenshots/frontend-reusable-workflow-source.png)

_The frontend calls the workflow from the backend repo at `@main`._

## 9. Deployment Revisions & Rollback

I keep every backend image on Docker Hub with its own `sha-` tag, and Render’s events list shows which tag each deploy used. Netlify keeps each frontend deploy labelled with its commit. If I need an older frontend version, I republish it manually from the Netlify dashboard. The rollback workflow is for the backend only.

To roll back the backend, I run **Backend Deploy** with an older `sha-` tag. The workflow skips the build, but the deploy still needs my approval. The **Check image exists** step runs `docker manifest inspect` before calling Render, so a typo stops the workflow without changing the live service. If the tag exists, the workflow tells Render to deploy that exact image. The run summary says **Rollback** when I supply a tag and **Release** for a normal release. I tested both directions: first back to `sha-d6b7d64`, then forward to `sha-d9c6f5d`. I used the same action both times. It took seconds to request each deploy because neither image needed rebuilding.

![Rollback: entering an old image tag](screenshots/backend-rollback-run-input.png)

_I entered `sha-d6b7d64` in Backend Deploy to roll back to that image._

![Rollback run: build skipped, waiting for approval](screenshots/backend-rollback-waiting.png)

_The rollback skipped the image build but still waited for my approval._

![Rollback succeeded](screenshots/backend-rollback-success.png)

_The run finished with `Rollback` in the summary instead of `Release`._

![Render showing the rollback](screenshots/render-rollback-event.png)

_Render’s events list shows the deploy back to `sha-d6b7d64`, then forward again to `sha-d9c6f5d`._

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
| Publishing from Actions | The workflow logs in with `DOCKERHUB_USERNAME` and a separate `DOCKERHUB_TOKEN` secret.                                       | The workflow can publish its repo’s image with the built-in `GITHUB_TOKEN` (GitHub, n.d.-e).             |
| Fit with Render         | Render can pull the public image by tag without a registry login.                                                             | Render also supports public GHCR images, so this wasn’t a Docker Hub-only advantage (Render, n.d.-a).    |

I chose Docker Hub because I’d used it in earlier work and already knew how to check which tags had been pushed. That gave me a straightforward way to follow a release: the `sha-` tag in the GitHub Actions summary is the same one I can look up on Docker Hub and pass to Render for a rollback. GHCR would have worked too, and it would have meant one less secret to manage. With Docker Hub, I used a separate read/write token with an expiry date instead of putting my account password in CI.

### Database

I kept MongoDB because the app already uses it through Mongoose. Switching to a relational database would mean rewriting the parts of the backend that read and write data. I ruled out running MongoDB in a second container on Render’s free plan because I’d lose the data stored there whenever the database service restarted, redeployed or spun down (Render, n.d.-b). With Atlas, the data lives separately from the app, so I can deploy a new backend image or roll back to an older tag without resetting the database.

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
2. **GitHub, both repos:** add the GitHub secrets and variables listed in [Section 7](#7-environment-variables--secrets), except the ones that come from Render and Netlify in steps 4 and 5. Create a `production` environment with yourself as required reviewer, limited to the `main` branch.
3. **First image:** run **Backend Deploy** on `main` with the tag left blank. The build job pushes the first image to Docker Hub, and the deploy job waits for approval. Don't approve it yet.
4. **Render:** create a web service from an existing image (`docker.io/<username>/<repo>:latest`) and add `MONGODB_URI`, `JWT_SECRET` and `NODE_ENV=production` as environment variables. In GitHub, add the deploy hook URL to the backend's `production` environment as `RENDER_DEPLOY_HOOK_URL`, and the service URL as `BACKEND_URL` (backend) and `VITE_API_URL` (frontend). Then approve the deploy waiting from step 3.
5. **Netlify:** create a site and a personal access token. In the frontend repo, add the token to the `production` environment as `NETLIFY_AUTH_TOKEN`, and the site ID and site URL as `NETLIFY_SITE_ID` and `FRONTEND_URL`.
6. **Frontend reusable workflow:** in the frontend `ci.yml`, change `c-joss/DEV1004_cicd_backend_GAMS` to your own backend repo.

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
- GitHub (n.d.-d) _Secure use reference_. Available at: https://docs.github.com/en/actions/reference/security/secure-use (Accessed: 6 December 2026).
- GitHub (n.d.-e) _Working with the Container registry_. Available at: https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry (Accessed: 5 December 2026).
- GitHub (n.d.-f) _Configuring the retention period for checks, workflow runs, commit statuses, artifacts, and logs in your organization_. Available at: https://docs.github.com/en/organizations/managing-organization-settings/configuring-the-retention-period-for-github-actions-artifacts-and-logs-in-your-organization (Accessed: 6 December 2026).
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
