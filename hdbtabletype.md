## Table Types (.hdbtabletype)
This object type represents a database type.

### Reference
The information on how to develop the design-time data-persistence table type model for a Kronos application.

#### SAP Help

> https://help.sap.com/docs/HANA_CLOUD_DATABASE/c2cc2e43458d4abda6788049c58143dc/83275bd31c1e4acba9285813e64ee12f.html

#### Example Artifact Code
```sql
TYPE "com.sap.hana.example::TT_PUBLISHERS" AS TABLE (
   "PUBLISHER" INTEGER, 
   "NAME" NVARCHAR(50), 
   "PRICE" DECIMAL, 
   "COUNT" INTEGER 
)
```

#### Sample
> https://github.com/codbex/codbex-kronos/tree/main/samples/hdb-tablefunction-simple

#### Modules

- Data Structure Parser
> https://github.com/codbex/codbex-kronos/tree/main/modules/engines/engine-hdb/src/main/java/com/codbex/kronos/hdb/ds/parser/hdbtabletype

- Processor
> https://github.com/codbex/codbex-kronos/tree/main/modules/engines/engine-hdb/src/main/java/com/codbex/kronos/hdb/ds/processors/tabletype

#### Unit Tests
> https://github.com/codbex/codbex-kronos/tree/main/modules/engines/engine-hdb/src/test/java/com/codbex/kronos/hdb/ds/parser/hdbtabletype
> https://github.com/codbex/codbex-kronos/tree/main/modules/engines/engine-hdb/src/test/java/com/codbex/kronos/hdb/ds/processors/tabletype

#### Integration Tests
> https://github.com/codbex/codbex-kronos/tree/main/integration-tests/engine-hdb/src/test/java/com/codbex/kronos/integration/tests/hdb/ds/itest/hdbtabletype