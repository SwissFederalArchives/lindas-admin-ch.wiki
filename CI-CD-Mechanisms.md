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

### CI/CD Architecture Overview

![CI/CD Overview](diagrams/images/cicd-overview.png)

<details>
<summary>View Mermaid source</summary>

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#e3f2fd', 'primaryTextColor': '#0d47a1', 'primaryBorderColor': '#1976d2', 'lineColor': '#1976d2', 'secondaryColor': '#f3e5f5', 'tertiaryColor': '#e8f5e9'}}}%%
flowchart TB
    subgraph DEV["Development"]
        DEVS[Developers]
        GITHUB[GitHub Repositories]
    end

    subgraph GHACTIONS["GitHub Actions CI/CD"]
        LINT[Lint & Type Check]
        TEST[Unit & E2E Tests]
        BUILD[Docker Multi-arch Build]
        SIGN[Cosign Image Signing]
        PUBLISH[Publish Artifacts]
    end

    subgraph REGISTRIES["Artifact Registries"]
        GHCR[GHCR<br/>ghcr.io/swissfederalarchives]
        NPM[npm Registry<br/>@lindas/* packages]
        DH[Docker Hub<br/>zazuko/*]
    end

    subgraph GITOPS["GitOps - FluxCD"]
        IRC[Image Reflector<br/>Polls every 5 min]
        IAC[Image Automation<br/>Updates tags]
        REPO[gitops-main<br/>GitLab]
    end

    subgraph K8S["Kubernetes Clusters"]
        INT[zazuko-int<br/>Auto-update]
        TEST_ENV[zazuko-test<br/>Auto-update]
        PROD[zazuko-prod<br/>Manual]
    end

    DEVS --> GITHUB
    GITHUB --> GHACTIONS
    LINT --> TEST --> BUILD --> SIGN --> PUBLISH
    PUBLISH --> GHCR
    PUBLISH --> NPM
    PUBLISH --> DH
    GHCR --> IRC --> IAC --> REPO
    REPO --> INT & TEST_ENV & PROD
```

</details>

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

### GitOps Architecture

![GitOps Architecture](diagrams/images/gitops-architecture.png)

<details>
<summary>View Mermaid source</summary>

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#e1f5fe', 'primaryTextColor': '#01579b', 'primaryBorderColor': '#0288d1', 'lineColor': '#0288d1', 'secondaryColor': '#f1f8e9', 'tertiaryColor': '#fff3e0'}}}%%
flowchart TB
    subgraph REGISTRIES["Container Registries"]
        GHCR[ghcr.io/swissfederalarchives/*]
        ZAZUKO[ghcr.io/zazuko/*]
        GITLAB[registry.ldbar.ch/zazuko/*]
    end

    subgraph FLUXCD["FluxCD Controllers"]
        IRC[Image Reflector Controller<br/>Polls every 5 minutes]
        IAC[Image Automation Controller<br/>Updates image tags]
        SC[Source Controller<br/>Git repository sync]
        KC[Kustomize Controller<br/>Apply manifests]
        HC[Helm Controller<br/>Helm releases]
        SS[Sealed Secrets Controller<br/>Decrypt secrets]
    end

    subgraph GITOPS["GitOps Repository"]
        direction TB
        REPO[gitops-main]
        SBAR[clusters/sbar/]
        PROD1[clusters/c-sbar-prod1/]

        subgraph ENVS["Environment Configs"]
            INTCFG[zazuko/int/]
            TESTCFG[zazuko/test/]
            PRODCFG[zazuko/prod/]
        end
    end

    subgraph K8S_SBAR["sbar Cluster"]
        INT_NS[zazuko-int<br/>Auto-update enabled]
        TEST_NS[zazuko-test<br/>Auto-update enabled]
        PROD_NS[zazuko-prod<br/>Manual updates]
        CV_NS[zazuko-cube-validator]
        LDW_NS[zazuko-ld-widget]
    end

    subgraph K8S_PROD1["c-sbar-prod1 Cluster"]
        SD_INT[stardog-int]
        SD_TEST[stardog-test]
        SD_PROD[stardog-prod]
        CV_PROD1[cube-validator]
        LDW_PROD1[ld-widget]
    end

    REGISTRIES --> IRC
    IRC --> IAC
    IAC -->|"Update tags"| GITOPS
    GITOPS --> SC
    SC --> KC
    SC --> HC
    KC --> K8S_SBAR
    HC --> K8S_SBAR
    KC --> K8S_PROD1
    HC --> K8S_PROD1
    SS --> K8S_SBAR
    SS --> K8S_PROD1
```

</details>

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

![Cube Creator Pipeline](diagrams/images/cube-creator-pipeline.png)

<details>
<summary>View Mermaid source</summary>

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#e8f5e9', 'primaryTextColor': '#1b5e20', 'primaryBorderColor': '#43a047', 'lineColor': '#43a047', 'secondaryColor': '#fff8e1', 'tertiaryColor': '#fce4ec'}}}%%
flowchart TB
    subgraph TRIGGERS["Workflow Triggers"]
        PUSH[Push to develop/master]
        PROPEN[Pull Request]
        MANUAL[Manual Dispatch]
    end

    subgraph WORKFLOWS["GitHub Workflows"]
        MAIN[main.yaml<br/>Lint, Test, Build]
        PIPELINE[pipeline.yaml<br/>Data Transform]
        ROLLBACK[rollback.yaml<br/>Disaster Recovery]
    end

    subgraph MAINJOB["Main Pipeline Jobs"]
        LINT[Lint Check<br/>ESLint]
        UNIT[Unit Tests<br/>Jest + Coverage]
        INTTEST[Integration Tests<br/>Docker Compose]
        DOCKERBUILD[Docker Build<br/>Multi-component]
    end

    subgraph IMAGES["Docker Images"]
        APP[app<br/>nginx:1.25.3<br/>Port 80]
        API[api<br/>node:18.19<br/>Port 45670]
        CLI[cli<br/>node:18.19<br/>Port 8080]
    end

    subgraph TAGS["Image Tagging"]
        DEVTAG[develop branch<br/>test-VERSION<br/>test-latest]
        PRODTAG[master branch<br/>prod-VERSION<br/>v-VERSION<br/>latest]
    end

    subgraph REGISTRIES["Registries"]
        GHCR[GHCR<br/>ghcr.io/swissfederalarchives]
        GITLAB[GitLab Registry<br/>registry.ldbar.ch]
    end

    PUSH --> MAIN
    PROPEN --> MAIN
    MANUAL --> PIPELINE
    MANUAL --> ROLLBACK

    MAIN --> LINT --> UNIT --> INTTEST --> DOCKERBUILD
    DOCKERBUILD --> APP & API & CLI
    APP --> DEVTAG & PRODTAG
    API --> DEVTAG & PRODTAG
    CLI --> DEVTAG & PRODTAG
    DEVTAG --> REGISTRIES
    PRODTAG --> REGISTRIES
```

</details>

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

![Trifid Pipeline](diagrams/images/trifid-pipeline.png)

<details>
<summary>View Mermaid source</summary>

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#f3e5f5', 'primaryTextColor': '#4a148c', 'primaryBorderColor': '#7b1fa2', 'lineColor': '#7b1fa2', 'secondaryColor': '#e0f7fa', 'tertiaryColor': '#fff8e1'}}}%%
flowchart TB
    subgraph TRIGGERS["Workflow Triggers"]
        PUSH[Push to main]
        PROPEN[Pull Request]
        TAGREL[Tag trifid@*.*.*]
        WEEKLY[Weekly Schedule]
    end

    subgraph WORKFLOWS["GitHub Workflows"]
        TEST[test.yaml<br/>Run tests<br/>Codecov upload]
        DOCKER[docker.yaml<br/>Multi-arch build<br/>amd64 + arm64]
        RELEASE[release.yaml<br/>Changesets<br/>npm publish]
        CODEQL[codeql.yaml<br/>Security scan]
    end

    subgraph DOCKERBUILD["Docker Configuration"]
        MULTI[Multi-architecture<br/>linux/amd64<br/>linux/arm64/v8]
        BASE[Base Image<br/>node:22-alpine<br/>with Tini]
        COSIGN[Image Signing<br/>Cosign + OIDC]
    end

    subgraph REGISTRIES["Registries"]
        GHCR[GHCR<br/>ghcr.io/zazuko/trifid]
        DH[Docker Hub<br/>zazuko/trifid]
    end

    subgraph NPM["NPM Packages"]
        TRIFID_PKG["lindas/trifid"]
        CORE_PKG["lindas/trifid-core"]
        PLUGINS[12 plugin packages<br/>graph-explorer, yasgui,<br/>sparql-proxy, etc.]
    end

    PUSH --> TEST
    PUSH --> RELEASE
    PROPEN --> TEST
    TAGREL --> DOCKER
    WEEKLY --> CODEQL

    DOCKER --> MULTI
    MULTI --> BASE
    BASE --> COSIGN
    COSIGN --> REGISTRIES

    RELEASE --> NPM
```

</details>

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

![Barnard59 Pipeline](diagrams/images/barnard59-pipeline.png)

<details>
<summary>View Mermaid source</summary>

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#fff3e0', 'primaryTextColor': '#e65100', 'primaryBorderColor': '#ff9800', 'lineColor': '#ff9800', 'secondaryColor': '#e8f5e9', 'tertiaryColor': '#e3f2fd'}}}%%
flowchart TB
    subgraph TRIGGER["Trigger"]
        PUSH[Push/PR to main]
    end

    subgraph MATRIX["Test Matrix"]
        NODE18[Node 18]
        NODE20[Node 20]
        NODE22[Node 22]
    end

    subgraph JOBS["Workflow Jobs"]
        TEST[test<br/>Per-package tests<br/>with coverage]
        TYPECHECK[type-check<br/>TypeScript validation]
        E2E[test-e2e<br/>End-to-end tests]
        CLI[test-cli<br/>CLI package tests]
        LINTJOB[lint<br/>ESLint validation]
        MANIFEST[ensure-manifests<br/>Validate manifest.ttl]
    end

    subgraph CROSSPLATFORM["Cross-Platform Tests"]
        UBUNTU[Ubuntu]
        MACOS[macOS]
        WINDOWS[Windows]
    end

    subgraph SMOKE["Smoke Tests"]
        SMOKECLI[smoke-test-cli<br/>Cross-platform CLI]
        GLOBAL[global-installation<br/>npm global install]
    end

    subgraph RELEASE["Release"]
        CHANGESETS[Changesets<br/>Version bump]
        NPMPUB[npm publish<br/>15 packages]
    end

    subgraph PACKAGES["lindas Packages"]
        B59_PKG["lindas/barnard59"]
        CORE_PKG["lindas/barnard59-core"]
        CUBE_PKG["lindas/barnard59-cube"]
        CSVW_PKG["lindas/barnard59-csvw"]
        MORE[+ 11 more packages]
    end

    TRIGGER --> MATRIX
    MATRIX --> JOBS
    JOBS --> CROSSPLATFORM
    CROSSPLATFORM --> SMOKE
    SMOKE --> RELEASE
    RELEASE --> PACKAGES
```

</details>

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

### NPM Release Flow

![NPM Release Flow](diagrams/images/npm-release-flow.png)

<details>
<summary>View Mermaid source</summary>

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#fce4ec', 'primaryTextColor': '#880e4f', 'primaryBorderColor': '#c2185b', 'lineColor': '#c2185b', 'secondaryColor': '#e8f5e9', 'tertiaryColor': '#e3f2fd'}}}%%
flowchart LR
    subgraph DEV["Development"]
        CODE[Code Changes]
        CHANGESET[npx changeset<br/>Create changeset file]
    end

    subgraph PR["Pull Request"]
        PROPEN[Open PR]
        REVIEW[Code Review]
        MERGE[Merge to main]
    end

    subgraph CICD["CI/CD Pipeline"]
        DETECT[Detect changesets]
        VERSION[changeset version<br/>Bump versions]
        CHANGELOG[Update CHANGELOG.md]
    end

    subgraph PUBLISH["Publish"]
        NPMPUB[npm publish<br/>@lindas/* packages]
        GITTAG[Create Git tags]
        GHREL[GitHub Release]
    end

    subgraph CONSUMERS["Consumers"]
        TRIFID[lindas-admin-ch]
        CC[lindas-cube-creator]
        CV[lindas-cube-validator]
    end

    CODE --> CHANGESET
    CHANGESET --> PROPEN
    PROPEN --> REVIEW
    REVIEW --> MERGE
    MERGE --> DETECT
    DETECT --> VERSION
    VERSION --> CHANGELOG
    CHANGELOG --> PUBLISH
    PUBLISH --> CONSUMERS
```

</details>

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

![Cube Creator Data Pipeline](diagrams/images/cube-creator-data-pipeline.png)

<details>
<summary>View Mermaid source</summary>

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#e0f2f1', 'primaryTextColor': '#004d40', 'primaryBorderColor': '#00897b', 'lineColor': '#00897b', 'secondaryColor': '#fff8e1', 'tertiaryColor': '#fce4ec'}}}%%
flowchart TB
    subgraph USER["User Actions"]
        UPLOAD[Upload CSV/Excel Files]
        CONFIG[Configure Mappings]
        TRIGGER[Trigger Pipeline]
    end

    subgraph CCUI["Cube Creator UI"]
        PROJECT[Create/Edit Project]
        MAPPING[Define Column Mappings]
        PREVIEW[Preview Transformations]
        MONITOR[Monitor Pipeline Status]
    end

    subgraph CCAPI["Cube Creator API"]
        STORE[Store Files to S3/MinIO]
        APITRIGGER[Trigger GitLab Pipeline]
        CALLBACK[Receive Status Callbacks]
    end

    subgraph S3["S3/MinIO Storage"]
        CSV[Source CSV Files]
        CONFIG_S3[Pipeline Configuration]
        OUTPUT[Output RDF Files]
    end

    subgraph GITLAB["GitLab CI Pipeline"]
        FETCH[Fetch from S3]
        TRANSFORM[barnard59 Transform<br/>CSV to RDF]
        VALIDATE[SHACL Validation<br/>cube-link shapes]
        PUBLISH[Publish to Stardog]
    end

    subgraph STARDOG["Stardog Triplestore"]
        SD_TEST[stardog-test<br/>Test Environment]
        SD_INT[stardog-int<br/>Integration Environment]
        SD_PROD[stardog-prod<br/>Production Environment]
    end

    subgraph CACHE["Cache Management"]
        PURGE[clear-sparql-cache<br/>CronJob every 2min]
        VARNISH[Varnish Cache<br/>Invalidate stale entries]
    end

    subgraph TRIFID["Trifid Portal"]
        QUERY[SPARQL Endpoint]
        BROWSE[Entity Browser]
        YASGUI[YASGUI Interface]
    end

    USER --> CCUI
    CCUI --> CCAPI
    CCAPI --> S3
    S3 --> GITLAB
    GITLAB --> STARDOG
    STARDOG --> CACHE
    CACHE --> TRIFID
```

</details>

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

![Security Practices](diagrams/images/security-practices.png)

<details>
<summary>View Mermaid source</summary>

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#ffebee', 'primaryTextColor': '#b71c1c', 'primaryBorderColor': '#c62828', 'lineColor': '#c62828', 'secondaryColor': '#e8f5e9', 'tertiaryColor': '#e3f2fd'}}}%%
flowchart TB
    subgraph IMGSEC["Image Security"]
        COSIGN[Cosign Signing<br/>GitHub OIDC tokens]
        MULTISTAGE[Multi-stage Builds<br/>Minimal runtime images]
        NONROOT[Non-root Users<br/>Unprivileged containers]
        READONLY[Read-only Filesystems<br/>Immutable containers]
    end

    subgraph SECRETS["Secret Management"]
        SEALED[Sealed Secrets<br/>Encrypted in Git]
        K8SSEC[Kubernetes Secrets<br/>Runtime decryption]
        ENVVAR[Environment Variables<br/>Injected at deploy]
    end

    subgraph DEPS["Dependency Management"]
        DEPENDABOT[Dependabot<br/>Weekly updates]
        AUDIT[npm audit<br/>Vulnerability scan]
        CODEQL[CodeQL<br/>Security analysis]
        SNYK[Snyk Integration<br/>Continuous monitoring]
    end

    subgraph ACCESS["Access Control"]
        GHTOKEN[GitHub Tokens<br/>Scoped permissions]
        NPMTOKEN[NPM Tokens<br/>Automated publishing]
        GLTOKEN[GitLab Tokens<br/>Pipeline auth]
        SDTOKEN[Stardog Credentials<br/>Per-environment]
    end

    subgraph NETWORK["Network Security"]
        NETPOL[Network Policies<br/>Namespace isolation]
        INGRESS[Ingress TLS<br/>Let's Encrypt certs]
        INTERNAL[Internal Services<br/>Cluster-local only]
    end

    IMGSEC --> SECRETS
    SECRETS --> DEPS
    DEPS --> ACCESS
    ACCESS --> NETWORK
```

</details>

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
