# Reusable GitHub Workflows

Centralized GitHub Actions workflows for all rhaversen projects.

## Available Workflows

### CI/CD (`ci-cd.yml`)

Full deployment pipeline for Node.js projects with Docker and Kubernetes.

**Usage:**
```yaml
name: CI/CD

on:
    push:
        branches: ["main", "staging"]

jobs:
    build-and-deploy:
        uses: rhaversen/.github/.github/workflows/ci-cd.yml@main
        with:
            project_name: "MyProject"
            dockerhub_image_name: "my-project"
            node_version: "lts/*"  # or "22" for specific version
        secrets:
            DOCKER_USERNAME: ${{ secrets.DOCKER_USERNAME }}
            DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}
            SENTRY_AUTH_TOKEN: ${{ secrets.SENTRY_AUTH_TOKEN }}
            DEVOPS_REPO_TOKEN: ${{ secrets.DEVOPS_REPO_TOKEN }}
```

**Features:**
- Environment detection (main → production, staging → staging)
- Build and test
- Source maps upload to Sentry (production only)
- Multi-platform Docker builds (arm64, amd64), reusing the layers of the last staging and production images that did not change
- Automatic deployment to DevOps repo

### Development Testing - Backend (`development-backend.yml`)

PR testing pipeline for backend Node.js projects.

**Usage:**
```yaml
name: Development Testing CI

on:
    pull_request:
        branches: ["development"]

jobs:
    test:
        uses: rhaversen/.github/.github/workflows/development-backend.yml@main
        with:
            node_version: "lts/*"
            run_unit_tests: true
            run_integration_tests: true
            run_development_tests: true
            image_platforms: "linux/amd64"  # the default; add linux/arm64 to also build the arm64 image
```

**Features:**
- One job, `test / checks`: build, lint, spellcheck, unit, integration and development environment tests, and a Docker image build, as steps; the job stops at the first that fails
- The image build reuses the layers of the last staging image that did not change
- A newer push to the same pull request cancels the run still going

### Development Testing - Frontend (`development-frontend.yml`)

PR testing pipeline for frontend Next.js projects.

**Usage:**
```yaml
name: Development Testing CI

on:
    pull_request:
        branches: ["development"]

jobs:
    test:
        uses: rhaversen/.github/.github/workflows/development-frontend.yml@main
        with:
            node_version: "lts/*"
            run_tests: true
            image_platforms: "linux/amd64"  # the default; add linux/arm64 to also build the arm64 image
```

**Features:**
- One job, `test / checks`: build, lint, spellcheck, tests (optional) and a Docker image build, as steps; the job stops at the first that fails
- A newer push to the same pull request cancels the run still going

## Projects Using These Workflows

- ExsysBackend / ExsysFrontend
- GaslightBackend / GaslightCodeRunner / GaslightFrontend
- GroupSchedulerBackend / GroupSchedulerFrontend
- LifeTrackerBackend / LifeTrackerFrontend