| Other settings window |
| --- |
| <img width="300" height="174" alt="image" src="https://github.com/user-attachments/assets/4b14d30c-f7d2-4221-bbc8-dc932ab34f8c" /> |

Mostly consists of a number of checkboxes.

## Enumerated left-to-right and top-to-bottom
- Convert all instruments to piano
- Remove tempo events
- Remove pitch change events
- Remove note events
- Ignore other events - (meta + channel controls)
- Enable legacy Meta/RSB behavior - `link to the quirks page will be here` - allows RSB bytes to be not reset after any meta/sysex event
- Allow sysex events
- **Enable important event filter** - `link to important filter feature description`.

- Important filter: piano
- Important filter: tempo
- Important filter: pitch
- Important filter: program change
- Important filter: other
- Enable zero velocity notes. - Forces SAFC to **not** convert zero vel. note on events to note off. 

- Apply - applies currently visible settings to the MIDI from which it was opened. 