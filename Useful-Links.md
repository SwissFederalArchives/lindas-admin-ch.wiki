# LINDAS architecture and components
This page presents the different components of Lindas, with links to their documentation and deployment address. 

In this directory you can also find specific pages for:
- [Data validation](DataValidation.md)
- [Dataset description and dataset metadata](Dataset_metadata.md)
- [Graylog](Graylog.md)  

## Warning
The information on this page is valid at the time of writing, but things can evolve as the project is under development.

## LINDAS MindMap
![LINDAS MindMap](Lindas-MindMap.png)

## LINDAS Components

### 1. Los 1 - Back-end - VSHN
VSHN provides documentation (requires access rights):
- [The different services (Stardog, Graylog, etc.)](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630052/Services)
- An overview documentation ["LINDAS Platform technical documentation and concept"](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2627797/LINDAS+Platform+technical+documentation+and+concept) 
- [How-To articles](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2588981/How-to+articles)
- And much more...


#### 1.1 Triple store components description
| Name       | Description   | Tool Doc   | Lindas Doc | TODO |
|------------|---------------|------------|------------|------|
| Stardog | The triple store that effectively stores data | [Stardog website](https://www.stardog.com/) | [VHSN Stardog documentation for BAR](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630980/Stardog) + a few [How-To articles about Stardog](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2588981/How-to+articles) |  |
| Kubernetes | Stardog triple store cluster orchestration | [Kubernetes - K8s](https://kubernetes.io/)  | [VSHN Kubernetes documentation for BAR](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2588882/Kubernetes+Cluster) + [How-To Stardog on Kubernetes](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2627120/Stardog+on+Kubernetes) |   |
| Trifid | The SPARQL end-points | [Zazuko Trifid](https://zazuko.com/products/trifid/) | [VSHN Trifid deployment for BAR](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630370/Trifid+Deployment)  |  |
| Varnish Cache | Data caching to speed-up queries | [Varnish Cache](https://varnish-cache.org/) |[VSHN Varnish documentation for BAR](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2634176/Varnish) +  [VSHN generic documentation](https://vshnwiki.atlassian.net/wiki/spaces/CKB/pages/7340430/Monitoring+Service+Check+varnish) | |
| User Role Operator (URO 2.0) | Tool to manage the Stardog users, their roles, credentials and permissions (on DBs, on Named Graphs, etc.) |  | [VSHN User and roles documentation for BAR](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2634810/How+to+create+users+and+roles) | | 


##### Triple store components deployment
| Name       | Description   | Link | Lindas Doc | TODO |
|------------|---------------|------------|------|------|
| Stardog TEST | Stardog TEST Cluster  | https://stardog-test.cluster.ldbar.ch/ | | TBD |
| Stardog INT | Stardog INT Cluster  | https://stardog-int.cluster.ldbar.ch/ | | TBD |
| Stardog PROD | Stardog PROD Cluster  | https://stardog.cluster.ldbar.ch/ | | TBD |
| Stardog Studio | [Stardog IDE](https://www.stardog.com/studio/) to manage the 3 deployed Stardog instances | https://studio.cluster.ldbar.ch/#/ | [VSHN Stardog Studio documentation for BAR](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2627775/Stardog+Studio) | TBD |
| SPARQL end-point TEST | Trifid | https://test.lindas.admin.ch/sparql/# | [VSHN Trifid deployment for BAR](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630370/Trifid+Deployment) | TBD |
| SPARQL end-point INT  | Trifid | https://int.lindas.admin.ch/sparql/# | [VSHN Trifid deployment for BAR](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630370/Trifid+Deployment) | TBD |
| SPARQL end-point PROD | Trifid | https://lindas.admin.ch/sparql/# | [VSHN Trifid deployment for BAR](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630370/Trifid+Deployment) | TBD |

#### 1.2 Monitoring components
| Name       | Description   | Tool Doc   | Lindas Doc | TODO |
|------------|---------------|------------|------------|------|
| LD-Platform Status | Status of Stardog, K8s, GitLab, Infrastructure Provider (Exoscale) | |  [VSHN page about status](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630272/Status+Page) | |
| Grafana | User interface to visualize, query, and analyze metrics and logs from multiple data sources | [Grafana](https://grafana.com/) | TBD | No VSHN documentation was found about Grafana - maybe it exists but was not found ? |
| Graylog | Logs management and analysis platform designed | [Graylog](https://graylog.org/) | [VSHN specific BAR documentation for Graylog](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630660/Graylog+Central+Logging) (requires access rights) + [VSHN generic documentation for Graylog](https://vshnwiki.atlassian.net/wiki/spaces/CKB/pages/7340199/Monitoring+Service+Check+graylog) | |

Find more information about Graylog on [Graylog.md](Graylog.md).


**Monitoring components deployment**
| Name       | Description   | Link | TODO |
|------------|---------------|------------|------|
| LD-Platform Status | Status of Stardog, K8s, GitLab, Infrastructure Provider (Exoscale) | https://status.ldbar.ch/ | TBD |
| Grafana    |  | https://grafana.cluster.ldbar.ch/?orgId=1 | TBD |
| Graylog    |  | https://logging.ldbar.ch/search | TBD |

Find more information about Graylog on [Graylog.md](Graylog.md).

#### 1.3 Data hosting for pipelines
Some pipelines need to receive data files  (.csv, .json, etc.) from data providers, here are the existing tools to achieve that.  
| Name       | Description   | Tool Doc   | Lindas Doc | TODO |
|------------|---------------|------------|------------|------|
| WebDAV | An extension of the HTTP protocol that enables users to collaboratively edit and manage files on a remote server - Web-based Distributed Authoring and Versioning | [WebDAV](http://www.webdav.org/)  | [VSHN 'Clean up WebDAV' documentation for BAR](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630988/Clean+up+WebDAV) |  |
| S3 Bucket | Storage container in Amazon Simple Storage Service (S3) | [Amazon S3](https://aws.amazon.com/s3/) | TBD | TBD |

Note: we need to clarify which pipelines make use of those.  
Moreover, Barnard59 does have a [S3 plugin](https://github.com/zazuko/barnard59/tree/master/packages/s3) to get data from S3.

#### 1.4 Communication with	VSHN
Tickets:: https://control.vshn.net/  
Chat: https://vshn.chat/channel/bar  

### 2. Los 2 - Data handling and Pipelines to feed LINDAS - Zazuko
#### 2.1 Developped for LINDAS
| Name       | Description   | Source   | Documentation | TODO |
|------------|---------------|------------|------------|------|
| Cube Creator | Cube Creator is a tool to create RDF data Cubes (based on [rdf-cube-schema](https://github.com/zazuko/rdf-cube-schema)) out of CSV files | https://github.com/zazuko/cube-creator | [High-level system architecture](https://github.com/zazuko/cube-creator/blob/master/docs/architecture.md)<BR>[User Documentation](https://github.com/zazuko/cube-creator/wiki)<BR>[Video from Zazuko - Erstellen von RDF Cubes aus CSV Dateien via Cube Creator](https://www.youtube.com/watch?v=r0sxnvOFqK8) | TBD |


**Components deployment**
| Name   | Description   | Doc/Link   | TODO |
|------------|------------|------------|------------|
| GitLab| Pipelines hosting, CI/CD for deployment | https://gitlab.ldbar.ch/pipelines | TBD |
| Cube Creator TEST | Cube Creator TEST Instance | https://test.cube-creator.lindas.admin.ch/app/ | TBD |
| Cube Creator INT | Cube Creator INT Instance | https://int.cube-creator.lindas.admin.ch/app/ | TBD |
| Cube Creator PROD | Cube Creator PROD Instance | https://cube-creator.lindas.admin.ch/app/ | TBD |
| Cube Creator - Zazuko instance | An instance deployed by Zazuko |	https://cube-creator.zazuko.com/app/cube-projects?creator=me | |

**Monitoring components deployment**
| Name   | Description   | Doc/Link   | TODO |
|------------|------------|------------|------------|
| Pipelines Dashboard | Dashboard of PROD pipelines | https://pipelines-dashboard.zazuko.net/ | TBD |

#### 2.2 Data schemas (ontologies)
| Name   | Description   | Doc/Link   | TODO |
|------------|------------|------------|------------|
| Cube Schema | Cube ontology developped for Lindas by Zazuko | Repo: https://github.com/zazuko/cube-link<BR>Documentation:	https://zazuko.github.io/cube-link/<BR>Best Practice: https://github.com/zazuko/rdf-cube-schema/blob/master/best-practice.md (as handling of Null/Empty values)| TBD |
| Cube Schema - Meta vocabulary | Cube ontology complements to describe Shared Dimension and their hierarchies, etc. | https://cube.link/meta/ | TBD |
| Cubes-RDF for Visualize | Documentation about the cubes needed triples for compatibility with Visualize | https://visualize.admin.ch/docs/charts/rdf-to-visualize | TBD |
| version.link: Identity Versioning | An ontology to handle versioning, developped by ? (BAR ? BFH ?) | https://version.link/ | TBD |
	
#### 2.3 Cubes validation tools
| Name   | Description   | Doc/Link   | TODO |
|------------|------------|------------|------------|
| Cube Validator | Online tool to validate published cubes using SHACL | https://cube-validator.lindas.admin.ch  | Where is the code source repo ? | 
| Cube Validator - SHACL files | SHACL Files used by the Cube Creator | They are listed on https://github.com/zazuko/cube-link?tab=readme-ov-file#validation-shapes  | TBD | 
| SHACL Playground (Zazuko) | Online tool to check RDF data against SHACL rules |	https://shacl-playground.zazuko.com/<br>Note that this Zazuko tool is referenced as a "newer implementation" by the [SHACL Playground proposed by shacl.org](https://shacl.org/playground/) |  |
| Apache Jena SHACL | To perform the SHACL tests locally, a tool is needed, as the  Apache Jena SHACL | https://jena.apache.org/documentation/shacl/ | |

Find more information about data validation on [this page](DataValidation.md).

#### 2.4 Dataset metadata - in progress
Talks and thoughts are currently ongoing about the dataset description and thus the needed triples for the dataset metadata.  
Find more details on the specific [page](Dataset_metadata.md). 


#### 2.5 Miscellaneous tools (interesting for developers)
| Name   | Description   | Doc/Link   | TODO |
|------------|------------|------------|------------|
| CSV Validation (Zazuko) | Toold from Zazuko | https://zazuko.com/csv-validate/ ||
| CSV-Lint | CSV Validation Online Tool | https://csvlint.io/ ||
| Barnard59 (Zazuko) |  A toolkit to automate extract, transform and load (ETL) tasks to create Linked Data | Code: https://github.com/zazuko/barnard59<BR>Documentation: https://github.com/zazuko/barnard59/wiki/primer ||
| Expressive RDF Mapper (XRM) (Zazuko) | An RDF mapping language for humans. It greatly facilitates the mapping of non-RDF resources to RDF. XRM is available as an Eclipse and Visual Studio Code Plugin | https://zazuko.com/products/expressive-rdf-mapper/ | |
| Misc data format to RDF (Zazuko) | Complementary tools for specific data format | JSON or XML: https://github.com/zazuko/xrm-xml-workflow<BR>CSV: https://github.com/zazuko/xrm-csvw-workflow<BR>MySQL:https://github.com/zazuko/xrm-r2rml-workflow ||
| Pipeline template in Python (from Fabian Cretton) | An example about a working template to generate Cubes for LINDAS. With a proposal to handle the cube's metadata | https://gitlab.ldbar.ch/fabian.cretton/pipeline-template-cube-generation/ | TODO: the validation and SHACL paragraphs should be updated to the new Cube Validator |
| Cube Viewer (Zazuko) | Cube Viewer is both an app and a reusable component to visualize data cubes based on the [rdf-cube-schema](https://github.com/zazuko/rdf-cube-schema) | Doc/Code: https://github.com/zazuko/cube-viewer<BR>Deployment: https://cube-viewer.zazuko.com/ | TBD |
| RDF Cube View Schema query library | An API and query builder to create and query views based on the cube view schema | 	https://github.com/zazuko/rdf-cube-view-query | TBD - is certainly used by Visualize, to be confirmed |

#### 2.6 Communication with Zazuko 
Redefine Communication and Processes August 2023  
- Slides: https://docs.google.com/presentation/d/1Wfb8GGXb1vMlmoDf2eJleT-l4lRlmQyZPMRA-i0qmSE/edit#slide=id.p  
 Flow chart: https://miro.com/app/board/uXjVMuMo9IM=/	
 - Zulip Zazuko: https://zulip.zazuko.com/#

### 3. Los 3 - Visualize - IXT

#### 3.1 Developped for LINDAS
| Name       | Description   | Source   | Documentation | TODO |
|------------|---------------|------------|------------|------|
| Visualize | Linked Data «Basistool Visualisierung» to create visualisation of Cubes hosted by on LINDAS | https://github.com/visualize-admin/visualization-tool | https://visualize.admin.ch/docs | TBD |

**Components deployment**
| Name   | Description   | Doc/Link   | TODO |
|------------|------------|------------|------------|
| Visualize TEST | Visualize TEST Instance | https://test.visualize.admin.ch/en?dataSource=Test | TBD |
| Visualize INT | Visualize INT Instance | https://int.visualize.admin.ch/en?dataSource=Int | TBD |
| Visualize PROD | Visualize PROD Instance | https://visualize.admin.ch/fr | TBD |
| GraphQL Playground | GraphQL is a generic query language for HTTP APIs. Tools like GraphQL-LD combine GraphQL's ease of use with SPARQL's power, allowing developers to query RDF data using GraphQL syntax | https://visualize.admin.ch/api/graphql<BR>GraphQL explanation: https://interactivethings.notion.site/GraphQL-explanation-bb61286e3bc6476ab927b86376834736 | TBD - Do IXT use GraphQL-LD to map GraphQL to SPARQL queries ? |
	
Note: TEST and INT can run with debug options, adding the "flag__debug=true" parameter to the url, as:  
&nbsp;&nbsp;&nbsp;&nbsp;https://test.visualize.admin.ch/en?dataSource=Test&flag__debug=true

**Monitoring components deployment**
| Name   | Description   | Doc/Link   | TODO |
|------------|------------|------------|------------|
| Visualize status | Status of Visual PROD services and data access to Swisstopo and Lindas | https://visualization-tool.status.interactivethings.io/ | Note: down on 5.12.24 |


### 4. Miscellaneous
#### 4.1 The LINDAS Website source
[lindas.admin.ch](https://lindas.admin.ch/) source hosted on the BAR's github: https://github.com/SwissFederalArchives/lindas-admin-ch

#### 4.2 Other tools from Zazuko - not mandatory
| Name   | Description   | Doc/Link   | TODO |
|------------|------------|------------|------------|
| Blueprint | Enterprise Knowledge Graph Frontend and Browser | https://github.com/zazuko/blueprint | TBD |
| SPeX | SPEX introspects data residing in SPARQL endpoints and help the user to understand the schema and  DATA | https://zazuko.com/tools/spex/ | TBD |
| GraphExplorer | Graph Explorer is a JavaScript application and library designed to visualize, navigate, and examine RDF-based knowledge graphs and data sources | https://github.com/zazuko/graph-explorer | TBD |

Note: Need for some input to better understand the use of those tools (as their description seems somehow similar).

**Components deployment**
| Name   | Description   | Doc/Link   | TODO |
|------------|------------|------------|------------|
| GraphExplorer | PROD ? | https://ld.admin.ch/graph-explorer/ | TBD |

#### 4.3 Showcases from Zazuko | opendata.swiss
https://opendata.swiss/de/showcase?q=author%3AMagdalena+Sur%C3%B3wka%2C+Zazuko&sort=score+desc%2C+metadata_modified+desc

#### 4.4 Applications based on LINDAS
- Termdat -  The terminology database of the Federal Administration (from BK - Michael Lüggen)  
See for instance the URL for LINDAS in Termdat (https://register.ld.admin.ch/termdat/414596) that redirects to https://www.termdat.bk.admin.ch/search/entry/414596
- Infosm - Informationssystem Seuchenmeldungen (from BLV)  
Example link to a report: https://www.infosm.blv.admin.ch/bulletin/2024/50
- WebGRUD (Agroscope)

#### 4.5 Linked Data Dienst: GeoDaten semantisch verlinken
https://www.geo.admin.ch/de/linked-data-dienst-geodaten-verlinken/

### 5 Identified Elements but context missing
To be better understood and moved here above
- EIAM  -> it is implemented in the tools (Cube Creator, Visualize), but did it require any deployment/set-up ?  
 Claudio: probably, but I not know -> to be further clarified
- Sedex Client  
Claudio: is security client. like sftp but for BFS -> to be further clarified where/how it is used

