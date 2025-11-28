# LINDAS Ecosystem - Inter-Component Dependencies

## Executive Summary

This document maps the internal dependency relationships within the LINDAS ecosystem, showing how different repositories and packages depend on each other. Understanding these relationships is crucial for:
- Planning upgrades and migrations
- Impact analysis for breaking changes
- Understanding the overall architecture

## 1. Cross-Repository Dependencies

### 1.1 lindas-admin-ch → lindas-trifid

The `lindas-admin-ch` application is the main frontend portal that heavily depends on the `lindas-trifid` monorepo packages:

| Dependency | Version | Purpose |
|------------|---------|---------|
| `lindas-trifid` | ^6.0.1 | Core Trifid server bundle |
| `lindas-trifid-core` | ^6.0.0 | Core framework and utilities |
| `lindas-trifid-entity-renderer` | ^2.0.1 | RDF entity HTML rendering |
| `lindas-trifid-markdown-content` | ^3.0.0 | Markdown content pages |
| `lindas-trifid-plugin-ckan` | ^5.0.0 | CKAN data catalog integration |
| `lindas-trifid-plugin-graph-explorer` | ^3.0.0 | Interactive graph visualization |
| `lindas-trifid-plugin-i18n` | ^4.0.0 | Internationalization support |
| `lindas-trifid-plugin-sparql-proxy` | ^3.0.5 | SPARQL endpoint proxy |
| `lindas-trifid-plugin-spex` | ^4.0.0 | SPARQL explorer interface |
| `lindas-trifid-plugin-yasgui` | ^4.0.2 | YASGUI SPARQL editor |

### 1.2 lindas-cube-link → External barnard59

The `lindas-cube-link` repository uses the official Zazuko barnard59 packages (not the LINDAS fork):

| Dependency | Version | Purpose |
|------------|---------|---------|
| barnard59 | ^5.0.0 | Pipeline runner CLI |
| barnard59-base | ^2.4.2 | Base operations |
| barnard59-cube | ^1.4.2 | Data cube operations |
| barnard59-formats | ^2.1.0 | RDF format handling |
| barnard59-http | ^2.0.0 | HTTP operations |
| barnard59-sparql | ^2.3.0 | SPARQL operations |
| trifid | ^2.4.0 | Official Trifid server |

### 1.3 lindas-cube-creator → External barnard59

The `lindas-cube-creator` CLI uses official Zazuko barnard59 packages:

| Dependency | Version | Purpose |
|------------|---------|---------|
| barnard59 | ^5.0.4 | Pipeline runner CLI |
| barnard59-core | ^6.0.0 | Core pipeline engine |
| barnard59-base | ^2.4.2 | Base operations |
| barnard59-cube | ^1.4.8 | Data cube operations |
| barnard59-formats | ^4.0.0 | RDF format handling |
| barnard59-graph-store | ^5.1.2 | Graph store operations |
| barnard59-http | ^2.0.0 | HTTP operations |
| barnard59-rdf | ^3.4.0 | RDF operations |
| barnard59-shacl | ^1.4.9 | SHACL validation |

## 2. Internal Monorepo Dependencies

### 2.1 lindas-trifid Monorepo

The lindas-trifid repository is organized as a monorepo with the following internal dependency structure:

![Trifid Monorepo Dependencies](diagrams/images/trifid-dependencies.png)

**Key Observations:**
- `lindas-trifid-core` is the foundation that all other packages depend on
- `lindas-trifid` is the main bundle that aggregates core + handler + multiple plugins
- Plugins are independent of each other but all depend on core

### 2.2 lindas-barnard59 Monorepo

The lindas-barnard59 repository is a fork of the official barnard59 with LINDAS-specific modifications:

![barnard59 Monorepo Dependencies](diagrams/images/barnard59-dependencies.png)

**Key Observations:**
- `lindas-barnard59-core` provides the pipeline engine
- `lindas-barnard59-env` provides the RDF environment (most packages depend on this)
- `lindas-barnard59-cube` is the most complex package with many internal dependencies

### 2.3 lindas-cube-creator Monorepo

The lindas-cube-creator repository contains multiple interconnected packages:

![Cube Creator Monorepo Dependencies](diagrams/images/cube-creator-dependencies.png)

**Key Observations:**
- `@cube-creator/core` is the foundational package
- `@cube-creator/model` extends core with domain models
- The API packages (core-api, shared-dimensions-api) are the main runtime components

