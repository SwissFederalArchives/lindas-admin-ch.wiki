# LINDASNext Environments

## INT

The environment serves for current LINDAS users that would like to test their queries and applications on a new LINDASNext
stack as a preparation for the actual migration to the LINDASNext stack.

```mermaid
flowchart TD

subgraph "INT"[INT]
    Trifid[Trifid]
    Varnish[Varnish]
    GraphDB[(GraphDB Cluster)]

    Varnish --> Trifid 
    Trifid --> GraphDB
end

subgraph "Gitlab"[Gitlab]
    sync[Sync Pipeline] -.daily sync from Stardog PROD.-> GraphDB
end

subgraph "Monitoring"[Monitoring]
    Status[Status page]
    Prometheus[Prometheus]
    Grafana[Grafana]
    Graylog[Graylog]
end

Monitoring ---> INT
Monitoring ---> Gitlab
```

### GraphDB Cluster
https://graphdb.int.cz-aws.net (credentials needed)

GraphDB is the RDF database used as a replacement of Stardog. All repositories are protected. 
GraphDB Cluster should not be accessed directly but via SPARQL proxy provided by Trifid.

Monitoring:
- [Status page](https://status.cz-aws.net)
- [Metrics dashboard](https://grafana.cz-aws.net/d/ddk52tapyhvk0b/graphdb?orgId=1&from=now-3h&to=now&timezone=browser) (access neeeded)
- [Logs](https://logs.cz-aws.net/streams/688a0172d6f08ac546677a17/search?q=&rangetype=relative&streams=688a0172d6f08ac546677a17&from=300) (credentials needed), [proxy logs](https://logs.cz-aws.net/streams/6889e2a8d6f08ac546673ad1/search?q=&rangetype=relative&streams=6889e2a8d6f08ac546673ad1&from=300) (credentials needed)

### Trifid
UI: https://lindas.int.cz-aws.net, SPARQL Proxy: https://lindas.int.cz-aws.net/query

Trifid is the main UI for the LINDASNext test environment. It serves public website as well as a R/O proxy to the SPARQL endpoint of 
the `lindas` GraphDB repository. It also provides dereferencing of RDF resources.

Notes:
- this component serves a copy of LINDAS PROD data. As a result the IRIs will dereference to the LINDAS PROD environment. In order
  to test the dereferencing of entities on this component, the IRIs need to be manually rewritten by replacing the `https://*.ld.admin.ch/` prefix with `https://lindas.int.cz-aws.net/`.
- due to the different evaluation of SPARQL DESCRIBE queries, the dereferenced entities might contain more triples than when
  dereferenced on the LINDAS PROD environment. 
  
  **Example**: https://lindas.int.cz-aws.net/.well-known/dataset/ais dereferences to a page with 28 triples, containing two more triples (the incoming ones) 
  than on https://culture.ld.admin.ch/.well-known/dataset/ais.

- For applications that need testing R/W access, a dedicated credentials will be issued per request. Note that data are synchronized daily from Stardog PROD `lindas` database,
  so any potential updates to the `lindas` repository performed during testing will be lost overnight.

Monitoring:
- [Status page](https://status.cz-aws.net)
- [Logs](https://logs.cz-aws.net/streams/6889e660d6f08ac5466751c0/search?q=&rangetype=relative&streams=6889e660d6f08ac5466751c0&from=300) (credentials needed)

### Varnish
https://lindas-cached.int.cz-aws.net

Varnish is a caching layer for Trifid. It mirrors the behaviour of Trifid, caching responses of HTTP requests (including SPARQL POST queries).

Notes:
- Varnish purging is not yet fully operational. 

Monitoring:
- [Status page](https://status.cz-aws.net)
- [Metrics dashboard](https://grafana.cz-aws.net/d/ce94a512-27a6-4447-b2ff-5cfde75a335f/varnish?orgId=1&from=now%2Fd&to=now&timezone=browser&var-varnish_instance=$__all) (credentials needed)
- [Logs](https://logs.cz-aws.net/streams/6889e442d6f08ac5466743a5/search?q=&rangetype=relative&streams=6889e442d6f08ac5466743a5&from=300) (credentials needed) 
- [Logs - cache purger](https://logs.cz-aws.net/streams/688caacad30ded861bfc217e/search?q=&rangetype=relative&streams=688caacad30ded861bfc217e&from=300) (credentials needed) 
- [Logs - cache purger proxy](https://logs.cz-aws.net/streams/688caab8d30ded861bfc2132/search?q=&rangetype=relative&streams=688caab8d30ded861bfc2132&from=300) (credentials needed)  

## Monitoring

### Status page
https://status.cz-aws.net

In analogy to https://status.ldbar.ch/, status page serves for monitoring the status of the services and to inform users about incidents and scheduled
maintenance of the environment.

### Graylog
https://logs.cz-aws.net (credentials needed)

Graylog is a log management system that collects logs from all components of the LINDASNext test environment. It provides a central place for searching and analyzing logs.

### Grafana, Prometheus
https://grafana.cz-aws.net (credentials needed),
https://prometheus.cz-aws.net (credentials needed)

Grafana provides dedicated dashboards over Prometheus metrics. Currently basic set of metrics is visualized over GraphDB Cluster, Varnish and Prometheus components.
