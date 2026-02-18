| **Props. and sets. window** as is in 1.6.2.0 |
| :---: |
| <img width="387" height="445" alt="image" src="https://github.com/user-attachments/assets/907ee4b9-69ce-45de-b323-ea7fa4031297" /> |
| This page was cut off from the Manual.png |

Can be called by clicking the MIDI in a list by right click. Shows settings of that particular MIDI.

## Buttons and fields from left-to-right, top-to-bottom:
| Name | Seen as | Description |
| ---- | ------- | ----------- |
| **Filename** | `...\EWBAshes_MO2025.mid` | ASCII-readable filename |
| **Per-MIDI `PPQ`** override field | `384` | PPQ value to which all ticks will be recalculated |
| **Tempo override** field | `12.95` | if zero, none of tempo events will be overridden. In other case they will, and there will be added additional tempo event to a first track, even if **«Ignore tempos»** option is on |
| **Offset calculation order switch** | | Switches the method of offset calculation - before or after PPQ recalculation |
| **Offset input** field | `34` | Allows to time-shift the particular MIDI. Is measured in *new* ticks of this particular MIDI |
| **Group ID** input field | `5` | Identifier of the thread that will process this MIDI. Value updates every time you add new MIDI (is set/overridden automatically) |
| **Remove empty tracks** checkbox | | If checked, the track will be deleted in case of having no «important» events |
| **Remove merge «remnants»** checkbox | | If checked, remnants will be deleted |
| [**Other settings**](https://github.com/DixelU/SAFC/wiki/Other-MIDI-settings) | `Other settings` | Opens up the window with additional processing settings |
| **Apply to all** | `A2A` | Broadcast current settings in checkboxes to every other midi |
| **Inplace merge** checkbox | | Enables/Disables inplace merge for specified MIDI |
| [**Volume map**](https://github.com/DixelU/SAFC/wiki/Volume-Map) | `Volume map ...` | Creates Volume map module and opens up its GUI window |
| [**Cut and transpose**](https://github.com/DixelU/SAFC/wiki/Cut-and-Transpose) | `Cut & Transpose...` | Creates C&T module and opens up its GUI window. |
| **Collapse all tracks** checkbox | | Enables merge of all tracks of the selected midi into one |
| [**Pitch map**]() | `Pitch map ...` | Placeholder for pitch map's GUI. Unavailable |
| [**Info collector**]() | `Collect info` | Opens up Single MIDI Info Collector window and starts "collection" immediately |
| **Apply** | `Apply` | Applies the settings in the window to the specified MIDI |
| **Selection start tick** | `6` | Marks the start of selected region |
| **Selection length** | `7` | Sets the selection length. If negative value is assigned - selection will not be applied |
| **Info field** | | |
