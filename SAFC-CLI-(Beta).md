# SAFC CLI (beta)

Starting SAFC with any command-line argument selects CLI mode instead of the GUI. The first argument is a UTF-8 JSON configuration path, unless it is a help flag. Processing starts immediately after the configuration is read.

**The CLI has known parser limitations. Read the caveats below before using it for an automated batch.** Keep original files and use a separate output directory.

## Run

From PowerShell in the executable's directory:

```powershell
.\SAFC.exe --help
.\SAFC.exe "C:\MIDIs\merge.json"
```

Other accepted help flags are `/?`, `-?`, and `/help`. Launch without arguments for the GUI. Passing a `.mid` file directly does not launch GUI playback: it is treated as a JSON config path.

## Configuration example

Use actual JSON: no comments or trailing commas. Escape backslashes in Windows paths, or use forward slashes.

```json
{
  "save_to": "C:/MIDIs/output/combined",
  "files": [
    {
      "filename": "C:/MIDIs/input/part-a.mid",
      "ppq_override": 480,
      "tempo_override": 0,
      "offset": 0,
      "selection_start": 0,
      "selection_length": -1,
      "piano_only": false,
      "ignore_notes": false,
      "ignore_pitches": false,
      "ignore_tempos": false,
      "ignore_other": false,
      "channel_split": false,
      "collapse_midi": false,
      "rsb_compression": false,
      "inplace_mergable": false,
      "ignore_meta_rsb": false,
      "allow_sysex": false,
      "enable_zero_velocity": false,
      "apply_offset_after": true,
      "remove_remnants": true
    },
    {
      "filename": "C:/MIDIs/input/part-b.mid",
      "ppq_override": 480,
      "tempo_override": 0,
      "offset": 1920,
      "apply_offset_after": true,
      "piano_only": false
    }
  ]
}
```

Create the output directory first. The example deliberately omits the output extension because of the suffix behavior below. With an output PPQ of 480, the second file's 1920-tick offset is four quarter notes. This places it at that tick, not automatically after the first file's end.

The first entry spells out common flags. The second illustrates that omitted settings inherit defaults; copy the explicit settings to every entry for a controlled batch. Some GUI defaults, including the important-event filter, have no corresponding CLI fields, so this is not a fully isolated, stateless configuration format.

## Configuration fields

| Top-level key | Meaning |
| --- | --- |
| `files` | Required array of objects. Provide at least one valid, readable MIDI; each entry requires `filename`. |
| `save_to` | Output path. If omitted, the first filename plus `.AfterSAFC.mid` is used. See suffix caveat below. |
| `global_tempo_override` | Initial tempo override for added files. Individual `tempo_override` values take precedence. |
| `global_offset` | Initial offset for added files. Individual `offset` values take precedence. |
| `global_ppq_override` | Recognized by the parser, but not reliably applied by the current setter call. Use a common per-file `ppq_override` instead. |

| Per-file key | Meaning |
| --- | --- |
| `filename` | Required input path. |
| `ppq_override` | Output PPQ for this file. Use the same valid nonzero PPQ for every file being merged. |
| `tempo_override` | Override BPM; processing enables the override only above 3 BPM. Zero leaves the tempo map unchanged unless it is filtered separately. |
| `offset` | Signed tick offset. |
| `apply_offset_after` | `true`: apply offset in output ticks after PPQ conversion; `false`: apply it in input ticks before conversion. |
| `selection_start`, `selection_length` | Input selection range. A negative length disables a finite selection end. |
| `ignore_notes`, `ignore_pitches`, `ignore_tempos` | Discard the corresponding event classes. |
| `ignore_other` | Discard events outside notes, pitch bends, and tempos. |
| `piano_only` | Replace program changes with program 0. |
| `remove_remnants` | Remove intermediate files after processing. |
| `channel_split` | Split multichannel tracks into single-channel tracks. |
| `collapse_midi` | Collapse the file's tracks. |
| `rsb_compression` | Enable running-status compression; incompatible with inplace merging. |
| `inplace_mergable` | Enable inplace merging for this file. Keep this exact spelling. |
| `ignore_meta_rsb` | Enable legacy running-status handling around meta/SysEx events. |
| `allow_sysex` | Permit SysEx through the corresponding filter; other filters can still affect the result. |
| `enable_zero_velocity` | Enable the special zero-velocity compatibility behavior. Normally leave it disabled. |
| `remove_empty_tracks` | **Miswired in the current CLI: changes piano replacement instead. Do not use it to control empty tracks.** |

## Known limitations

These observations come from the parser and settings code in both v1.9.0.0 and the checked development revision:

- **The offset key is `global_offset`.** The older wiki and embedded help use `global_offset_override`, which the parser does not read.
- **Prefer per-file PPQ.** The global-PPQ setter is called without its force flag and can ignore the supplied value.
- **Omit `remove_empty_tracks`.** Its CLI handler writes the piano-replacement flag and runs after `piano_only`, potentially overriding your intended instrument setting. The GUI has the separate empty-track control.
- **Avoid supplying `.mid` in `save_to` in these versions.** The suffix condition can append `.mid` even when the path already ends with it, producing names such as `combined.mid.mid`. Check the actual file written.
- **Defaults are inherited.** The CLI restores application settings from the registry before reading the config, and not every GUI flag is exposed in JSON.
- **Do not use the process exit code alone as proof of success.** Some configuration-error paths print an error and return normally. Inspect console output and verify that a valid output file was produced.
- Check every input path before running. The beta parser assumes a valid configuration; malformed entries and rejected inputs are not a robust batch-validation interface.

## Upcoming 1.10

The CLI remains the MIDI conversion/merge interface. The new archive-player, SYNCore setup, and MP4-render controls are GUI workflows; this JSON format does not gain playback or MP4-export commands.

The 1.10 implementation checks for background failures after input processing, the regular/inplace merge, and finalization, and raises the reported merge error instead of proceeding to the next stage. This does not fix the earlier configuration paths that print an error and return normally: keep checking console output and the actual file rather than treating the process exit code as complete validation.

No CLI runtime regression test was performed for this documentation revision. The application code was not changed as part of the wiki update.

Source reference: [`safc_cli_runtime` and settings setters in the 1.10 baseline](https://github.com/DixelU/SAFC/blob/e863e1680b59d3f357e2f356d27f818c4afed96e/_SAFC_/_SAFC_.cpp). See also [MIDI concepts](~-Direct-cutoff-of-different-definitions-from-older-Manual.) and [Other MIDI settings](Other-MIDI-settings).
