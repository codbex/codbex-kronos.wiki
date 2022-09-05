## Calculation Views (.hdbcalculationview)
This object type represents a database calculation view.

### Reference
The information on how to develop and transform a design-time calculation view for a Kronos application.

#### SAP Help
> https://help.sap.com/docs/HANA_CLOUD_DATABASE/c2cc2e43458d4abda6788049c58143dc/3db2a35e714e4f6e9711fb62997d0c5c.html

#### Example Artifact Syntax
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Calculation:scenario id="com.codbex.kronos.samples::KRONOS_HDI_SIMPLE_CALC_VIEW" outputViewType="Projection">
    <dataSources>
        <DataSource id="KRONOS_HDI_SIMPLE_TABLE" type="DATA_BASE_TABLE">
            <resourceUri>KRONOS_HDI_SIMPLE_TABLE</resourceUri>
        </DataSource>
    </dataSources>
    <calculationViews>
        <calculationView xsi:type="Calculation:ProjectionView" id="KRONOS_HDI_SIMPLE_CALC_VIEW">
            <viewAttributes>
                <viewAttribute id="COLUMN1"/>
            </viewAttributes>
            <input node="#KRONOS_HDI_SIMPLE_TABLE">
                <mapping xsi:type="Calculation:AttributeMapping" target="COLUMN1" source="COLUMN1"/>
            </input>
        </calculationView>
    </calculationViews>
    <logicalModel id="KRONOS_HDI_SIMPLE_CALC_VIEW">
        <attributes>
            <attribute id="COLUMN1">
                <keyMapping columnObjectName="KRONOS_HDI_SIMPLE_CALC_VIEW" columnName="COLUMN1"/>
            </attribute>
        </attributes>
    </logicalModel>
</Calculation:scenario>
```

**Kronos** currently supports calculation views through [HDI Containers](https://help.sap.com/docs/HANA_CLOUD_DATABASE/c2cc2e43458d4abda6788049c58143dc/4559e002676d469980fa00f0b4fa5b38.html).

#### Sample
> https://github.com/codbex/codbex-kronos/tree/main/samples/hdi-simple
> https://github.com/codbex/codbex-kronos/tree/main/samples/hdi-cube
> https://github.com/codbex/codbex-kronos/tree/main/samples/hdi-ext
> https://github.com/codbex/codbex-kronos/tree/main/samples/products