## 3. Complete Dependency Flow Diagram

This diagram shows the complete picture of how LINDAS components depend on each other:

![Complete Component Flow](diagrams/images/component-flow.png)

## 4. Version Compatibility Matrix

### 4.1 lindas-trifid Package Versions

| Package | Current Version | Dependencies |
|---------|-----------------|--------------|
| lindas-trifid | 6.0.1 | lindas-trifid-core ^6.0.0 |
| lindas-trifid-core | 6.0.0 | - |
| lindas-trifid-entity-renderer | 2.0.1 | lindas-trifid-core ^6.0.0 |
| lindas-trifid-handler-fetch | 4.0.0 | lindas-trifid-core ^6.0.0 |
| lindas-trifid-plugin-ckan | 5.0.0 | lindas-trifid-core ^6.0.0 |
| lindas-trifid-plugin-graph-explorer | 3.0.0 | lindas-trifid-core ^6.0.0 |
| lindas-trifid-plugin-i18n | 4.0.0 | lindas-trifid-core ^6.0.0 |
| lindas-trifid-plugin-iiif | 2.0.0 | lindas-trifid-core ^6.0.0 |
| lindas-trifid-plugin-sparql-proxy | 3.0.5 | lindas-trifid-core ^6.0.0 |
| lindas-trifid-plugin-spex | 4.0.0 | lindas-trifid-core ^6.0.0 |
| lindas-trifid-plugin-yasgui | 4.0.2 | lindas-trifid-core ^6.0.0 |
| lindas-trifid-markdown-content | 3.0.0 | lindas-trifid-core ^6.0.0 |

### 4.2 lindas-barnard59 Package Versions

| Package | Current Version | Key Internal Dependencies |
|---------|-----------------|---------------------------|
| lindas-barnard59 (CLI) | 6.0.1 | core 7.0.1, env 2.0.1 |
| lindas-barnard59-core | 7.0.1 | env ^2.0.1 |
| lindas-barnard59-env | 2.0.1 | - |
| lindas-barnard59-base | 3.0.1 | core ^7.0.1 |
| lindas-barnard59-formats | 5.0.1 | base ^3.0.1, env ^2.0.1 |
| lindas-barnard59-http | 3.0.1 | - |
| lindas-barnard59-rdf | 4.0.1 | env ^2.0.1 |
| lindas-barnard59-graph-store | 7.0.1 | base, rdf, core, env |
| lindas-barnard59-sparql | 3.0.1 | env ^2.0.1 |
| lindas-barnard59-shacl | 2.0.1 | base, formats, rdf, core, env |
| lindas-barnard59-cube | 2.0.1 | base, formats, http, rdf, shacl, sparql |
| lindas-barnard59-csvw | 3.0.1 | env ^2.0.1 |
| lindas-barnard59-ftp | 3.0.1 | - |
| lindas-barnard59-s3 | 1.0.1 | - |
| lindas-barnard59-validation | 1.0.1 | env, base, core, formats |

## 5. Key Findings

### 5.1 Critical Dependency Paths

1. **lindas-trifid-core** is the foundation for all Trifid-based applications
   - Breaking changes here affect: lindas-admin-ch, all Trifid plugins
   
2. **lindas-barnard59-env** is the foundation for all data pipeline operations
   - Breaking changes here affect: All barnard59 packages, data pipelines

3. **@cube-creator/core** is the foundation for Cube Creator
   - Breaking changes here affect: CLI, API, UI components

### 5.2 Potential Concerns

| Concern | Description | Impact |
|---------|-------------|--------|
| Monorepo Coupling | Tight coupling between packages in monorepos | Coordinated releases required |
| Version Drift | lindas-cube-creator uses older barnard59 versions | Potential compatibility issues |
| Fork Maintenance | lindas-barnard59 is a fork of official barnard59 | Merge conflicts on upstream updates |

### 5.3 Recommendations

1. **Version Alignment**: Consider aligning lindas-cube-creator with lindas-barnard59 versions
2. **Dependency Updates**: Plan coordinated updates for tightly coupled packages
3. **Documentation**: Maintain changelog documentation for breaking changes

---

**Related Documentation:**
- [[Ecosystem-Dependencies-Overview]] - Main overview and statistics
- [[External-NPM-Dependencies]] - External npm package hierarchy
- [[Legacy-Dependencies-Analysis]] - Deprecated packages and technical debt