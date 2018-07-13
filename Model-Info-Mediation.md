Mediation provides a method to recover control of Model records in which the current set of administrators are unresponsive.  When a Model record is first created, two to five mediators may be added by any of the users in the AdminList.

In order to enter mediation, the original owner of the record shall request mediation from each mediator on the MediatorList.  The owner must supply a new AdminId to the mediators, and the mediators must securely prove the request is valid, and the new AdminId belongs to the owner.  The methods in which this occurs is not defined in this SmartContract.

The model record shall enter the "MediationStateInMediation" state once the first mediator submits a new AdminId using the WriteMediatorAdmin API.  The model record shall enter the "MediationStateReadyForNewAdmin" state once all mediators have assigned the same AdminId.  At this point, the new AdminId may be used to go back to the "MediationStateNormal" by calling the ExitMediationState API.

## APIs
[WriteMediator](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Model-Info-Mediation#writemediator)<br>
[ReadMediatorList](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Model-Info-Mediation#readmediatorlist)<br>
[WriteMediatorAdmin](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Model-Info-Mediation#writemediatoradmin)<br>
[ReadMediatorAdminList](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Model-Info-Mediation#readmediatoradminlist)<br>
[ReadMediationState](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Model-Info-Mediation#readmediationstate)<br>
[ExitMediationState](https://github.com/VerimatrixGen1/VeriteemComplianceLedger/wiki/Model-Info-Mediation#exitmediationstate)<br>

***


## WriteMediator
### Description
The WriteMediator shall be called by any Admin on the AdminList to add/modify the list of mediators.
### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ModelId | ModelId for the model. |
| uint | Index | Mediator list index |
| address | MediatorId | Mediator ID to be added to the list |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| bool | Status | True if successful |

### Example
`var ModelId = "0xbd4d579e0819c4ab3d1b6d59b8429218fc923507";`<br>
`var Index = 0;`<br>
`var MediatorId = "0x1bbe4a661fdcb10ccc698ff484549555513684dc";`<br>
`ModelInfo.WriteMediator(ModelId, Index, AdminId, {AdminId,gas:470000});`<br>


## ReadMediatorList
### Description
Return the list of Mediators for the Model record.  Any user may call this function.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ModelId | ModelId for the model. |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| address[] | MediatorList | List of mediators |

### Example
`var ModelId = "0xbd4d579e0819c4ab3d1b6d59b8429218fc923507";`<br>
`ModelInfo.ReadMediatorList(ModelId);`<br>
`0x2ce23c3c4692079c1eba9ffce2b7175fa43d106e,0x0000000000000000000000000000000000000000,0x0000000000000000000000000000000000000000,0x0000000000000000000000000000000000000000,0x0000000000000000000000000000000000000000`<br>


## WriteMediatorAdmin
### Description
The Mediator contained in the MediatorList shall be allowed to nominate a new Admin by writing the suggested AdminId to the MediatorAdminList corresponding to the Mediator's Index in the MediatorList.  The list is cleared once the model record exits mediation.
### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ModelId | ModelId for the model. |
| uint | Index | Mediator list index |
| address | AdminId | Nominated AdminId from the mediator |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| bool | Status | True if successful |

### Example
`var ModelId = "0xbd4d579e0819c4ab3d1b6d59b8429218fc923507";`<br>
`var Index = 0;`<br>
`var AdminId = "0x1bbe4a661fdcb10ccc698ff484549555513684dc";`<br>
`ModelInfo.WriteMediatorAdmin(ModelId, Index, AdminId, {MediatorId,gas:470000});`<br>


## ReadMediatorAdminList
### Description
Return the list of AdminIds contained in the MediatorAdminList for the Model record.  Any user may call this function.

### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ModelId | ModelId for the model. |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| address[] | Adminlist | List of AdminIds |

### Example
`var ModelId = "0xbd4d579e0819c4ab3d1b6d59b8429218fc923507";`<br>
`ModelInfo.ReadMediatorAdminList(ModelId);`<br>
`0x2ce23c3c4692079c1eba9ffce2b7175fa43d106e,0x0000000000000000000000000000000000000000,0x0000000000000000000000000000000000000000,0x0000000000000000000000000000000000000000,0x0000000000000000000000000000000000000000`<br>


## ReadMediationState
### Description
Return the current Mediation State for the model record. Any user may call this function. 
The defined states are:<br>

| State | Description |
| ---- | ---- |
| 0 | MediationStateNormal |
| 1 | MediationStateInMediation |
| 2 | MediationStateReadyForNewAdmin |


### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ModelId | ModelId for the model. |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| uint | MediationState | Current mediation state for the Model record|

### Example
`var ModelId = "0xbd4d579e0819c4ab3d1b6d59b8429218fc923507";`<br>
`ModelInfo.ReadMediatorState(ModelId);`<br>
`0`<br>


## ExitMediationState
### Description
Once all the mediators have submitted a new AdminId, and they all agree upon the same AdminId, then that AdminId may move the Model record back to "MediationStateNormal" through the ExitMediationState API.


### Input Parameters

| Type | Name | Description |
| ------ | ------- |------- |
| address | ModelId | ModelId for the model. |

### Return Values

| Type | Name | Description |
| ------ | ------- |------- |
| bool | Status | True if successful | 

### Example
`var ModelId = "0xbd4d579e0819c4ab3d1b6d59b8429218fc923507";`<br>
`ModelInfo.ExitMediationState(ModelId,{AdminId,gas:470000});`<br>

