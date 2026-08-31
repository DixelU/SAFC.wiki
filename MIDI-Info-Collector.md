# MIDI Info Collector

Right-click a file in the [main MIDI list](List-of-loaded-MIDIs), then click **Collect info** in [Props. and sets.](Props.-and-sets.). Collection starts immediately. Wait for it to finish before exporting data or copying the time map.

![MIDI Info Collector after scanning the four-track demo, with tempo and polyphony graphs enabled](https://raw.githubusercontent.com/wiki/DixelU/SAFC/images/v1.9.1.0/midi-info.png)

*Collector in the v1.9.1.0 development build. **Graph A** shows the demo's tempo change; **Graph B** shows polyphony. The lower NPS panel remained **Graph disabled** during this capture, even after collection finished.*

## What it shows

The collector reads the MIDI's tracks and builds timing and note-activity information. Its graphs include tempo, polyphony, and notes per second. The status area shows collection progress and the track count found during parsing.

Use the tempo graph to locate tempo changes and note-activity graphs to investigate dense sections. A spike alone is not proof that a file is corrupt or that a particular synth will fail.

## Controls

| Control | Purpose |
| --- | --- |
| Enable/Disable graph A | Show or hide the tempo graph. |
| Enable/Disable graph B | Show or hide the polyphony graph. |
| Export Tempo | Export the tempo data. |
| Export all | Export the collector's combined per-tick data. |
| `.csv` / `.atraw` | Choose the format for Export all. Use CSV for ordinary spreadsheet analysis. |
| Delimiter | Set the CSV separator; the default shown is `;`. Choose the same separator when importing the file. |
| Integrate ticks | Convert the minutes/seconds/milliseconds input into a tick position. |
| Integrate time | Convert the tick input into elapsed time. |
| Copy time map | Attach the collected timing map to the MIDI's conversion settings. |

Tick/time conversion follows the tempo map, so it is useful when a file changes tempo and a single BPM calculation would be wrong.

## Tempo remapping with Copy time map

Changing a tempo value alone changes playback timing. SAFC also has a conversion path that uses the original timing map to remap event ticks onto a new constant-tempo timeline.

1. Open **Collect info** for the MIDI you want to convert.
2. Wait for collection to finish, then click **Copy time map**.
3. Back in the file's properties, check that **Time map status** is **Present**.
4. Set the target tempo to a value greater than **3 BPM**, apply the settings, and convert to a new file.

A copied time map plus a tempo override above 3 BPM enables the remapping path. Without a time map, the tempo override only replaces tempo values. Tick rounding can still change the result slightly, so compare the output's duration and event timing before using it in a merge.

The copied time map belongs to that file's conversion settings. It is not the editor's Tempo lane or an automatic synchronization of every MIDI in the merge list.

Source reference: [collector and conversion callbacks](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/_SAFC_.cpp), [collector data](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/SAFC_InnerModules/single_midi_info_collector.h), and [processing transforms](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/SAFC_InnerModules/single_midi_processor_2.h).
