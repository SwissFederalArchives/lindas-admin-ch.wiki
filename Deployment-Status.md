# Deployment Status

This page provides an overview of the deployment status for all LINDAS components across the three environments (Test, Integration, Production).

## Environment URLs

| Environment | LINDAS Portal | Cube Creator | Cube Validator | LD Widget |
|-------------|---------------|--------------|----------------|-----------|
| **Test** | https://test.lindas.admin.ch | https://test.cube-creator.lindas.admin.ch | - | - |
| **Integration** | https://int.lindas.admin.ch | https://int.cube-creator.lindas.admin.ch | - | - |
| **Production** | https://lindas.admin.ch | https://cube-creator.lindas.admin.ch | https://cube-validator.lindas.admin.ch | https://widget.lindas.admin.ch |

### Additional Production Domains

The production environment also serves the following specialized domains:
- `ld.admin.ch` - Main Linked Data portal
- `schema.ld.admin.ch` - Schema definitions
- `culture.ld.admin.ch` - Cultural data
- `energy.ld.admin.ch` - Energy data
- `education.ld.admin.ch` - Education data
- `agriculture.ld.admin.ch` - Agricultural data
- `environment.ld.admin.ch` - Environmental data
- `finance.ld.admin.ch` - Financial data
- `register.ld.admin.ch` - Register data
- `politics.ld.admin.ch` - Political data
- `health.ld.admin.ch` - Health data
- `communication.ld.admin.ch` - Communication data
- `transport.ld.admin.ch` - Transport data
- `population.ld.admin.ch` - Population data
- `ld.zh.ch` - Canton Zurich data

---

## Component Deployment Details

### lindas-admin-ch (Trifid)

LINDAS portal based on Trifid for browsing and querying linked data.

| Environment | Image Repository | Image Tag | Helm Chart Version |
|-------------|-----------------|-----------|-------------------|
| **Test** | `ghcr.io/swissfederalarchives/lindas-admin-ch` | `test_2025-12-15_102219` | trifid 2.0.2 |
| **Integration** | `ghcr.io/swissfederalarchives/lindas-admin-ch` | `int_2025-10-14_112922` | trifid 2.0.2 |
| **Production** | `ghcr.io/swissfederalarchives/lindas-admin-ch` | `prod_2025-10-14_112954` | trifid 2.0.2 |

**Local Package Version:** 0.14.0

**GitOps Location:** `gitops-main/clusters/sbar/zazuko/{env}/lindas/release.yaml`

---

### lindas-cube-creator

Web application for creating and managing RDF data cubes.

#### API Component

| Environment | Image Repository | Image Tag |
|-------------|-----------------|-----------|
| **Test** | `ghcr.io/swissfederalarchives/lindas-cube-creator-api` | `latest` |
| **Integration** | `ghcr.io/swissfederalarchives/lindas-cube-creator-api` | `pipeline-master-19136902977` |
| **Production** | `ghcr.io/zazuko/cube-creator-api` | `v2.4.2` |

#### App Component (UI)

| Environment | Image Repository | Image Tag |
|-------------|-----------------|-----------|
| **Test** | `ghcr.io/swissfederalarchives/lindas-cube-creator-app` | `latest` |
| **Integration** | `ghcr.io/swissfederalarchives/lindas-cube-creator-app` | `pipeline-master-19136902971` |
| **Production** | `ghcr.io/zazuko/cube-creator-app` | `v1.15.0` |

**Replicas:** 3 per component per environment

**GitOps Location:** `gitops-main/clusters/sbar/zazuko/{env}/cube-creator/{api,app}/deployment.yaml`

---

### lindas-cube-validator

Angular-based web application for validating RDF data cubes against SHACL shapes.

| Environment | Image Repository | Image Tag |
|-------------|-----------------|-----------|
| **Production (sbar)** | `registry.ldbar.ch/zazuko/cube-validator` | `branch-main-20240701220857` |
| **Production (c-sbar-prod1)** | `registry.ldbar.ch/zazuko/cube-validator` | `branch-main-20240701220857` |

