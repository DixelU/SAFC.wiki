| **Props. and sets. window** as is in 1.6.2.0 |
| :---: |
| <img width="387" height="445" alt="image" src="https://github.com/user-attachments/assets/907ee4b9-69ce-45de-b323-ea7fa4031297" /> |
| This page was cut off from the Manual.png |

Can be called by clicking the MIDI in a list by right click. Shows settings of that particular MIDI.

## Buttons and fields from left-to-right, top-to-bottom:
1. **Filename** - Seen as: `...\EWBAshes_MO2025.mid` - ASCII-readable filename.  
2. **Per-MIDI `PPQ`** override field. - Seen as: `384` - PPQ value to which all ticks will be recalculated. 
3. **Tempo override** field. - Seen as: `12.95` - If zero, none of tempo events will be overridden. In other case they will, and there will be added additional tempo event to a first track, even if **«Ignore tempos»** option is on. 
4. **Offset calculation order switch** - Switches the method of offset calculation - before or after PPQ recalculation.
5. **Offset input** field. - Seen as: `34` - Allows to time-shift the particular MIDI. Is measured in *new* ticks of this particular MIDI.
6. **Group ID** input field. - Seen as: `5` - Identifier of the thread that will process this MIDI. Value updates every time you add new MIDI (is set/overridden automatically).
7. **Remove empty tracks checkbox.** - If checked, the track will be deleted in case of having no «important» events.
8. **Remove merge «remnants» checkbox.** - If checked, remnants will be deleted.
9. [**Other settings**](https://github.com/DixelU/SAFC/wiki/Other-MIDI-settings). - Opens up the window with additional processing settings.
10. **A2A `~Apply to all`**. - Broadcast current settings in checkboxes to every other midi. 
11. **Inplace merge checkbox.** - Enables/Disables inplace merge for specified MIDI.
12. [**Volume map.**]() - Creates Volume map module and opens up its GUI window
13. [**Cut&Transpose.**]() - Creates C&T module and opens up its GUI window.
14. **Collapse all tracks checkbox.** - Merge all tracks into one.
15. [**Pitch map.**]() - Placeholder for pitch map's GUI. Unavailable.
16. [**Collect Info.**]()  - Opens up Single MIDI Info Collector window and starts collection immediately.
17. **Apply.** - Applies the settings in the window to the specified MIDI.
20. **Selection start tick.** - Seen as: `6` - Marks the start of select region.
21. **Selection length.** - Seen as: `7` - Sets the selection length. If negative value is assigned - selection will not be applied.
22. **Info field** - 