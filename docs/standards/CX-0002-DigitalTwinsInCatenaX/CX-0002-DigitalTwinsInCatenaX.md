---
tags:
  - CAT/Enablement Service Provider
  - CAT/Digital Twin Registry aaS
  - CAT/Digital Twin Registry
  - CAT/Semantic
  - CAT/Digital Twin
---

# CX-0002 Digital Twins in Catena-X v2.4.0

## ABSTRACT

The Catena-X network is about accessing/sharing/providing/using data, formulated in the different use cases. This standardization scenario is about how the data, and the data models look like and how the modelling has to be done, so that data between ecosystem partners can be shared, lossless and in a machine-readable way. This document focuses on Digital Twins and their application and administration within Catena-X.

The purpose of this standard is to provide concepts and specifications in order to allow proper data provisioning with Digital Twins in Catena-X.

## FOR WHOM IS THE STANDARD DESIGNED

This standard is designed as an implementable specification and thus
is relevant for all technical roles concerned with APIs and Data Exchange
in the Catena-X network

## 1 INTRODUCTION

### 1.1 AUDIENCE & SCOPE

This standard is relevant for

- data provider / consumer
- solution provider

The standard is applicable in the following cases for the
following roles:

- all data providers who need to provide information via Digital Twins
- all data consumers and business application provider who need access
  to data provided via Digital Twins
- solution providers of a Digital Twin Registry
- onboarding service providers who need to offer core service of a
  Digital Twin Registry to their customers
- enabling service providers who need access to data provided via Digital Twins
- consulting service providers who need to explain how Digital Twins are implemented and/or used

### 1.2 CONTEXT AND ARCHITECTURE FIT

> *This section is non-normative*

Catena-X creates a decentral, uniform, and consistent solution for data sharing
in automotive industry. In this context, the
exchange of data is an essential requirement for the
success of this network. For this purpose, Catena-X provides various
methods, tools, and standards to ensure semantic interoperability.
Digital Twins have established themselves here as a central element for
structuring and accessing data. With the help of defined semantics, both
data provisioning and app development are simplified and encouraged.

#### 1.2.1 Digital Twins in Catena-X

The term Digital Twin (DT) describes a digital representation of an asset sufficient
to meet the requirements of a set of use cases.

Any asset - it can be an actual physical asset like an engine hood
but also something virtual like a web service - has a digital
representation with consistent semantics. Hence, Digital Twins adhere to
the following characteristics:

- The DT has at least one Catena-X-wide unique identifier (ID).
- An asset can have more than one DT. However, each DTR may only contain a single DT for each asset.
- DTs organize a set of Aspects. A DT's set of aspects can be extended over lifetime.
- An Aspect of a DT includes both structural and behavioral data and models, including operations and simulation models.
- The semantics of an Aspect can be described via semantic models.
- A single Aspect can be connected to different heterogeneous data sources, including behavioral models.
- The DT can represent type assets (*e.g.*, virtual prototype of a car) and instance assets (*e.g.*, real car).
- A DT can cover the whole asset lifecycle including, *e.g.*, the planning, production, sales, use, and decommissioning phases. However, in practice there may be more than one twin with different IDs representing different lifecycle phases, *e.g.*, one twin for types and multiple twins for instances.
- The DT represents current available information about an asset, synchronized at a specified frequency and fidelity, which can be leveraged for simulation and business process integration.
- In the context of Catena-X Digital Twins are exposed to the Catena-X Dataspace according to the Dataspace Protocol (DSP).

#### 1.2.2 Digital Twin Registry

A Digital Twin Registry (DTR) is an operated solution which lists Digital Twins and their respective Aspects. Each Digital Twin represents a single asset. Some basic information about the asset being represented is part of each entry in a DTR.

For each asset, several data sets in form of Aspects can be provided. These Aspects are referenced in each Digital Twin together with information about access to the Aspect endpoints.

Moreover, a DTR also offers basic discovery functionality to find Digital Twin(s) representing an asset under consideration.

In general, every data provider in the dataspace must decide how and where to operate a DTR.

The data provider needs to register all their Digital Twins including its respective Aspects to its DTR service in order to reveal its \"offer\" of sharing respective data sets.

The data offered by a Digital Twin via Aspects should be semantically described by a semantic Aspect Model conformant to CX-0003.

#### 1.2.3 Asset Administration Shell

