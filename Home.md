
> **📢 Important Update**: LINDAS is undergoing a major infrastructure migration to LINDASnext. The current Stardog-based system is being replaced with GraphDB EE. New contracts have been awarded in two lots for the period 2025-2034: **Lot 1** (Infrastructure) to **Cognizone** and **Lot 2** (Application Development) to **Liip**, **Zazuko**, and **Adnovum** with their respective partners. Services remain operational during transition. See **[LINDASnext](LINDASnext.md)** for details.

# LINDAS


**LINDAS** (Linked Data Services) is the central linked data platform of the Swiss federal administration, operated by the Swiss Federal Archives (SFA) since 2019.

## Overview

LINDAS hosts and publishes Swiss open government data as RDF using W3C standards, creating a "social network" for government data through stable HTTP URIs and semantic interconnections. Rather than transforming data itself, LINDAS provides the infrastructure and tools that enable data publishers to convert their datasets into RDF format and make them accessible via SPARQL endpoints.

At the center of data storage is the triplestore (graph database), which serves as the core of the LINDAS system. Within the Swiss federal administration's Linked Data ecosystem, there are three specialized triplestores: **LINDAS** operated by the Federal Archives as a topic-independent store, **Swisstopo** for geographic data, and the **Federal Chancellery (Fedlex)** for legislative data. Each triplestore has its own SPARQL endpoint and serves specific domain requirements, while LINDAS serves as the central, generic platform for the entire federal administration.

Since its launch in 2019, LINDAS has grown to encompass hundreds of millions of triples. The platform runs on Kubernetes infrastructure hosted on Exoscale and uses Stardog as its triplestore technology, providing SPARQL as its primary query language for complex data retrieval and analysis across interconnected government datasets.

### Swiss Federal Administration Triplestores

| Name | Operator | Domain | URL | SPARQL Endpoint | Technology |
|------|----------|--------|-----|------------------|------------|
| **LINDAS** | Swiss Federal Archives | Generic, topic-independent | https://ld.admin.ch | https://ld.admin.ch/sparql | Stardog |
| **Swisstopo** | Swisstopo | Geographic data | https://geo.ld.admin.ch | https://geo.ld.admin.ch/sparql | Fuseki |
| **Fedlex** | Federal Chancellery | Legislative data | https://fedlex.data.admin.ch | https://fedlex.data.admin.ch/sparqlendpoint | Virtuoso |

## Wiki Navigation

### 📖 General Documentation
- **[Architecture and Components](Architecture.md)** - Technical overview of the platform
- **[Use Cases](Use-Cases.md)** - Concrete applications in administration
- **[Environments](Environments.md)** - TEST, INT, PROD and their specifications

### 🔧 Technical Documentation
- **[Technical Components](Technical-Components.md)** - Core and peripheral components of the LINDAS ecosystem
- **[LINDASnext Migration](LINDASnext.md)** - Transition from Stardog to GraphDB EE and architectural updates

### 👨‍💻 Developer Guides
- **[Getting Started](Getting-Started.md)** - For developers, data publishers and users
- **[API Documentation](API-Documentation.md)** - SPARQL, GraphQL endpoints and authentication
- **[Schemas and Standards](Schemas-Standards.md)** - RDF Cube Schema, SHACL, ontologies

## Quick Links

### Service Access
- **Production**: [lindas.admin.ch](https://lindas.admin.ch/) | [ld.admin.ch](https://ld.admin.ch)
- **SPARQL UI**: [ld.admin.ch/sparql](https://ld.admin.ch/sparql) | [ld.admin.ch/query](https://ld.admin.ch/query)
- **Cube Creator**: [cube-creator.lindas.admin.ch](https://cube-creator.lindas.admin.ch/) *(CH-LOGIN required)*
- **Visualize**: [visualize.admin.ch](https://visualize.admin.ch/)
- **Graph Explorer**: [ld.admin.ch/graph-explorer/](https://ld.admin.ch/graph-explorer/)
- **GitLab**: [gitlab.ldbar.ch](https://gitlab.ldbar.ch/) *(CI/CD pipelines and issue management)*
- **Status**: [status.ldbar.ch](https://status.ldbar.ch/)

### Related Federal Triplestores
- **Swisstopo**: [geo.ld.admin.ch](https://geo.ld.admin.ch) | [SPARQL](https://geo.ld.admin.ch/sparql)
- **Fedlex**: [fedlex.data.admin.ch](https://fedlex.data.admin.ch) | [SPARQL](https://fedlex.data.admin.ch/sparqlendpoint)

### Support
- **Cube Creator Wiki**: [GitHub Wiki](https://github.com/zazuko/cube-creator/wiki)
- **LINDAS Support**: support.lindas@bar.admin.ch *(for CH-LOGIN access to Cube Creator)*
- **VSHN Technical Documentation**: [Confluence](https://vshnwiki.atlassian.net/) *(access required)*
- **LINDASnext Project Management**: [Confluence](https://confluence.edi.admin.ch/display/BL/BAR%3A+LINDASnext+Home) *(access required)*
- **LINDASnext Project Website**: [SharePoint](https://portal.collab.admin.ch/sites/305-bar-collaboration/lindasnext/lindasnext-projekt/default.aspx) *(access required)*

## Key Tools Overview

**[Cube Creator](https://cube-creator.lindas.admin.ch/)** - Converts tabular data (CSV) into RDF cubes with metadata enrichment. Requires CH-LOGIN access via support.lindas@bar.admin.ch.

**[GitLab](https://gitlab.ldbar.ch/)** - Houses CI/CD pipelines for data publishing to LINDAS and manages issues for various datasets.

**[Graph Explorer](https://ld.admin.ch/graph-explorer/)** - Explores and visualizes LINDAS data and their connections to other datasets graphically.

**[Visualize](https://visualize.admin.ch/)** - Creates interactive visualizations from RDF cube data with minimal technical knowledge required.

