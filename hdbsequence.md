## Sequences (.hdbsequence)

This object type represents a database sequence.

### Reference

The information on how to develop the design-time data-persistence sequence model for a Kronos application.

#### SAP Help
> https://help.sap.com/docs/SAP_HANA_PLATFORM/cc2b23beaa3344aebffa2f6e717df049/a1e95af655ee4e00bd9183518d1fa5c5.html
> https://help.sap.com/docs/SAP_HANA_PLATFORM/4fe29514fd584807ac9f2a04f6754767/20d509277519101489029c064d468c5d.html

#### Sample Hana XS Classic Syntax

```sql
schema= "TEST_DUMMY";
start_with= 10;
maxvalue= 30;
nomaxvalue=false;
minvalue= 1;
nominvalue=true;
cycles= false;
reset_by= "SELECT T1.\"Column2\" FROM \"MYSCHEMA\".\"com.acme.test.tables::MY_TABLE1\" AS T1 LEFT JOIN \"MYSCHEMA\".\"com.acme.test.tables::MY_TABLE2\" AS T2 ON T1.\"Column1\" = T2.\"Column1\"";
depends_on=["com.acme.test.tables::MY_TABLE1", "com.acme.test.tables::MY_TABLE2"];
```

#### Sample Hana XS Advanced Syntax

```sql
SEQUENCE "com.sap.hana.example::CUSTOMER_ID" 
RESET BY 
SELECT IFNULL(MAX(ID), 0) + 1 FROM "com.sap.hana.example::CUSTOMERS"
```

#### Configuration Schema

| Name       | Description                                                 | Type     | Default value | Required |
|------------|-------------------------------------------------------------|:--------:|:-------------:|:--------:|
| schema | Name of the schema that contains the sequence you are defining. |  String  |     None      |   Yes    |
| increment_by | Specify that the sequence increments by a defined value.  | Integer  |      1        |    No    |
| start_with | Specify that the sequence starts with a specific value. Cannot be less than the minvalue. | Integer  |  1  | No |
| maxvalue | Specify that the sequence stops at a specific maximum value.  | Integer  |  Different for each DB | No |
| nomaxvalue | Specify that the sequence does not stop at any specific maximum value. | Boolean | False | No |
| minvalue | Specify that the sequence stops at a specific minimum value.  | Integer  |      1        | No |
| nominvalue | Specify that the sequence does not stop at any specific minimum value. |    Boolean    |  false  |  No  |
| cycles | Enables you to specify whether the sequence number will be restarted after it reaches its maximum or minimum valueg. | Boolean | None | No |
| reset_by | Enables you to reset the sequence using a query on any view, table or even table function. However, any dependency must be declared explicitly, for example, with the depends_on_view or depends_on_table keyword. If the table or view specified in the dependency does not exist, the activation of the sequence object in the repository fails. | String | None | No |
| public | Specifies if it is public or not. |    Boolean    | False | No |
| depends_on_table | Enables you to define a dependency to one or more specific tables. | List(String) | None | No |
| depends_on_view | Enables you to define a dependency to one or more specific views. | List(String) | None | No |
| depends_on | Enables you to define a dependency to one or more specific tables or views, for example when using the reset_by option to specify the query to use when resetting the sequence. | List(String) | None | No |

#### Sample
> https://github.com/codbex/codbex-kronos/tree/main/samples/hdb-hdbsequence-simple

#### Modules

- ANTLR Parser
> https://github.com/codbex/codbex-kronos/tree/main/modules/parsers/parser-hdbsequence/src/main

- Data Structure Parser
> https://github.com/codbex/codbex-kronos/tree/main/modules/engines/engine-hdb/src/main/java/com/codbex/kronos/hdb/ds/parser/hdbsequence

- Processor
> https://github.com/codbex/codbex-kronos/tree/main/modules/engines/engine-hdb/src/main/java/com/codbex/kronos/hdb/ds/processors/table

#### Unit Tests
> https://github.com/codbex/codbex-kronos/tree/main/modules/parsers/parser-hdbsequence/src/test
> https://github.com/codbex/codbex-kronos/tree/main/modules/engines/engine-hdb/src/test/java/com/codbex/kronos/hdb/ds/parser/hdbsequence
> https://github.com/codbex/codbex-kronos/tree/main/modules/engines/engine-hdb/src/test/java/com/codbex/kronos/hdb/ds/processors/sequence

#### Integration Tests
> https://github.com/codbex/codbex-kronos/tree/main/integration-tests/engine-hdb/src/test/java/com/codbex/kronos/integration/tests/hdb/ds/itest/hdbsequence
