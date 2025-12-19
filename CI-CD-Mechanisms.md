# CI/CD Mechanisms for LINDAS Ecosystem

This document provides a comprehensive overview of the Continuous Integration and Continuous Deployment (CI/CD) mechanisms across the LINDAS ecosystem, including interactions between CI/CD pipelines and data pipelines.

## Table of Contents

- [Overview](#overview)
- [GitOps Infrastructure](#gitops-infrastructure)
- [Component CI/CD Pipelines](#component-cicd-pipelines)
  - [Cube Creator](#cube-creator)
  - [Trifid](#trifid)
  - [Barnard59](#barnard59)
  - [Cube Validator](#cube-validator)
  - [LD Widget](#ld-widget)
  - [Stack Libraries](#stack-libraries)
  - [Cube Link](#cube-link)
- [Artifact Management](#artifact-management)
- [Data Pipeline Integration](#data-pipeline-integration)
- [CI/CD Architecture Diagram](#cicd-architecture-diagram)

---

## Overview

The LINDAS ecosystem uses a multi-layered CI/CD approach combining:

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Source Control** | GitHub | Code repositories for all components |
| **CI/CD Pipelines** | GitHub Actions | Automated testing, building, and publishing |
| **Container Registry** | GitHub Container Registry (GHCR) | Docker image storage |
| **GitOps** | FluxCD | Kubernetes deployment automation |
| **Data Pipelines** | GitLab CI | Data transformation and publishing |
| **Release Management** | Changesets | Version management and npm publishing |

---

## GitOps Infrastructure

The LINDAS infrastructure is managed via GitOps using **FluxCD** from a central GitLab repository (`gitlab.ldbar.ch/vshn/gitops-main`).

### Environment Structure

| Environment | Namespace | Image Tag Pattern | Auto-Update |
|-------------|-----------|-------------------|-------------|
| **INT** | zazuko-int | `pipeline-master-*`, `int_*` | Enabled |
| **TEST** | zazuko-test | `test_*` | Enabled |
| **PROD** | zazuko-prod | `prod_*` | Disabled (manual) |

### FluxCD Configuration

```
gitops-main/
├── clusters/
│   └── sbar/
│       ├── flux-system/           # FluxCD core controllers
│       ├── helmrepositories/      # Helm chart sources
│       ├── sealed-secrets/        # Secret encryption
│       ├── stardog-*/             # Database instances (int/prod/test)
│       ├── zazuko/                # LINDAS applications
│       │   ├── int/               # INT environment
│       │   ├── test/              # TEST environment
│       │   ├── prod/              # PROD environment
│       │   ├── cube-validator/
│       │   └── ld-widget/
│       └── user-role-operator/    # Stardog user management
```

### Image Automation

- **Image Reflector Controller**: Polls container registries every 5 minutes
- **Image Automation Controller**: Updates Git with new image tags
- **INT/TEST**: Automatic updates from `pipeline-*` tags
- **PROD**: Manual updates via Git commits (suspended automation)

### Deployed Components

| Component | Image Registry | Helm Chart |
|-----------|----------------|------------|
| Trifid-Lindas | `ghcr.io/swissfederalarchives/lindas-admin-ch` | appuio/trifid v2.0.2 |
| Cube Creator API | `ghcr.io/swissfederalarchives/lindas-cube-creator-api` | Custom |
| Cube Creator App | `ghcr.io/swissfederalarchives/lindas-cube-creator-app` | Custom |
| Cube Creator CLI | `ghcr.io/swissfederalarchives/lindas-cube-creator-cli` | Custom |
| Cube Validator | `ghcr.io/swissfederalarchives/lindas-cube-validator` | Custom |
| LD Widget | `ghcr.io/swissfederalarchives/lindas-ld-widget` | Custom |
| Stardog | appuio charts | appuio/stardog v0.26.2-1 |

---

## Component CI/CD Pipelines

### Cube Creator

**Repository**: `github.com/SwissFederalArchives/lindas-cube-creator`

#### Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `main.yaml` | Push/PR | Lint, test, build, publish Docker images |
| `pipeline.yaml` | Manual dispatch | Data transformation and publishing |
| `rollback.yaml` | Manual dispatch | Disaster recovery for images |

#### Pipeline Stages

```mermaid
graph LR
    A[Lint] --> B[Unit Tests]
    B --> C[Integration Tests]
    C --> D[Build Docker Images]
    D --> E[Publish to GHCR]
    E --> F[Sentry Release]
```

#### Docker Images

| Component | Dockerfile | Port | Base Image |
|-----------|------------|------|------------|
| **app** (UI) | `app.Dockerfile` | 80 | nginx:1.25.3 |
| **api** (Backend) | `api.Dockerfile` | 45670 | node:18.19.1 |
| **cli** (Pipeline) | `cli.Dockerfile` | 8080 | node:18.19.1 |

#### Image Tagging Strategy

| Branch | Tags |
|--------|------|
| `develop` | `test-{VERSION}`, `test-latest` |
| `master` | `prod-{VERSION}`, `v{VERSION}`, `latest` |

---

### Trifid

**Repository**: `github.com/zazuko/trifid` (fork: `github.com/SwissFederalArchives/lindas-trifid`)

#### Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `test.yaml` | Push | Run tests, upload coverage to Codecov |
| `docker.yaml` | Tags `trifid@*.*.*` | Multi-arch Docker build and push |
| `release.yaml` | Push to main | Changesets release and npm publish |
| `codeql.yaml` | Weekly/Push/PR | Security vulnerability scanning |

#### Docker Configuration

- **Multi-architecture**: linux/amd64, linux/arm64/v8
- **Registries**: GHCR (`ghcr.io/zazuko/trifid`) + Docker Hub (`zazuko/trifid`)
- **Image Signing**: Cosign with GitHub OIDC tokens
- **Base Image**: node:22-alpine with Tini

#### Monorepo Structure

12 packages published to npm under `@lindas/` scope:
- `@lindas/trifid` (main application)
- `@lindas/trifid-core`
- Plugin packages (graph-explorer, yasgui, sparql-proxy, etc.)

---

### Barnard59

**Repository**: `github.com/SwissFederalArchives/lindas-barnard59`

#### Workflow Jobs

| Job | Platform | Purpose |
|-----|----------|---------|
| `test` | Ubuntu | Per-package tests with coverage |
| `type-check` | Ubuntu | TypeScript validation |
| `test-e2e` | Ubuntu | End-to-end pipeline tests |
| `test-cli` | Ubuntu | CLI package tests |
| `lint` | Ubuntu | ESLint validation |
| `ensure-manifests` | Ubuntu | Validate manifest.ttl files |
| `smoke-test-cli` | Ubuntu/macOS/Windows | Cross-platform CLI tests |
| `global-installation` | Ubuntu/macOS/Windows | npm global install tests |
| `release` | Ubuntu | Changesets publish to npm |

#### Monorepo Packages

15 packages under `@lindas/` scope:
- `@lindas/barnard59` (CLI)
- `@lindas/barnard59-core`, `base`, `cube`, `csvw`, `formats`, `graph-store`, `http`, `rdf`, `s3`, `sparql`, `shacl`, `validation`, `env`, `ftp`

---

### Cube Validator

**Repository**: `github.com/SwissFederalArchives/lindas-cube-validator`

#### Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `ci.yml` | Push/PR to main | Build Angular app, upload artifacts |
| `docker.yml` | Push to main, tags | Build and push Docker image |

#### Docker Configuration

- **Multi-stage build**: Node 22-alpine (builder) + nginx:1.26-alpine (runtime)
- **Registry**: GHCR (`ghcr.io/swissfederalarchives/lindas-cube-validator`)
- **Angular version**: 19.x

#### GitLab CI Integration

Also configured with `.gitlab-ci.yml` using Kaniko for registry.ldbar.ch builds.

---

### LD Widget

**Repository**: `github.com/SwissFederalArchives/lindas-ld-widget`

#### Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `docker.yaml` | Push to main, tags | Multi-arch Docker build |
| `github-pages.yaml` | Push to main | Deploy to GitHub Pages |

#### Dual Deployment

1. **Docker**: GHCR for orchestrated deployments
2. **GitHub Pages**: Static web deployment at ld-widget.zazuko.com

---

### Stack Libraries

**Repository**: `github.com/SwissFederalArchives/lindas-stack-libraries`

#### Workflow Jobs

| Job | Purpose |
|-----|---------|
| `build-and-test` | Matrix tests on Node 18, 20, 22 |
| `security-audit` | npm audit for vulnerabilities |
| `release` | Changesets publish to npm |

#### Build System

- **Monorepo Tool**: Turbo for orchestrated builds
- **Packages**: `@lindas/formats-lazy`, `@lindas/env-core`, etc.

---

### Cube Link

**Repository**: `github.com/SwissFederalArchives/lindas-cube-link`

#### Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `test.yaml` | Push/PR | Cross-platform validation tests |
| `ci.yaml` | Push (non-dependabot), tags | Test + Docker build |
| `release.yaml` | Push to main | Changesets release |

#### Build Process

Uses ReSpec to generate HTML documentation before containerization.

---

## Artifact Management

### Container Registries

| Registry | URL | Usage |
|----------|-----|-------|
| GitHub Container Registry | `ghcr.io/swissfederalarchives/*` | Primary for all components |
| GitLab Registry | `registry.ldbar.ch/zazuko/*` | Secondary for some components |
| Docker Hub | `index.docker.io/zazuko/*` | Public Trifid images |

### NPM Packages

All packages published under `@lindas/` scope to npm registry:

| Package Group | Examples |
|---------------|----------|
| Trifid | `@lindas/trifid`, `@lindas/trifid-core` |
| Barnard59 | `@lindas/barnard59`, `@lindas/barnard59-cube` |
| Stack Libraries | `@lindas/formats-lazy`, `@lindas/env-core` |

### Image Tagging Convention

| Pattern | Environment | Example |
|---------|-------------|---------|
| `pipeline-master-*` | INT | `pipeline-master-20251219-123456` |
| `int_*` | INT | `int_2025-12-19_112922` |
| `test_*` | TEST | `test_2025-12-15_102219` |
| `prod_*` | PROD | `prod_2025-10-14_112954` |
| `v*.*.*` | Release | `v1.2.3` |
| `branch-main-*` | Main branch | `branch-main-20251219123456` |

---

## Data Pipeline Integration

### Cube Creator Data Pipeline

The Cube Creator integrates CI/CD with data pipelines:

```mermaid
graph TD
    A[CSV/Data Files] --> B[S3/MinIO Storage]
    B --> C[Cube Creator UI]
    C --> D[GitLab CI Pipeline]
    D --> E[barnard59 Transform]
    E --> F[SHACL Validation]
    F --> G[Stardog Triplestore]

    subgraph "CI/CD"
    H[GitHub Actions] --> I[Docker Build]
    I --> J[GHCR Push]
    J --> K[FluxCD Sync]
    K --> L[Kubernetes Deploy]
    end

    C -.-> H
```

### Pipeline Trigger Flow

1. **Data Upload**: Files uploaded to S3/MinIO via Cube Creator UI
2. **Pipeline Trigger**: Cube Creator API triggers GitLab CI pipeline
3. **Transformation**: barnard59 processes CSV to RDF
4. **Validation**: SHACL shapes validate cube structure
5. **Publishing**: RDF triples published to Stardog endpoints

### GitLab CI Configuration (Data Pipelines)

Located in Cube Creator CLI, triggered via API:

```yaml
# Example pipeline job structure
transform:
  stage: transform
  script:
    - barnard59 run transform.ttl
  artifacts:
    paths:
      - output/*.nt

publish:
  stage: publish
  script:
    - barnard59 run publish.ttl --endpoint $SPARQL_ENDPOINT
```

---

## CI/CD Architecture Diagram

```mermaid
graph TB
    subgraph "Development"
        DEV[Developer] --> GH[GitHub Repositories]
    end

    subgraph "GitHub Actions CI/CD"
        GH --> LINT[Lint & Type Check]
        LINT --> TEST[Unit & E2E Tests]
        TEST --> BUILD[Docker Build]
        BUILD --> SIGN[Image Signing]
        SIGN --> PUSH[Push to GHCR]

        GH --> CS[Changesets]
        CS --> NPM[npm Publish]
    end

    subgraph "Container Registries"
        PUSH --> GHCR[GitHub Container Registry]
        PUSH --> DH[Docker Hub]
        PUSH --> GLREG[GitLab Registry]
    end

    subgraph "GitOps - FluxCD"
        GHCR --> IRC[Image Reflector Controller]
        IRC --> IAC[Image Automation Controller]
        IAC --> GITOPS[GitOps Repo]
        GITOPS --> FLUX[FluxCD Controllers]
    end

    subgraph "Kubernetes Cluster"
        FLUX --> INT[INT Namespace]
        FLUX --> TEST2[TEST Namespace]
        FLUX --> PROD[PROD Namespace]

        INT --> APPS1[Trifid, Cube Creator, etc.]
        TEST2 --> APPS2[Trifid, Cube Creator, etc.]
        PROD --> APPS3[Trifid, Cube Creator, etc.]
    end

    subgraph "Data Pipelines"
        APPS1 --> GLCI[GitLab CI]
        GLCI --> B59[barnard59]
        B59 --> SD[Stardog]
    end

    subgraph "Monitoring"
        APPS3 --> GRAF[Grafana]
        APPS3 --> GRAY[Graylog]
        APPS3 --> PROM[Prometheus]
    end
```

---

## Security Practices

### Image Security

- **Cosign Signing**: Production images signed with GitHub OIDC tokens
- **Multi-stage Builds**: Minimal runtime images without build dependencies
- **Non-root Users**: Containers run as non-privileged users
- **Sealed Secrets**: Kubernetes secrets encrypted in Git

### Dependency Management

- **Dependabot**: Weekly automated dependency updates
- **npm Audit**: Security vulnerability scanning in CI
- **CodeQL**: Weekly security code analysis

### Access Control

- **GitHub Tokens**: Scoped permissions for CI/CD
- **NPM Tokens**: Automated publishing credentials
- **GitLab Tokens**: Data pipeline authentication

---

## Related Documentation

- [Architecture](Architecture) - Overall system architecture
- [Technical Components](Technical-Components) - Component details
- [Data Integration](Data-Integration) - Data pipeline processes
- [LINDASnext](LINDASnext) - Migration to GraphDB EE
