# LINDAS Ecosystem - External NPM Dependencies

## Executive Summary

This document provides a hierarchical view of external npm dependencies used across the LINDAS ecosystem, organized by functional category. Understanding these dependencies helps with:
- Security auditing and vulnerability management
- Coordinated dependency upgrades
- Identifying shared libraries for optimization

## 1. Most Common External Dependencies

The following table shows packages used by multiple LINDAS repositories:

| Package | Repositories Using It | Category |
|---------|----------------------|----------|
| `sparql-http-client` | 7 repositories | RDF/SPARQL |
| `@opentelemetry/*` | 3 repositories | Observability |
| `commander` | 5 packages | CLI Framework |
| `express` | 4 repositories | Web Framework |
| `readable-stream` | 6 packages | Streams |
| `clownface` | 5 repositories | RDF Manipulation |
| `rdf-ext` | 4 repositories | RDF Core |
| `typescript` | 6 repositories | Build Tools |
| `chai` | 8 packages | Testing |
| `mocha` | 6 packages | Testing |
| `fastify` | lindas-trifid-core | Web Framework |

## 2. Dependencies by Category

### 2.1 RDF & Linked Data

These packages form the foundation for working with RDF data:

#### Core RDF Libraries

| Package | Used By | Version Range |
|---------|---------|---------------|
| `@rdfjs/data-model` | lindas-clownface | ^2.0.1 |
| `@rdfjs/environment` | lindas-clownface | 0 - 1 |
| `@rdfjs/namespace` | barnard59, clownface, cube-creator | ^1.1.0 - ^2.0.0 |
| `@rdfjs/dataset` | lindas-clownface | ^2.0.1 |
| `@rdfjs/parser-n3` | barnard59-formats, cube-creator | ^1.1.4 - ^2.0.1 |
| `@rdfjs/parser-jsonld` | barnard59-formats | ^2.1.0 |
| `@rdfjs/serializer-jsonld` | barnard59-formats | ^2.0.0 |
| `@rdfjs/serializer-ntriples` | barnard59-formats | ^2.0.1 |
| `@rdfjs/fetch` | barnard59-csvw, barnard59-shacl, barnard59-rdf | ^3.0.0 - ^3.1.1 |
| `@rdfjs/fetch-lite` | cube-creator, cube-validator | ^2.0.1 - ^3.2.2 |
| `@rdfjs/to-ntriples` | barnard59-cube, barnard59-shacl, trifid-entity-renderer | ^3.0.0 - ^3.0.1 |
| `@rdfjs/formats-common` | cube-creator, trifid-entity-renderer | ^2.1.0 - ^3.1.0 |
| `@rdfjs/term-map` | cube-creator | ^1.0.0 |
| `@rdfjs/term-set` | cube-creator-ui | ^1.0.1 |
| `@rdfjs/sink-to-duplex` | barnard59-formats | ^1.0.0 |
| `@rdfjs/express-handler` | cube-creator | ^1.2.1 |

#### Zazuko RDF Ecosystem

| Package | Used By | Version Range |
|---------|---------|---------------|
| `@zazuko/env` | trifid-ckan, trifid-entity-renderer, trifid-iiif, cube-validator, barnard59-sparql | ^2.1.1 - ^3.0.1 |
| `@zazuko/env-node` | barnard59-env, trifid-sparql-proxy | ^3.0.0 |
| `@zazuko/env-core` | barnard59-formats | ^1.1.2 |
| `@zazuko/prefixes` | trifid-ckan, trifid-entity-renderer | ^2.4.0 |
| `@zazuko/rdf-vocabularies` | cube-creator | >=2021.3.17 |
| `@zazuko/vocabulary-extras` | cube-creator-core | ^1.2.3 |
| `@zazuko/vocabulary-extras-builders` | barnard59-env | ^1.1.3 |
| `@zazuko/rdf-parser-csvw` | barnard59-formats, cube-creator-cli | ^0.17.0 |
| `@zazuko/rdf-parser-csvw-xlsx` | barnard59-formats | ^0.3 |
| `@zazuko/rdf-entity-webcomponent` | trifid-entity-renderer | ^0.7.7 |
| `@zazuko/yasgui` | trifid-yasgui | ^4.5.0 |
| `@zazuko/spex` | trifid-spex | ^0.2.2 |
| `@zazuko/shacl-playground` | cube-creator-cli, cube-validator | ^1.0.0 - ^2.0.0 |
| `@zazuko/shacl-test` | cube-link | ^0.1 |
| `@zazuko/s` | cube-creator-cli | ^1.0.0 |
| `@zazuko/cube-hierarchy-query` | cube-creator-ui | ^1.0.2 |
| `@zazuko/rdf-utils-fs` | barnard59-test-e2e | ^3.3.1 |

