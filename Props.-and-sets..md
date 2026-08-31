# Per-file properties

Right-click a file in the [MIDI list](List-of-loaded-MIDIs) to edit its conversion settings. Click **Apply** after changing fields. These settings affect conversion/merging; the player opens the source file and the editor has its own document.

![Per-file properties of the original four-track, 480 PPQ demo MIDI](https://raw.githubusercontent.com/wiki/DixelU/SAFC/images/v1.9.1.0/file-properties.png)

*Props. and sets. in the v1.9.1.0 development build. The demo uses 480 PPQ, offset 0, and no tempo override. **Time map status: Empty** means no collector time map has been copied into these conversion settings.*

<details>
<summary>Earlier properties illustration (v1.6.2.0)</summary>

| **Props. and sets. window** as is in 1.6.2.0 |
| :---: |
| <img width="387" height="445" alt="image" src="https://github.com/user-attachments/assets/907ee4b9-69ce-45de-b323-ea7fa4031297" /> |

</details>

Example values in the table below refer to the earlier illustration. Use the control names and tooltips when your layout differs.

## Buttons and fields from left-to-right, top-to-bottom:
| Name | Seen as | Description |
| ---- | ------- | ----------- |
| **Filename** | `...\EWBAshes_MO2025.mid` | ASCII-readable filename |
| **Per-MIDI `PPQ`** override field | `384` | PPQ value to which all ticks will be recalculated |
| **Tempo override** field | `12.95` | Processing enables the override above 3 BPM. Zero does not override original tempos. An override can insert a replacement tempo even when original tempo events are ignored. See [tempo remapping](MIDI-Info-Collector#tempo-remapping-with-copy-time-map). |
| **Offset calculation order switch** | | Switches the method of offset calculation - before or after PPQ recalculation |
| **Offset input** field | `34` | Shift this file in time. Units are input ticks if applied before PPQ conversion, or output ticks if applied after it. |
| **Group ID** input field | `5` | Identifier of the thread that will process this MIDI. Value updates every time you add new MIDI (is set/overridden automatically) |
| **Remove empty tracks** checkbox | | Remove empty processed tracks. The configurable [important-event filter](Other-MIDI-settings#important-event-filter) can also clear track contents before output. |
| **Remove merge «remnants»** checkbox | | If checked, remnants will be deleted |
| [**Other settings**](https://github.com/DixelU/SAFC/wiki/Other-MIDI-settings) | `Other settings` | Opens up the window with additional processing settings |
| **Apply to all** | `A2A` | Broadcast current settings in checkboxes to every other midi |
| **Inplace merge** checkbox | | Enables/Disables inplace merge for specified MIDI |
| [**Volume map**](https://github.com/DixelU/SAFC/wiki/Volume-Map) | `Volume map ...` | Creates Volume map module and opens up its GUI window |
| [**Cut and transpose**](https://github.com/DixelU/SAFC/wiki/Cut-and-Transpose) | `Cut & Transpose...` | Creates C&T module and opens up its GUI window. |
| **Collapse all tracks** checkbox | | Combine this file's tracks; with multichannel split enabled, keep channel-separated output. |
| **Multichannel split** checkbox | | Split multichannel tracks into single-channel tracks. |
| **RSB compression** checkbox | | Enable running-status compression. This disables inplace merging for the input. |
| **Pitch map** | `Pitch map ...` | Placeholder for the converter's pitch-map GUI; unavailable. The editor's Pitch lane is a separate feature. |
| [**Info collector**](MIDI-Info-Collector) | `Collect info` | Open the collector and start scanning the source file. |
| **Apply** | `Apply` | Applies the settings in the window to the specified MIDI |
| **Selection start tick** | `6` | Marks the start of selected region |
| **Selection length** | `7` | Set the selection length in input ticks. A negative value disables a finite end limit; use start 0 and length -1 for the unrestricted range. |
| **Info field** | | Includes whether a copied time map is present for tempo remapping. |

For PPQ, offset, tempo, selection, and inplace-merge explanations, see [MIDI concepts](~-Direct-cutoff-of-different-definitions-from-older-Manual.).
