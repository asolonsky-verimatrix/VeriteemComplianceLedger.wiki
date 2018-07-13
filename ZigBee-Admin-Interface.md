The ZigBeeDeviceCompliance contract includes one list of Administrators, Testers, and Mediators for the entire contract.  The following describes the Administer and Tester management functions, along with the submission of Test results by a tester, and then the validation of the test record by the administrator.

The family tree data objects and APIs are described in the [Family Tree section.](https://github.com/VerimatrixGen1/ZigBeeDeviceCompliance/wiki/Family-Tree)

## API List
### [Administrator List Management](https://github.com/VerimatrixGen1/ZigBeeDeviceCompliance/wiki/Admin-Interface#administrator-list-management-1)
[WriteAdmin](https://github.com/VerimatrixGen1/ZigBeeDeviceCompliance/wiki/Admin-Interface#writeadmin)<br>
[ReadAdminList](https://github.com/VerimatrixGen1/ZigBeeDeviceCompliance/wiki/Admin-Interface#readadminlist)<br>
### [Tester List Management](https://github.com/VerimatrixGen1/ZigBeeDeviceCompliance/wiki/Admin-Interface#tester-list-management-1)
[WriteTester](https://github.com/VerimatrixGen1/ZigBeeDeviceCompliance/wiki/Admin-Interface#writetester)<br>
[ReadTesterList](https://github.com/VerimatrixGen1/ZigBeeDeviceCompliance/wiki/Admin-Interface#readtesterlist)<br>
### [Compliance Record Management](https://github.com/VerimatrixGen1/ZigBeeDeviceCompliance/wiki/Admin-Interface#compliance-record-management-1)
[ModelListCount](https://github.com/VerimatrixGen1/ZigBeeDeviceCompliance/wiki/Admin-Interface#modellistcount)<br>
[ReadModelList](https://github.com/VerimatrixGen1/ZigBeeDeviceCompliance/wiki/Admin-Interface#readmodellist)<br>
[WriteValid](https://github.com/VerimatrixGen1/ZigBeeDeviceCompliance/wiki/Admin-Interface#writevalid)<br>
[Write](https://github.com/VerimatrixGen1/ZigBeeDeviceCompliance/wiki/Admin-Interface#write)<br>
[Delete](https://github.com/VerimatrixGen1/ZigBeeDeviceCompliance/wiki/Admin-Interface#delete)<br>

***

# Administrator List Management
## WriteAdmin
This function inserts an AdminID into the Admin list.  The submitter must already be on the admin list.  The current list length is 5.  To remove an AdminId, the value stored at the index should be set to NULL.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| uint | Index | Index of the Admin List.  (Starts at 0)|
| address | AdminId | New AdminId to be written. |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| bool | Status | True if the operation was successful |

### Example
`var NewAdminId = "0xbd4d579e0819c4ab3d1b6d59b8429218fc923507";`<br>
`ZigBeeDeviceCompliance.Write(1, NewAdminId, {Admin1,gas:470000});`<br>


## ReadAdminList
This function returns the complete admin list.  The function is publicly accessible.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | NULL |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| address[5] | ReturnList | AdminList Array |

### Example
`ZigBeeDeviceCompliance.ReadAdminList();`<br>


# Tester List Management
## WriteTester
This function writes an Tester ID to the Tester list.  Only users in the Admin List are allowed to modify the Tester list.  In order to remove a tester, the TesterId at the TesterIndex should be set to NULL.

Currently, the maximum number of testers is 5.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| uint | index | Tester List Index (Starts at 0)|
| address | TesterId | New Tester ID to be written to the Tester List |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| bool | Status | True if the operation was successful |

### Example
`var TesterId = "0xbd4d579e0819c4ab3d1b6d59b8429218fc923507";`<br>
`var Index = 0;`<br>
`var AdminId = "0x1bbe4a661fdcb10ccc698ff484549555513684dc";`<br>
`ZigBeeDeviceCompliance.WriteTester(Index, TesterId, {AdminId,gas:470000});`<br>

## ReadTesterList
This function returns the entire TesterList.

Currently, the maximum number of administrators per ModelId is 5.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| address[] | TesterId | TesterId Array |

### Example
`ZigBeeDeviceCompliance.ReadTesterList();`<br>

# Compliance Record Management
## ModelListCount
This function returns the total number of Models in the compliance contract.  This function may be used to for exporting data to a new contract.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| NULL | NULL | |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| uint | Count | Total number of compliance records |

### Example
`ZigBeeDeviceCompliance.ModelListCount();`<br>


## ReadModelList
This function returns the ComplainceAddress for a model in the compliance contract.This function may be used to for exporting data to a new contract.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| uint | Index | Index into the ModelList|

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| address | ComplianceId | ComplianceID stored at the ModelList Index |

### Example
`var Index = 0;`<br>
`ZigBeeDeviceCompliance.ReadModelList(Index);`<br>


## WriteValid
This function is used to write the valid flag for a compliance record.  Only a user in the Admin list may call this function.  A valid record may be invalidated by call this function with the valid parameter set to false,

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ComplainceId | ComplianceId = hash(MfgName, MdlName, HwVer, FwVer, "ZigBee") |
| bool | ValidFlag | true/false |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| bool | Status | True if the operation was successful |

### Example
`ZigBeeDeviceCompliance.WriteValid(ComplianceId, true);`<br>


## Write
This function is used to write a compliance record, or modify a compliance record.  The normal sequence of events would be for the tester to call this function, while the Admin only needs to call the WriteValid API.  If the admin calls this function, the valid flag will automatically be set to true.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ComplainceId | ComplianceId = hash(MfgName, MdlName, HwVer, FwVer, "ZigBee") |
| address | ModelId | Manufacturer Model ID, which is located in the DeviceInfo contract |
| string | ExpirationDate | Expiration date for the record.  NULL if not applicable.  Also, the record will not automatically clear the valid bit if the date has expired. |
| string | ComplianceData | JSON compliance data |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| bool | Status | True if the operation was successful |

### Example
`ZigBeeDeviceCompliance.Write(ComplianceId, ModelId, ExpirationDate, ComplianceData);`<br>


## Delete
This function is used to delete a compliance record.  Only the admin may call this function.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ComplainceId | ComplianceId = hash(MfgName, MdlName, HwVer, FwVer, "ZigBee") |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| bool | Status | True if the operation was successful |

### Example
`ZigBeeDeviceCompliance.Delete(ComplianceId);`<br>

