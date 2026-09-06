# Merging and conversion

**Start merging** runs the [processing sequence](https://github.com/DixelU/SAFC/wiki/~-Direct-cutoff-of-different-definitions-from-older-Manual.#sequence-of-events-during-merging) in the background and opens the **SMRP Container** progress window. A single input is valid when you only want conversion or repair.

Choose a new output path after finishing changes to the input list. Review each file's settings before starting; filtering, selections, and modules can discard data.

## Choosing a merge layout

| Mode | Result |
| --- | --- |
| Regular merge | Keep the processed input tracks as separate tracks in the output. |
| Inplace merge | Merge corresponding track positions from the participating files: first with first, second with second, and so on. |
| Collapse all tracks | A per-input processing option that combines that file's tracks before the collection merge. Multichannel split can keep channel-separated output. |

These modes share a timeline; they do not automatically place files end-to-end. Normalize PPQ, set offsets, and review tempo maps separately. Running-status compression disables inplace merging for an input.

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


When all processing is complete, the SMRP Container window closes and the Main window reappears. Reopen the output and check timing, track layout, instruments, and any warnings. Successful completion alone does not prove that all source data was preserved.

Intermediate files are called **remnants**. Their cleanup is controlled by the per-file removal setting. See [MIDI concepts](~-Direct-cutoff-of-different-definitions-from-older-Manual.) and [Troubleshooting](Troubleshooting).

## Failure reporting in upcoming 1.10

Background processing and merge stages now pass failures back to the main window. If an error is reported, read its stage and detail and check the destination before using any result. A progress window closing after a failure does not mean a complete MIDI was produced. This change does not add an interactive merge-cancel control.