#### RDF Utility Packages

| Package | Used By | Purpose |
|---------|---------|---------|
| `rdf-ext` | cube-creator, clownface | Extended RDF library |
| `rdf-literal` | barnard59-cube, barnard59-rdf, cube-creator | RDF literal handling |
| `rdf-validate-shacl` | barnard59-shacl, cube-creator, cube-validator | SHACL validation |
| `rdf-validate-datatype` | cube-creator | Datatype validation |
| `rdf-dataset-ext` | cube-creator, barnard59-shacl | Dataset extensions |
| `rdf-loader-code` | barnard59-cli, barnard59-core, cube-creator | Code loading |
| `rdf-loaders-registry` | barnard59-core | Loader registry |
| `rdf-transform-graph-imports` | barnard59-cli, barnard59-rdf, cube-validator | Graph imports |
| `rdf-transform-triple-to-quad` | barnard59-rdf, cube-creator-testing | Triple to quad |
| `rdf-stream-to-dataset-stream` | barnard59-rdf, cube-creator-cli | Stream conversion |
| `rdf-utils-fs` | cube-creator | Filesystem utilities |
| `rdf-parser-px` | cube-creator-testing | PX format parser |
| `rdfxml-streaming-parser` | barnard59-formats | RDF/XML parser |

#### SPARQL Clients

| Package | Used By | Version Range |
|---------|---------|---------------|
| `sparql-http-client` | lindas-trifid-core, trifid-ckan, trifid-iiif, barnard59-sparql, barnard59-graph-store, cube-creator, clear-sparql-cache-endpoint | ^2.2.2 - ^3.0.1 |
| `@tpluscode/sparql-builder` | cube-creator, barnard59-graph-store | ^0.3.15 - ^2.0.0 |

#### RDFine Type-safe RDF

| Package | Used By | Purpose |
|---------|---------|---------|
| `@tpluscode/rdfine` | cube-creator | Type-safe RDF resources |
| `@tpluscode/rdf-ns-builders` | cube-creator | Namespace builders |
| `@tpluscode/rdf-string` | trifid-ckan, trifid-iiif, cube-creator | RDF string templates |
| `@rdfine/csvw` | cube-creator | CSVW types |
| `@rdfine/hydra` | cube-creator | Hydra types |
| `@rdfine/schema` | cube-creator | Schema.org types |
| `@rdfine/shacl` | cube-creator | SHACL types |
| `@rdfine/rdfs` | cube-creator | RDFS types |
| `@rdfine/prov` | cube-creator | PROV types |

#### Graph Manipulation

| Package | Used By | Purpose |
|---------|---------|---------|
| `clownface` | cube-creator | Graph traversal |
| `clownface-shacl-path` | cube-creator-ui | SHACL path traversal |
| `is-graph-pointer` | barnard59-cli, barnard59-core, trifid-ckan | Graph pointer checks |

### 2.2 Web Frameworks

#### HTTP Servers

