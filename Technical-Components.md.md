> **📢 Important Update**: LINDAS is undergoing a major infrastructure migration to LINDASnext. The current Stardog-based system is being replaced with GraphDB EE. New contracts have been awarded in two lots for the period 2025-2034: **Lot 1** (Infrastructure) to **Cognizone** and **Lot 2** (Application Development) to **Liip**, **Zazuko**, and **Adnovum** with their respective partners. Services remain operational during transition. See **[LINDASnext](LINDASnext.md)** for details.

# LINDAS Technical Components

The LINDAS platform consists of core components operated by the Swiss Federal Archives (BAR) and peripheral components developed by partner organizations within the extended LINDAS ecosystem.

## LINDASnext Contract Structure

### New Contract Overview

| Lot | Prime Contractor | Subcontractors | Services |
|-----|------------------|----------------|----------|
| **Lot 1** | **Cognizone** | Liip, Ontotext | Infrastructure provision, migration, operations |
| **Lot 2** | **Liip** | Interactive Things, Cognizone, MetaSolutions | Application development (Cube Creator, Pipelines, I14Y) |
| **Lot 2** | **Zazuko** | Puzzle ICT, bit42 | Application development, opendata.swiss implementation |
| **Lot 2** | **Adnovum** | Squirro | Application development (Cube Creator, Pipelines, I14Y) |

## Core Infrastructure Components (Operated by SFA)

The Federal Archives is responsible for the operation and development of the central components of the LINDAS platform, which form the backbone of the system and ensure efficient storage, integration, and provision of Linked Data.

### RDF Triplestore Infrastructure

#### Current Technology (During Migration)
| Current | Future (LINDASnext) |
|---------|---------------------|
| **Stardog** | **GraphDB EE** |
| Named graph permissions | Enhanced enterprise features |
| Kubernetes deployment | Improved scalability |

**Note**: The current Stardog-based infrastructure ended its operational contract in May 2025. Migration to GraphDB EE is underway as part of LINDASnext, which will impact satellite systems and partner applications dependent on LINDAS APIs.

