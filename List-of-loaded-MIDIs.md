# List of loaded MIDIs

This is the converter's input list. Add files with **Add MIDIs** or drop them onto the main merge window. It is separate from the document loaded in the [MIDI Editor](MIDI-Editor).

The following picture shows several inputs with one selected.

| List with a few midis |
|:---:|
| <img alt="image" src="https://github.com/user-attachments/assets/ebc021a9-c9a7-46bf-b0d9-095545deb5df" /> |

You can select (by single click of left mouse button) or deselect (by single click once again) some MIDIs. 
Selected entries will be highlighted in a same color as hovered entries. You can also select multiple MIDIs though (entry will not be automatically deselected if other one was selected).  
When list is getting too big, the big buttons above and bellow it are enabled, to indicate overflow and to move across the list (though you can also scroll it with a mouse wheel). 

| Full list example |
|:---:|
| <img width="747" height="756" alt="image" src="https://github.com/user-attachments/assets/2b795af0-39a1-4848-8ca3-edece695b8de" /> |

This list also provides a way into the biggest part of SAFC's internals. A `Per-MIDI settings window` - internally called [Props. and sets.](https://github.com/DixelU/SAFC/wiki/Props.-and-sets.) You can call it for any particular MIDI by clicking on it with right mouse button. 

In **upcoming 1.10**, open **Tools... → On-drive MIDI Player → Browse...** to choose a source for the [player](Simple-Player). The player opens MIDI files and supported archives independently of this list. The **Play MIDI** button that opens the first selected list entry belongs to v1.9.0.0 and older layouts.

When **Simple MIDI player** or **Open MIDI or archive** is the frontmost inner window in 1.10, dropping files opens the first non-empty filename in the player. It does not add the dropped files to this list or create a playlist. Bring the main window forward before dropping conversion inputs. Archive playback support does not add archive conversion or archive editing to the other tools.

Finish list changes before choosing **Save as...**, because regrouping the inputs can reset the default output destination.
