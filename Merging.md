Jumpstarts the [merge process](https://github.com/DixelU/SAFC/wiki/~-Direct-cutoff-of-different-definitions-from-older-Manual.#sequence-of-events-during-merging) in the background and opens up the "SMRP Container" window.

| `SMRP_CONTAINER` as of 1.7.0.0 |
| --- |
| <img alt="image" src="https://github.com/user-attachments/assets/81669644-61c1-48ea-83c7-fd624d255298" /> |

Is a temporary window that appears automatically when processing begins. It cannot be opened manually and cannot be closed. It is designed so that its corners, edges, and title bar are never reachable.

## **Stage 1 — PPQ recalculation and processing**
One SMRP visualiser appears per processing thread. Each shows:
- A progress percentage at the top.
- The first 30 characters of the current MIDI's filename (visible on hover over the central waiting circle).
- Three status lines: log, warning, and error (warning and error here not shown).

## **Stage 2 — Merge**
Two simplified SMRP visualisers show progress (measured in processed tracks):
- Left: Inplace merge progress.
- Right: Regular merge progress.

| Stage 2 view as of 1.2.6.0 |
| --- |
| <img alt="image" src="https://github.com/user-attachments/assets/4046ca5c-38a4-46c4-aebd-2faff5b085ff" /> |

## **Stage 3 — Finalization:**
A minimal visualizer confirms the process is still running.


When all processing is complete, the SMRP Container window closes and the Main window reappears.
