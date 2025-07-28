> **📢 Important Update**: LINDAS is undergoing a major infrastructure migration to LINDASnext. The current Stardog-based system is being replaced with GraphDB EE. New contracts have been awarded in two lots for the period 2025-2034: **Lot 1** (Infrastructure) to **Cognizone** and **Lot 2** (Application Development) to **Liip**, **Zazuko**, and **Adnovum** with their respective partners. Services remain operational during transition. See **[LINDASnext](LINDASnext.md)** for details.

# Backend Components (Lot 1 - VSHN)

VSHN provides the complete backend infrastructure for LINDAS, including the triplestore, monitoring, and security.

## 1. Triplestore Components

### Stardog - RDF Database

| Characteristic | Description |
|----------------|-------------|
| **Type** | Triplestore/Graph database |
| **Permissions** | Named graph-based system |
| **Configuration** | Adjustments without service interruption |
| **High Availability** | Cluster (optimization in progress) |
| **Backup** | Docker images in independent registry |

#### Stardog Deployments

| Environment | URL | Usage |
|-------------|-----|-------|
| **TEST** | https://stardog-test.cluster.ldbar.ch/ | Testing and development |
| **INT** | https://stardog-int.cluster.ldbar.ch/ | Integration |
| **PROD** | https://stardog.cluster.ldbar.ch/ | Production |
| **Studio** | https://studio.cluster.ldbar.ch/#/ | Management interface |

### Kubernetes - Orchestration

| Component | Description | VSHN Documentation |
|-----------|-------------|---------------------|
| **K8s Cluster** | Container orchestration | [Kubernetes Cluster](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2588882/Kubernetes+Cluster) |
| **Rancher RKE** | Kubernetes distribution | [How-To Stardog on K8s](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2627120/Stardog+on+Kubernetes) |
| **Local volumes** | Data persistence | Specialized configuration |

### Trifid - SPARQL Endpoints

| Functionality | Description |
|---------------|-------------|
| **IRI Dereferencing** | IRI resolution to data |
| **SPARQL Interface** | UI based on YASGUI |
| **Content-negotiation** | Multiple RDF format support |
| **LINDAS Website** | Public portal publication |

#### Trifid Endpoints

| Environment | URL | Documentation |
|-------------|-----|---------------|
| **TEST** | https://test.lindas.admin.ch/sparql/# | [Trifid Deployment](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630370/Trifid+Deployment) |
| **INT** | https://int.lindas.admin.ch/sparql/# | Same documentation |
| **PROD** | https://lindas.admin.ch/sparql/# | Same documentation |

### Varnish Cache - Performance

| Aspect | Configuration |
|--------|---------------|
| **Type** | HTTP accelerator |
| **Specialty** | SPARQL POST request caching |
| **Cached URL** | https://lindas-cached.cluster.ldbar.ch/sparql/ |
| **Documentation** | [Zazuko Blog](https://zazuko.com/blog/caching-sparql-http-requests/) |

### User Role Operator (URO 2.0)

| Function | Description |
|----------|-------------|
| **User Management** | Stardog account creation and management |
| **Roles** | Permission assignment |
| **Named Graphs** | Granular access control |
| **Databases** | Per-DB permissions |

## 2. Monitoring and Surveillance

### Monitoring Components

| Tool | Function | URL | Documentation |
|------|----------|-----|---------------|
| **Status Page** | Service status | https://status.ldbar.ch/ | [Status Page](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630272/Status+Page) |
| **Grafana** | Metrics and dashboards | https://grafana.cluster.ldbar.ch/ | To be documented |
| **Graylog** | Log management | https://logging.ldbar.ch/search | [Graylog BAR](https://vshnwiki.atlassian.net/wiki/spaces/SBAR/pages/2630660/Graylog+Central+Logging) |

### Notifications
- **Incidents**: Automatic alerts
- **Maintenance**: Planned notifications
- **Customization**: Service-specific subscriptions
- **Manual Updates**: Status page updated by VSHN

## 3. Data Hosting

### Delivery Methods

| Protocol | Usage | Description |
|----------|-------|-------------|
| **S3 Buckets** | Large files | S3-compatible API, used by Cube Creator |
| **SFTP** | Government agencies | Secure FTP upgrade |
| **WebDAV** | Collaboration | HTTP extension for collaborative editing |

### Supported Pipelines
- Cube Creator uses S3
- Several government agencies use SFTP
- WebDAV for certain collaborative workflows

## 4. Communication with VSHN

### Support Channels

| Channel | URL | Usage |
|---------|-----|-------|
| **Tickets** | https://control.vshn.net/ | Official technical support |
| **Chat** | https://vshn.chat/channel/bar | Direct communication |
| **Documentation** | [VSHN Wiki](https://vshnwiki.atlassian.net/) | Technical documentation (access required) |

### Available VSHN Documentation
- Services (Stardog, Graylog, etc.)
- How-To articles
- LINDAS platform technical concept
- Deployment guides