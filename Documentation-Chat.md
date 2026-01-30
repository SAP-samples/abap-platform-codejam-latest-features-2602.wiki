## Feature Overview

DocChat is your friend each time you need some help with public documentation on the SAP Help Portal. This capability in SAP Joule for developers, ABAP AI capabilities allows you to easily and efficiently and get answers directly from the documentation. This increases significantly your user experience by ensuring to always have the right references.  

The purpose of this guide is provide you with basic steps on how to initialize it. 

## Technical Setup for the Event
* A dedicated ABAP System ([Link to the Fiori Launchpad](https://811b8f03-fcbb-4aef-84ea-be223d95c35d.abap-web.eu10.hana.ondemand.com/ui#Shell-home)) in an SAP BTP ABAP environment is prepared for this event: Follow this [link](https://adt.only.sap/bridge.html#adt://AI5?sap-adt-project-type=abap-http&sap-adt-project-instance-url=https://811b8f03-fcbb-4aef-84ea-be223d95c35d.abap.eu10.hana.ondemand.com) to create your ABAP Cloud Project in ADT
* You have been assigned to a participant number
* There are development packages for your number already present in the system
* You can work within your respective development packages and you are strongly encouraged to create sub-packages for each feature you choose to try out

## Resources
* The [CodeJam repository](https://github.tools.sap/ABAP-for-HANA-Programming-Model/), including the other guides in the [Wiki](https://github.tools.sap/ABAP-for-HANA-Programming-Model/CodeJam-2602/)
* [Reference Scenario on GitHub](https://github.com/SAP-samples/abap-platform-refscen-flight/tree/ABAP-platform-cloud) / in the System: /DMO/FLIGHT
* [Documentation for the ABAP RESTful Application Programming Model](https://help.sap.com/docs/abap-cloud/abap-rap/abap-restful-application-programming-model?ai=true&locale=en-US&version=LATEST) on the SAP Help Portal
* [ABAP Cheat Sheets](https://github.com/SAP-samples/abap-cheat-sheets)
* Latest ADT version can be found [here](https://tools.hana.ondemand.com/#abap), or with installation tutorial [here](https://developers.sap.com/tutorials/abap-install-adt.html)
* The RAP Experts present at the event, get in touch!

***

## Development Guide
### Prerequisites
 1. Make sure to have an up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT) with the Joule Installed. If you do not have Joule, please check this: [guide](https://help.sap.com/docs/abap-cloud/abap-development-tools-user-guide/joule-for-developers-abap-ai-capabilities) 
 2. Make sure that you correctly followed the section _Technical Setup for the Event_, i.e know your participant number so that you can identify your development package in the ABAP System 
 
The goal is to: 

* get familiar with docs 
* use it continuously as a helping tool when you need references to documentation 

## 1. Get familiar with DocChat as an additional ABAP AI capability

For general information about the documentation chat, see [Documentation Chat](https://help.sap.com/docs/abap-cloud/abap-development-tools-user-guide/docchat?locale=en-US&state=PRODUCTION&version=sap_cross_product_abap). 

## 2. Learn how to use DocChat

To start using DocChat, follow the guide in [Using the Documentation Chat](https://help.sap.com/docs/abap-cloud/abap-development-tools-user-guide/using-documentation-chat?locale=en-US&state=PRODUCTION&version=sap_cross_product_abap). 

## 3. Be creative 

DocChat should be your helping hand, so feel free to test exploratively, give various prompts and be creative! 

***

## Feature Enhancement Ideas
## Feedback
* Feedback concerning the Features showcased in this CodeJam can be addressed via [GitHub issues](https://github.tools.sap/ABAP-for-HANA-Programming-Model/CodeJam-2602/issues) in this repository
* Feel free to approach the experts and event facilitators present at any time if you see the need for an in-depth discussion
* You will also be asked kindly to participate in a small survey when the event is concluded to give feedback regarding the CodeJam itself