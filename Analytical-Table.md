## Feature Overview

The _RAP Analytical Table_, released with 2511, is a kind of data visualization on an SAP Fiori UI that contains a set of structured data and provides several possibilities for aggregating the data.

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

This guide provides links to official documentation on the SAP Help Portal, that contains the steps required to...
1. Create a read-only RAP BO based on a provided Database Table.
2. Enable Analytical Table capabilities for the exposed BO.

### Prerequisites

- Access to the [AI5 ABAP System](https://811b8f03-fcbb-4aef-84ea-be223d95c35d.abap-web.eu10.hana.ondemand.com/ui#Shell-home) in a SAP BTP ABAP environment
- Know your participant number, so you can identify your development package in the ABAP System
- Make sure to have an up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT)

### 1. Create a Read-only Business Object Based on an Existing Database Table

1. In your development package in the ABAP System, find the already existing database table that was provided for you.
2. Based on this database table, create the following development objects:
2.1 An interface view
2.2 A consumption view/projection view
2.3 Metadata extension
2.4 Service definition
2.5 Service binding

### 2. Add Analytical Table Capabilities

As soon as you have created all your development objects, follow the steps in the following documentation in order to implement the RAP Analytical Table: [Developing Read-Only RAP Analytical Tables](https://help.sap.com/docs/abap-cloud/abap-rap/developing-read-only-rap-analytical-tables).

>[!Note]
> You can ignore the prerequisites in the documentation and immediately start with the implementation steps for the interface view.




### Reference Scenario

If you get stuck or need a reference point, you may always refer to this [simple Reference Scenario](https://811b8f03-fcbb-4aef-84ea-be223d95c35d.abap-web.eu10.hana.ondemand.com:443/sap/bc/adt/businessservices/bindings/%2fdmo%2fui_travel_o4_cd?version=active&sap-client=100) in the package `/DMO/FLIGHT_ANA`, showcasing the RAP Analytical Table feature.

---

## Feature Enhancement Ideas

- 

## Feedback

- We appreciate your feedback. See [Tell Us what You Think](./#tell-us-what-you-think).