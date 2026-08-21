# Pipeline Audit

## lint

**Purpose:**  
The lint job checks the source code for linting errors and coding issues.

**Problem:**  
The original workflow did not define a timeout and did not explicitly control its position in the pipeline.

**Fix:**  
A 10-minute timeout was added. Lint is the first validation job, so other validation jobs depend on it using `needs: lint`.

## unit-tests

**Purpose:**  
The unit-tests job runs the application's unit test suite.

**Problem:**  
The original workflow had no `needs:` dependency, so it could start at the same time as lint. It also had no timeout.

**Fix:**  
The job now uses `needs: lint`, ensuring lint passes before unit tests start. A 15-minute timeout was also added.

## build

**Purpose:**  
The build job installs dependencies and creates the application's `dist/` build output.

**Problem:**  
The original workflow had no dependency on lint and did not upload the generated `dist/` directory.

**Fix:**  
The build job now uses `needs: lint`, has a 20-minute timeout, and uploads `dist/` using `actions/upload-artifact@v4` with the artifact name `app-build`.

## integration-tests

**Purpose:**  
The integration-tests job runs integration tests against the built application.

**Problem:**  
The original workflow did not depend on the build job and did not download the build artifact. Therefore, the required `dist/` directory was not available on the integration-test runner.

**Fix:**  
The job now uses `needs: build`, has a 30-minute timeout, and downloads the `app-build` artifact using `actions/download-artifact@v4` before running the integration tests.

## deploy-staging

**Purpose:**  
The deploy-staging job deploys the validated application to the staging environment.

**Problem:**  
The original workflow had no dependency on the validation jobs and had no branch restriction, meaning it could run on feature branches.

**Fix:**  
The job now depends on both `unit-tests` and `integration-tests` using `needs: [unit-tests, integration-tests]`. It only runs when `github.ref == 'refs/heads/main'` and has a 15-minute timeout.

## deploy-production

**Purpose:**  
The deploy-production job deploys the application to production.

**Problem:**  
The original workflow had no dependency on staging and no branch restriction. This meant production could run on every pushed branch without waiting for staging validation.

**Fix:**  
The job now depends on `deploy-staging`, only runs when `github.ref == 'refs/heads/main'`, and has a 15-minute timeout.

## notify

**Purpose:**  
The notify job reports the result of the pipeline.

**Problem:**  
The original job did not use `if: always()`. It could therefore be skipped when an upstream job failed.

**Fix:**  
`if: always()` was added so the notification job runs regardless of the success or failure of previous jobs. A 15-minute timeout was also added.

## Final Pipeline Design

The final dependency structure is:

lint
→ unit-tests
→ deploy-staging
→ deploy-production

and:

lint
→ build
→ integration-tests
→ deploy-staging

Unit tests and build run in parallel after lint succeeds.

The build artifact `app-build` is uploaded by the build job and downloaded by the integration-tests job.

Staging and production deployments are restricted to the `main` branch.
