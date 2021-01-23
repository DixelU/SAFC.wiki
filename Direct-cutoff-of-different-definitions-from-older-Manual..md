## This page contains some of the definitions and explanations on different important features of SAFC. 

- **PPQN**: `~Pulses per quarter note` i.e. maximum possible amount of minimal, non-zero length, non-overlapping notes in a single beat. Some apps also call it «MIDI Quality» and «Time base».
	
- **Offset**: - Shift of the midi from the real «beginning». Measured in «postprocessed» ticks i.e. is measured in *new* ticks of this particular MIDI.

- **Tempo**: - also known as BPM `~Beats per minute.`. Means exactly what it says.

- #### Following 3 definitions are talking about an early version of currently developed `Modules` that are supposed to be set up by some script. But for now these modules are set up by specific GUI-manipulated modules that are not even related to new kind of `Modules`. They're considered being legacy. 
  - *`Volume mapper`*: The module, allowing to surjectively convert volumes of the notes with using graphed interface. More is in GUI’s info.
  - *`Cut&Transpose tool`*: The module, allowing to cut notes out of specific range and transpose notes in MIDIs. More is in GUI’s info.
  - *`Pitch mapper`*: Currently unavailable module, allowing to surjectively convert pitch bending values in same fashion as volume-mapper.
	
- **`Sequence of events during merging`**: 
  - First stage of merging involves processing MIDIs one-by-one. There are a lot of stuff going on at this stage. Including PPQ recalculation, running status reversal, selection e.t.c. The result of this stage is called `remnant` and by default it'd be removed after final stage of the merge. *UPD: The remnant is completely normal MIDI file.*
  - Actual merge: It splits to two different threads of processing. «Inplace merge» and «Regular merge» modules check if there are MIDIs to merge by corresponding way. Result is correspondingly marked with postfix `I` or `R`. If both will be present - third stage will begin. Otherwise it stops as all midis will be merged. The result of this stage is also considered as remnant. 
  - Final merge: Just dumbs header-less inplace merge result at the end of regular's midi file with fixing track's count. Supposed to run way more faster than 2nd stage.

- **`«Inplace merge»`**: That’s brand new merge technique allowing to keep amount of tracks at the minimum. Globally saying, corresponding tracks are fused together into single track, allowing to keep tracks count being the maximum of tracks count in merged midis. 
	
- `«Important» events`: Non-meta events, plus end of track and tempo event.
	
- `Merge remnant`: Look up into `Sequence of events during merging`
	
- `«Selection»`: Allows to pass through **only** events within specified range. If there are notes right on the edge - they will be cut right on edge, passing only the part inside selection region.

## Additional features: 
- **SAFC** checks for note events being «finished». Which means that if there’s not enough note-on events, additional note-offs will be added to the end of the track. Also it checks if note-off event appears when there’s no corresponding note-on. Those will ignored, with corresponding warning massage printing-out. 

- Default save path is first MIDI’s file path (including filename and extension) + «.AfterSAFC.mid» postfix.
