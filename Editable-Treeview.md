## Feature Overview
An editable TreeView in a SAP Fiori application bound to a RAP-based OData V4 service displays hierarchical data in a tree table layout instead of a flat table structure. This allows users to view and maintain hierarchical relationships.

The editable Treeview enables users to:
* Expand and collapse hierarchical nodes
* Create new nodes within the hierarchy
* Modify existing nodes
* Delete nodes
* Reassign nodes to a different parent using drag-and-drop
* Change the position of nodes within the same hierarchy level

Common business scenarios for this functionality are:
* Organizational structures (e.g. organizational hierarchy: Manager → Employee)
* Product structures (e.g. product hierarchy: Product → Module → Component)

This guide assists you in developing a hierarchy-based CDS model on an OData UI Service, which you are going to create using the _OData UI Service Generator from Scratch_.

## Technical Setup for the Event
* A dedicated ABAP System ([Link to the Fiori Launchpad](https://811b8f03-fcbb-4aef-84ea-be223d95c35d.abap-web.eu10.hana.ondemand.com/ui#Shell-home)) in an SAP BTP ABAP environment is prepared for this event: [Follow this link to create your ABAP Cloud Project in ADT](https://adt.only.sap/bridge.html#adt://AI5?sap-adt-project-type=abap-http&sap-adt-project-instance-url=https://811b8f03-fcbb-4aef-84ea-be223d95c35d.abap.eu10.hana.ondemand.com)
* You have been assigned to a participant number
* There are development packages for your number already present in the system
* You can work within your respective development packages and you are strongly encouraged to create sub-packages for each feature you choose to try out

## Resources
* The [CodeJam repository](https://github.tools.sap/ABAP-for-HANA-Programming-Model/), including the other guides in the [Wiki](https://github.tools.sap/ABAP-for-HANA-Programming-Model/CodeJam-2602/)
* [Reference Scenario on GitHub](https://github.com/SAP-samples/abap-platform-refscen-flight/tree/ABAP-platform-cloud) / in the System: /DMO/FLIGHT
* [Documentation for the ABAP RESTful Application Programming Model](https://help.sap.com/docs/abap-cloud/abap-rap/abap-restful-application-programming-model?ai=true&locale=en-US&version=LATEST) on the SAP Help Portal
* [ABAP Cheat Sheets](https://github.com/SAP-samples/abap-cheat-sheets)
* Latest ADT version: [found here](https://tools.hana.ondemand.com/#abap), or with installation tutorial [here](https://developers.sap.com/tutorials/abap-install-adt.html)
* The RAP Experts present at the event, get in touch!

***

## Development Guide
### Prerequisites
### 1. Generate a Draft-Enabled OData V4 UI Service
Generate your UI Service using the [OData UI Service from Scratch Wizard](https://help.sap.com/docs/abap-cloud/abap-rap/odata-ui-service-from-scratch?ai=true&locale=en-US&version=LATEST). Detailed information on how to use the wizard can be found on the SAP Help Portal [here](https://help.sap.com/docs/abap-cloud/abap-rap/using-odata-ui-service-from-scratch-wizard?ai=true&locale=en-US&version=LATEST).

The goal is to...

* generate a draft-enabled RAP BO,
* and expose it as an OData V4 UI Service.

The entities and data fields you want to use for your application are entirely up to you, but to experience the Editable Treeview feature, it would make sense to have some editable data fields and a data model with a parent-child relationship.
For example, Employee with a field manager (for parent-child relation) and some other fields like first name, last name and salary. 

After generating your BO, you should try to launch the Fiori Elements App Preview from the Service Binding artifact to verify, that the UI Service works as expected end-to-end.

### 2. Add hierarchical structure to your model
Follow the guide for [Developing Transactional Apps with Editable Treeview](https://help.sap.com/docs/abap-cloud/abap-rap/editable-treeviews-development-process-in-overview?locale=en-US) provided in the Develop section of the [RAP documentation](https://help.sap.com/docs/abap-cloud/abap-rap/editable-treeviews-with-draft-capabilities?locale=en-US) on the SAP Help Portal to add editable treeview capabilities to your model.

Once again, launch the Fiori Elements App Preview from the Service Binding artefact of your now modified BO to verify that the UI service works end-to-end as expected and experience the editable treeview in action.


### Reference Scenario
If you get stuck or need a reference point, you may always refer to this >>Reference Scenario<< (insert link) already present in the ABAP System, showcasing the Editable Treeview feature.
***

## Feature Enhancement Ideas
## Feedback
* Feedback concerning the Features showcased in this CodeJam can be addressed via [GitHub issues](https://github.tools.sap/ABAP-for-HANA-Programming-Model/CodeJam-2602/issues) in this repository
* Feel free to approach the experts and event facilitators present at any time if you see the need for an in-depth discussion
* You will also be asked kindly to participate in a small survey when the event is concluded to give feedback regarding the CodeJam itself