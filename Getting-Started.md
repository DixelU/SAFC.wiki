# Getting started

SAFC combines MIDI conversion and merging, a player, and a piano-roll editor. Start with a copy of a small MIDI so you can check the result before processing a large collection.

## Download and run

1. Open the [releases page](https://github.com/DixelU/SAFC/releases/latest). The latest published release checked on **6 September 2026** is [v1.9.0.0](https://github.com/DixelU/SAFC/releases/tag/v1.9.0.0). The [1.10 features](Whats-new-in-1.10) described below are in development and are not included in that download.
2. Download `SAFC64.7z` for 64-bit Windows, or `SAFC32.7z` for 32-bit Windows. Extract the archive before running the program.
3. Launch `SAFC.exe` without command-line arguments to open the GUI. Arguments select the separate [CLI mode](SAFC-CLI-%28Beta%29); a MIDI filename is not a GUI-open argument.

The main window contains smaller, draggable windows drawn by SAFC itself. Click a window to bring it forward. Hover input fields before typing, and hover controls to read their tooltips. Green checkboxes are enabled; red checkboxes are disabled. Use **Alt+Up / Alt+Down** to adjust interface scaling.

## Convert or merge MIDI files

1. Use **Add MIDIs** or drop files onto the main merge window.
2. Right-click a file in the [MIDI list](List-of-loaded-MIDIs) to open [Props. and sets.](Props.-and-sets.). Review its settings, including **Other settings**. Defaults can change instruments or discard events; do not assume a conversion preserves everything.
3. For an initial trial, leave tempo and offset unchanged and let SAFC choose a common PPQ. See [MIDI concepts](~-Direct-cutoff-of-different-definitions-from-older-Manual.) before changing timing.
4. Finish adding/removing files, then use **Save as...** to choose a new output path. List changes can reset the destination. The default is the first input filename followed by `.AfterSAFC.mid`.
5. Click **Start merging**. This also works with one MIDI when you only want conversion, filtering, or repair.
6. Wait for the [processing window](Merging) to finish. Check the actual output filename, then reopen the result and verify its timing, instruments, and notes in your intended player or editor.

Merging places files on a shared timeline; it does not automatically arrange them one after another. Use offsets for that. Files with independent tempo maps may also need tempo remapping before they play together as intended.

## Play a MIDI

In **upcoming 1.10**, open **Tools... → On-drive MIDI Player**, then **Browse...** in **Open MIDI or archive**. Choose a MIDI or supported archive and wait for it to open paused. Press **Play** to begin. To change the output after opening, press **Stop** first; **Pause** keeps the output locked. See [Simple Player](Simple-Player) for restarting and seeking.

Choose **SYNCore (embedded)** for built-in sound in a SYNCore-enabled build, or select an installed Windows MIDI output. **Settings... → SYNCore...** lets you load an SF2/SFZ bank or use the built-in sine instrument. See [SYNCore output](SYNCore-Output).

In **v1.9.0.0**, add a MIDI to the main list, select it, and use **Play MIDI**. That release sends events to an external MIDI output and has no embedded SYNCore or MP4 export.

## Export an MP4 (upcoming 1.10)

Open a MIDI in the player, then click **Render...**. Review the video and audio settings in **Player video render**, click **Render MP4**, and choose an output path. The result combines the piano-roll visualization with audio synthesized by SYNCore. It uses the player's source file; save editor changes and open that saved MIDI before rendering them. See the [MP4 export guide](MP4-Export) for requirements, audio setup, and cancellation.

## Edit notes

In **upcoming 1.10**, click **Tools... → Piano roll editor**, then **Load MIDI**. In v1.9.0.0, use the main **MIDI Editor** button. Choose the active track, select or draw notes, and use **Save MIDI** to write a separate output file. The editor has its own loaded document: edits are not automatically applied to entries in the merge list. Add the saved MIDI to that list if you want to merge it later.

Start with the [MIDI Editor guide](MIDI-Editor), particularly its mouse controls and file limitations. Synthesizer selection currently lives in the player and is shared with editor playback.

## Before using valuable or very large files

- Keep the original file and save to a different path. Loading another editor document clears its edit history.
- Check [editor limitations](MIDI-Editor#file-format-and-large-file-limitations), especially SMPTE timing and files with more than 255 tracks.
- Conversion and repair can discard information; a successfully written file is not proof that every event survived.
- If the result is unexpected, use [Troubleshooting](Troubleshooting) and change one setting at a time.