| Package | Used By | Version | Purpose |
|---------|---------|---------|---------|
| `fastify` | lindas-trifid-core | ^5.6.1 | Main HTTP server |
| `express` | cube-creator | ^4.20.0 | API server |
| `@fastify/accepts` | lindas-trifid-core | ^5.0.3 | Content negotiation |
| `@fastify/compress` | lindas-trifid-core | ^8.1.0 | Compression |
| `@fastify/cookie` | lindas-trifid-core | ^11.0.2 | Cookie handling |
| `@fastify/cors` | lindas-trifid-core | ^11.1.0 | CORS support |
| `@fastify/formbody` | lindas-trifid-core | ^8.0.2 | Form body parsing |
| `@fastify/static` | lindas-trifid-core, plugins | ^8.2.0 | Static file serving |
| `@fastify/otel` | lindas-trifid-core | ^0.10.0 | OpenTelemetry |
| `cors` | cube-creator | ^2.8.5 | CORS middleware |
| `body-parser` | cube-creator | ^1.20.3 | Body parsing |

#### HTTP Clients

| Package | Used By | Version |
|---------|---------|---------|
| `node-fetch` | barnard59-csvw, barnard59-http, cube-creator | ^2.6.1 - ^3.3.2 |
| `node-fetch-cache` | cube-link | ^3.1.3 |
| `file-fetch` | barnard59-csvw, barnard59-rdf | ^1.7.0 |
| `proto-fetch` | barnard59-csvw, barnard59-rdf | ^1.0.0 |

#### Routing & Middleware

| Package | Used By | Purpose |
|---------|---------|---------|
| `hydra-box` | cube-creator | Hydra API framework |
| `@hydrofoil/labyrinth` | cube-creator | API extensions |
| `@hydrofoil/shape-to-query` | cube-creator | SHACL to SPARQL |
| `@hydrofoil/shaperone-*` | cube-creator-ui | Form generation |
| `middleware-async` | cube-creator | Async middleware |
| `express-conditional-middleware` | cube-creator | Conditional middleware |

### 2.3 Angular Framework (Frontend)

Used by `lindas-cube-validator` and `lindas-ld-widget`:

| Package | Version |
|---------|---------|
| `@angular/core` | ^17.2.4 - ^17.3.9 |
| `@angular/common` | ^17.2.4 - ^17.3.9 |
| `@angular/compiler` | ^17.2.4 - ^17.3.9 |
| `@angular/router` | ^17.2.4 - ^17.3.9 |
| `@angular/forms` | ^17.2.4 - ^17.3.9 |
| `@angular/animations` | ^17.2.4 - ^17.3.9 |
| `@angular/platform-browser` | ^17.2.4 - ^17.3.9 |
| `@angular/platform-browser-dynamic` | ^17.2.4 - ^17.3.9 |
| `@angular/material` | ^17.3.9 |
| `@angular/cdk` | ^17.3.9 |
| `angular-oauth2-oidc` | ^17.0.0 |

### 2.4 Vue Framework (Frontend)

Used by `lindas-cube-creator` UI:

| Package | Version |
|---------|---------|
| `vue` | ^3.2.47 |
| `vue-router` | ^4.0.0 |
| `vuex` | ^4.0.0 |
| `vuex-oidc` | ^3.10.1 |
| `vue-select` | ^4.0.0-beta.3 |
| `@vue/cli-*` | ^5.0.1 |
| `@vue/compiler-sfc` | ^3.1.0 |

### 2.5 Observability & Monitoring

#### OpenTelemetry Stack

