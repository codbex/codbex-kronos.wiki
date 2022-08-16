## Welcome

This is the Wiki space of the project "Kronos"

### Mission

Provide XS Classic compatibility development tools and runtime stack for existing and new workloads running on the Kubernetes based environment.

### Principles and Decisions

* Open-source by default
* Striving for near zero-modifications compatibility
* Kubernetes based environment by default
* Iterative regular deliveries
* Customer focus

### Development
 
* Project Home: GitHub - https://github.com/codbex/codbex-kronos
* CI: GitHub Actions - https://github.com/codbex/codbex-kronos/actions
* Backlog: GitHub Issues - https://github.com/codbex/codbex-kronos/issues
* Documentation: GitHub Wiki - https://github.com/codbex/codbex-kronos/wiki
* Dev Process: GitHub Projects - https://github.com/codbex/codbex-kronos/projects
* Slack channel: https://eclipse-dirigible.slack.com/archives/C03SU1HAVST

### Project

* [Readiness](Readiness)
* [Limitations](Limitations)

### Architecture

* [HDB Related Artefacts](HDB-Related-Artefacts)

* [Parsers](Parsers)
  * hdb related artefacts
    * [hdbtable](Parser-hdbtable)
    * [hdbstructure](Parser-hdbstructure)
    * [hdbview](Parser-hdbview)
    * [hdbtablefunction](Parser-tablefunction)
    * [hdbprocedure](Parser-hdprocedure)
    * [hdbschema](Parser-hdbschema)
    * [hdbti](Parser-hdbti)
    * [hdbsynonym](Parser-hdbsynonym)
    * [hdbdd(cds artifacts)](Parser-hdbdd)
    * [hdbsequence](Parser-hdbsequence)
    * calculationview
    * hdbcalculationview
  * xs related artefacts
    * xsaccess
    * xsprivileges
    * xssecurestore
    * xshttpdest
    * xsjob
    * xsjs
    * xsjslib
    * [xsodata](Parser-xsodata)
* [API](API)
  * [$.db](api-db)
  * [$.web](api-web)
  * [$.request](api-request)
  * [$.response](api-response)
  * [$.session](api-session)
  * [$.trace](api-trace)
  * [$.net](api-net)
  * [$.net.http](api-net.http)
  * [$.import](api-import)
  * [$.util](api-util)
  * [$.util.codec](api-util.codec)
  * [$.hdb](api-hdb)

* [Samples](Samples)
  * non-HDI related
    * [hdb-simple](/codbex/codbex-kronos/tree/main/samples/hdb-simple)
    * [xsjs-simple](/codbex/codbex-kronos/tree/main/samples/xsjs-simple)
    * [products](/codbex/codbex-kronos/tree/main/samples/products)
  * HDI related
    * [hdi-simple](/codbex/codbex-kronos/tree/main/samples/hdi-simple)
    * [hdi-ext](/codbex/codbex-kronos/tree/main/samples/hdi-ext)
    * [hdi-cube](/codbex/codbex-kronos/tree/main/samples/hdi-cube)

### Infrastructure

* [Release Process](Release-Process)
* [Release Notes](Release-Notes)


### Projects migration
* [Multiple Schema Concept](Multiple-Schema-Concept)
* [Dev process for importing a customer project](Dev-process-for-importing-a-customer-project)

### Troubleshooting guide

* [Guide](Troubleshooting-Guide)
