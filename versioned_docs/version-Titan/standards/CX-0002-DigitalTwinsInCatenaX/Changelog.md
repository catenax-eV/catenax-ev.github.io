---
title: "Changelog"
---

All notable changes to CX-0002 will be documented in this file.

## [2.4.0] - CX-Titan (26.03)

### Changed (clarifications and editorial fixes)

- Added notes for clarification on the handling of `href` for the Submodel API (`SUBMODEL-3.x`) and the Submodel Value API (`SUBMODEL-VALUE-3.x`), see sections 4.1.1, 4.1.2 and 5
- Fixed typo "SUBMODEL-3-0" to "SUBMODEL-3.0" in the note in section 4.1.2

### Changed (normative)

- consideration of Release 26-01 of the Specifications of the Asset Administration Shell
  - support of Digital Product Passport System as defined by JTC24
- policy handling is defined in CX-0152 and not in CX-0018
- comply to changes in CX-0018: it is not 'dcat:' any longer but 'dspace:', used more generic formulation
  
### Changed (non-normative)

- terms adapted to IEC 63278-1:2023 (Submodel, SubmodelElement)
- notes reflecting SUBMODEL-VALUE endpoint interface
- chapter on context and architecture fit (removed: "By using Aspects, a DT can reference other DTs to express "part of" or "consists of" relations.")
- removed CX-0001 from References since not referenced any longer
- Conformity Assessment Criteria (CAC) extracted into separate file in new format
- editorial changes

## [2.3.0] - CX-Saturn (25.09)

### Added

- Selected new features from Release 25-01 of the Specifications of the Asset Administration Shell
  - new API operation *SearchAllAssetAdministrationShellIdsByAssetLink* substituting deprecated logical operation *GetAllAssetAdministrationShellIdsByAssetLink*
  - new query profile may be provided by solution providers
  - new bulk profile may be provided by solution providers

### Changed

- Consideration of Release 25-01 of the Specifications of the Asset Administration Shell
  - Discovery Service Specification V3.1 Read Profile SSP-002 now used instead of Full Profile SSP-001 with deviations Asset Administration Shell Registry Service Specification V3.1 Minimal Read Profile SSP-005 now used instead of Read Profile SSP-002
  - security attributes in endpoint are now optional
- update to reflect dependencies to other standards
- improved documentation (adding links etc.)

### Deprecated

- Consideration of deprecated features from Release 25-01 of the Specifications of the Asset Administration Shell
  - deprecated logical operation *GetAllAssetAdministrationShellIdsByAssetLink* substituted by *SearchAllAssetAdministrationShellIdsByAssetLink*

### Removed

/

## [2.2.0] CX-Io (25.03)

### Added

/

### Changed

/

### Deprecated

- Declare outdated typization mechanism (asset:prop:type) optional

### Removed

- Remove all normative references to the EDC implementation

## Legal

Copyright © 2026 Catena-X Automotive Network e.V. All rights reserved. For more information, please see [Catena-X Copyright Notice](https://catenax-ev.github.io/copyright).
