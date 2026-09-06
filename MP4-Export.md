# MP4 Export

**Upcoming 1.10 / beta:** the [Simple Player](Simple-Player) can render its piano-roll visualization to an MP4 file with H.264 video and stereo AAC audio from [embedded SYNCore](SYNCore-Output). This page describes the 1.10 development implementation, including the pending change that copies the player's overlap mode into the export.

## Requirements

- A Windows SAFC build with embedded SYNCore enabled. A build made with `SAFC_ENABLE_SYNCORE=OFF`, or without the SYNCore dependency, cannot export MP4. See [Building from Source](Building-from-Source).
- Windows Media Foundation and an available encoder configuration for the requested H.264/AAC output, plus a working OpenGL context for drawing the frames. Passing SAFC's numeric validation does not guarantee that the installed encoder accepts every resolution and frame rate combination.
- A MIDI opened in the player, or an archive whose MIDI preparation has finished. Use the [player's MIDI/archive workflow](Simple-Player) first.
- An existing output folder with space for the rendered video. A custom sound bank is optional: SYNCore uses its built-in sine instrument when no bank is selected.

The exporter uses the embedded renderer directly; choosing a different live MIDI output does not change the sound source used by MP4 export.

## Render a video

1. Open the intended MIDI or prepared archive in the **Simple MIDI player**. Playback does not need to be running.
2. If you need to change the sound, press **Stop** first, then open **Settings... > SYNCore...** to choose the bank and synthesis settings. Click **Apply and save** for changed preferences. Pausing alone keeps the playback lock. See [SYNCore Output](SYNCore-Output) for the controls.
3. Choose the player's overlap mode: **Overlaps drawn**, **Naive OR**, or **R/t OR (Beta)**. In the upcoming overlap update, the chosen mode is copied when the render starts and is used by both the render preview and the saved video.
4. Click **Render...** in the player to open **Player video render**.
5. Set the video and audio fields below. **Apply** saves them without starting a render; **Render MP4** also saves the entered settings.
6. Click **Render MP4**, choose the destination, and confirm the save dialog. The output must use the `.mp4` extension; SAFC adds it when no extension is supplied.
7. Wait for **Done**. The status also reports the written video and audio frame counts and any completion warning.

The render covers the source from the beginning, with a fixed three-second lead-in and the configured tail. The player's current playback position does not select an export range. For a converted or edited result, save that MIDI and open it in the player before exporting.

## Settings and defaults

There is no preset selector in the current dialog. Edit the fields directly; the defaults below are the initial values before saved preferences are restored.

| Field | Default | Accepted values and meaning |
| --- | --- | --- |
| **Width** | 1280 | Output width in pixels; an even integer from 16 to 8192. |
| **Height** | 720 | Output height in pixels; an even integer from 16 to 8192. |
| **FPS** | 60 | Integer frame rate from 1 to 240. |
| **Visible sec** | 4.2 | Time span shown by the piano roll, from 0.25 to 60 seconds. This is independent of the live player's viewport-length slider. |
| **Video kbps** | 12000 | Requested H.264 bitrate, from 64 to 250000 kbps. |
| **AAC kbps** | 192 | Exactly 96, 128, 160, or 192 kbps. |
| **AAC Hz** | 48000 | Exactly 44100 or 48000 Hz for the encoded audio. |
| **Tail sec** | 2.0 | Additional time after the MIDI duration, from 0 to 60 seconds, allowing note releases to continue. |

For example, a 1920 × 1080 export is entered as **Width = 1920** and **Height = 1080**; it is not a separate preset. Keep decimal values finite and within the listed ranges. Invalid entries produce a warning instead of starting a render.

Settings are saved between runs. Reopening the dialog restores saved values, so use **Apply** before closing it if you want to keep edits without rendering.

## Embedded audio and captured settings

The SYNCore summary in the render dialog shows the selected bank, synthesis sample rate, buffer size, cohort ceiling, render-thread setting, phase mode, output gain, and limiter state. Change these in **Settings... > SYNCore...**; the MP4 dialog's **Apply** button saves only its own render fields.

SYNCore renders audio at its configured synthesis sample rate. **AAC Hz** is a separate output setting: Media Foundation resamples the PCM when the two rates differ. Export uses the saved bank and synthesis preferences even when the live player is set to WinMM or KDMAPI.

The bank path, synthesis preferences, video settings, and player overlap mode are copied for the job after the destination is chosen. Later control changes apply to subsequent renders. Keep the source and the selected bank files available while the job loads them.

Overlap handling affects the drawn notes, not the MIDI events or synthesized audio. Export uses its own **Visible sec** value and disables simulated visualization lag.

## Progress and cancellation

The preview shows frames produced by the exporter. Its cyan bar tracks video and its yellow bar tracks audio. The status displays available audio, video, and event percentages, and may show synthesis threads, current/peak voices and cohorts, cohort steals, and parallel rendering counters.

Audio and video are processed concurrently, so their percentages can differ and the displayed stage can alternate. Wait through **Finalizing MP4** until **Done** before using the destination file. Render stages identify whether OpenGL is accelerated or using a software fallback, and whether drawing uses an FBO or a backbuffer fallback; these describe the frame renderer, not the H.264 encoder.

**Cancel** requests cancellation and changes the status to **Cancelling...**, followed by **Render cancelled** when the job stops. Closing **Player video render** also requests cancellation. Only one export runs at a time.

SAFC writes a temporary `.safc-part-...mp4` beside the destination and replaces the destination only after successful finalization. A normally cancelled or failed render removes that temporary output and preserves any existing destination. An overwrite confirmation therefore applies to the completed result.

## Limits and troubleshooting

- **Prepared archives:** preparation must finish before export. Export reads the prepared event cache with independent audio and video cursors; the [archive preparation restrictions](Simple-Player) still apply, including the nesting limit and lack of SMPTE-time MIDI support in that path. Plain-MIDI export has a separate parser and supports SMPTE timing.
- **Source size:** plain-MIDI export reads the file into memory for analysis. Prepared archive export uses its temporary event cache; it still needs disk space and memory for the cache, sound bank, synthesis, and frames.
- **Bank loading:** supported bank extensions are `.sf2` and `.sfz`. If export reports that the bank path is unsupported by the loader, use a location representable in the Windows system code page. An unreadable or empty bank fails the render.
- **Cohort warning:** a completed export can warn that SYNCore reached its cohort limit and stole cohorts. Review the audio and the **Cohort ceiling** setting in [SYNCore Output](SYNCore-Output); the warning means the synthesis limit was reached, even though the MP4 was written.
- **OpenGL fallback warning:** completion may report that frames used software OpenGL. A fallback warning is distinct from **Render failed**.
- **Unavailable export:** “This SAFC build does not include embedded SYNCore” means the build lacks the export backend. Selecting a Windows MIDI device does not enable it.
- **Output errors:** use an existing writable folder and a `.mp4` filename. SAFC rejects attempts to overwrite the MIDI source or the selected sound bank. Encoder, OpenGL, allocation, and file errors appear under **Render failed**.

This dialog exports a complete MP4 with its SYNCore audio track. It has no clip-range, silent-video, external-audio, or standalone WAV control.

Source baseline: [render dialog](https://github.com/DixelU/SAFC/blob/e863e1680b59d3f357e2f356d27f818c4afed96e/_SAFC_/SAFCGUIF_Local/player_video_render_ui.cpp), [export implementation](https://github.com/DixelU/SAFC/blob/e863e1680b59d3f357e2f356d27f818c4afed96e/_SAFC_/SAFC_InnerModules/simple_player_video_export.cpp), and [export regression coverage](https://github.com/DixelU/SAFC/blob/e863e1680b59d3f357e2f356d27f818c4afed96e/_SAFC_/tests/player_video_export_tests.cpp). The overlap-mode snapshot described above is a pending 1.10 working-tree change beyond that commit.
