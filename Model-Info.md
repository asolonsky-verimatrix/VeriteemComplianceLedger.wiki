# Table of Contents
## [Contract Overview](https://github.com/VeriteemComplianceLedger/wiki/Model-Info#contract-overview-1)<br>
## Build Instructions
[Build and Test](https://github.com/VeriteemComplianceLedger/wiki/Model-Info/Build-and-Test)<br>
[User Install Contract](https://github.com/VeriteemComplianceLedger/wiki/Model-Info/User-Install-Contract)<br>
## Interfaces
[Manufacturer Interface](https://github.com/VeriteemComplianceLedger/wiki/Model-Info/Manufacturer-Interface)<br>
[User Interface](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Model-Info/User-Interface)<br>
## Architecture Documents
[Data Objects](https://github.com/VeriteemComplianceLedger/wiki/Model-Info/Data-Objects)<br>
[Mediation](https://github.com/VeriteemComplianceLedger/wiki/Model-Info/Mediation)<br>
[Use Case Examples](https://github.com/VeriteemComplianceLedger/wiki/Model-Info/Use-Case-Examples)<br>
[File Descriptions](https://github.com/VeriteemComplianceLedger/wiki/Model-Info/File-Descriptions)<br>


***


# Contract Overview

The ModelInfo contract is the top-level contract for the [Veriteem Compliance Ledger](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki).  It is expected that at least one compliance contract shall reference the specific device model in the ModelInfo contract.  The [DeviceSecurity contract](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Device-Security) contract also shall point back to the device model.

This data row is indexed by the Model Identifier (a random and unique identifier).  Each Model record shall contain a JSON blob for the manufacturer, the manufacturer's ID, and a list of components contained in the device.  The components are stored in the same contract as standalone devices.

There are three primary interfaces to the DeviceInfo contract: Manufacturer, Mediator, and Ecosystem Operator.  The Manufacturer is the primary owner of the data and administrative rights to the model record, while the Ecosystem Operator shall have read access to all fields.  The mediator shall be described in the Mediation section below.

This contract shall be launch in a parallel subdirectory to the ComplianceBlockchain (TBD) repository and expects the miner to be running in the ComplianceBlockchain folder.

Included in this repository is the Solidity Contract, and scripts to compile and launch the contract.  There are also regression test scripts used to validate the operation of the contract.  These scripts may be executed from a Linux prompt with the AutoRun.py, or executed from a Geth command prompt.

