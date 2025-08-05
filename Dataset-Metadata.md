> **📢 Important Update**: LINDAS is undergoing a major infrastructure migration to LINDASnext. The current Stardog-based system is being replaced with GraphDB EE. New contracts have been awarded in two lots for the period 2025-2034: **Lot 1** (Infrastructure) to **Cognizone** and **Lot 2** (Application Development) to **Liip**, **Zazuko**, and **Adnovum** with their respective partners. Services remain operational during transition. See **[LINDASnext](LINDASnext.md)** for details.

# LINDAS Dataset Metadata

**Dataset description and metadata standards for LINDAS are currently under active development.**

## Current Status

### Ongoing Initiative
Active discussions are taking place regarding **dataset description requirements** and **necessary RDF triples for dataset metadata** to establish consistent standards across LINDAS datasets.

**Primary Discussion**: [GitLab Issue - Updating LINDAS Dataset Description](https://gitlab.ldbar.ch/BAR/governance/-/issues/22)

**Key Document**: [LINDAS_Dataset_Description_v0.2.docx](https://gitlab.ldbar.ch/-/project/124/uploads/e80b03d58be9e06898d101a099bfb277/LINDAS_Dataset_Description_v0.2.docx)

## Standards Alignment

### DCAT-AP Switzerland
Metadata standards will conform with the **[DCAT Application Profile for Switzerland (DCAT-AP)](https://www.dcat-ap.ch)**.

### OpenData.swiss Integration
Building upon existing OpenData.swiss metadata specifications with SHACL validation profiles:
- **profile-opendataswiss**: General OpenData.swiss compliance
- **profile-opendataswiss-lindas**: LINDAS-specific integration

## Main Challenges

The team has identified synchronization challenges between:
1. **Ontology definitions** across multiple vocabularies
2. **User documentation** (currently in Word format)
3. **SHACL validation files** for automated validation

Manual maintenance of these related files is error-prone and creates inconsistencies.

## Proposed Solutions

### SHACL-First Approach
Use SHACL files as the source of truth and automatically generate user documentation.

### Documentation Generation Tools
- **SHACL Play**: https://shacl-play.sparna.fr/play/doc (recommended)
- **LinkML**: https://linkml.io/linkml/index.html (comprehensive schema management)
- **Zazuko's approach**: [Profile DSL proposal](https://gist.github.com/ktk/4df8ea6859605b4ca71af3d1643d5e75)

## Expected Metadata Categories

### Core Properties
- **Identity**: URI, title, description
- **Provenance**: Creator, publisher, dates
- **Access**: License, rights, distributions
- **Quality**: Validation status, accuracy

### LINDAS Extensions
- **Platform**: Visualization compatibility, cube structure
- **Governance**: Data steward, update frequency
- **Technical**: SPARQL endpoint, named graph

## Contact and Participation

**Active Discussions**:
- **GitLab**: [Governance Issue #22](https://gitlab.ldbar.ch/BAR/governance/-/issues/22)
- support.lindas@bar.admin.ch