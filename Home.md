Table of contents
=================

<!--ts-->
   * [Overview](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki#overview)
   * [Veriteem Access Control](https://github.com/VerimatrixGen1/Veriteem/wiki#access-control)
   * [Installation](#usage)
      * [Ubuntu](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Ubuntu-Install)
      * [MacOS](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/MacOS-Install)
      * [Windows](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Windows-Install)
   * [User Interface](#usage)
      * [ZigBee User](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/ZigBee-User)
      * [Device Manufacturer](#local-files)
      * [Compliance Organization](#remote-files)
      * [Ledger Guardian](https://github.com/VerimatrixGen1/Veriteem/wiki/Ledger-Guardian)
<!--te-->


# Overview
The Veriteem Compliance Ledger provides application specific access to Distributed Ledgers running over the Veriteem Distributed Ledger Technology fabric.  Veriteem in turn is an Ethereum Fork which provides a publicly readable ledger with multiple levels of write access with Proof of Authority consensus.  The ledger is managed by a group of Ledger Guardians, who provide the transaction processing, Proof of Authority consensus, and management of Smart Contracts running on the ledger.

The Veriteem Compliance Ledger framework is used to provide device information from manufacturers and compliance organizations to network and ecosystem operators.  The information includes compliance status, firmware update links, operating instructions, and expected network behavior.  This information is provided in a machine readable interface for use by onboarding/installer tools, gateways, and backend systems.

The access control to the ledger is managed within the Veriteem Distributed Ledger Technology.  Please refer to the Veriteem Access Control section for more information about how this is managed for the ledger applications that make up the Veriteem Compliance Ledger.

[[https://github.com/VerimatrixGen1/VeriteemComplianceLedger/blob/master/Wiki/Images/UseCases.png]]

# Veriteem Access Control
## Private/Public Ethereum
[[https://github.com/VerimatrixGen1/Veriteem/blob/master/Wiki/Images/EthereumPermissions.png]]

## Compliance Ledger
[[https://github.com/VerimatrixGen1/Veriteem/blob/master/Wiki/Images/ComplianceLedgerPermissions.png]]

| Use Case | Description | Ethereum | Compliance Ledger |
| ----- | ----- | ----- | ----- |
| 1 | User Bob sends data to user Tom | All users are allowed | Not Allowed |
| 2 | User Bob launches a contract onto the chain | All users are allowed | Only Ledger Guardians are allowed |
| 3 | User Bob writes data into contract | Permissions based on Smart Contract rules | Permissions based on Smart Contract rules |
| 4 | User Bob reads data from contract | All users are allowed | All users are allowed |


