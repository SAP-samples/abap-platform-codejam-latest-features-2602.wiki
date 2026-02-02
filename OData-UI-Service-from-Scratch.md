## Feature Overview

In the RAP world, the requirement to create a RAP BO is the very first step to start with. Among various existing generators ( see more [here](https://help.sap.com/docs/abap-cloud/abap-rap/generating-rap-business-service-with-generate-abap-repository-objects-wizard) ), OData UI Service from Scratch Generator is the wizard that actually allows you to reach this step from scratch, namely from an empty package. As the name implies, the Generator will then build an end-to-end a full-blown RAP UI service for you. 

## Technical Setup for the Event
* A dedicated ABAP System ([Link to the Fiori Launchpad](https://811b8f03-fcbb-4aef-84ea-be223d95c35d.abap-web.eu10.hana.ondemand.com/ui#Shell-home)) in an SAP BTP ABAP environment is prepared for this event: Follow this [link](https://adt.only.sap/bridge.html#adt://AI5?sap-adt-project-type=abap-http&sap-adt-project-instance-url=https://811b8f03-fcbb-4aef-84ea-be223d95c35d.abap.eu10.hana.ondemand.com)
* You have been assigned to a participant number  (for example ###=042) 
* There are development packages for your number ( for example ZDEVELOPER_### ) already present in the system. 
* You can work within your respective development packages and you are strongly encouraged to create sub-packages for each feature you choose to try out

## Resources
* The [CodeJam repository](https://github.tools.sap/ABAP-for-HANA-Programming-Model/), including the other guides in the [Wiki](https://github.tools.sap/ABAP-for-HANA-Programming-Model/CodeJam-2602/)
* [Reference Scenario on GitHub](https://github.com/SAP-samples/abap-platform-refscen-flight/tree/ABAP-platform-cloud) / in the System: /DMO/FLIGHT
* [Documentation for the ABAP RESTful Application Programming Model](https://help.sap.com/docs/abap-cloud/abap-rap/abap-restful-application-programming-model?ai=true&locale=en-US&version=LATEST) on the SAP Help Portal
* [ABAP Cheat Sheets](https://github.com/SAP-samples/abap-cheat-sheets)
* Latest ADT version that can be [found here](https://tools.hana.ondemand.com/#abap), or with installation tutorial [here](https://developers.sap.com/tutorials/abap-install-adt.html)
* The RAP Experts present at the event, get in touch!

***

## Development Guide

### Prerequisites
 1. Make sure to have an up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT). [Installation Tutorial](https://developers.sap.com/tutorials/abap-install-adt.html)
 2. Make sure that you correctly followed the section _Technical Setup for the Event_, i.e know your participant number so that you can identify your development package in the ABAP System. 
 
The goal is to: 

* get familiar with the OData UI Service from Scratch generator  
* use it continuously as a helping tool when you need to build a RAP BO 

## 1. Get familiar with OData UI Service from Scratch Wizard

For general information about the wizard  [General Information](https://help.sap.com/docs/abap-cloud/abap-rap/odata-ui-service-from-scratch). 

## 2. Learn how to use OData UI Service from Scratch Wizard

To start using the wizard, follow the guide in [Using the Odata UI Service from Scratch](https://help.sap.com/docs/abap-cloud/abap-rap/using-odata-ui-service-from-scratch-wizard)

## 3. Be creative 

OData UI Service from Scratch Generator should be your helping hand, so feel free to test exploratively, give various prompts and be creative! 

## Feature Enhancement Ideas
## Feedback

- We appreciate your feedback. See [Tell Us what You Think](./#tell-us-what-you-think).