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
3. As soon as you have created all your development objects, follow the steps in the documentation in order to implement the RAP Analytical Table: [Developing Read-Only RAP Analytical Tables](https://help.sap.com/docs/abap-cloud/abap-rap/developing-read-only-rap-analytical-tables) 

The goal is to...
- generate a draft-enabled RAP BO,
- and expose it as an OData V4 UI Service.

The entities and data fields you want to use for your application are entirely up to you, but to experience the Collaborative Draft feature, it would make sense to have some editable data fields.

Your prompt could look like this, where `XX` are your initials and `###` your assigned participant number:
> Create a transactional application for a travel agency. Create a root entity for travels and a child entity for bookings. Add some fields like end_date, start_date, total_price and description with meaningful names. Create all repository objects with the prefix 'XX_' and the suffix '###'.

After generating your BO, you should try to launch the Fiori Elements App Preview from the Service Binding artifact to verify, that the UI Service works as expected end-to-end.

>[!Note]
> If you are not very familiar with draft altogether, this would be a good opportunity to check the behavior of your application before adding Collaborative Draft capabilities.

### 2. Add Collaborative Draft Capabilities to your BO

Follow the guide for [_Developing Transactional Apps with Collaborative Draft Capabilities_](https://help.sap.com/docs/abap-cloud/abap-rap/adding-collaboration-capability-to-draft-enabled-managed-business-object?ai=true&locale=en-US&version=LATEST) provided in the _Develop_ section of the [RAP documentation](https://help.sap.com/docs/abap-cloud/abap-rap/abap-restful-application-programming-model?ai=true&locale=en-US&version=LATEST) on the SAP Help Portal to add Collaborative Draft capabilities to your BO.

Once again, launch the Fiori Elements App Preview from the Service Binding artifact of your now modified BO to verify that the UI service works end-to-end as expected and experience the Collaborative Draft in action.

> [!Tip]
> What about inviting other participants or the experts present in the session to collaborate with you on a draft?

### Reference Scenario

If you get stuck or need a reference point, you may always refer to this [simple Reference Scenario](https://811b8f03-fcbb-4aef-84ea-be223d95c35d.abap-web.eu10.hana.ondemand.com:443/sap/bc/adt/businessservices/bindings/%2fdmo%2fui_travel_o4_cd?version=active&sap-client=100) in the package `/DMO/FLIGHT_COLLDRAFT`, showcasing the Collaborative Draft feature.

---

## Feature Enhancement Ideas

- Combine Collaborative Draft with other features showcased in this CodeJam, for example, add Recommendations to your BO
- Add Event-driven Side Effects to your BO, another feature that makes use of a WebSocket-connection
- ...

## Feedback

- We appreciate your feedback. See [Tell Us what You Think](./#tell-us-what-you-think).