#### Triplestore Components
| Component | Description | Documentation | Technology |
|-----------|-------------|---------------|------------|
| **Stardog** | The triplestore that effectively stores RDF data | [Stardog website](https://www.stardog.com/) \| [VSHN Stardog docs](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630980/Stardog) | Graph Database |
| **Kubernetes** | Container orchestration for triplestore cluster | [Kubernetes](https://kubernetes.io/) \| [VSHN K8s docs](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2588882/Kubernetes+Cluster) | Container Orchestration |
| **Trifid** | SPARQL endpoints and data serving | [Zazuko Trifid](https://zazuko.com/products/trifid/) \| [VSHN Trifid docs](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630370/Trifid+Deployment) | API Gateway |
| **Varnish Cache** | HTTP caching layer to speed up queries | [Varnish Cache](https://varnish-cache.org/) \| [VSHN Varnish docs](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2634176/Varnish) | HTTP Cache |
| **User Role Operator (URO 2.0)** | Manages Stardog users, roles, and permissions | [VSHN User management docs](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2634810/How+to+create+users+and+roles) | Access Control |

#### Environment Deployments
| Environment | Stardog Cluster | SPARQL Endpoint | Usage |
|-------------|-----------------|-----------------|-------|
| **PROD** | https://stardog.cluster.ldbar.ch/ | https://lindas.admin.ch/sparql/ | Production |
| **INT** | https://stardog-int.cluster.ldbar.ch/ | https://int.lindas.admin.ch/sparql/ | Integration testing |
| **TEST** | https://stardog-test.cluster.ldbar.ch/ | https://test.lindas.admin.ch/sparql/ | Development testing |

#### Management Tools
| Tool | Description | URL |
|------|-------------|-----|
| **Stardog Studio** | IDE for managing Stardog instances | https://studio.cluster.ldbar.ch/#/ |

### Monitoring and Operations

#### Monitoring Components
| Component | Description | URL | Documentation |
|-----------|-------------|-----|---------------|
| **Platform Status** | Overall system status monitoring | https://status.ldbar.ch/ | [VSHN Status docs](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630272/Status+Page) |
| **Grafana** | Metrics visualization and analysis | https://grafana.cluster.ldbar.ch/?orgId=1 | [Grafana](https://grafana.com/) |
| **Graylog** | Centralized logging and analysis | https://logging.ldbar.ch/search | [VSHN Graylog docs](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630660/Graylog+Central+Logging) \| **[Graylog Guide](Graylog.md)** |

### Data Hosting Infrastructure

#### File Storage for Pipelines
| Service | Description | Usage | Documentation |
|---------|-------------|-------|---------------|
| **WebDAV** | Web-based file sharing for data providers | Pipeline data ingestion | [WebDAV](http://www.webdav.org/) \| [VSHN WebDAV docs](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630988/Clean+up+WebDAV) |
| **S3 Bucket** | Object storage for data files | Pipeline data storage | [Amazon S3](https://aws.amazon.com/s3/) \| [Barnard59 S3 plugin](https://github.com/zazuko/barnard59/tree/master/packages/s3) |

## Data Processing Components

### Cube Creator Platform
**Primary tool for converting CSV files to RDF cubes with rich metadata management.**

#### Core Features
- **CSV-RDF Conversion**: Guided web interface for data mapping
- **Metadata Management**: Rich metadata annotation and code lists  
- **Shared Dimensions**: Reusable dimensions across multiple cubes
- **Automated Publishing**: Direct integration with triplestore

#### Deployments
| Environment | URL | Access Requirements |
|-------------|-----|-------------------|
| **PROD** | https://cube-creator.lindas.admin.ch/app/ | CH-LOGIN required |
| **INT** | https://int.cube-creator.lindas.admin.ch/app/ | CH-LOGIN required |
| **TEST** | https://test.cube-creator.lindas.admin.ch/app/ | CH-LOGIN required |
| **Zazuko Instance** | https://cube-creator.zazuko.com/app/cube-projects?creator=me | External development |

#### Documentation
- **Source Code**: https://github.com/zazuko/cube-creator
- **Architecture**: [System architecture documentation](https://github.com/zazuko/cube-creator/blob/master/docs/architecture.md)
- **User Guide**: [Cube Creator Wiki](https://github.com/zazuko/cube-creator/wiki)
- **Video Tutorial**: [Creating RDF Cubes from CSV (German)](https://www.youtube.com/watch?v=r0sxnvOFqK8)

### Pipeline Infrastructure

#### GitLab Environment
Central repository for data pipeline management and CI/CD automation.

| Component | Description | URL |
|-----------|-------------|-----|
| **Main Instance** | Pipeline hosting and execution | https://gitlab.ldbar.ch/pipelines |
| **CI/CD Pipelines** | Automated data transformation workflows | Integrated in GitLab |
| **Issue Management** | Dataset-specific tracking | Per repository |

#### Pipeline Monitoring
| Tool | Description | URL |
|------|-------------|-----|
| **Pipelines Dashboard** | Production pipeline monitoring | https://pipelines-dashboard.zazuko.net/ |

### Data Schemas and Ontologies

#### Core Ontologies
| Schema | Description | Documentation |
|--------|-------------|---------------|
| **Cube Schema** | RDF cube ontology for LINDAS | [GitHub](https://github.com/zazuko/cube-link) \| [Documentation](https://zazuko.github.io/cube-link/) \| [Best Practices](https://github.com/zazuko/rdf-cube-schema/blob/master/best-practice.md) |
| **Cube Meta Vocabulary** | Metadata extensions for shared dimensions | https://cube.link/meta/ |
| **Visualize RDF Compatibility** | Cube requirements for Visualize integration | https://visualize.admin.ch/docs/charts/rdf-to-visualize |
| **version.link** | Identity versioning ontology | https://version.link/ |

### Data Validation Infrastructure

#### Validation Tools
| Tool | Description | URL | Usage |
|------|-------------|-----|-------|
| **Cube Validator** | SHACL-based cube validation | https://cube-validator.lindas.admin.ch | Online validation |
| **SHACL Playground** | Interactive SHACL testing | https://shacl-playground.zazuko.com/ | Development testing |
| **Apache Jena SHACL** | Local validation toolkit | https://jena.apache.org/documentation/shacl/ | Command-line validation |

#### SHACL Validation Profiles
Current validation profiles available:
- **standalone-cube-constraint**: Standard cube with minimal metadata
- **profile-opendataswiss**: OpenData.swiss handbook compliance
- **profile-visualize**: Visualize platform compatibility
- **basic-cube-constraint**: Minimum cube requirements

**See [Data Validation](DataValidation.md) for detailed information.**

## Visualization Components

### Visualize Platform
**Primary visualization tool for creating interactive charts from RDF cube data.**

#### Deployments
| Environment | URL | Features |
|-------------|-----|----------|
| **PROD** | https://visualize.admin.ch/fr | Production visualizations |
| **INT** | https://int.visualize.admin.ch/en?dataSource=Int | Integration testing |
| **TEST** | https://test.visualize.admin.ch/en?dataSource=Test | Development (add `&flag__debug=true` for debug mode) |

#### Technical Components
| Component | Description | URL |
|-----------|-------------|-----|
| **Source Code** | Open source visualization tool | https://github.com/visualize-admin/visualization-tool |
| **Documentation** | User and developer guides | https://visualize.admin.ch/docs |
| **GraphQL API** | Query interface for RDF data | https://visualize.admin.ch/api/graphql |
| **Status Monitoring** | Service availability tracking | https://visualization-tool.status.interactivethings.io/ |

## Developer Tools and Utilities

### Data Processing Tools
| Tool | Description | URL | Use Case |
|------|-------------|-----|---------|
| **Barnard59** | ETL toolkit for Linked Data | [GitHub](https://github.com/zazuko/barnard59) \| [Documentation](https://github.com/zazuko/barnard59/wiki/primer) | Pipeline automation |
| **Expressive RDF Mapper (XRM)** | Human-friendly RDF mapping language | https://zazuko.com/products/expressive-rdf-mapper/ | Data transformation |
| **CSV Validation** | Online CSV validation | https://zazuko.com/csv-validate/ | Data quality |
| **Cube Viewer** | RDF cube visualization component | [GitHub](https://github.com/zazuko/cube-viewer) \| [Demo](https://cube-viewer.zazuko.com/) | Data exploration |

### Format-Specific Tools
| Format | Tool | Repository |
|--------|------|-----------|
| **JSON/XML** | XRM XML Workflow | https://github.com/zazuko/xrm-xml-workflow |
| **CSV** | XRM CSVW Workflow | https://github.com/zazuko/xrm-csvw-workflow |
| **MySQL** | XRM R2RML Workflow | https://github.com/zazuko/xrm-r2rml-workflow |

### Pipeline Templates
| Template | Description | Repository |
|----------|-------------|-----------|
| **Python Cube Generation** | Working template for LINDAS cube creation | https://gitlab.ldbar.ch/fabian.cretton/pipeline-template-cube-generation/ |

### Exploration and Analysis Tools
| Tool | Description | URL | Purpose |
|------|-------------|-----|---------|
| **Graph Explorer** | RDF knowledge graph visualization | https://ld.admin.ch/graph-explorer/ \| [GitHub](https://github.com/zazuko/graph-explorer) | Data exploration |
| **Blueprint** | Enterprise knowledge graph browser | [GitHub](https://github.com/zazuko/blueprint) | Data browsing |
| **SPeX** | SPARQL endpoint introspection | https://zazuko.com/tools/spex/ | Schema analysis |

## Related Systems and Applications

### Federal Triplestore Ecosystem
| System | Operator | Domain | SPARQL Endpoint |
|--------|----------|--------|-----------------|
| **LINDAS** | Swiss Federal Archives | Generic data | https://ld.admin.ch/sparql |
| **Swisstopo** | Swisstopo | Geographic data | https://geo.ld.admin.ch/sparql |
| **Fedlex** | Federal Chancellery | Legislative data | https://fedlex.data.admin.ch/sparqlendpoint |

### Applications Using LINDAS Data
| Application | Description | Operator | Example URL |
|-------------|-------------|----------|-------------|
| **Termdat** | Federal terminology database | Federal Chancellery | https://www.termdat.bk.admin.ch/search/entry/414596 |
| **Infosm** | Disease reporting information system | Federal Veterinary Office | https://www.infosm.blv.admin.ch/bulletin/2024/50 |
| **WebGRUD** | Agricultural research data | Agroscope | - |

### OpenData.swiss Integration
**LINDAS data is featured in multiple showcases on the Swiss Open Government Data portal.**
- **Showcases**: https://opendata.swiss/de/showcase?q=author%3AMagdalena+Sur%C3%B3wka%2C+Zazuko&sort=score+desc%2C+metadata_modified+desc

## Communication and Support

### Technical Support Channels
| Service | Contact | Purpose |
|---------|---------|---------|
| **VSHN Support** | https://control.vshn.net/ \| https://vshn.chat/channel/bar | Infrastructure support |
| **Zazuko Communication** | https://zulip.zazuko.com/ | Development coordination |
| **LINDAS Support** | support.lindas@bar.admin.ch | CH-LOGIN access requests |

### Project Management
| Resource | URL | Access |
|----------|-----|--------|
| **LINDASnext Project** | [Confluence](https://confluence.edi.admin.ch/display/BL/BAR%3A+LINDASnext+Home) | Access required |
| **LINDASnext Website** | [SharePoint](https://portal.collab.admin.ch/sites/305-bar-collaboration/lindasnext/lindasnext-projekt/default.aspx) | Access required |
| **VSHN Documentation** | [Confluence](https://vshnwiki.atlassian.net/) | Access required |

## Website and Documentation
| Resource | Description | URL |
|----------|-------------|-----|
| **LINDAS Website** | Public platform website | https://lindas.admin.ch/ |
| **Website Source** | GitHub repository | https://github.com/SwissFederalArchives/lindas-admin-ch |
