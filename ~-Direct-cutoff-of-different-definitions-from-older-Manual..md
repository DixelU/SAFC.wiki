This page contains some of the definitions and explanations on different important features of SAFC from the old manual. 

## **PPQN**
`~Pulses per quarter note` - i.e. maximum possible amount of minimal, non-zero length, non-overlapping notes in a single beat. Some apps also call it «MIDI Quality» and «Time base». Can be changed manually in per-MIDI settings and globally by clicking «Global PPQN».
	
## **Offset**
Shift of the midi from the start. By default is calculated in original ticks (before PPQ change). May be switched to be calculated to "new ticks" - next to the offset field.

## **Tempo**
Also known as BPM `~Beats per minute.`. Means exactly what it says. 

## *`Volume mapper`*
The module, allowing to surjectively convert volumes of the notes with using graphed interface. More is in GUI’s info.

## *`Cut&Transpose tool`*
The module, allowing to cut notes out of specific range and transpose notes in MIDIs. More is in GUI’s info.

## *`Pitch mapper`*
Currently unavailable module, allowing to surjectively convert pitch bending values in same fashion as volume-mapper.
	
## **`Sequence of events during merging`**
  - First stage of merging involves processing MIDIs one-by-one. Includes PPQ recalculation, filtering, internal data transformation e.t.c. The result of this stage is called `remnant` file and by default it'd be removed after final stage of the merge. Do note that this file is a valid MIDI file.
  - R/I merge: Performs two kinds of merge at the same time. «Inplace merge» and «Regular merge» modules check if there are MIDIs to merge in corresponding to their names way. Result is correspondingly marked with postfix `I` or `R`. If both will be present - third stage will begin. Otherwise it stops as all midis will be merged. The result of this stage is also considered as a remnant. 
  - Final merge: Just dumps header-less inplace merge result at the end of regular's midi file with fixing track's count. Supposed to run way more faster than 2nd stage.

## **`«Merge remnant»`**
Temporary files created during processing They normally have a postfix of `[number]_.mid`. Two additional remnant types exist:
- **Inplace merge remnant** — postfix `.I`
- **Regular merge remnant** — postfix `.R`

## **`«Inplace merge»`**
A merge technique that minimizes the output track count. The first tracks of every MIDI are combined into one track, then the second tracks, then the third, and so on. If a MIDI runs out of tracks, it is ignored while others continue. The output has as many tracks as the input with the most tracks.

## What Events Does SAFC Count as "Important"?
All non-meta events, plus end-of-track and tempo events.
	
## `«Selection»`
Allows to pass through **only** events within specified range. If there are notes right on the edge - they will be cut right on edge, passing only the part inside selection region. In order to restore the control change states, the latest (compared to the begining of the selection) CC events are moved to the border of the said selection.

## Additional features: 
- **SAFC** checks for note events being «finished». Which means that if there’s not enough note-off events to finish every active note, additional ones will be added to the end of the track. It also checks if note-off event appears when there’s no corresponding note-on. Those events will ignored, with corresponding warning massage being printed out. 

- Default save path is first MIDI’s file path (including filename and extension) + `.AfterSAFC.mid` postfix.
