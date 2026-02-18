## Feature Overview
An editable Treeview in a SAP Fiori application bound to a RAP-based OData V4 service displays hierarchical data in a tree table layout instead of a flat table structure. This allows users to view and maintain hierarchical relationships.

The editable Treeview enables users to:
* Expand and collapse hierarchical nodes
* Create new nodes within the hierarchy
* Copy a hierarchy node
* Modify existing nodes
* Delete nodes
* Reassign nodes to a different parent using drag-and-drop
* Change the position of nodes within the same hierarchy level

![image](images/tree_001_overview.png)

Common business scenarios for this functionality are:
* Organizational structures (e.g. organizational hierarchy: Manager → Employee)
* Product structures (e.g. product hierarchy: Product → Module → Component)

This guide assists you in developing a hierarchy-based CDS model and and treeview-specific behavior. 

>#### :bulb:  Development Effort: **L**  :bulb:

### Further Reading

- [Concept documentation for Editable Treeview](https://help.sap.com/docs/abap-cloud/abap-rap/treeviews?locale=en-US) on the SAP Help Portal in the _Learn_ section. 

### Availability
This feature is available for the following products: 
- SAP BTP, ABAP environment as of **2502**
- SAP S/4HANA Cloud as of **2502**
- SAP S/4HANA and SAP S/4HANA Cloud, private edition as of **2025**

### Reference Scenario
If you get stuck or need a reference point, you may always refer to this `/DMO/FLIGHT_HIERARCHY_DRAFT` already present in the ABAP System, showcasing the Editable Treeview feature.

***

## Development Guide 

This guide provides links to official documentation on the SAP Help Portal, that contains the steps required to establish hierarchical relationships in the data model and enhance the standard behavior of a RAP BO with treeview features. 
### Prerequisites
- Access to the [AI5 ABAP System](https://811b8f03-fcbb-4aef-84ea-be223d95c35d.abap-web.eu10.hana.ondemand.com/ui#Shell-home) in a SAP BTP ABAP environment
- Know your participant number, so you can identify your development package in the ABAP System
- Make sure to have an up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT)

### Create your BO with Hierarchical Relationships

The Editable Treeview feature requires specific hierarchical data modeling. That is why, for this feature you are not going to use the `OData UI Service from Scratch` generator. Instead, you will create your BO manually to adopt it directly to the hierarchical set-up. 

Before you switch to the step-by-step guide in the documentation, please consider the following points that are not described in full detail in the documentation: 

>[!Caution]
> When you reach the step [Creating the Projection Layer and Metadata Extension](https://help.sap.com/docs/abap-cloud/abap-rap/creating-consumption-view-and-business-services) before _Add projection in the behavior definition /DMO/C_AgencyTP_HD_ , please ensure to have the CDS Projection of your Agency. You can refer to the reference scenario artefact, namely /DMO/C_AGENCYTP_HD for your reference. After a successful activation of both CDS Projections (/DMO/C_AgencyTP_HD and /DMO/C_EmployeeTP_HD), you can continue with the step of _Add projection in the behavior definition /DMO/C_AgencyTP_HD_. 
> The reference scenario includes two behavior feature that require high implementation effort in the behavior pool: 
* The reference scenario defines `early internal numbering` and uses a complex determination logic for drawing key values. 
- high implementation effort for 
   - early numbering exit (see ZVM_BP_R_AGENCYTP_HD or external unmanaged agencyID/employeeID given by user)
   - copy action (complicated due to recursive, copy action optional) 
   - You can use value helps views from /DMO/Package in projection layer(if you want to use value helps)

> [!IMPORTANT]  
> For organization purposes, please use the pre-generated feature-specific package for Collaborative Draft in AI5: `ZDEVELOPER_TREEVIEW_###`

>[!Caution]
> Before you start, please consider the following remarks: 
- projection
- high implementation effort for 
   - early numbering exit (see ZVM_BP_R_AGENCYTP_HD or external unmanaged agencyID/employeeID given by user)
   - copy action (complicated due to recursive, copy action optional) 
   - You can use value helps views from /DMO/Package in projection layer(if you want to use value helps)

Follow the guide for [Developing Apps with Hierarchical Data Structure with Draft Capabilities](https://help.sap.com/docs/abap-cloud/abap-rap/editable-treeviews-development-process-in-overview?locale=en-US) provided in the _Develop_ section of the RAP documentation on the SAP Help Portal to create a business object with hierarchical data structures step-by-step. 





***

## Feature Enhancement Ideas
You can also create a RAP Service with the [OData UI Service from Scratch Wizard](https://help.sap.com/docs/abap-cloud/abap-rap/odata-ui-service-from-scratch?ai=true&locale=en-US&version=LATEST) and add hierarchical relationships to the data model and the treeview-specific behavior to the existing UI service. Be aware that the generator always created UUID-field as keys and that this might lead to difficulties setting up the hierarchy. 

## Feedback
- We appreciate your feedback. See [Tell Us what You Think](./../blob/main/README.md#tell-us-what-you-think).