**Note:** Cube Validator is deployed only to production environments on both clusters.

**GitOps Location:**
- `gitops-main/clusters/sbar/zazuko/cube-validator/deployment.yaml`
- `gitops-main/clusters/c-sbar-prod1/zazuko/cube-validator/deployment.yaml`

---

### lindas-varnish-post (Cache Layer)

Varnish-based HTTP cache for LINDAS SPARQL endpoints.

| Environment | Image Repository | Image Tag | Cache Size |
|-------------|-----------------|-----------|------------|
| **Test** | `ghcr.io/swissfederalarchives/lindas-varnish-post` | `v2.8.0` | 9G |
| **Integration** | `ghcr.io/zazuko/varnish-post` | `v2.8.0` | 9G |
| **Production** | `ghcr.io/zazuko/varnish-post` | `v2.8.0` | 39G |

**Configuration:**
- Backend timeout: 600s
- Cache TTL: 23h
- Error caching disabled (30s TTL for errors)
- Prometheus metrics enabled on port 9131

**GitOps Location:** `gitops-main/clusters/sbar/zazuko/{env}/varnish/deployment.yaml`

---

### lindas-ld-widget

Embeddable widget for displaying linked data.

| Environment | Image Repository | Image Tag |
|-------------|-----------------|-----------|
| **Production** | `ghcr.io/zazuko/ld-widget` | `pipeline-main-8245427970` |

**Note:** LD Widget is deployed only to production.

**GitOps Location:** `gitops-main/clusters/sbar/zazuko/ld-widget/deployment.yaml`

---

## NPM Packages (Not Deployed as Services)

### lindas-cube-link

SHACL validation schemas for LINDAS cubes. This is an NPM package, not a deployed service.

| Property | Value |
|----------|-------|
| **Package Name** | `lindas-cube-link` |
| **Current Version** | 0.2.4 |
| **Repository** | https://github.com/SwissFederalArchives/lindas-cube-link |
| **Type** | NPM Package (private) |

---

## Cluster Infrastructure

### Clusters

| Cluster | Purpose | Components |
|---------|---------|------------|
| **sbar** | Main application cluster | Trifid, Cube Creator, Varnish, LD Widget, Cube Validator |
| **c-sbar-prod1** | Production infrastructure | Cube Validator, Stardog instances |

### Namespaces

| Namespace | Environment | Components |
|-----------|-------------|------------|
| `zazuko-test` | Test | Trifid, Cube Creator, Varnish |
| `zazuko-int` | Integration | Trifid, Cube Creator, Varnish |
| `zazuko-prod` | Production | Trifid, Cube Creator, Varnish, LD Widget |
| `zazuko-cube-validator` | Production | Cube Validator |
| `zazuko-ld-widget` | Production | LD Widget |

### Stardog Instances

| Instance | Namespace | Purpose |
|----------|-----------|---------|
| `stardog-test` | stardog-test | Test environment triplestore |
| `stardog-int` | stardog-int | Integration environment triplestore |
| `stardog-prod` | stardog-prod | Production environment triplestore |

---

## Deployment Process

All deployments are managed via **FluxCD** GitOps:

1. **Image Updates:** Automated via Flux image policies
2. **Configuration Changes:** Merge to main branch triggers reconciliation
3. **Secrets:** Managed via Sealed Secrets

### Image Policies

- **Test:** Uses `latest` tag with `imagePullPolicy: Always`
- **Integration:** Uses pipeline-generated tags (e.g., `pipeline-master-{buildId}`)
- **Production:** Uses semantic versioned tags (e.g., `v2.4.2`)

---

## Monitoring

- **Prometheus:** Metrics collection from Varnish and other services
- **Grafana:** Dashboard visualization (available on sbar cluster)
- **Graylog:** Log aggregation (see [Graylog Guide](Graylog))

---

## Related Documentation

- [Architecture](Architecture)
- [Technical Components](Technical-Components)
- [LINDASnext Environments](LINDASnext-Environments)
- [Graylog Guide](Graylog)
