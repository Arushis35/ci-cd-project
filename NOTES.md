
# Block 1 - Notes

## 1. Architecture and Pipeline

### Q1. Which jobs run on GitHub-hosted runners and which on self-hosted runners?

GitHub-hosted runners are generally used for CI tasks such as:
- Checking out source code
- Installing dependencies
- Running automated tests
- Building the Docker image

Self-hosted runners are used for deployment-related tasks that require access to our self-managed Kubernetes infrastructure.

### Q2. Where does the image live between CI and CD?

The Docker image is pushed to a container registry (such as Amazon ECR). The deployment process pulls the image from the registry.

### Q3. What triggers a rollback?

A rollback can be triggered when a deployment fails, application health checks fail, or the new version does not become healthy.

Note: Verify these answers against the architecture diagram explained by your instructor.

## 2. Docker Layer Caching

Docker reuses the cached npm ci layer because package.json and package-lock.json have not changed. Only the application source code needs to be copied again.

## 3. Docker Image Size

Image: cicd-demo-app:local

Size: 87.8MB

## 4. Non-root Verification

Command: docker compose exec app whoami

Expected output: node

The application runs using an unprivileged user instead of root. 