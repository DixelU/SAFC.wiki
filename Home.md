# SAFC — Simple AF Complex

SAFC is a Windows MIDI converter and merger with an embedded MIDI player and piano-roll editor. It began as a tool for repairing difficult MIDI files and changing PPQ and tempo; combining MIDIs with different timebases grew out of that work.

The project is maintained as a legacy application. The current name, **Simple AF Complex**, reflects the player and editor added alongside the original converter.

<img width="128" height="128" alt="SAFC icon introduced in v1.6" src="https://github.com/user-attachments/assets/de6bcb09-5cf1-4491-a5b6-d724c00637dd" />

## Start here

**New to SAFC? Read [Getting started](Getting-Started).** Keep your original MIDIs and save processed or edited results to a different path.

| I want to… | Guide |
| --- | --- |
| Download and run SAFC | [Getting started](Getting-Started) · [Latest release](https://github.com/DixelU/SAFC/releases/latest) |
| Convert, repair, or merge files | [MIDI list](List-of-loaded-MIDIs) · [Per-file properties](Props.-and-sets.) · [Merging](Merging) |
| Understand PPQ, offsets, and tempo | [MIDI concepts](~-Direct-cutoff-of-different-definitions-from-older-Manual.) |
| Change note velocities or pitch ranges | [Volume map](Volume-Map) · [Cut and transpose](Cut-and-Transpose) |
| Filter events or handle unusual files | [Other MIDI settings](Other-MIDI-settings) · [MIDI quirks](Quricks-of-midi-standard) |
| Inspect timing and note activity | [MIDI Info Collector](MIDI-Info-Collector) |
| Listen to a MIDI | [Simple Player](Simple-Player) |
| Play a compressed MIDI or nested archive | [Compressed MIDI and archives](Simple-Player#compressed-midi-and-archives) |
| Choose a SoundFont or configure embedded audio | [SYNCore output](SYNCore-Output) |
| Export a piano-roll video with audio | [MP4 export (beta)](MP4-Export) |
| Edit notes, controllers, or tempo | [MIDI Editor](MIDI-Editor) · [Editor tools](Editor-Tools) |
| Run conversion from a script | [CLI (beta)](SAFC-CLI-%28Beta%29) |
| Adjust defaults or solve a problem | [Global settings](Global-Settings) · [Troubleshooting](Troubleshooting) |
| Build the program or update these pages | [Building from source](Building-from-Source) · [Maintaining the wiki](Maintaining-the-Wiki) |

## Version scope

The latest published release checked on **6 September 2026** is [v1.9.0.0 — Embedded MIDI Editor](https://github.com/DixelU/SAFC/releases/tag/v1.9.0.0). **Version 1.10 is upcoming**, and its new controls and workflows are documented in [What's new in 1.10](Whats-new-in-1.10).

The 1.10 review uses development commit [`e863e16`](https://github.com/DixelU/SAFC/commit/e863e1680b59d3f357e2f356d27f818c4afed96e) and the maintainer's pending synth and render fixes, identified in the [documentation baseline](Maintaining-the-Wiki#documentation-baseline). Screenshots still show the **v1.9.1.0 development build** captured on 31 August, or explicitly captioned older versions. They do not show the new Tools menu, SYNCore setup, or MP4 dialog. The guides describe checked source behavior and known limitations; they are not a guarantee that every MIDI or output device has been tested.

<a id="2-gui-interactions"></a>

## How the interface works

SAFC draws its own smaller windows inside the main application window. Drag their title bars to move them, and click a window to bring it to the front. They cannot be detached into separate Windows desktop windows.

- Most controls receive keyboard input while hovered. Move the pointer over an input field before typing.
- Checkboxes are colored squares: **green = enabled**, **red = disabled**.
- Hover buttons, fields, and checkboxes to read their tooltips.
- Use **Alt+Up / Alt+Down** to change UI scaling.
- **Global settings** establishes defaults for newly added MIDIs. Each file also has its own settings; review both when a conversion gives an unexpected result.

<a id="1-introduction"></a>

## Main merge window reference

The list holds conversion inputs. Left-click selects or deselects entries; right-click opens a file's properties. The surrounding controls add/remove files, apply global timing changes, remove processing modules, choose the output path, and start conversion.

**In upcoming 1.10**, open **Tools...** to reach **On-drive MIDI Player** or **Piano roll editor**. The player can open a file directly without adding it to the conversion list. The older screenshot below still shows the previous player and editor buttons.

![SAFC main window with the demo MIDI selected and converter, player, and editor controls visible](https://raw.githubusercontent.com/wiki/DixelU/SAFC/images/v1.9.1.0/main.png)

*Main window in the v1.9.1.0 development build, captured 31 August 2026. [Download the demo MIDI](https://raw.githubusercontent.com/wiki/DixelU/SAFC/examples/SAFC-wiki-demo.mid) or see the [editor](MIDI-Editor) and [player](Simple-Player) views of the same file.*

<details>
<summary>Earlier main-window illustrations</summary>

These are the illustrations from the original wiki introduction, retained as a reference for the converter layout. They do not show every newer control.

<img width="740" height="746" alt="Earlier SAFC main merge window" src="https://github.com/user-attachments/assets/67f79d54-ce08-42ae-bfb2-0699a887d946" />

![Earlier main window with control groups numbered](https://github.com/user-attachments/assets/eea7ae2b-8e83-4615-a022-857d0cd3af00)

| Group | Purpose |
| --- | --- |
| 0 | [List of loaded MIDIs](List-of-loaded-MIDIs). |
| 1 | Add MIDIs, remove selected entries, or clear the list. |
| 2 | Apply global PPQ, offset, or tempo changes. |
| 3 | Remove processing modules from inputs. |
| 4 | [Settings](Global-Settings) and output destination. |
| 5 | [Start merge](Merging). |

</details>

Project links: [source repository](https://github.com/DixelU/SAFC), [releases](https://github.com/DixelU/SAFC/releases), and [issue tracker](https://github.com/DixelU/SAFC/issues).
