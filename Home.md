
> **📢 Important Update**: LINDAS is undergoing a major infrastructure migration to LINDASnext. The current Stardog-based system is being replaced with GraphDB EE. New contracts have been awarded in two lots for the period 2025-2034: **Lot 1** (Infrastructure) to **Cognizone** and **Lot 2** (Application Development) to **Liip**, **Zazuko**, and **Adnovum** with their respective partners. Services remain operational during transition. See **[LINDASnext](LINDASnext)** for details.

# LINDAS


**LINDAS** (Linked Data Services) is the central linked data platform of the Swiss federal administration, operated by the Swiss Federal Archives (SFA) since 2019.

![LINDAS System Overview](diagrams/images/lindas-architecture.png)


## Overview

LINDAS hosts and publishes Swiss open government data as RDF using W3C standards. It provides the infrastructure and tools that enable data publishers to convert their datasets into RDF format and make them accessible via SPARQL endpoints.

At the center of data storage is the triplestore (graph database), which serves as the core of the LINDAS system. Within the Swiss federal administration's Linked Data ecosystem, there are three specialized triplestores: **LINDAS** operated by the Federal Archives as a topic-independent store, **Swisstopo** for geographic data, and the **Federal Chancellery (Fedlex)** for legislative data. Each triplestore has its own SPARQL endpoint and serves specific domain requirements, while LINDAS serves as a generic platform for the federal administration.

Since its launch in 2019, LINDAS has grown to encompass hundreds of millions of triples. The platform runs on Kubernetes infrastructure hosted on Exoscale and uses Stardog as its triplestore technology, providing SPARQL as its primary query language for complex data retrieval and analysis across interconnected government datasets.

## Key Components

**[Cube Creator](https://cube-creator.lindas.admin.ch/)** - Converts tabular data (CSV) into RDF cubes with metadata enrichment. 

**[lindas.admin.ch](https://lindas.admin.ch/)** - Main Website serving data from LINDAS. Including trifid to display datasets. 

**[Graph Explorer](https://ld.admin.ch/graph-explorer/)** - Explores and visualizes LINDAS data and their connections to other datasets graphically.

**[Visualize](https://visualize.admin.ch/)** - Creates interactive visualizations from RDF cube data with minimal technical knowledge required.

**[GitLab](https://gitlab.ldbar.ch/)** - Houses CI/CD pipelines for data publishing to LINDAS and manages issues for various datasets.

**[SPAQRL API](https://lindas.admin.ch/sparql/)** - Access to the GraphDB Triplestore's SPARQL API via trifid. 

**[ETL Pipeline](https://lindas.admin.ch/)** - Standard data pipelines for data ingestion. 



## Wiki Navigation

### 📖 General Documentation
- **[Architecture](Architecture)** - Technical overview and data flow
- **[Use Cases](Use-Cases)** - Concrete applications in administration
- **[Technical Components](Technical-Components)** - All platform components and infrastructure
- **[Data Integration into LINDAS](Data-Integration)**
- **[Data Validation](Data-Validation)** - Based on SHACL
- **[Graylog Guide](Graylog)** - Centralized logging platform for LINDAS

### 🔗 Dependencies & Architecture
- **[Ecosystem Dependencies Overview](Ecosystem-Dependencies-Overview)** - Complete dependency analysis and statistics
- **[Inter-Component Dependencies](Inter-Component-Dependencies)** - How LINDAS components depend on each other
- **[External NPM Dependencies](External-NPM-Dependencies)** - 200+ external packages categorized and analyzed
- **[Legacy Dependencies Analysis](Legacy-Dependencies-Analysis)** - Technical debt, deprecated packages, and upgrade recommendations

### 🚀 Migration & Evolution
- **[LINDASnext](LINDASnext)** - **🔥 Current Migration: Stardog → GraphDB EE** 
- **[LINDASnext Environments](LINDASnext-Environments)** 

## Quick Links

- **Production**: [lindas.admin.ch](https://lindas.admin.ch/) | [ld.admin.ch](https://ld.admin.ch)
- **SPARQL UI**: [ld.admin.ch/sparql](https://ld.admin.ch/sparql) | [ld.admin.ch/query](https://ld.admin.ch/query)
- **Cube Creator**: [cube-creator.lindas.admin.ch](https://cube-creator.lindas.admin.ch/) Requires CH-LOGIN access via support.lindas@bar.admin.ch.
- **Visualize**: [visualize.admin.ch](https://visualize.admin.ch/)
- **Visualize Repository**: [Visualize GitHub Repository](https://github.com/visualize-admin/visualization-tool)
- **Visualize Documentation**: [Visualize Documentation](https://visualize.admin.ch/docs)
- **Graph Explorer**: [ld.admin.ch/graph-explorer/](https://ld.admin.ch/graph-explorer/)
- **GitLab**: [gitlab.ldbar.ch](https://gitlab.ldbar.ch/) *(CI/CD pipelines and issue management)*
- **Status**: [status.ldbar.ch](https://status.ldbar.ch/)

- **Cube Creator Wiki**: [GitHub Wiki](https://github.com/zazuko/cube-creator/wiki)
- **LINDAS Support**: support.lindas@bar.admin.ch *(for CH-LOGIN access to Cube Creator)*
- **VSHN Technical Documentation**: [Confluence](https://vshnwiki.atlassian.net/) *(access required)*
- **LINDASnext Project Management**: [Confluence](https://confluence.edi.admin.ch/display/BL/BAR%3A+LINDASnext+Home) *(access required)*
- **LINDASnext Project Website**: [SharePoint](https://portal.collab.admin.ch/sites/305-bar-collaboration/lindasnext/lindasnext-projekt/default.aspx) *(access required)*



### Related Federal Triplestores

| Name | Operator | Domain | URL | SPARQL Endpoint | Technology |
|------|----------|--------|-----|------------------|------------|
| **LINDAS** | Swiss Federal Archives | Generic, topic-independent | https://ld.admin.ch | https://ld.admin.ch/sparql | Stardog |
| **Swisstopo** | Swisstopo | Geographic data | https://geo.ld.admin.ch | https://geo.ld.admin.ch/sparql | Fuseki |
| **Fedlex** | Federal Chancellery | Legislative data | https://fedlex.data.admin.ch | https://fedlex.data.admin.ch/sparqlendpoint | Virtuoso |


