## Feature Overview

The _RAP Analytical Table_ is a kind of data visualization on an SAP Fiori UI that contains a set of structured data and provides several possibilities for aggregating the data.

The purpose of this guide is to provide you with basic instructions on how to use read-only RAP Analytical Tables in OData V4. The HelpPortal documentation draft guides you through every step by adjusting your artifacts with the required aggregation annotations. Finally, you will be able to see the results via the ADT Preview. 

### Further Reading

- [Concept documentation for RAP Analytical Table](https://help.sap.com/docs/abap-cloud/abap-rap/using-aggregate-data-in-sap-fiori-apps) on the SAP Help Portal in the _Learn_ section


### Availability

This feature is available for the following products:

- SAP BTP, ABAP environment as of **2511**
- SAP S/4HANA Cloud as of **2511**
- SAP S/4HANA and SAP S/4HANA Cloud, private edition as of **2025**

---
## Development Guide

This guide explains the steps required to...
1. Create a read-only RAP BO based on a provided Database Table.
2. Enable Analytical Table capabilities for the exposed BO (by providing links to the official documentation on the SAP Help Portal).

### Prerequisites

- Access to the [AI5 ABAP System](https://811b8f03-fcbb-4aef-84ea-be223d95c35d.abap-web.eu10.hana.ondemand.com/ui#Shell-home) in a SAP BTP ABAP environment
- Know your participant number, so you can identify your development package in the ABAP System
- Make sure to have an up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT)

### 1. Create a Read-only Business Object Based on an Existing Database Table

1. In your development package in the ABAP system, find the already existing database table that was provided for you.
2. Based on this database table, create the following development objects for a read-only business object:

   2.1. An interface view
```
@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Interface View Travel Analytical Table'
@Metadata.ignorePropagatedAnnotations: true
define root view entity TEST_I_TRAVEL_ANA_MI
  as select from testdb_trvl_ana
{
  key travel_uuid    as TravelUuid,
      travel_id      as TravelId,
      agency_id      as AgencyId,
      customer_id    as CustomerId,
      begin_date     as BeginDate,
      end_date       as EndDate,
      @Semantics.amount.currencyCode: 'CurrencyCode'
      booking_fee    as BookingFee,
      @Semantics.amount.currencyCode: 'CurrencyCode'
      total_price    as TotalPrice,
      currency_code  as CurrencyCode,
      description    as Description,
      overall_status as OverallStatus
}
```
   2.2. A consumption view / projection view 
```
@Metadata.allowExtensions: true
@AccessControl.authorizationCheck:#NOT_REQUIRED
@EndUserText.label: 'Projection View Travel Analytical Table'
define root view entity TEST_C_TRAVEL_ANA_MI
  provider contract transactional_query
  as projection on TEST_I_TRAVEL_ANA_MI
{
  key TravelUuid,
      TravelId,
      AgencyId,
      CustomerId,
      BeginDate,
      EndDate,
      @Semantics.amount.currencyCode: 'CurrencyCode'
      BookingFee,
      @Semantics.amount.currencyCode: 'CurrencyCode'
      TotalPrice,
      @Consumption: {
          valueHelpDefinition: [ {
          entity.element: 'Currency',
          entity.name: 'I_CurrencyStdVH',
          useForValidation: true
          } ]
          }
      CurrencyCode,
      Description,
      OverallStatus
}

``` 
   2.3. A metadata extension  
   2.4. A service definition (OData V4 UI Service)  
   2.5. A service binding (OData V4 UI Service)

### 2. Add Analytical Table Capabilities

As soon as you have created all your development objects, follow the steps in the following documentation in order to implement the RAP Analytical Table: [Developing Read-Only RAP Analytical Tables](https://help.sap.com/docs/abap-cloud/abap-rap/developing-read-only-rap-analytical-tables).



### Reference Scenario

If you get stuck or need a reference point, you may always refer to this [simple Reference Scenario](https://811b8f03-fcbb-4aef-84ea-be223d95c35d.abap-web.eu10.hana.ondemand.com:443/sap/bc/adt/packages/%2fdmo%2fflight_ana?version=active&sap-client=100) in the package `/DMO/FLIGHT_ANA`, showcasing the RAP Analytical Table feature.

---

## Feature Enhancement Ideas

- 

## Feedback

- We appreciate your feedback. See [Tell Us what You Think](./#tell-us-what-you-think).