## Feature Overview

This feature introduces **AI-driven enhancements to the RAP framework**, enabling users of a Fiori application **to benefit from intelligent recommendations when interacting with draft instances** of business objects. Through the integration of the ABAP AI SDK, **AI capabilities** are **embedded directly into the application**, **enriching the traditional value help functionality with context-aware suggestions**.

### Availability

This feature is available for the following products:

- SAP BTP, ABAP environment as of **2602**
- SAP S/4HANA Cloud as of **2602**
- SAP S/4HANA and SAP S/4HANA Cloud, private edition expected with **2027**

---

## Development Guide

In this guide, you'll learn how to:
1. Create a RAP Business Object (BO) exposed as an OData V4 UI Service.
2. Add AI-driven Recommendations to the exposed BO.

### Prerequisites

>[!Note]
> The system has been transitioned from AI5 to **AI2** to demonstrate the AI connection.

Ensure you have:
- Access to the [AI2 ABAP System](https://942665f4-0b3e-4a8b-b0dd-4440c9189d73.abap-web.eu10.hana.ondemand.com/) in a SAP BTP ABAP environment.
- Your participant number for identifying your development package in the ABAP System.
- An up-to-date version of _ABAP Development Tools in Eclipse_ (ADT).

### 1. Generate a Draft-Enabled OData V4 UI Service

Start by generating your UI Service using the OData UI Service wizard. The goal here is to:
- Create a draft-enabled RAP BO.
- Expose it as an OData V4 UI Service.

Imagine you are creating an application for a travel agency. Your root entity could be `travels`. You might add fields like `description`, `destination`, and `accommodation`. Use meaningful names and ensure all repository objects are prefixed with 'XX_' (your initials) and suffixed with '###' (your participant number).

After generating your BO, launch the Fiori Elements App Preview from the Service Binding artifact to verify the end-to-end functionality of your UI Service.

>[!Note]
> If you're not familiar with draft functionality, this is a good opportunity to check the behavior before you add Recommendations.

For detailed steps on generating the UI Service, refer to the documentation: [OData UI Service from Scratch Wizard](https://help.sap.com/docs/abap-cloud/abap-rap/odata-ui-service-from-scratch?ai=true&locale=en-US&version=LATEST).

### 2. Add Recommendations to your BO

Integrate AI-driven recommendations into your BO.

#### 2.1 Value Help Definition

Add a value help definition to "Destination" and "Accommodation" fields. The annotations can be:

**Field `Destination`**

```
@Consumption.valueHelpDefinition: [{ entity: { name: '/dmo/c_dst_rc_h_99',
                                               element: 'CountryName'
                                             }
                                  }]
```


**Field `Accommodation`**

```
@Consumption.valueHelpDefinition: [{ entity: { name: '/dmo/c_cc_rc_h_99',
                                               element: 'AccName'
                                             }
                                  }]
```


For more details, refer to the guide on Adding Value Help: [Adding Value Help](https://help.sap.com/docs/abap-cloud/abap-rap/providing-value-help?locale=en-US).

#### 2.2 Implement Generative AI Features

Use an intelligent scenario where the placeholder `MyIntelligentScen` is replaced with the identifier `ZINTS_RAP120`.

Detailed steps can be found in: [Example: Implementing Generative AI Features for RAP Recommendations](https://help.sap.com/docs/abap-cloud/abap-rap/example-implementing-generative-ai-features-for-rap-recommendations?state=DRAFT).

#### 2.3 Verify Results

Launch the Fiori Elements App Preview from the Service Binding artifact of your modified BO to ensure the end-to-end functionality and experience the Recommendations feature.

For adding Recommendations, follow the guidelines: [Adding RAP Recommendations](https://help.sap.com/docs/abap-cloud/abap-rap/defining-and-implementing-rap-recommendations?locale=en-US&state=DRAFT).

### Reference Scenario

If you need a reference or get stuck, use this example showcasing the Recommendations feature: [Reference Scenario](https://942665f4-0b3e-4a8b-b0dd-4440c9189d73.abap-web.eu10.hana.ondemand.com:443/sap/bc/adt/packages/%2fdmo%2fflght_99_rec?version=active&sap-client=100) in the package `/DMO/FLIGHT_REC`.

### Further Reading

- Learn more about RAP Recommendations: [RAP Recommendations](https://help.sap.com/docs/abap-cloud/abap-rap/recommendations?locale=en-US&state=DRAFT)
- Detailed steps for Adding RAP Recommendations: [Adding RAP Recommendations](https://help.sap.com/docs/abap-cloud/abap-rap/defining-and-implementing-rap-recommendations?locale=en-US&state=DRAFT)

---

## Feature Enhancement Ideas

- Combine Recommendations with Collaborative Draft functionality in your BO.
- Enhance your BO by incorporating additional nodes and adding recommendations to each node.
- ...

## Feedback

- We appreciate your feedback. See [Tell Us what You Think](./../blob/main/README.md#tell-us-what-you-think).