The Asset Administration Shell (AAS) is a key concept of Industry 4.0
(or "Industrie 4.0" in German), maintained by the [Industrial Digital Twin
Association](https://industrialdigitaltwin.org) (IDTA), and is used to describe an asset
electronically in a standardized manner. The AAS is a standardized way to implement a Digital Twin.
One of the main concepts of the AAS is the concept of Submodels, each of which can characterize the
asset by describing its Aspects for different use cases and data consumers.

The specifications of the AAS offers a set of standardized API methods and resources to access data of a Digital Twin.

Also, an Asset Administration Shell Registry service and other services in the context of Digital
Twins are standardized.

In Catena-X the semantics of a Submodel is described via an Aspect Model conformant to standard CX-0003,
preferrable by using standardized properties conformant to standard CX-0044.

The following figure gives a high-level overview how the concepts relevant for this standard relate
with each other and concepts from neighboring domains.
![Terminology](./assets/CX-0002-picture2.png "Non-normative overview of relations between terms relevant
in CX - 0002")

In general, the AAS has proven to be suitable for the following missions:

- representing data exchanged in a standardized way between two parties (API payload)
- Providing uniform access to data exchanged between two parties (API operations)
- Data discovery for the asset under consideration for exchange between two parties in a standardized way (Digital Twin Registry)

The Asset Administration Shell specifications are open source and can be found in the [Content Hub of the IDTA](https://industrialdigitaltwin.org/en/content-hub) and on GitHub:
[https://github.com/admin-shell-io/](https://github.com/admin-shell-io), repositories starting with "aas-specs". The html documentation can be found here: https://industrialdigitaltwin.io/aas-specifications/index/home/index.html.

#### 1.2.4 Architecture Overview

The Digital Twin Registry (DTR) component is a decentral component in the Catena-X dataspace.
Typically, each data provider offers its own DTR, either using an enablement service provider that also operates the DTR for the data provider or operating it themselves.

The DTR does not only contain pure registration functionality but also basic
discovery functionality based on asset identifiers.
The corresponding APIs for this kind of discovery are specified in this document.

A DTR is accessed via a dataspace connector conformant to standard CX-0018.
Business solutions first need to find the relevant connectors and thus negotiate with them for the relevant DTR.
Besides discovery of registered participant agents in the dataspace (see standard CX-0018, section 2.6), additional discovery services (see standard CX-0053) are provided to reduce the number of dataspace connectors that need to be accessed by the business application.

![TwinArch](./assets/CX-0002-picture1.jpg "Pattern for decentralized Digital Twin Registry")

### 1.3 CONFORMANCE

> *This section is non-normative*

As well as sections marked as non-normative, all authoring guidelines,
diagrams, examples, and notes in this specification are non-normative.
Everything else in this specification is normative.

The keywords MAY, MUST, MUST NOT, OPTIONAL, RECOMMENDED, REQUIRED,
SHOULD and SHOULD NOT in this document are to be interpreted as described in \[[BCP
14](https://datatracker.ietf.org/doc/html/bcp14)], \[[RFC2119](https://www.w3.org/TR/did-core/#bib-rfc2119)\],
\[[RFC8174](https://www.w3.org/TR/did-core/#bib-rfc8174)\] when, and
only when, they appear in all capitals, as shown here.

### 1.5 Examples

Examples can be found in
[the Tractus-X DTR's documentation](https://github.com/eclipse-tractusx/sldt-digital-twin-registry/tree/main/docs) and the [Digital Twin Kit](https://eclipse-tractusx.github.io/docs-kits/next/category/digital-twin-kit/)

### 1.6 Terminology

> *This section is non-normative*

#### Aspect

> a domain-specific view on information and functionality associated with
a specific [*Digital Twin*](#digital-twin) with a reference to a concrete [*Aspect Model*](#aspect-model).

Note 1 to entry: An Aspect is a software service to retrieve the actual
runtime data of a Digital Twin (current or aggregated) from a data
source or to trigger operations. Thus, an Aspect is built with an
implementation that ensures that the exchanged data is compliant to the
specification of the referenced Aspect Model via a defined
interface.

Note 2 to entry: Aspects are registered (incl. their "API endpoint"
information) within the Digital Twin to which they belong in the
Digital Twin Registry.

Note 3 to entry: an Aspect corresponds to a [*Submodel*](#submodel) in the [*Asset Administration Shell*](#asset-administration-shell)

*\[SOURCE: [Eclipse Semantic Modeling Framework (ESMF)](https://projects.eclipse.org/projects/dt.esmf), editorial changes and notes
added\]*

#### Aspect Model

> a formal, machine-readable semantic description (expressed with
RDF/turtle) of data accessible from an [*Aspect*](#aspect).

Note 1 to entry: An Aspect Model must adhere to the Semantic Aspect Meta
Model (SAMM), *i.e.*, it utilizes elements and relations defined in the
SAMM and is compliant with the validity rules
defined by the SAMM.

Note 2 to entry: Aspect Models are logical data models which can be used
to detail a conceptual model in order to describe the semantics of
runtime data related to a concept. Further, elements of an Aspect Model
can/should refer to terms of a standardized Business Glossary (if
existing).

Note 3 to entry: An Aspect Model may describe the semantics of a [*Submodel*](#submodel).

\[SOURCE: [Eclipse Semantic Modeling Framework (ESMF)](https://projects.eclipse.org/projects/dt.esmf), editorial changes and notes added\]

#### Asset Administration Shell

> standardized [*digital representation*](#digital-representation) of an asset

Note 1 to entry: Asset Administration Shell and Administration Shell are
used synonymously.

\[SOURCE: IEC 63278-1:2023, note added\]

#### Digital Twin

> [*digital representation*](#digital-representation), sufficient to meet the requirements of a set of
use cases

Note 1 to entry: in this context, the entity in the definition of
digital representation is typically an asset.

*\[SOURCE: IIC Vocabulary IIC:IIVOC:V2.3:20201025, adapted (an asset,
process, or system was changed to an asset)\]*

#### Digital Representation

> information and services representing an entity from a given viewpoint

EXAMPLE 1: examples of information are properties (*e.g.*, maximum
temperature), actual parameters (*e.g.*, actual velocity), events (*e.g.*,
notification of status change), schematics (electrical), and
visualization information (2D and 3D drawings).

EXAMPLE 2: examples of services are providing the history of the
configuration data, providing the actual velocity, and providing a
simulation.

EXAMPLE 3: examples of viewpoints are mechanical, electrical, or
commercial characteristics.

\[SOURCE: IEC 63278-1:2023, editorial changes\]

#### Submodel

> representation of an aspect of an asset

\[SOURCE: IEC 63278-1:2023\]

#### SubmodelElement

> element of a [*Submodel*](#submodel)

\[SOURCE: IEC 63278-1:2023\]

## 2. Digital Twin Registry API for Solution Providers \[NORMATIVE\]

### 2.1 API Specification

#### 2.1.1 Standards and Profiles

The specification
[*Specification of the Asset Administration Shell - Part 2: Application Programming Interfaces*](#61-normative-references)
is the basis for the Digital Twin Registry implementation in Catena-X.

The API is offered as OpenAPI file in addition to its formal specification. The corresponding links can be found in the specification.

For relevant profiles of the Service Specifications see chapters on [*API endpoints & resources*](#212-api-endpoints--resources).

#### 2.1.2 API Endpoints & resources

The API MUST be implemented as specified for the profiles:

- [*Asset Administration Shell Registry Service Specification - Read Profile (SSP-005)*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/http-rest-api/service-specifications-and-profiles.html#asset-administration-shell-registry-service-specification-ssp-005) and its bugfix releases

- [*Discovery Service Specification - Read Profile (SSP-002)*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/http-rest-api/service-specifications-and-profiles.html#discovery-service-specification-ssp-002) and its bugfix releases

Additionally, API operations of the AAS not contained in these profiles but required for Digital Product Passport implementations MUST be provided.

The following profiles SHOULD be implemented:

- [*Asset Administration Shell Registry Service Specification - Full Profile (SSP-001)*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/http-rest-api/service-specifications-and-profiles.html#asset-administration-shell-registry-service-specification-ssp-001) and its bugfix releases

The following profiles MAY be implemented:

- [*Asset Administration Shell Registry Service Specification - Query Profile (SSP-004)*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/http-rest-api/service-specifications-and-profiles.html#asset-administration-shell-registry-service-specification-ssp-004) and its bugfix releases

- [*Asset Administration Shell Registry Service Specification - Bulk Profile (SSP-001)*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/http-rest-api/service-specifications-and-profiles.html#asset-administration-shell-registry-service-specification-ssp-003) and its bugfix releases

> Note: [*GetAllAssetAdministrationShellIdsByAssetLink*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces.html#GetAllAssetAdministrationShellIdsByAssetLink) (`GET /lookup/shells`) is deprecated. Additionally, its substitute [*SearchAllAssetAdministrationShellIdsByAssetLink*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces.html#SearchAllAssetAdministrationShellIdsByAssetLink) MUST be provided.

EXAMPLE for Self-Description (**GetSelfDescription**) of a Digital Twin Registry solution:

```json
{
  "profiles": [
    "https://admin-shell.io/aas/API/3/0/DiscoveryServiceSpecification/SSP-001",
    "https://admin-shell.io/aas/API/3/1/DiscoveryServiceSpecification/SSP-002",
    "https://admin-shell.io/aas/API/3/2/DiscoveryServiceSpecification/SSP-002",
    "https://admin-shell.io/aas/API/3/0/AssetAdministrationShellRegistryServiceSpecification/SSP-002",
    "https://admin-shell.io/aas/API/3/0/AssetAdministrationShellRegistryServiceSpecification/SSP-005",
    "https://admin-shell.io/aas/API/3/1/AssetAdministrationShellRegistryServiceSpecification/SSP-005",
    "https://admin-shell.io/aas/API/3/2/AssetAdministrationShellRegistryServiceSpecification/SSP-005"
   ]
}
```

API paths SHOULD be versioned only holding the major version of the AAS specification, for instance `/v3/`.

> Note: The version segment of the API-endpoint will usually be hidden by a Proxy (for example an EDC Data Plane) that
obfuscates the base-URL while allowing restricted client-side navigation along the path-structure defined by the AAS
specification. For instance, a consumer can assume that (when accessing a DTR) adding the path-elements
`/shell-descriptors/{someAasId}` will reliably yield a response containing an AAS-Descriptor.

#### 2.1.3 Available Data Types

The API MUST use JSON as the payload transported via HTTP.

For explanation of data types see [*Specification of the Asset Administration Shell - Part 2:
Application Programming Interfaces*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces-payload.html).

#### 2.1.4 Representation in DSP catalogs

Not applicable, since catalogs are created by data provider not by the DTR's solution provider.

#### 2.1.5 Error Handling

Error response **501 Not Implemented** MUST be used for operations or parameter values
not yet supported.

For other error codes and error handling see [*Specification of the Asset Administration Shell -
Part 2: Application Programming Interfaces*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces-payload.html#_status_code_error_handling_result_messages).

## 3. Digital Twin Registry API for Data Providers \[NORMATIVE\]

### 3.1 API Specification

#### 3.1.1 Standards and Profiles

The specification of the [Asset Administration Shell - Part 2:
Application Programming Interfaces](#61-normative-references) is the basis for the Digital Twin Registry
implementation in Catena-X.

The API is offered as OpenAPI file in addition to its formal specification published on [https://industrialdigitaltwin.org/](https://industrialdigitaltwin.org/).

For relevant profiles of the Service Specifications see chapters on [*API endpoints & resources*](#312-api-endpoints--resources).

#### 3.1.2 API Endpoints & resources

The API MUST be implemented as specified for the profiles:

- [*Asset Administration Shell Registry Service Specification Minimal READ Profile SSP-005*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/http-rest-api/service-specifications-and-profiles.html#asset-administration-shell-registry-service-specification-ssp-005) and its bugfix releases
- [*Discovery Service Specification V3.2 Read Profile SSP-002*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/http-rest-api/service-specifications-and-profiles.html#discovery-service-specification-ssp-002) and its bugfix releases

The following profiles SHOULD be implemented:

- [*Asset Administration Shell Registry Service Specification  Query Profile*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/http-rest-api/service-specifications-and-profiles.html#asset-administration-shell-registry-service-specification-ssp-004) and its bugfix releases

The WRITE operations of the following profile MAY be used to create and delete Digital Twins:

- [*Asset Administration Shell Registry Service Specification  Full Profile SSP-001*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/http-rest-api/service-specifications-and-profiles.html#asset-administration-shell-registry-service-specification-ssp-001) and its bugfix releases

The BULK operations of the following profile MAY be used to create, update and delete Digital Twins:

- [*Asset Administration Shell Registry Service Specification  Bulk Profile SSP-001*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/http-rest-api/service-specifications-and-profiles.html#asset-administration-shell-registry-service-specification-ssp-003)

The same deviations are defined as for Digital Twin solution providers.

API paths SHOULD be versioned only holding the major version of the AAS specification, for instance `/v3/`.

> Note: However, the version segment of the API-endpoint will usually be hidden by a Proxy (for example an EDC Data Plane) that obfuscates the base-URL while allowing restricted client-side navigation along the path-structure defined by the AAS specification. For instance, a data consumer can assume that (when accessing a DTR) adding the path-elements `/shell-descriptors/{{someAasId}}` will reliably yield a response containing an AAS-Descriptor.

Access rules MAY be communicated with data consumers using the access rule modelling language in [*Specification of the Asset Administration Shell -
Part 4: Security*](#61-normative-references).

#### 3.1.3 Available Data Types

The API MUST use JSON as payload transported via HTTP.

For explanation of data types see [Specification of the Asset Administration Shell - Part 2:
Application Programming Interfaces](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces-payload.html).

#### 3.1.4 Representation in DSP catalogs

If a Digital Twin Registry shall be made accessible via a DSP-compliant connector the data provider MUST expose a Dataset in the DSP catalog representing the DTR to be registered with the following properties and restrictions on their values:

- `"dct:type": {"@id":"https://w3id.org/catenax/taxonomy#DigitalTwinRegistry"}`.
The "dct" prefix MUST resolve to "http://purl.org/dc/terms/".
- `"cx-common:version"`.
The "cx-common" prefix MUST resolve to "https://w3id.org/catenax/ontology/common#".
The value MUST indicate the major and minor version of the implemented AAS-specification and must be at least `"3.0"`.
For more details on conventions of the DSP Catalog see CX-0018.

For backward compatibility it MAY be necessary to still provide the deprecated `"asset:prop:type": "data.core.digitalTwinRegistry"` entry.

As the Digital Twin Registry is an Enablement Service that is shared across use-cases, it SHOULD be offered via a set
of policies agnostic to the FrameworkCredentials of a participant.

#### 3.1.5 Error Handling

Error response **501 Not Implemented** MUST be used for operations or parameter values
not yet supported.

For other error codes and error handling see [*Specification of the Asset Administration Shell -
Part 2: Application Programming Interfaces*](#61-normative-references).

## 4. Submodel API for Data Providers \[NORMATIVE\]

### 4.1 API Specification

#### 4.1.1 Standards and Profiles

The [Specification of the Asset Administration Shell - Part 2:
Application Programming Interfaces](#61-normative-references)
is the basis for exchanging data via Digital Twins in Catena-X.

The API is offered as OpenAPI file in addition to its formal specification published on [https://industrialdigitaltwin.org/](https://industrialdigitaltwin.org/).

For relevant profiles of the Service Specifications see chapters on [*API endpoints & resources*](#412-api-endpoints--resources).

API paths SHOULD be versioned only holding the major version of the AAS specification, for instance `/v3/`.

> Note: However, the version segment of the API-endpoint will usually be hidden by a Proxy (for example an EDC Data Plane) that obfuscates the base-URL while allowing restricted client-side navigation along the path-structure defined by the AAS specification. For instance, a data consumer can assume that when accessing data from a single registered Submodel with Endpoint interface "SUBMODEL-3.0" , adding the path-element `$value` will reliably yield a response containing the value-only serialization of a Submodel.

> **Note:** The path-element `$value` mentioned in the note above is added only for Endpoint interface `SUBMODEL-3.x` (at least `SUBMODEL-3.0`, e.g. `SUBMODEL-3.0`, `SUBMODEL-3.1`, `SUBMODEL-3.2`). It does not apply to `SUBMODEL-VALUE-3.x`, whose `href` already addresses the value-only representation.

#### 4.1.2 API Endpoints & resources

A Submodel that provides data MUST be implemented in conformance to the API-definition of [Submodel Service Specification - Value Profile  (SSP-003)](https://app.swaggerhub.com/apis/Plattform_i40/SubmodelServiceSpecification/V3.2.0_SSP-003) of the [Submodel Service Specification](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/http-rest-api/service-specifications-and-profiles.html#submodel-service-specification) and its bugfix releases.

---

> Note: The logical operation [*GetSubmodel*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces.html#GetSubmodel) can be implemented in different ways. The only relevant information for the data consumer is the [endpoint information](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces-payload.html#_endpoint) in the Digital Twin Registry. Besides its availability in the Submodel Service Specification the [*GetSubmodelById*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces.html#GetSubmodelById) operation is functionally equivalent if the full path is given. It is available in the [Asset Administration Shell Service Specification](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/http-rest-api/service-specifications-and-profiles.html#asset-administration-shell-service-specification) as well as the [Submodel Repository Service Specification](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/http-rest-api/service-specifications-and-profiles.html#submodel-repository-service-specification) or [Asset Administration Shell Repository Service Specification](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/http-rest-api/service-specifications-and-profiles.html#asset-administration-shell-repository-service-specification-service-specification) via superpaths.

---

The following additional restrictions apply:

- The `semanticId` of a referred Submodel MUST be added to the Submodel Descriptor registered for the DT ([*SubmodelDescriptor/semanticId*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces-payload.html#_submodeldescriptor)).
  - A data provider MUST add the unique identifier as specified in the use case standards of Catena-X when registering
    a corresponding new Aspect to a Digital Twin ([*Submodel/semanticId*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01001/v3.2/spec-metamodel/common.html#has-semantics-attributes)).
- The `subprotocol` MUST be set to "DSP" (*SubmodelDescriptor/endpoints/protocolInformation/subprotocol*).
- The `subprotocolBody` MUST be set according to the concatenation of the following key-value-pairs (assigned by a "=" and separated by a semicolon ";"):
  - `id` represents the id of that DataSet in the Data Providers DSP catalog that contains the Submodel.
  - `dspEndpoint` represents the endpoint of the Data Provider's Control Plane where the catalog containing the relevant DataSet is located.
- The `href` property ([SubmodelDescriptor/endpoints/protocolInformation/href](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces-payload.html#_protocolinformation)) MUST be set to the concatenation of the relevant Data Plane endpoint concatenated with the relative path to the resource's endpoint that exposes the logical operation `GetSubmodel` or `GetSubmodelById`, respectively. A Data Consumer is allowed to attempt swapping the Data Plane endpoint if the Data Provider has signalled that it differs from the `href`. This may be signalled via the access token returned from the transfer process.

A full example satisfying these restrictions is at the end of this chapter.

---

> Note: Beside Aspect Models standardized in Catena-X also other Aspects and Submodels may be registered, either
conformant to proprietary standards or standards from other organizations.
An Aspect Model conformant to standard CX-0003 SHOULD be made available for these Aspects.

---

The following deviations are allowed, *i.e.*, the following API operations and operation parameters
SHOULD be supported but these are not mandatory to be implemented.

- provision of API **/description**
- support of API operation **/submodel** (*i.e.*, logical interface operation "GetSubmodel with
  logical parameter "Content"="Normal", the API operation **/submodel/&#36;value** extending the
  default operation's URL with the parameter **/submodel/&#36;value** remains mandatory)
- support of API operation **/submodel/submodel-elements/&lt; IdShortPath &gt;/invoke** and
  **/submodel/submodel-elements/&lt; IdShortPath &gt; /invoke/&#36;value**
- support of query parameter **Extent=WithoutBLOBValue**

---

> Note: for Profile SSP-003 of the Submodel Service Specification the following parameters are not included:

- no provision of API **/serialization**
- no support of logical parameter **Content=Metadata**, *i.e.*, no support of API operation with path
  parameter "&#36;metamodel" **/submodel&#36;metamodel**
- no support of logical parameter **Content=Reference**, *i.e.*, no support of API operation with
  path parameter "&#36;reference"  **/submodel/&#36;reference**
- no support of logical parameter **Content=Path**, *i.e.*, no support of API operation with path
  parameter "&#36;path"  **/submodel/&#36;path**
- no support of query parameter **Level=Core** (only of **Level=Deep**)

---

EXAMPLE for a Submodel descriptor in the DTR accessible via a DSP-compliant connector, separated in control plane and
Data Plane:

```json
{
  "id": "<unique ID of Submodel>",
  "semanticId": {
    "type": "ExternalReference",
    "keys": [
      {
        "type": "GlobalReference",
        "value": "urn:samm:io.catenax.material_demand:1.0.0#MaterialDemand"
      }
    ]
  },
  "endpoints": [
    {
      "protocolInformation": {
        "href": "https://edc.data.plane/<path>/submodel/$value",
        "endpointProtocol": "HTTP",
        "endpointProtocolVersion": [
          "1.1"
        ],
        "subprotocol": "DSP",
        "subprotocolBody": "id=123;dspEndpoint=https://edc.control.plane/",
        "subprotocolBodyEncoding": "plain"
      },
      "interface": "SUBMODEL-VALUE-3.2"
    }
  ]
}

```

> Note: For endpoint interfaces "SUBMODEL-3.0" the endpoint within the SubmodelDescriptor MUST not contain the path suffix for the logical parameter "Content" like in */submodel/$value*. The data consumer will add the needed path suffix explicitly to the endpoint before calling the value-only Submodel operation.

> **Note (handling of `href`):** The value of `href` and the way it is called depend on `Endpoint/interface`. Only the major version 3 of the interface is relevant (`3.x`, at least `3.0`). The minor version does not change the handling of `href`.
>
> | `Endpoint/interface` | `href` registered by the data provider | Call by the data consumer |
> |---|---|---|
> | Submodel API: `SUBMODEL-3.x` (at least `SUBMODEL-3.0`) | URL of the resource exposing `GetSubmodel`/`GetSubmodelById`, **without** the path suffix `/$value`, without query parameters and without trailing slash | `GET {href}/$value` – the consumer **MUST** append `/$value` |
> | Submodel Value API: `SUBMODEL-VALUE-3.x` (at least `SUBMODEL-VALUE-3.0`) | Complete URL returning the value-only payload (e.g. `…/submodel/$value`) | `GET {href}` – the consumer **MUST NOT** append a path suffix |
>
> For `SUBMODEL-3.x` the data provider MUST ensure that `{href}/$value` returns the value-only payload. The registered `interface` MUST match the actual behaviour of the endpoint. The example above (`SUBMODEL-VALUE-3.2` with `…/submodel/$value`) is conformant. The preceding note applies to every `SUBMODEL-3.x`, not only to `SUBMODEL-3.0`.
>
> Use-case standards MAY recommend or prescribe one of the two interface types for an aspect. They MUST NOT redefine the handling of `href` for that interface type.

#### 4.1.3 Available Data Types

The API MUST use JSON as payload transported via HTTP.

#### 4.1.4 Representation in DSP catalogs

Access to the Submodels of a Digital Twin MUST take into account restrictions set by policies defined for them at the
connector to the Dataspace (see standard CX-0152).

The data provider MAY cluster several Submodels into one Dataset of the DSP catalog.

If a single Submodel is registered as a Dataset of the DSP catalog, it MUST be registered with the following restrictions on
values for given properties.

- `"dct:type": {"@id":"https://w3id.org/catenax/taxonomy#Submodel"}`. The "dct" prefix MUST resolve to "http://purl.org/dc/terms/".
- `"cx-common:version"`. The "cx-common" prefix MUST resolve to "https://w3id.org/catenax/ontology/common#". The value
MUST indicate the major and minor version of the implemented AAS-specification and must be at least `"3.0"`.

In that case, data providers SHOULD also add a property `aas-semantics:semanticId` that is set to the composite semanticId of the Submodel that the Asset represents. The "aas-semantics" prefix MUST resolve to "https://admin-shell.io/aas/3/2/HasSemantics/", "https://admin-shell.io/aas/3/1/HasSemantics/" or "https://admin-shell.io/aas/3/0/HasSemantics/", depending on the version of the specification used for the Submodel.

For more details on conventions for the DSP catalog see CX-0018.

#### 4.1.5 Error Handling

Error response **501 Not Implemented** MUST be used for API operations and parameter values
not yet supported.

For error handling see
[Specification of the Asset Administration Shell - Part 2: Application Programming Interfaces](#61-normative-references).

## 5. Submodel API for Data Consumers \[NORMATIVE\]

The specification
[Specification of the Asset Administration Shell - Part 2: Application Programming Interfaces](#61-normative-references)
is the basis for consuming data via Digital Twins in Catena-X.

The API is offered as OpenAPI file in addition to its formal specification published on [https://industrialdigitaltwin.org/](https://industrialdigitaltwin.org/).

This is the relevant service specification profile for data consumers:

- [Submodel Service Specification - Value Profile  (SSP-003)](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/http-rest-api/service-specifications-and-profiles.html#submodel-service-specification-SSP-002) and its bugfix releases

The READ API operations of the Asset Administration Shell profile SSP-003 of the Submodel Service
Specification MAY be used to access the Submodels provided by data providers.

Depending on the value of [*Endpoint/interface*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces-payload.html#_endpoint) the data consumer needs to react in different ways:

- If [*Endpoint/interface*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces-payload.html#_endpoint) equal to "SUBMODEL-3.x", for example "SUBMODEL-3.0", then the following behavior is to be implemented:
The logical parameter ["Content"](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces-operation-parameters.html#enumeration-content) is realized via path suffixes (starting with `$`) like in `/submodel/$value`. The endpoint within the Digital Twin Registry is not including the path suffixes.
This is why the path suffix needs to be explicitly added to the endpoint before calling the value-only Submodel operation, ensuring type-safety for the response object.
A logical parameter like "Level" is realized as query parameter.

- If [*Endpoint/interface*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces-payload.html#_endpoint) equal to "SUBMODEL-VALUE-3.x", e.g. "SUBMODEL-VALUE-3.2",  then the endpoint in [*ProtocolInformation/href*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces-payload.html#ProtocolInformation) can be directly called.

---

> **Note:** The interface values named above are examples. Every interface value `SUBMODEL-3.x` or `SUBMODEL-VALUE-3.x` with at least version `3.0` is covered; the minor version does not change the handling of `href`. A data consumer MUST support both interface types and MUST evaluate `Endpoint/interface` before calling `href`. For `SUBMODEL-3.x` the consumer MUST append `/$value`; for `SUBMODEL-VALUE-3.x` the consumer MUST call `href` as is.

---

> Note: For Value-Only payload the minor version of the endpoint interface has no impact and can be ignored.

---

> Note: The logical [*GetSubmodel*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces.html#GetSubmodel) operation is not called explicitly by the data consumer.
Instead, the [endpoint](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/specification/interfaces-payload.html#_submodeldescriptor) as provided via the Digital Twin Registry for the asset and [*Submodel*](https://industrialdigitaltwin.io/aas-specifications/IDTA-01001/v3.2/spec-metamodel/core.html#submodel-attributes) of interest is called with GET.
Additionally, the data consumer MAY need to set parameters before calling the API operation.

---

## 6. References

### 6.1 Normative References

- Specification of the Asset Administration Shell - Part 1: Metamodel. V3.2, IDTA number: 01001-3-2. On [IDTA Content Hub](https://industrialdigitaltwin.org/en/content-hub/aasspecifications)

- Specification of the Asset Administration Shell - Part 2: Application Programming Interfaces. V3.2, IDTA number: 01002-03-2. On [IDTA Content Hub](https://industrialdigitaltwin.org/en/content-hub/aasspecifications)
  
- Specification of the Asset Administration Shell - Part 4: Security. V3.1, IDTA number: 01004-3-1. On [IDTA Content Hub](https://industrialdigitaltwin.org/en/content-hub/aasspecifications)

### 6.2 Non-Normative References

> *This section is non-normative*

- CX-0003 Semantic Aspect Meta Model v1.3.0. In [Catena-X Standard Library](https://catenax-ev.github.io/docs/standards/CX-0003-SAMMSemanticAspectMetaModel)
- CX-0018 Dataspace Connectivity v4.1.1. In [Catena-X Standard Library](https://catenax-ev.github.io/docs/standards/CX-0018-DataspaceConnectivity)
- CX-0053 Discovery Finder and BPN Discovery Service APIs v1.1.1. In [Catena-X Standard Library](https://catenax-ev.github.io/docs/standards/CX-0053-BPNDiscoveryServiceAPIs)
- CX-0044 ECLASS v1.0.2. In [Catena-X Standard Library](https://catenax-ev.github.io/docs/standards/CX-0044-ECLASS)

### 6.3 Reference Implementations

> *This section is non-normative*

The following open-source project implements a Digital Twin Registry
solution conformant to this standard:

[Eclipse Tractus-X Digital Twin Registry](https://github.com/eclipse-tractusx/sldt-digital-twin-registry)

## ANNEXES

### FIGURES

> *This section is non-normative*

Terminology - "Non-normative overview of relations between terms relevant
in CX - 0002"

Architecture Overview

## Legal

Copyright © 2026 Catena-X Automotive Network e.V. All rights reserved. For more information, please see [Catena-X Copyright Notice](https://catenax-ev.github.io/copyright).
