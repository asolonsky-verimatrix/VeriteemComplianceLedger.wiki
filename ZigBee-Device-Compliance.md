# Table of Contents
## [Contract Overview](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/ZigBee-Device-Compliance#overview)<br>
## Interfaces
[Admin Interface](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/ZigBee-Admin-Interface)<br>
[Tester Interface](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/ZigBee-Tester-Interface)<br>
[User Interface](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/ZigBee-User-Interface)<br>
## Architecture Documents
[Compliance Data Objects](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/ZigBee-Compliance-Data-Objects)<br>
[Family Tree](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/ZigBee-Family-Tree)<br>
[Mediation](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/ZigBee-Mediation)<br>
[Use Case Examples](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/ZigBee-Use-Case-Examples)<br>

# Overview
The ZigBee Device Compliance contract contains a Family Tree, which is passed a Family String (data provided by a device), and returns a Compliance ID.  The Compliance ID may then be used to read the Compliance table to determine the current compliance state for a device.  The Compliance table also contains a ModelID, which may be used to access manufacturer provided tables.
