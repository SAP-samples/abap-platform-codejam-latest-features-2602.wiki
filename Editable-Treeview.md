## Feature Overview
An editable Treeview in a SAP Fiori application bound to a RAP-based OData V4 service displays hierarchical data in a tree table layout instead of a flat table structure. This allows users to view and maintain hierarchical relationships.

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

### Further Reading

- [Concept documentation for Editable Treeview](https://help.sap.com/docs/abap-cloud/abap-rap/treeviews?locale=en-US) on the SAP Help Portal in the _Learn_ section. 

### Availability
This feature is available for the following products: 
- SAP BTP, ABAP environment as of **2502**
- SAP S/4HANA Cloud as of **2502**
- SAP S/4HANA and SAP S/4HANA Cloud, private edition as of **2025**



***

## Development Guide
### Prerequisites
### Option 1: Create your BO with hierarchical relationships manually
Follow the guide for [Developing Apps with Hierarchical Data Structure with Draft Capabilities](https://help.sap.com/docs/abap-cloud/abap-rap/editable-treeviews-development-process-in-overview?locale=en-US) provided in the _Develop_ section of the [RAP documentation](https://help.sap.com/docs/abap-cloud/abap-rap/abap-restful-application-programming-model?ai=true&locale=en-US&version=LATEST) on the SAP Help Portal to create a business object with hierarchical data structures step-by-step. 

### Option 2: Add hierarchical data structures to an exisiting draft-enabled UI service
Kick-start your development by generating a draft-enabled UI service and then add hierarchical relationships and editable treeview capabilities to your business object. 

#### 1. Generate a Draft-Enabled OData V4 UI Service
Generate your UI Service using the [OData UI Service from Scratch Wizard](https://help.sap.com/docs/abap-cloud/abap-rap/odata-ui-service-from-scratch?ai=true&locale=en-US&version=LATEST). Detailed information on how to use the wizard can be found on the SAP Help Portal [here](https://help.sap.com/docs/abap-cloud/abap-rap/using-odata-ui-service-from-scratch-wizard?ai=true&locale=en-US&version=LATEST).

The goal is to...

* generate a draft-enabled RAP BO,
* and expose it as an OData V4 UI Service.

The entities and data fields you want to use for your application are entirely up to you, but to experience the Editable Treeview feature, it would make sense to have some editable data fields and data fields that allow a data model with a parent-child relationship. In addition, you will need a composition hierarchy that allows a directory  modeling in your CDS data model.
For example, you can create an _Agency_ entity and an _Employee_ child entity with a field manager (for parent-child relation) and some other fields like first name, last name and salary. For more information about the architecture of an editable treeview scenario, see [Architecture Overview](https://help.sap.com/docs/abap-cloud/abap-rap/treeviews-architecture-overview?locale=en-US#loiob652cefda7b9476f8901e1785cf0dc98__section_mbb_2nb_tdc).

Your prompt could look like this, where `XX` are your initials and `###` your assigned participant number:
> Create a transactional application for managing an agency and its employees. Create a root entity for agency with the fields agencyID and agency name. Create an employee child entity with the fields employeeID , name, agencyID, managerUUID, manager ID, and sibling order number. Use meaningful names for all fields. Create all repository object names with prefix XX and the suffix ###.

For more information about the data model used in the example scenario, see Creating the [Database Table](https://help.sap.com/docs/abap-cloud/abap-rap/creating-database-tables?locale=en-US).

> [!CAUTION]
> The wizard can generate a standard scenario with two BOs, but it's not specifically designed for implementing treeviews. Therefore, you must edit the following **before** you start with the actual implementation of the treeview: In the employee (child) database tables and the corresponding CDS view entities, **make the ParentUUID a key field**.

After generating your BO, you should try to launch the Fiori Elements App Preview from the Service Binding artifact to verify, that the UI Service works as expected end-to-end.

 

### 2. Add hierarchical structure and behavior to your business object
Follow the guide for [Developing Transactional Apps with Editable Treeview](https://help.sap.com/docs/abap-cloud/abap-rap/editable-treeviews-development-process-in-overview?locale=en-US) provided in the Develop section of the [RAP documentation](https://help.sap.com/docs/abap-cloud/abap-rap/editable-treeviews-with-draft-capabilities?locale=en-US) on the SAP Help Portal to add editable treeview capabilities to your model.

The concrete steps are: 
1. Add hierarchical associations to the base view entities, as described in [Creating the View Entity for the Directory as Composition Child](https://help.sap.com/docs/abap-cloud/abap-rap/creating-view-entity-for-directory-as-composition-child?locale=en-US). 
The generator has already set the compositional relationship by the compositional associations between root and child entity. 

> The documentation also mentions "interface views" (I-level). These are optional and have not been generated by the wizard. No need to create them, you won't need them here.

2. Create a CDS hierarchy, as described in [Defining the Structure of the Hierarchy](https://help.sap.com/docs/abap-cloud/abap-rap/creating-hierarchy-view-to-define-structure-of-hierarchy?locale=en-US).

3. Define the hierarchical behavior in the behavior definition and implement the treeview copy action. Follow the steps described in [Defining the Behavior for the Hierarchy](https://help.sap.com/docs/abap-cloud/abap-rap/adding-behavior-definition-to-hierarchy?locale=en-US) and [Implementing the Copy Action for the Hierarchy](https://help.sap.com/docs/abap-cloud/abap-rap/implementing-copy-action?locale=en-US).

4. Add associations and annotations in the projection CDS view entities and the projection behavior definition. Also edit the metadata extension. The relevant annotation and associations are described in [Creating the Projection Layer and the Metadata Extension](https://help.sap.com/docs/abap-cloud/abap-rap/creating-consumption-view-and-business-services?locale=en-US). 

Once again, launch the Fiori Elements App Preview from the Service Binding artefact of your now modified BO to verify that the UI service works end-to-end as expected and experience the editable treeview in action.


### Reference Scenario
If you get stuck or need a reference point, you may always refer to this >>Reference Scenario<< (insert link) already present in the ABAP System, showcasing the Editable Treeview feature.
***

## Feature Enhancement Ideas
## Feedback
- We appreciate your feedback. See [Tell Us what You Think](./../../blob/main/README.md#tell-us-what-you-think).