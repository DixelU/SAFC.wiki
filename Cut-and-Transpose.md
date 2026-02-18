| Cut and Transpose window as of 1.7.0.0 |
| --- |
| <img alt="image" src="https://github.com/user-attachments/assets/4a79a5a0-28ca-4625-95e6-3c9be2c21fec" /> |

Transposes notes and cuts them to a specified pitch range.

**Keyboard controls** (hover the active area first):

| Key | Action |
|-----|--------|
| W / S | Transpose up / down |
| Q / E | Move upper cut limit up / down |
| A / D | Move lower cut limit up / down |

Notes within the cut frame are kept and transposed to their new position. If a transposed note falls outside the keyboard entirely, it is deleted.

# Buttons and fields from left-to-right, top-to-bottom
| Element | Description |
|---------|-------------|
| Widget area | The main keyboard visualizer and interaction area. Includes visualization of shifted and cut piano pane, as well as percise min/max key values and transpose value |
| `Reset` | Sets transpose to 0 and allows all keys through |
| `0-127 -> 128-255` | Transposes the MIDI by 128 keys. |
| `Cut down to 128` | Sets transpose to 0 and removes all notes outside the standard range. This is the default state. |
| `Copy` | Copies the current C&T settings to an internal state. |
| `Paste` | Applies the copied C&T state to the currently active C&T module. |
| `Delete` | Removes the C&T module from this MIDI. |