# What's new in 1.10

**Upcoming development version, reviewed 6 September 2026.** The latest published release remains [v1.9.0.0](https://github.com/DixelU/SAFC/releases/tag/v1.9.0.0). This page describes the current 1.10 work; it is not a release announcement or a promise that every development detail will ship unchanged. See the [documentation baseline](Maintaining-the-Wiki#documentation-baseline).

## Finding the player and editor

The main **Tools...** button opens **MIDI utilities**, with **On-drive MIDI Player** and **Piano roll editor**. The player opens its own source file through **Open MIDI or archive → Browse...**. You no longer need to add a playback-only file to the merge list. Older wiki screenshots show the previous direct **Play MIDI** and **MIDI Editor** buttons.

## MIDI and archive playback

One [Simple Player](Simple-Player) handles ordinary MIDI and prepared compressed sources. XZ, ZIP, 7z, GZip, and BZip2 sources, including supported nested layers, can be prepared for playback without writing a full uncompressed MIDI first. Preparation uses temporary disk storage and takes time; it is not instant playback or a zero-memory mode. Archives select one matching entry rather than becoming playlists.

The player buffers upcoming events and visualization notes, provides a visible start lead-in, and applies a seek after you release the position slider. Dragging files onto the frontmost player or source dialog opens the first file there. The editor and conversion list continue to have separate documents and input paths.

## Embedded SYNCore sound

[SYNCore output](SYNCore-Output) adds sound inside SAFC, with a built-in sine instrument and support for an SF2/SFZ bank. The selected output is shared by player playback, editor playback, and note audition.

Use **Settings... → SYNCore...** for the bank, synthesis rate, buffer size, cohort limit, render threads, phase mode, gain, and limiter. Preferences are saved between runs. Stop playback before changing them. Embedded sound is optional at build time; builds without it retain external MIDI outputs.

## MP4 export (beta)

**Render...** in the player opens the new [video export dialog](MP4-Export). Its **Render MP4** button writes an H.264 piano-roll video with stereo AAC audio from SYNCore, with controls for dimensions, frame rate, bitrate, visible time span, and tail. The dialog shows a preview and rendering progress and allows cancellation.

Export uses the opened player source and snapshots sound settings at the start. Save editor changes and open the saved file to include them. Choosing a Windows MIDI output for live playback does not record that device into the MP4. The current pending update also carries the player's overlap display mode into the render preview and exported video.

## Other changes to know about

- Editor saving now supplies `.mid` as the default extension when a filename has none.
- File dialogs use the newer Explorer-style layout with the legacy hook removed.
- Background-worker shutdown, collector cancellation, and merge failure reporting were revised. A merge error should be checked before using its output.
- [Source builds](Building-from-Source) now include the SYNCore submodule and its nested utility dependency. Both CMake entry points include current player and renderer sources; zstd is an explicit dependency of the archive cache.

The original conversion, PPQ, tempo-remapping, velocity-map, and editor-tool guides still apply unless a page states otherwise. Existing screenshots remain versioned historical examples. No performance comparison or new screenshot set is claimed by this update.
