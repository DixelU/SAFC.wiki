# Simple Player

The embedded player reads MIDI events and sends them to an available Windows MIDI output or supported synth interface while displaying a piano-roll visualization. It is a MIDI player, not an audio renderer or a WAV exporter.

![Maximised player paused on the demo MIDI, with colored notes and output-device controls visible](https://raw.githubusercontent.com/wiki/DixelU/SAFC/images/v1.9.1.0/player.png)

*Player in the v1.9.1.0 development build, paused after briefly playing the [demo MIDI](https://raw.githubusercontent.com/wiki/DixelU/SAFC/examples/SAFC-wiki-demo.mid). The viewport-length slider is near its maximum. The device list reflects the capture machine, not a set of bundled synthesizers.*

## Open and play

1. Add a MIDI to the [main list](List-of-loaded-MIDIs) and select it.
2. Click **Play MIDI**. If several entries are selected, the player uses the first selected entry.
3. Wait for the initial scan. Opening a file starts paused so you can choose the output.
4. Choose a device from the list, then press **Play**.

The available names depend on your system; they can include Microsoft GS Wavetable and OmniMIDI. The source includes OmniMIDI KDMAPI support. Stop playback before changing the output device. The chosen device is also used by [editor playback](MIDI-Editor#playback-and-midi-output).

The player opens the source file. Per-file conversion filters in the merge list are not an automatic preview of the processed output; convert and open the result when checking those settings.

## Controls

| Control | Behavior |
| --- | --- |
| Play / Pause | Start or pause the currently opened MIDI. |
| Stop | Stop playback and release the current playback resources. Reopen the MIDI through **Play MIDI** to start a fresh run. |
| Viewport-length slider | Change the time span drawn in the visualization. This is not a playback-speed control. |
| Status field | Show reading progress or playback time. |
| Simulate lag / Allow unbuffered | Change how the visualization handles notes that are not fully buffered. |
| Device list | Choose the MIDI output or synth interface available on this system. |
| Maximise / Restore | Expand the player within SAFC or restore its previous layout. |
| Playback-position slider | Seek within the MIDI. |
| Overlaps drawn / Naive OR / R/t OR (Beta) | Cycle visualization overlap handling. These modes do not edit or remove notes from the MIDI file. |

## Drag-and-drop in development builds

**Added after v1.9.0.0:** when **Simple MIDI player** is the frontmost inner window, dropping files opens the first non-empty filename in the player and stops its previous playback. It is not a playlist import, and the drop does not add those files to the merge list.

Bring the main merge window forward before dropping files intended for conversion. Use **Load MIDI** to open a document in the editor.

## Memory and playback limits

The player uses memory-mapped input and buffering rather than the editor's complete editable note model. It still scans the file and needs memory for playback and visualization data. Loading time, note density, available memory, and the selected synth all affect the result; there is no blanket performance guarantee relative to other players.

If playback is silent or a device change is rejected, see [Troubleshooting](Troubleshooting#the-player-or-editor-is-silent).

## Earlier screenshots

| Embedded MIDI player in v1.7.0.0 |
| --- |
| <img alt="Embedded MIDI player in SAFC v1.7.0.0" src="https://github.com/user-attachments/assets/f5417650-9f38-4385-879e-41be1419cfc1" /> |

| Maximised player in v1.7.0.0 |
| --- |
| <img alt="Maximised MIDI player in SAFC v1.7.0.0" src="https://github.com/user-attachments/assets/f9fe56be-0403-4171-89f2-b55dd0db5716" /> |

These screenshots predate newer overlap controls and the editor.

Source reference: [player callbacks and device selection](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/_SAFC_.cpp), [playback implementation](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/SAFC_InnerModules/simple_player.h), and [visualization](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/SAFCGUIF_Local/simple_player_viewer.h).