| Package | Used By | Version |
|---------|---------|---------|
| `@opentelemetry/api` | lindas-trifid-core, barnard59-cli, barnard59-base, cube-creator | ^1.0.1 - ^1.9.0 |
| `@opentelemetry/sdk-node` | lindas-trifid-core, barnard59-cli | ^0.203.0 - ^0.205.0 |
| `@opentelemetry/sdk-metrics` | lindas-trifid-core, barnard59-cli | ^2.0.1 - ^2.1.0 |
| `@opentelemetry/sdk-trace-base` | barnard59-cli | ^2.0.1 |
| `@opentelemetry/resources` | lindas-trifid-core, barnard59-cli, cube-creator | ^0.26.0 - ^2.1.0 |
| `@opentelemetry/semantic-conventions` | lindas-trifid-core, barnard59-cli, cube-creator | ^0.26.0 - ^1.36.0 |
| `@opentelemetry/exporter-metrics-otlp-http` | lindas-trifid-core, barnard59-cli, cube-creator | ^0.35.1 - ^0.205.0 |
| `@opentelemetry/exporter-trace-otlp-http` | lindas-trifid-core, barnard59-cli | ^0.203.0 - ^0.205.0 |
| `@opentelemetry/auto-instrumentations-node` | lindas-trifid-core, barnard59-cli | ^0.62.1 - ^0.64.6 |
| `@opentelemetry/instrumentation-http` | barnard59-cli, cube-creator | ^0.35.1 - ^0.203.0 |
| `@opentelemetry/instrumentation-winston` | cube-creator | ^0.31.1 |

#### Logging

| Package | Used By | Version |
|---------|---------|---------|
| `winston` | barnard59-core, cube-creator | ^3.3.3 |
| `pino` | lindas-trifid-core | ^10.0.0 |
| `pino-pretty` | lindas-trifid-core | ^13.1.1 |
| `anylogger` | barnard59-core, barnard59-validation | ^1.0.11 |
| `anylogger-console` | barnard59-validation | ^1.0.0 |
| `debug` | cube-creator | ^4.1.1 - ^4.3.1 |

#### Error Tracking

| Package | Used By |
|---------|---------|
| `@sentry/node` | cube-creator |
| `@sentry/tracing` | cube-creator |
| `@sentry/vue` | cube-creator-ui |

### 2.6 Stream Processing

| Package | Used By | Purpose |
|---------|---------|---------|
| `readable-stream` | barnard59-* | Stream utilities |
| `through2` | barnard59-*, cube-creator, trifid-iiif | Transform streams |
| `duplexify` | barnard59-base, barnard59-core, barnard59-http | Duplex streams |
| `duplex-to` | barnard59-* | Stream conversion |
| `parallel-transform` | barnard59-base | Parallel processing |
| `get-stream` | barnard59-*, cube-creator | Stream to value |
| `into-stream` | barnard59-base | Value to stream |
| `string-to-stream` | barnard59-*, cube-creator | String to stream |
| `readable-to-readable` | barnard59-base | Stream bridging |
| `merge2` | cube-creator | Stream merging |

### 2.7 CLI & Configuration

#### CLI Frameworks

| Package | Used By | Version |
|---------|---------|---------|
| `commander` | barnard59-cli, barnard59-validation, lindas-trifid-core, cube-creator | ^4.1.1 - ^14.0.0 |
| `chalk` | barnard59-validation | ^4.1.0 |

#### Configuration

| Package | Used By | Version |
|---------|---------|---------|
| `dotenv` | clear-sparql-cache-endpoint, cube-creator | ^16.0.0 - ^17.2.3 |
| `yaml` | lindas-trifid-core | ^2.8.1 |
| `json5` | lindas-trifid-core | ^2.2.3 |
| `ajv` | lindas-trifid-core | ^8.17.1 |

#### Templating

| Package | Used By | Version |
|---------|---------|---------|
| `handlebars` | lindas-trifid-core | ^4.7.8 |
| `xmlbuilder2` | trifid-ckan | ^3.1.1 |

### 2.8 Build & Development Tools

#### TypeScript

| Package | Used By | Version |
|---------|---------|---------|
| `typescript` | lindas-trifid, barnard59, cube-creator, ld-widget, cube-validator | ~4.5.0 - ^5.9.3 |
| `ts-node` | barnard59, cube-creator, cube-link | ^9.0.0 - ^10.9.2 |
| `@types/node` | all repositories | ^14 - ^24 |

#### ESLint & Linting

