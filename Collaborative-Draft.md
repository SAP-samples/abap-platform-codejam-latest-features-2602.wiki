## Feature Overview

The _Collaborative Draft_ feature, released with 2508, enables multiple users of a Fiori Application to work simultaneously and collaboratively on the same draft instance of an entity, similar to co-working experiences one might be already used to from working with other state of the art web applications. To accomplish this, a permanent WebSocket-connection is established between the client and the ABAP Application Server to transfer data in real-time.

The purpose of the guide is provide you with basic information on how to include the Collaborative Draft feature in a _RAP_ _Business Object_ (BO) that you generate with the _OData UI Service from Scratch_ generator.

You will also be provided with some pointers and ideas on how to expand your BO and enhance it with additional functionality, while having the opportunity to raise questions and address feedback directly.

## Technical Setup for the Event

- A dedicated ABAP System ([Link to the Fiori Launchpad](https://811b8f03-fcbb-4aef-84ea-be223d95c35d.abap-web.eu10.hana.ondemand.com/ui#Shell-home)) in an SAP BTP ABAP environment is prepared for this event: [Follow this link to create your ABAP Cloud Project in ADT](https://adt.only.sap/bridge.html#adt://AI5?sap-adt-project-type=abap-http&sap-adt-project-instance-url=https://811b8f03-fcbb-4aef-84ea-be223d95c35d.abap.eu10.hana.ondemand.com)
- You have been assigned to a participant number
- There are development packages for your number already present in the system
- You can work within your respective development packages and you are strongly encouraged to create sub-packages for each feature you choose to try out

## Resources
- The [CodeJam repository](./../../), including the other guides in the [Wiki](./../)
- [Reference Scenario on GitHub](https://github.com/SAP-samples/abap-platform-refscen-flight/tree/ABAP-platform-cloud) / in the System: _/DMO/FLIGHT_
- [Documentation for the ABAP RESTful Application Programming Model](https://help.sap.com/docs/abap-cloud/abap-rap/abap-restful-application-programming-model?ai=true&locale=en-US&version=LATEST) on the SAP Help Portal
- [ABAP Cheat Sheets](https://github.com/SAP-samples/abap-cheat-sheets)
- Latest ADT version: [found here](https://tools.hana.ondemand.com/#abap), or with installation tutorial [here](https://developers.sap.com/tutorials/abap-install-adt.html)
- The RAP Experts present at the event, get in touch! 

---
## Development Guide

This guide provides links to official documentation on the SAP Help Portal, that contains the steps required to...
1. Create a RAP BO that is exposed as a OData V4 UI Service with a generator
2. Enable Collaborative Draft capabilities for the exposed BO

### Prerequisites

- Access to the AI5 ABAP System in a SAP BTP ABAP environment
- Know your participant number, so you can identify your development package in the ABAP System
- Up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT)

### 1. Generate a Draft-Enabled OData V4 UI Service

Generate your UI Service using the [OData UI Service from Scratch Wizard](https://help.sap.com/docs/abap-cloud/abap-rap/odata-ui-service-from-scratch?ai=true&locale=en-US&version=LATEST). Detailed information on how to use the wizard can be found on the SAP Help Portal [here](https://help.sap.com/docs/abap-cloud/abap-rap/using-odata-ui-service-from-scratch-wizard?ai=true&locale=en-US&version=LATEST).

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

If you get stuck or need a reference point, you may always refer to this >>simple Reference Scenario<< (insert link) already present in the ABAP System, showcasing the Collaborative Draft feature.

---

## Feature Enhancement Ideas

- Combine Collaborative Draft with other features showcased in this CodeJam, for example, add Recommendations to your BO
- Add Event-driven Side Effects to your BO, another feature that makes use of a WebSocket-connection
- ...

## Feedback

### Feature Feedback
- Feedback concerning the Features showcased in this CodeJam can be addressed via [GitHub issues](./../../issues) in this repository
- Feel free to approach the experts and event facilitators present at any time if you see the need for an in-depth discussion

### Event Feedback
- You will be asked to participate in a small survey when the event is concluded to give feedback regarding the CodeJam itself
- Just chat us up directly if you see room for improvement!