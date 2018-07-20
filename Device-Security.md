## [Contract Overview](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Device-Security#contract-overview-1)<br>
## Interfaces
[Manufacturer Interface](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Device-Security-Manufacturer-Interface)<br>
[User Interface](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Device-Security-User-Interface)<br>
## Architecture Documents
[Data Objects](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Device-Security-Data-Objects)<br>
[Mediation](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Device-Security-Mediation)<br>
[Use Case Examples](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Device-Security-Use-Case-Examples)<br>

# Contract Overview
The Device Security contract provides manufacturers a place to post security related information regarding their device model.  Each ModelID has a security record.  However, there is a separate index for each firmware version, as the security of a device most likely changes with the code running in the device.

The primary data contained in the device security record is:
* Firmware version name
* Firmware version URL
* Manufacturer Usage Descriptor, which is based on the [IETF MUD](https://datatracker.ietf.org/doc/draft-ietf-opsawg-mud/)
* Security Info meta data, which may contain information regarding compliance to regional IoT Security laws.
  