| Package | Used By | Version |
|---------|---------|---------|
| `eslint` | cube-creator, cube-validator, clear-sparql-cache-endpoint | ^8.0.0 - ^9.37.0 |
| `@typescript-eslint/eslint-plugin` | barnard59, cube-creator | ^5.0.0 - ^6.13.2 |
| `@typescript-eslint/parser` | barnard59, cube-creator | ^5.0.0 - ^6.13.2 |
| `@tpluscode/eslint-config` | lindas-trifid, barnard59, clownface, cube-creator | ^0.3.3 - ^0.6.4 |
| `standard` | lindas-admin-ch, cube-link | ^14.3.4 - ^17.1.2 |

#### Build Tools

| Package | Used By | Purpose |
|---------|---------|---------|
| `esbuild` | trifid-yasgui | ^0.25.10 |
| `rimraf` | multiple | Directory cleanup |
| `c8` | lindas-trifid, barnard59, clownface | Code coverage |
| `nodemon` | lindas-trifid-core | Development server |

#### Version Management

| Package | Used By | Version |
|---------|---------|---------|
| `@changesets/cli` | lindas-trifid, barnard59, clownface, clear-sparql-cache-endpoint, cube-link | ^2.26.1 - ^2.29.7 |
| `husky` | lindas-trifid, barnard59, clownface, cube-creator | ^4.2.5 - ^9.1.7 |
| `lint-staged` | lindas-trifid, barnard59, cube-creator | ^13.1.0 - ^16.2.3 |

### 2.9 Testing

#### Test Frameworks

| Package | Used By | Version |
|---------|---------|---------|
| `mocha` | barnard59, clownface, cube-creator | ^10.2.0 - ^11.7.1 |
| `chai` | barnard59, clownface, cube-creator | ^4.2.0 - ^6.2.0 |
| `sinon` | barnard59, clownface, cube-creator | ^9.0.2 - ^17.0.0 |
| `sinon-chai` | barnard59, cube-creator | ^3.5.0 - ^3.7.0 |
| `jasmine-core` | ld-widget, cube-validator | ~4.5.0 - ~5.1.0 |
| `karma` | ld-widget, cube-validator | ~6.4.0 |
| `karma-chrome-launcher` | ld-widget, cube-validator | ~3.1.0 - ~3.2.0 |
| `karma-jasmine` | ld-widget, cube-validator | ~5.1.0 |
| `karma-coverage` | ld-widget, cube-validator | ~2.2.0 |
| `cypress` | cube-creator-ui | ^8.3.0 |

#### Testing Utilities

| Package | Used By | Purpose |
|---------|---------|---------|
| `supertest` | cube-creator | HTTP testing |
| `nock` | barnard59, cube-creator | HTTP mocking |
| `chai-as-promised` | cube-creator | Promise assertions |
| `chai-snapshot-matcher` | cube-creator | Snapshot testing |
| `chai-subset` | lindas-trifid | Object subset matching |
| `express-as-promise` | barnard59 | Express testing |
| `fast-check` | cube-creator | Property testing |
| `approvals` | barnard59-cli, cube-link | Approval testing |
| `mocha-chai-jest-snapshot` | barnard59 | Jest-style snapshots |
| `mocha-chai-rdf` | cube-creator | RDF assertions |

### 2.10 Cloud & Infrastructure

#### AWS SDK

| Package | Used By | Version |
|---------|---------|---------|
| `@aws-sdk/client-s3` | barnard59-s3, clear-sparql-cache-endpoint | ^3.481.0 - ^3.908.0 |
| `aws-sdk` | cube-creator | ^2.559.0 - ^2.1361.0 |

#### Authentication

| Package | Used By | Purpose |
|---------|---------|---------|
| `express-jwt` | cube-creator | JWT middleware |
| `express-jwt-permissions` | cube-creator | JWT permissions |
| `jwks-rsa` | cube-creator | JWKS handling |
| `oidc-client` | cube-creator-ui | OIDC client |
| `jwt-decode` | cube-validator | JWT decoding |

#### File Transfer

| Package | Used By | Purpose |
|---------|---------|---------|
| `ftp` | barnard59-ftp | FTP client |
| `ssh2-sftp-client` | barnard59-ftp | SFTP client |
| `mkdirp` | barnard59-s3 | Directory creation |

