# LINDAS Ecosystem - Dependencies Overview

This documentation provides comprehensive dependency analysis for the LINDAS (Linked Data Service) ecosystem - the Swiss Federal Government's platform for publishing and accessing Linked Open Data.

## 📚 Documentation Structure

| Document | Description | Use Case |
|----------|-------------|----------|
| **[[Inter-Component-Dependencies]]** | Internal dependencies between LINDAS components and monorepo structures | Planning changes across repositories |
| **[[External-NPM-Dependencies]]** | Hierarchical categorization of 200+ external npm packages | Dependency upgrades and security audits |
| **[[Legacy-Dependencies-Analysis]]** | Analysis of 8 deprecated packages and 132 version inconsistencies | Technical debt prioritization |

## 🏗️ LINDAS Ecosystem Architecture

![LINDAS Ecosystem Architecture](diagrams/images/architecture-overview.png)

## 📊 Key Ecosystem Statistics

| Metric | Value |
|--------|-------|
| **Total Repositories** | 10 |
| **Monorepo Packages** | 35+ |
| **External npm Dependencies** | 200+ |
| **Internal Dependencies** | 50+ |
| **Deprecated Packages** | 8 |
| **Version Inconsistencies** | 132 |

## 🔍 Repository Overview

| Repository | Type | Primary Use |
|------------|------|-------------|
| `lindas-admin-ch` | Application | Main portal at lindas.admin.ch |
| `lindas-trifid` | Monorepo | Linked Data browser/server (Fastify) |
| `lindas-barnard59` | Monorepo | Data pipeline framework (Node.js streams) |
| `lindas-cube-creator` | Monorepo | Data cube creation tool (Vue.js + Express) |
| `lindas-cube-validator` | Application | Cube validation service (Angular) |
| `lindas-cube-link` | Library | Cube linking specifications |
| `lindas-ld-widget` | Application | Embeddable LD widget (Angular) |
| `lindas-clownface` | Library | RDF graph traversal library |
| `lindas-clear-sparql-cache-endpoint` | Service | Cache invalidation endpoint |
| `gitops-main` | Infrastructure | GitOps deployment configs (FluxCD) |

## 🚀 Quick Start Guide

### For New Team Members
1. Read [[Inter-Component-Dependencies]] for the big picture of how components relate
2. Explore [[External-NPM-Dependencies]] for technology stack details
3. Check [[Legacy-Dependencies-Analysis]] for known technical debt

### For Dependency Updates
1. Check [[Legacy-Dependencies-Analysis]] for priorities
2. Reference [[External-NPM-Dependencies]] for current versions
3. Review impact using [[Inter-Component-Dependencies]]

### For Security Audits
1. Start with [[Legacy-Dependencies-Analysis]]
2. Review deprecated packages (8 identified)
3. Analyze version inconsistencies (132 found)
4. Cross-reference with `npm audit` results from repositories

### For Architecture Planning
1. Study diagrams throughout this documentation
2. Map dependencies using [[Inter-Component-Dependencies]]
3. Review external dependencies in [[External-NPM-Dependencies]]

## 🛠️ Technology Stack

### Frontend
- Vue.js 3 (Cube Creator UI)
- Angular 17 (Cube Validator, LD Widget)
- Handlebars (Trifid templates)

### Backend
- Fastify 5 (Trifid core)
- Express 4 (Cube Creator API)
- Node.js streams (barnard59)

### Data & Storage
- Stardog (triple store)
- SPARQL endpoints
- S3 (Exoscale)

### Infrastructure
- Kubernetes clusters
- Container orchestration
- Varnish (caching)

### Observability
- OpenTelemetry
- Prometheus
- Sentry

## 📝 Documentation Generation

All documentation was generated on **2025-11-28** through automated analysis of:
- Repository package.json files
- Cross-repository dependency graphs
- Monorepo structures and internal dependencies

## 🔗 Related Resources

- [LINDAS Official Portal](https://lindas.admin.ch)
- [Cube Creator](https://cube-creator.lindas.admin.ch)
- [GitHub - Swiss Federal Archives](https://github.com/swissfederalarchives)
