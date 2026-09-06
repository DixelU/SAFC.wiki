# Troubleshooting

Before changing settings, keep the original MIDI and write each trial to a new output path. Record the SAFC version and whether you used the converter, player, editor, or CLI: they do not all use the same file-loading path.

## The interface is too small, or typing does nothing

Use **Alt+Up / Alt+Down** to change UI scaling. Click the inner window to bring it forward and hover the input field before typing. Most controls use hover-based keyboard interaction. Tooltips identify the compact checkboxes and buttons.

## The player or editor is silent

Check the [player's device list](Simple-Player), choose an available output, and check its volume and synth setup. Opening a MIDI in the player starts paused; press Play. Stop playback before changing devices.

In **1.10**, **SYNCore (embedded)** is an in-process synth. Open **Settings... > SYNCore...** and check its status and selected bank. Wait for bank preparation to finish; playback waits until the output is ready. If a saved bank was moved or no longer loads, stop playback and choose it again, or select **Built-in sine** to check basic audio output. The built-in sine is a test instrument, so it will not sound like a full instrument bank. See [SYNCore Output](SYNCore-Output).

Editor playback and note audition use the same output selection. SAFC does not provide a separate editor synth selector. [MP4 export](MP4-Export) renders audio separately through SYNCore; it does not record an external WinMM synth.

## SYNCore settings are unavailable, or dense playback falls behind

If **SYNCore...** and **SYNCore (embedded)** are missing, the application was built without SYNCore. See [Building from Source](Building-from-Source) for the required submodules and build options.

Use **Stop** before changing the bank, sample rate, buffering, or other synthesis preferences. **Pause** keeps the playback session active and does not unlock these settings. **Apply and save** validates the fields; the accepted ranges and meanings are listed in [SYNCore Output](SYNCore-Output).

For **invalid live playback options**, also check the buffer against the live backend limits: at least **512 frames** and at most **sample rate × 30**, within the dialog's own range. The dialog currently accepts some values outside those live limits; see [SYNCore settings](SYNCore-Output#settings).

In the pending 1.10 working-tree changes beyond `e863e16`, SYNCore delivery waits for queue capacity during very dense file playback. Sustained overload can therefore delay playback. Use **Stop** or **Pause** to interrupt playback, and compare a smaller passage with the same bank and settings. A successful load does not establish that a score can be synthesized at full speed. See [the documentation baseline](Maintaining-the-Wiki) for the distinction between committed and pending changes.

## A dropped file replaced the player's MIDI instead of joining the merge list

In the upcoming **1.10**, dropping files while **Simple MIDI player** or **Open MIDI or archive** is the frontmost inner window sends the first non-empty filename to playback. Bring the main merge window to the front before dropping files you want to add to its list.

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

## An archive will not play, or SAFC chose a different file inside it

Open **Tools... > On-drive MIDI Player** to reach **Open MIDI or archive**, then use **Browse...** or drop the source there. See [Simple Player](Simple-Player). Archive preparation uses a separate loader from the editor and merge tools.

- The player recognizes MIDI data wrapped in XZ, ZIP, 7z, gzip, or bzip2, including nested combinations, with a maximum of 16 decoded layers. Extract deeper nesting first.
- At each archive layer it selects the first regular entry with a supported MIDI/archive suffix; it does not offer an archive-member picker. Extract the intended MIDI first when the archive has several candidates. A file merely renamed to `.mid` is not necessarily a valid MIDI stream.
- **SMPTE-time MIDI is not supported by the compressed player yet** is a timing-format limitation. Extracting the file does not convert its timing division.
- **Unable to create/open/write compressed MIDI page cache** requires checking free space and write access in Windows' temporary directory. Nested 7z data may also need a temporary seekable archive cache. Preparation trades some RAM use for temporary disk use; leave the caches available while the source is open or rendering.

If decompression or MIDI parsing fails, retain the exact message. The message may distinguish a damaged archive, an unsupported stream, and a malformed MIDI event.

## MP4 rendering fails, or its sound differs from live playback

Open a MIDI in the player, or finish preparing its archive source, before clicking **Render...**. To export editor changes, save them and reopen that file in the player. See [MP4 Export](MP4-Export) for the complete workflow.

- **This SAFC build does not include embedded SYNCore** requires a build with SYNCore enabled.
- The audio uses the saved SYNCore bank and synthesis preferences, even if live playback uses an external MIDI device. Choose the intended bank in **Settings... > SYNCore...** before rendering.
- Validation errors identify the setting or destination to correct. Use an existing writable output directory and an `.mp4` filename, distinct from the MIDI source and sound bank.
- A **Steals** count or cohort-limit warning means synthesis reached its cohort capacity. Review the **Cohort ceiling** setting and rerender if the audible result loses voices; increasing it can increase memory and rendering work.
- A software OpenGL fallback warning means the renderer used software graphics. A failure to create the offscreen surface or read frames is a graphics issue; include the graphics driver and exact error in a report.
- Media Foundation failures include an operation and hexadecimal error code. Include both, along with resolution, FPS, and audio settings, when reporting an encoding failure.

The exporter writes a temporary MP4 beside the destination and replaces the destination only after successful completion. A failed or cancelled render does not publish a partial replacement. Keep enough free space for that temporary output.

## The output filename or CLI result is unexpected

Choose the merge destination after finishing list changes, then check the actual output. The checked GUI/CLI suffix logic can append another `.mid` to a name already ending in `.mid`. The [CLI guide](SAFC-CLI-%28Beta%29#known-limitations) documents this and other parser mismatches.

The 1.10 editor save dialog supplies `.mid` when no extension is entered. It does not use the merge/CLI's additional suffix step. Choose a new filename when testing an editor save.

## Reporting a problem

Include the version or source commit, Windows version, build architecture, exact steps, and relevant settings. For playback issues, include the selected output device/synth and, for SYNCore, the bank and synthesis preferences. For archives, include the nesting formats and chosen member. For MP4 export, include the render status/error and export settings. Attach a small reproducible MIDI if you can share it, or describe its size, track count, and timing division. Include the console error text where available.

Use the project's [issue tracker](https://github.com/DixelU/SAFC/issues). Do not publish private file paths or files you are not allowed to share.
