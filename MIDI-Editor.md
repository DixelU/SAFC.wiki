# MIDI piano-roll editor

The editor was introduced in [v1.9.0.0](https://github.com/DixelU/SAFC/releases/tag/v1.9.0.0). It edits notes, velocity, channel controls, and tempo, with undo/redo and playback of unsaved edits.

![Maximised MIDI editor with orange melody notes, gray ghost tracks, and the velocity lane](https://raw.githubusercontent.com/wiki/DixelU/SAFC/images/v1.9.1.0/editor.png)

*SAFC v1.9.1.0 development build, captured 31 August 2026. Track 1 (Melody) is active; the chord and bass tracks appear in gray. The status counts 52 notes across the document. [Download the demo MIDI](https://raw.githubusercontent.com/wiki/DixelU/SAFC/examples/SAFC-wiki-demo.mid).*

## Open, edit, and save

1. Click **MIDI Editor** in the main window, then **Load MIDI**.
2. Choose a track in the track list, or use **Next track / Prev track** to cycle through tracks containing notes.
3. Zoom into the area you want to edit. Select notes before moving them or applying a tool to a small region.
4. Use **Play** to listen from the beginning, or **Play from view** to start at the visible range's first tick.
5. Click **Save MIDI** or press **Ctrl+S** and choose a new filename. Both open a save dialog.

**Save before loading another file or closing SAFC.** Loading resets the document and undo history; do not rely on an unsaved-changes prompt. **Back** returns to the main merge interface. To merge your edits, save them and add the resulting file to the merge list.

## Tracks, channels, and drawing defaults

The active track's notes are colored; other tracks appear as gray *ghost notes*. A track is a file container, while a channel is part of a MIDI event. Several tracks can use the same channel.

- Select a track in the list or right-click a gray note to activate its track. If a note selection exists, the first right-click clears that selection.
- **Rename track** changes the active track's name.
- The numbered **1–16** buttons choose the channel for newly drawn notes. The selected channel has a brighter border.
- Clicking an unselected note on the active track selects it and picks up its length, velocity, and channel for subsequent drawing.
- **Alt+V** toggles ghost-note visibility. Hidden ghost notes cannot be used for right-click track switching.

Selecting a channel button does not move existing notes to that channel. Use **Alt+C** to assign the chosen channel to selected notes.

## Mouse controls

| Gesture | Action |
| --- | --- |
| Left-click empty piano-roll space | Draw a note on the active track using the current defaults and snap grid. |
| Left-drag empty space | Draw a note and extend its end; the picked-up note length is the minimum drawing length. |
| Left-click an unselected active-track note | Select it and copy its drawing defaults. |
| Left-drag a selected note | Move the selected notes in time and pitch. The edit is committed on release. |
| Alt while moving notes | Bypass movement snapping. |
| Shift+left-drag | Add notes in a rectangle to the selection. |
| Shift+Alt+left-drag | Remove notes in a rectangle from the selection. |
| Right-click with a selection | Clear the selection. |
| Right-drag across active-track notes, with no selection | Erase notes under the pointer. Use **Delete** for a selected group. |
| Right-click a gray note, with no selection | Activate that note's track. |
| Middle-drag the piano roll | Pan horizontally in time. |
| Mouse wheel over the piano roll | Zoom time around the pointer. |
| Mouse wheel over the piano keyboard | Zoom the pitch range around the pointer. |
| Middle-drag the piano keyboard | Scroll the pitch range. |
| Shift+wheel over the roll | Scroll the pitch range one semitone at a time. |

**Snap** cycles the drawing grid. Drawing a new note and moving existing notes are separate gestures: select the note first, then drag it to move it.

## Keyboard reference

Bring the editor to the front before using these shortcuts. Move the pointer over the roll if a text field or another control is receiving the key.

| Shortcut | Action |
| --- | --- |
| Space | Play from the visible start tick; stop if editor playback is active. |
| Delete | Delete selected notes. |
| Ctrl+S | Open the save dialog. |
| Ctrl+Z | Undo. |
| Ctrl+Y or Ctrl+Shift+Z | Redo. |
| Ctrl+C | Copy selected notes into the editor's internal clipboard. |
| Ctrl+V | Paste into the active track. |
| Ctrl+B | Duplicate the selected notes. |
| Ctrl+A | Select notes in the active track. |
| Ctrl+D | Clear selection. |
| Shift+C | Select notes on the current drawing channel within the active track. |
| Alt+C | Assign the current drawing channel to selected notes. |
| Ctrl+Up / Ctrl+Down | Transpose selected notes up/down one octave. |
| Alt+V | Show/hide inactive-track ghost notes. |
| Alt+U | Open Chopper. |
| Alt+Y | Open Flip. |
| Alt+W | Open Claw. |
| Alt+O | Open LFO. |

## Bottom lanes

Choose a lane with **Vel**, **Pitch**, **Pan**, **CCVol**, or **Tempo**. **Hide Lane / Show Lane** toggles the panel; drag its divider to resize it.

| Lane | Edited data |
| --- | --- |
| Vel | Note-on velocity. If notes are selected, painting targets that selection. |
| Pitch | Pitch-bend events for the current track and drawing channel. The audible bend range depends on the receiving synth. |
| Pan | Channel pan, CC10. |
| CCVol | Channel volume, CC7. This is separate from each note's velocity. |
| Tempo | The MIDI tempo map. Tempo affects the shared timeline, not only the active track. |

**Left-drag** paints values; **right-drag** draws a ramp. Read the value under the pointer in the status field. Over the **Tempo** lane, **Ctrl+wheel** zooms the BPM range, **Shift+wheel** pans it, and **Ctrl+Shift+wheel** resets it.

For generated modulation and note transformations, see [Editor Tools](Editor-Tools). LFO does **not** target the Tempo lane.

## Playback and MIDI output

The editor shares the [player's MIDI output](Simple-Player). To choose a synth, open the player from a selected MIDI in the main list, select the device, and stop player playback before returning to the editor.

Editor playback includes the current unsaved edits and does not require exporting a temporary MIDI. Restart playback to hear changes made after playback was prepared. The editor and player share one playback engine; they are not independent simultaneous players.

## File format and large-file limitations

- **Save to a different file.** The source remains memory-mapped while editing. Saving rebuilds a format-1 MIDI; it is not a byte-for-byte preservation operation.
- Notes are reconstructed and captured non-note events are written back. Event ordering and note-off encoding can change. Check the saved result with your target software.
- **SMPTE division is unsupported.** The loader substitutes 480 PPQ for SMPTE or zero division. This does not preserve SMPTE timing.
- **The loader processes at most 255 tracks.** A file with more tracks is not completely represented in the editor. Do not save it as a replacement for the original.
- Memory mapping avoids an extra input-file copy, but the editor still builds note/event data in memory. Saving and preparing playback also require additional memory; huge files are not free to load or export.
- Development builds after v1.9.0.0 use a sparse edit overlay to reduce work for small edits to large scores. This is an implementation improvement, not a guarantee for arbitrary multi-gigabyte files.

Documentation checked against [editor interaction code](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/SAFCGUIF_Local/midi_editor_viewer.h), [editor file I/O](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/SAFC_InnerModules/midi_editor.h), and the [GUI callbacks](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/_SAFC_.cpp). These are source checks, not a claim of testing every shortcut, synth, or file in the GUI.
