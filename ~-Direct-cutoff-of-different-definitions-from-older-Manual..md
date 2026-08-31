# MIDI concepts and conversion behavior

This reference keeps the original manual page's URL and headings so older links remain usable. For a first conversion, start with [Getting started](Getting-Started).

## **PPQN**
**PPQN / PPQ** means pulses (ticks) per quarter note. At 480 PPQ, a quarter note spans 480 ticks and a sixteenth note spans 120 ticks. It describes timing resolution, not audio quality. Raising PPQ does not recover timing detail that was absent from the input.

PPQ conversion rescales event ticks to a new timebase. For a merge, use a common output PPQ for all inputs. SAFC normally derives a common value from the maximum input PPQ; per-file overrides and global controls can change it. Tempo maps still need separate consideration.
	
## **Offset**
A shift of the file on the output timeline. The switch next to the offset determines its units:

- **After PPQ conversion:** the offset is measured in output ticks.
- **Before PPQ conversion:** the offset is measured in input ticks and is rescaled with them.

For an input at 480 PPQ converted to 960 PPQ, an offset of 480 means half a quarter note when applied after conversion, or one quarter note when applied before it. Check the switch rather than relying on old default descriptions; saved settings can change it. Negative offsets can trim events before the output start.

## **Tempo**
Tempo is commonly shown as BPM, with MIDI tempo events specifying microseconds per quarter note. At a constant 120 BPM, one quarter note lasts half a second. With tempo changes, converting ticks to seconds requires the complete tempo map.

The converter enables its tempo override for values **greater than 3 BPM**. Zero leaves the original values alone unless tempo events are filtered separately. Replacing tempo values changes playback timing. To remap ticks using the original timing map, use [Collect info → Copy time map](MIDI-Info-Collector#tempo-remapping-with-copy-time-map) before setting the target tempo.

Merging files with different PPQ values does not automatically preserve several independent tempo maps on one shared timeline.

## *`Volume mapper`*
Maps incoming note velocities to new velocities using a piecewise linear graph. This changes note velocity, not channel volume or an audio waveform. See [Volume Map](Volume-Map).

## *`Cut&Transpose tool`*
The module, allowing to cut notes out of specific range and transpose notes in MIDIs. More is in GUI’s info.

## *`Pitch mapper`*
Currently unavailable module, allowing to surjectively convert pitch bending values in same fashion as volume-mapper.
	
## **`Sequence of events during merging`**
  - First stage of merging involves processing MIDIs one-by-one. Includes PPQ recalculation, filtering, internal data transformation e.t.c. The result of this stage is called `remnant` file and by default it'd be removed after final stage of the merge. Do note that this file is a valid MIDI file.
  - R/I merge: Performs two kinds of merge at the same time. «Inplace merge» and «Regular merge».
    Modules check if there are MIDIs to merge in corresponding ways. The result is correspondingly marked with postfix `I` or `R`. If both will be present - third stage will begin. Otherwise it stops as all midis will be merged. The result of this stage is also considered as a remnant. 
  - Final merge: Just dumps header-less inplace merge result at the end of regular's midi file with fixing track's count. Supposed to run way faster than second stage.

## **`«Merge remnant»`**
Temporary files created during processing They normally have a postfix of `[number]_.mid`. Two additional remnant types exist:
- **Inplace merge remnant** — postfix `.I`
- **Regular merge remnant** — postfix `.R`

## **`«Inplace merge»`**
A merge technique that minimizes the output track count. The first tracks of every MIDI are combined into one track, then the second tracks, then the third, and so on. If a MIDI runs out of tracks, it is ignored while others continue. The output has as many tracks as the input with the most tracks.

## What Events Does SAFC Count as "Important"?
The configurable **important-event filter** determines whether processed track content contains any enabled event category. If no qualifying event is found, that track's buffered content is cleared. This is separate from deleting individual event types. See [Other MIDI settings](Other-MIDI-settings#important-event-filter) for the categories and the misleading historical label **piano**, which means note events.
	
## `«Selection»`
Restricts processing to a tick range. Notes crossing its boundaries can be clipped to the retained region; events outside it are filtered. The processor also carries relevant prior controller state to the selection boundary. A negative selection length disables a finite end limit; use start 0 and length -1 for the unrestricted range. This conversion range is separate from selecting notes in the editor.

## Additional features: 
- **SAFC** checks for note events being «finished». Which means that if there’s not enough note-off events to finish every active note, additional ones will be added to the end of the track. It also checks if note-off event appears when there’s no corresponding note-on. Those events will ignored, with corresponding warning massage being printed out. 

- Default save path is first MIDI’s file path (including filename and extension) + `.AfterSAFC.mid` postfix.

Source reference: [settings construction](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/_SAFC_.cpp) and [processing transforms](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/SAFC_InnerModules/single_midi_processor_2.h).
