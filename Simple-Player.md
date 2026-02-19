| Embedded MIDI player into SAFC as of 1.7.0.0 |
| --- |
| <img alt="image" src="https://github.com/user-attachments/assets/f5417650-9f38-4385-879e-41be1419cfc1" /> |

A simple player with expected performance higher than the PFA, little to no memory footprint (midi is not loaded into RAM directly) and TMIDI-like core architecture. 

Do note that once MIDI is loaded you have to manually click "play" button, so you could select the synth before the playback begins.

## Buttons and fields from left-to-right, top-to-bottom:
| Name | Seen as | Description |
| ---- | ------- | ----------- |
| Play/Pause | `▶` or `❚❚` | Start/pause playback |
| Stop | `⏹` | Halt playback and unload all resources |
| Viewport length/Note scale | `----⏹-----` | Slider allowing to adjust visible notes length |
| Status field | `00:00:00` | Prints the current status of a player |
| Simulate lag/Allow unbuffered | `Simulate lag` | Switches the rendering mode, either allowing or disallowing visibility of unbuffered/partially loaded notes |
| Synth selection | `Microsoft GS Wavetable` / `OmniMIDI` | Allows to choose the kind of synth to use for playback (KDMAPI support for OmniMIDI included) |
| Maximise/Restore button | `Maximise` / `Restore` | Unwraps the player to take full window space for the MIDI player | 
| Playback position slider | `----⏹-----------------------------------------` | Slider allowing adjust (and view) the current playback position of a MIDI |


| Maximised Simple MIDI player as of 1.7.0.0 |
| --- |
| <img alt="image" src="https://github.com/user-attachments/assets/f9fe56be-0403-4171-89f2-b55dd0db5716" /> |

