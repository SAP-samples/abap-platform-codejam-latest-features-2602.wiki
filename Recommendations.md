## Feature Overview

This feature introduces **AI-driven enhancements to the RAP framework**, enabling users of a Fiori application **to benefit from intelligent recommendations when interacting with draft instances** of business objects, much like the seamless AI assistance experienced in modern digital platforms. Through the integration of the ABAP AI SDK, **AI capabilities** are **embedded directly into the application**, **enriching the traditional value help functionality with context-aware suggestions.**

### Further reading

- [RAP Recommendations](https://help.sap.com/docs/abap-cloud/abap-rap/recommendations?locale=en-US&state=DRAFT) on the SAP Help Portal in the _Learn_ section
- [Adding RAP Recommendations](https://help.sap.com/docs/abap-cloud/abap-rap/defining-and-implementing-rap-recommendations?locale=en-US&state=DRAFT) on the SAP Help Portal in the _Developing_ section

### Availability

This feature is available for the following products:

- SAP BTP, ABAP environment as of **2602**
- SAP S/4HANA Cloud as of **2602**
- SAP S/4HANA and SAP S/4HANA Cloud, private edition expected with **2027**

---
## Development Guide

This guide provides links to official documentation on the SAP Help Portal, that contains the steps required to...
1. Create a RAP BO that is exposed as a OData V4 UI Service with a generator
2. Add Recommendations for the exposed BO

### Prerequisites

>[!Note]
> Please be informed that the system has been transitioned from AI5 to **AI2** to demonstrate the AI connection.

- Access to the [AI2 ABAP System](https://942665f4-0b3e-4a8b-b0dd-4440c9189d73.abap-web.eu10.hana.ondemand.com/) in a SAP BTP ABAP environment
- Know your participant number, so you can identify your development package in the ABAP System
- Make sure to have an up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT)

### 1. Generate a Draft-Enabled OData V4 UI Service

Generate your UI Service using the [OData UI Service from Scratch Wizard](https://help.sap.com/docs/abap-cloud/abap-rap/odata-ui-service-from-scratch?ai=true&locale=en-US&version=LATEST). Detailed information on how to use the wizard can be found on the SAP Help Portal [here](https://help.sap.com/docs/abap-cloud/abap-rap/using-odata-ui-service-from-scratch-wizard?ai=true&locale=en-US&version=LATEST).

The goal is to...
- generate a draft-enabled RAP BO,
- and expose it as an OData V4 UI Service.

The entities and data fields you want to use for your application are entirely up to you, but to experience the Recommendation feature, it would make sense to have one field as a input field (e.g. `Description`) for the AI to process and an output field (e.g. `Destination`) where you can add a value help to.

Your prompt could look like this, where `XX` are your initials and `###` your assigned participant number:
> Create a transactional application for a travel agency. Create a root entity for travels. Add some fields like description, destination and accommodation with meaningful names. Create all repository objects with the prefix 'XX_' and the suffix '###'.

After generating your BO, you should try to launch the Fiori Elements App Preview from the Service Binding artifact to verify, that the UI Service works as expected end-to-end.

>[!Note]
> If you are not very familiar with draft altogether, this would be a good opportunity to check the behavior of your application before adding Recommendations.

### 2. Add Recommendations to your BO

Follow the guide for [Adding RAP Recommendations](https://help.sap.com/docs/abap-cloud/abap-rap/defining-and-implementing-rap-recommendations?locale=en-US&state=DRAFT) provided in the _Develop_ section of the [RAP documentation](https://help.sap.com/docs/abap-cloud/abap-rap/abap-restful-application-programming-model?ai=true&locale=en-US&version=LATEST) on the SAP Help Portal to add Recommendations to your BO.

#### 2.1 Addition to Chapter - Adding Value Help

To add a value help definition for the "Destination" and "Accommodation" fields, please consult the chapter [Adding Value Help](https://help.sap.com/docs/abap-cloud/abap-rap/providing-value-help?locale=en-US). The annotation for both fields can be defined as follows:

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

#### 2.2 Addition to Chapter - Example: Implementing Generative AI Features for RAP Recommendations

We have provided an intelligent scenario for your use. In Chapter [Example: Implementing Generative AI Features for RAP Recommendations](https://help.sap.com/docs/abap-cloud/abap-rap/example-implementing-generative-ai-features-for-rap-recommendations?state=DRAFT), you will find detailed instructions on establishing a connection to your intelligent scenario. Please replace the placeholder `MyIntelligentScen` with the scenario identifier `ZINTS_RAP120`.

#### 2.3 Take a Look at the Results

Once again, launch the Fiori Elements App Preview from the Service Binding artifact of your now modified BO to verify that the UI service works end-to-end as expected and experience the Recommendations feature in action.

### Reference Scenario

If you get stuck or need a reference point, you may always refer to this [simple Reference Scenario](https://942665f4-0b3e-4a8b-b0dd-4440c9189d73.abap-web.eu10.hana.ondemand.com:443/sap/bc/adt/packages/%2fdmo%2fflght_99_rec?version=active&sap-client=100) in the package `/DMO/FLIGHT_REC`, showcasing the Recommendations feature.

---

## Feature Enhancement Ideas

- Combine Recommendations with other features showcased in this CodeJam, for example, add Collaborative Draft to your BO
- Enhance your Business Object by incorporating additional nodes, and add recommendations to each of these nodes
- ...

## Feedback

- We appreciate your feedback. See [Tell Us what You Think](./../../blob/main/README.md#tell-us-what-you-think).