### 2.11 Data Processing

#### CSV Processing

| Package | Used By | Purpose |
|---------|---------|---------|
| `csv-parse` | cube-creator | CSV parsing |
| `csv-sniffer` | cube-creator | CSV format detection |

#### JSON Processing

| Package | Used By | Purpose |
|---------|---------|---------|
| `jsonld` | trifid-iiif | JSON-LD processing |
| `jsonld-streaming-parser` | barnard59-csvw | JSON-LD stream parsing |
| `jsonld-context-parser` | barnard59-csvw | Context parsing |

#### Markdown Processing

| Package | Used By | Purpose |
|---------|---------|---------|
| `remark-parse` | trifid-markdown-content | Markdown parsing |
| `remark-gfm` | trifid-markdown-content | GitHub Flavored Markdown |
| `remark-frontmatter` | trifid-markdown-content | Frontmatter support |
| `remark-rehype` | trifid-markdown-content | Markdown to HTML |
| `rehype-stringify` | trifid-markdown-content | HTML serialization |
| `rehype-slug` | trifid-markdown-content | Heading slugs |
| `rehype-autolink-headings` | trifid-markdown-content | Heading links |
| `unified` | trifid-markdown-content | Unified processing |
| `markdown-it` | cube-creator-ui | Markdown rendering |

### 2.12 Utilities

| Package | Used By | Purpose |
|---------|---------|---------|
| `lodash` | barnard59-cli, barnard59-cube, lindas-trifid-core | Utility functions |
| `glob` | barnard59-base | File globbing |
| `find-up` | barnard59-cli | File finding |
| `pkg-dir` | barnard59-cli | Package directory |
| `onetime` | barnard59-base, barnard59-core | Single execution |
| `once` | cube-creator | Single execution |
| `nanoid` | cube-creator | ID generation |
| `uuid` | trifid-handler-fetch | UUID generation |
| `slugify` | cube-creator | URL slugs |
| `slug` | cube-creator | URL slugs |
| `mime-types` | barnard59-rdf, cube-creator | MIME type handling |
| `content-disposition` | cube-creator | Content headers |
| `http-errors` | cube-creator | HTTP errors |
| `http-status` | cube-creator | HTTP status codes |
| `oxigraph` | barnard59-sparql, trifid-handler-fetch | In-memory triplestore |

## 3. Dependency Usage Heatmap

![Dependency Usage Heatmap](diagrams/images/dependency-heatmap.png)

## 4. Key Findings

### 4.1 Version Inconsistencies

| Package | Versions in Use | Recommendation |
|---------|-----------------|----------------|
| `sparql-http-client` | v2.2.2, v2.4.0, v3.0.0, v3.0.1 | Upgrade all to v3.x |
| `commander` | v4.1.1 to v14.0.0 | Review breaking changes |
| `typescript` | v4.5.0 to v5.9.3 | Plan TS5 migration |
| `@opentelemetry/resources` | v0.26.0 to v2.1.0 | Significant API changes |
| `clownface` | v1.x | Consider upgrade strategy |

### 4.2 Security Considerations

| Package | Concern | Action |
|---------|---------|--------|
| `aws-sdk` (v2) | Deprecated | Migrate to `@aws-sdk/*` v3 |
| `node-fetch` v2 | CommonJS only | Consider undici or native fetch |
| Express v4 | Maintenance mode | Consider Fastify migration |

### 4.3 Optimization Opportunities

1. **Consolidate SPARQL clients**: All repositories should use `sparql-http-client` v3.x
2. **Standardize OpenTelemetry**: Align versions across all repositories
3. **RDF environment**: Use `@zazuko/env` consistently across all packages

---

**Related Documentation:**
- [[Ecosystem-Dependencies-Overview]] - Main overview and statistics
- [[Inter-Component-Dependencies]] - Internal component relationships
- [[Legacy-Dependencies-Analysis]] - Deprecated packages and technical debt