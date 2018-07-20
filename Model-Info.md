# Table of Contents
## [Contract Overview](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Model-Info#contract-overview-1)<br>
## Interfaces
[Manufacturer Interface](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Model-Info-Manufacturer-Interface)<br>
[User Interface](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Model-Info-User-Interface)<br>
## Architecture Documents
[Data Objects](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Model-Info-Data-Objects)<br>
[Mediation](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Model-Info-Mediation)<br>
[Use Case Examples](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Model-Info-Use-Case-Examples)<br>


***


# Contract Overview

It is expected that a device query starts with a physical interface, and thus will enter through a protocol compliance contract, such as the [Zigbee](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/blob/master/src/veriteemcomplianceledger/scripts/ZigBeeCompliance.sol) contract.  The compliance organization will convert a device generated ComplianceID to a ModelID.  The ModelID shall be used to reference manufacturer supplied data in the [ModelInfo](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/blob/master/src/veriteemcomplianceledger/scripts/ModelInfo.sol), [Device Security](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/blob/master/src/veriteemcomplianceledger/scripts/DeviceSecurity.sol), and [Meta Data](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/blob/master/src/veriteemcomplianceledger/scripts/MetaData.sol) contracts.  Further, the ModelID may be used to check compliance with other compliance organizations for devices which meet multiple compliance standards.

This data row is indexed by the Model Identifier (a random and unique identifier).  Each Model record shall contain a JSON blob for the manufacturer, the manufacturer's ID, and a list of components contained in the device.  The components are stored in the same contract as standalone devices.

There are three primary interfaces to the DeviceInfo contract: Manufacturer, Mediator, and Ecosystem Operator.  The Manufacturer is the primary owner of the data and administrative rights to the model record, while the Ecosystem Operator shall have read access to all fields.  The mediator shall be described in the Mediation section below.

