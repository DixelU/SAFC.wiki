# SYNCore output

**Upcoming in 1.10:** builds with embedded SYNCore can synthesize the [player](Simple-Player) and [MIDI editor](MIDI-Editor#playback-and-midi-output) directly through Windows audio. **SYNCore (embedded)** appears alongside the installed Windows MIDI outputs. Its setup button is shown only in builds that include SYNCore; see [Building from source](Building-from-Source) for the optional dependency.

## Choose a sound bank

1. Stop player or editor playback. Pausing is not sufficient for changing the output, bank, or synthesis preferences.
2. Open **Settings... → SYNCore...** from the main window.
3. In **SYNCore setup**, click **Choose SF2/SFZ...** and select a SoundFont 2 (`.sf2`) or SFZ (`.sfz`) bank. This also selects **SYNCore (embedded)** as the shared MIDI output.
4. Alternatively, click **Built-in sine** to clear the bank path and select SYNCore's test sine instrument.
5. Return to the player or editor and start playback. A stopped player source first reopens paused; press Play again to resume it.

The built-in sine instrument is a test sound, not a bundled General MIDI sound bank. SF2 bank-select and program-change events select presets in the loaded bank. The result depends on the bank and the engine's supported SF2/SFZ features.

The selected output, bank path, and saved preferences are shared by player playback, editor playback, and editor note audition. SYNCore uses the Windows default multimedia audio output chosen when its session starts; SAFC's setup does not contain a separate audio-endpoint picker.

## Settings

Edit the fields, then click **Apply and save** while stopped. Successful changes are stored in SAFC's Windows registry preferences. Changing the bank or applying preferences can reopen SYNCore if its output is already open, including loading/preparing the bank again.

| Label | Default | UI-accepted range / meaning |
| --- | --- | --- |
| Sample rate | 48000 | 8000–192000 Hz. Requested synthesis sample rate. |
| Buffer frames | 4096 | 256–1048576 audio frames of render-ahead buffering. At 48000 Hz, 4096 frames is about 85 ms; total audible latency includes additional processing and Windows audio buffering. |
| Cohort ceiling | 4096 | 1–1048576 physical synthesis cohorts. A cohort groups compatible voices for mixing; this is not a MIDI-note count or a process-memory ceiling. |
| Render threads | 0 | 0–64. **0** selects the automatic thread count; **1** uses one rendering lane. |
| Gain (dB) | -12 | -60 to +12 dB output gain. |
| Phase: Coherent | Coherent | Click to cycle **Coherent**, **Random polarity**, **Analytic**, **Smooth field**, and **Independent bins**. |
| Limiter | Enabled | Enable SYNCore's -1 dB sample-peak limiter. |

These are defaults for a fresh configuration, not values forced over your saved settings. The fields accept a range of workloads; maximum values are not performance recommendations.

**Live buffering has an additional backend constraint:** at the current 256-frame render block size, **Buffer frames** must be at least **512**, and no greater than **Sample rate × 30**, while staying within the dialog's range. For example, 256 frames passes the dialog's numeric check but fails live startup with **invalid live playback options**; at 8000 Hz, the backend maximum is 240000 frames. MP4 rendering uses a separate offline audio path, so successful export does not establish that the same buffer setting works for live playback.

## Startup and sound limits

Bank loading and phase preparation run outside the interface thread. Playback waits for SYNCore to become ready before starting its MIDI clock. Keep **SYNCore setup** open to see **Status**, startup errors, and phase-preparation counts and cache MiB when available.

**Coherent** is the deterministic default. **Random polarity** does not require transformed sample buffers. **Analytic**, **Smooth field**, and **Independent bins** can prepare additional sample data before playback, increasing startup time and memory use. The SAFC dialog exposes the phase mode; it does not expose all phase-cache and tuning options of the standalone SYNCore tools.

The cohort ceiling bounds physical mixing work and invokes the synth's voice-stealing policy when necessary. Higher settings can retain more simultaneous sound but require more resources. Bank samples, phase caches, logical-note bookkeeping, and player data use additional memory. More rendering threads do not guarantee that a dense MIDI can play in real time, and larger buffers cannot cure sustained synthesis overload.

The maintainer's **pending 1.10 queue-handling update** waits for embedded MIDI queue capacity during file playback so dense bursts retain their queued notes and controller changes. Sustained overload can delay playback; **Stop** and **Pause** interrupt capacity waits. Natural completion releases held notes and lets their decay finish. This behavior is newer than the committed source links below; see the [documentation baseline](Maintaining-the-Wiki#documentation-baseline).

The default gain and limiter apply to SYNCore output, not to other Windows MIDI devices. The sample-peak limiter can change dynamics; it is not a loudness-normalization setting. A MIDI that depends on unsupported bank features or device-specific messages can sound different from another synthesizer.

## Video export

[MP4 export](MP4-Export) renders its audio through SYNCore and uses the selected SYNCore bank and preferences, even when a different device is selected for live MIDI playback. Configure the bank before exporting. See that page for export-specific settings and limits.

For missing output or startup failures, see [Troubleshooting](Troubleshooting#the-player-or-editor-is-silent).

Source references: [setup controls and persistence](https://github.com/DixelU/SAFC/blob/e863e1680b59d3f357e2f356d27f818c4afed96e/_SAFC_/_SAFC_.cpp), [SYNCore preferences](https://github.com/DixelU/SAFC/blob/e863e1680b59d3f357e2f356d27f818c4afed96e/_SAFC_/SAFC_InnerModules/syncore_output.h), and [embedded output adapter](https://github.com/DixelU/SAFC/blob/e863e1680b59d3f357e2f356d27f818c4afed96e/_SAFC_/SAFC_InnerModules/syncore_output.cpp). The [SYNCore repository](https://github.com/DixelU/SAFSYNCore) also documents the engine and its separate standalone tools.
