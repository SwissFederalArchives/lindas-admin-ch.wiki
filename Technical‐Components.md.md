# LINDAS Technical Components

> **📢 Important Update**: LINDAS is undergoing a major infrastructure migration to LINDASnext. The current Stardog-based system is being replaced with GraphDB EE. New contracts have been awarded in two lots for the period 2025-2034: **Lot 1** (Infrastructure) to **Cognizone** and **Lot 2** (Application Development) to **Liip**, **Zazuko**, and **Adnovum** with their respective partners. Services remain operational during transition. See **[LINDASnext](LINDASnext.md)** for details.

The LINDAS platform consists of core components operated by the Swiss Federal Archives (BAR) and peripheral components developed by partner organizations within the extended LINDAS ecosystem.

## LINDASnext Contract Structure

### New Contract Overview

| Lot | Prime Contractor | Subcontractors | Services |
|-----|------------------|----------------|----------|
| **Lot 1** | **Cognizone** | Liip, Ontotext | Infrastructure provision, migration, operations |
| **Lot 2** | **Liip** | Interactive Things, Cognizone, MetaSolutions | Application development (Cube Creator, Pipelines, I14Y) |
| **Lot 2** | **Zazuko** | Puzzle ICT, bit42 | Application development, opendata.swiss implementation |
| **Lot 2** | **Adnovum** | Squirro | Application development (Cube Creator, Pipelines, I14Y) |

## Core Components (Operated by SFA)

The Federal Archives is responsible for the operation and development of the central components of the LINDAS platform, which form the backbone of the system and ensure efficient storage, integration, and provision of Linked Data.

### RDF Triplestore

| Current | Future (LINDASnext) |
|---------|---------------------|
| **Stardog** | **GraphDB EE** |
| Named graph permissions | Enhanced enterprise features |
| Kubernetes deployment | Improved scalability |

**Note**: The current Stardog-based infrastructure ended its operational contract in May 2025 and is being migrated to the new GraphDB EE triplestore as part of LINDASnext. This migration will have some impacts on satellite systems and partner applications that depend on LINDAS data and APIs.

#### Current Deployments (During Migration)

| Environment | URL | Usage |
|-------------|-----|-------|
| **TEST** | https://stardog-test.cluster.ldbar.ch/ | Testing and development |
| **INT** | https://stardog-int.cluster.ldbar.ch/ | Integration |
| **PROD** | https://stardog.cluster.ldbar.ch/ | Production |

### GitLab Environment

Central repository for data pipeline management and issue tracking.

| Component | Description | URL |
|-----------|-------------|-----|
| **Main Instance** | Pipeline management and execution | https://gitlab.ldbar.ch/ |
| **CI/CD Pipelines** | Automated data transformation workflows | Integrated in GitLab |
| **Issue Management** | Dataset-specific issue tracking | Per repository |

#### Key Features
- **Pipeline Management**: Central hub for data conversion workflows
- **Version Control**: Source code and configuration management
- **Automated Deployment**: CI/CD for data publishing
- **Documentation**: GitLab Pages for project documentation

### Cube Creator

Specialized tool for converting CSV files to RDF cubes with metadata management.

| Feature | Description |
|---------|-------------|
| **CSV-RDF Conversion** | Guided web interface for data mapping |
| **Metadata Management** | Rich metadata annotation and code lists |
| **Shared Dimensions** | Reusable dimensions across multiple cubes |
| **Automated Publishing** | Direct integration with triplestore |

#### Deployments

| Environment | URL | Access |
|-------------|-----|--------|
| **PROD** | https://cube-creator.lindas.admin.ch/ | CH-LOGIN required |
| **INT** | https://int.cub