The format of all tags shall be: "Use"-"Tag"-"Language(optional)".  The Language tag shall follow he ISO 639-1 standard.

For example, instructions to install a device in english shall have the following value: Instruction-Install-en.

# Use values
| Use | Description |
| --- | ---- |
| Instruction | Human readable instruction tag |
| Configuration | Configuration tag |

# Instruction values
 
| Instruction | Description | 
| --- | --- |
| Install | Install Instructions |
| Remove | Network removal instructions |
| Test | Device test instructions |
| Rejoin | Device rejoin instructions |
| BatteryReplacement | Battery Replacement Instructions |

# Configuration values
| Instruction | Description | 
| --- | --- |
| Initialization | Commands to be performed when a device first joins the network |
| Removal | Commands to be performed when removing the device |
| PollInterval | Time in ms for when a gateway should poll the device |
