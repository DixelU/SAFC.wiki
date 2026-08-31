# Other MIDI settings

Open **Other settings** from a file's [Props. and sets.](Props.-and-sets.). These options affect conversion and merging, not the editor's document or an automatic preview in the player. Click **Apply** to store the visible settings.

| Earlier Other settings window |
| --- |
| <img width="300" height="174" alt="Other MIDI settings window" src="https://github.com/user-attachments/assets/4b14d30c-f7d2-4221-bbc8-dc932ab34f8c" /> |

## Event conversion and removal

| Option | Effect |
| --- | --- |
| All instruments to piano | Replace program-change values with program 0. This does not independently rewrite every possible bank or synth setting. |
| Remove tempo events | Filter original tempo events. A separately configured tempo override can still insert a replacement tempo. |
| Remove pitch events | Discard pitch bends. |
| Remove notes | Discard note events. |
| Ignore other events | Filter events outside notes, pitch bends, and tempos, including controllers and other metadata. This can change playback significantly. |
| Allow sysex events | Permit SysEx in the corresponding filter. Use it when the file requires those messages and the receiver supports them. |

Filters can combine. Enabling one permission does not guarantee an event survives every other processing stage.

## Important-event filter

This is a **track-content test**, separate from individual event removal. When enabled, SAFC tracks whether a processed track contains any event from the enabled importance categories. If none is found, it clears that track's buffered data.

| Category | What qualifies |
| --- | --- |
| Important filter: piano | Note events, regardless of which instrument plays them. The label does not mean only acoustic-piano notes. |
| Important filter: tempo | Tempo events. |
| Important filter: pitch | Pitch-bend events. |
| Important filter: program change | Program-change events. |
| Important filter: other | Other categories handled by the importance checker, including controller and metadata events. |

For example, keeping only note-bearing track content requires enabling the filter and the note category. This does **not** mean that all non-note events are individually removed from qualifying tracks. The separate removal flags control that.

Enabling the filter without any qualifying category can discard track contents throughout the file. Review it carefully before a large conversion.

## Compatibility switches

- **Enable legacy RSB/Meta behavior** keeps the running-status byte across meta/SysEx events in the compatibility path. Leave it disabled unless a particular legacy file needs it.
- **Enable zero velocity notes** prevents the converter's usual normalization of zero-velocity note-on events into note-offs. This is a special compatibility option, not a general way to make silent notes audible.

See [MIDI quirks](Quricks-of-midi-standard) for context. These conversion options do not imply that every loader in SAFC handles malformed files in the same way.

Source reference: [settings construction and labels](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/_SAFC_.cpp) and [event/importance filters](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/SAFC_InnerModules/single_midi_processor_2.h).
