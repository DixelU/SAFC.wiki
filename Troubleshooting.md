# Troubleshooting

Before changing settings, keep the original MIDI and write each trial to a new output path. Record the SAFC version and whether you used the converter, player, editor, or CLI: they do not all use the same file-loading path.

## The interface is too small, or typing does nothing

Use **Alt+Up / Alt+Down** to change UI scaling. Click the inner window to bring it forward and hover the input field before typing. Most controls use hover-based keyboard interaction. Tooltips identify the compact checkboxes and buttons.

## The player or editor is silent

Check the [player's device list](Simple-Player), choose an available MIDI output, and check that device's volume and synth setup. Opening a MIDI in the player starts paused; press Play. Stop playback before changing devices.

Editor playback uses the same output selection. SAFC does not provide a separate editor synth selector, and choosing a MIDI output does not export an audio file.

## A dropped file replaced the player's MIDI instead of joining the merge list

In development builds after v1.9.0.0, dropping files while **Simple MIDI player** is the frontmost inner window sends the first non-empty filename to that player. Bring the main merge window to the front before dropping files you want to add to its list.

## The merged file sounds different

Review [Other MIDI settings](Other-MIDI-settings), particularly piano replacement and removal of controllers, pitch bends, tempos, or SysEx. Saved application defaults can affect newly added MIDIs. Recheck each file's settings rather than assuming every checkbox is disabled.

Also check channel conflicts: different tracks can share a channel, so program changes and controllers from one input can affect notes from another. Different PPQ values can be normalized, but that alone does not reconcile independent tempo maps.

## Files do not line up in time

Check the common output PPQ, each file's offset, and whether its offset is applied before or after PPQ conversion. The same numeric offset can mean a different delay in those two modes. See [MIDI concepts](~-Direct-cutoff-of-different-definitions-from-older-Manual.).

To change tempo while retaining event timing, read [Copy time map](MIDI-Info-Collector#tempo-remapping-with-copy-time-map). Merging without offsets starts files on the same timeline; it is not automatic end-to-end concatenation.

## Tracks or notes disappeared

Check selection start/length, Cut & Transpose, event-removal flags, the important-event filter, and track-collapse options. These can deliberately trim notes, discard track contents, or change track counts.

For the editor, check the active track and ghost-note visibility. Its loader processes at most 255 tracks, so files beyond that limit are not fully loaded. Never overwrite the source to investigate missing data.

## Loading is slow or memory usage is high

Use the 64-bit build for large files. The player and editor have different memory needs: the editor builds an editable note/event model even though its source file is memory-mapped. Saving, playback preparation, and whole-track tool previews can allocate additional data.

Start with a small selection for score tools and zoom into a limited area. A source-level optimization or a successful small-file test does not establish that a particular multi-gigabyte MIDI will load and save correctly.

## The output filename or CLI result is unexpected

Choose the merge destination after finishing list changes, then check the actual output. The checked GUI/CLI suffix logic can append another `.mid` to a name already ending in `.mid`. The [CLI guide](SAFC-CLI-%28Beta%29#known-limitations) documents this and other parser mismatches.

## Reporting a problem

Include the version or source commit, Windows version, build architecture, exact steps, and relevant settings. For playback issues, include the selected output device/synth. Attach a small reproducible MIDI if you can share it, or describe its size, track count, and timing division. Include the console error text where available.

Use the project's [issue tracker](https://github.com/DixelU/SAFC/issues). Do not publish private file paths or files you are not allowed to share.
