# MIDI quirks and compatibility

SAFC's converter includes recovery and compatibility behavior for MIDI files that other software may reject. Recovery means making a usable interpretation of the remaining data, not guaranteeing restoration of the original performance.

The filename of this page retains its original spelling so existing links continue to work.

## Running status (RSB)

Running status lets repeated MIDI channel messages omit a repeated status byte. It is a file-size optimization, not audio compression.

The converter can expand incoming running status and optionally compress the output again. **RSB compression disables inplace merging for that input in the current processing setup.** Choose the track layout you need before enabling it.

Some legacy files rely on running-status behavior around meta or SysEx events that SAFC normally resets. The **Enable legacy RSB/Meta behavior** option keeps the prior status in that compatibility path. Try it only on a copy of a file that needs it, then verify the result.

## Zero-velocity note-ons

Ordinary MIDI handling treats a note-on with velocity zero as a note-off. The converter normally normalizes it that way. **Enable zero velocity notes** changes this interpretation for special inputs; leave it disabled for ordinary files.

The editor separately reconstructs notes on save and clamps note-on velocity to at least 1. Converter compatibility settings are not a promise of byte-preserving editor round trips.

## Unmatched notes

The conversion processor maintains note-pairing state. It can discard unmatched note-offs and finish still-active notes at a track boundary. This may make a damaged file playable, but it cannot recover missing musical intent or guarantee the intended note lengths.

## Timing, channels, and tracks

- PPQ determines tick resolution; tempo determines how those ticks map to elapsed time. Changing one is not interchangeable with changing the other.
- Normalizing PPQ does not resolve competing tempo maps in different input files. See [MIDI Info Collector](MIDI-Info-Collector#tempo-remapping-with-copy-time-map).
- A track and a MIDI channel are different things. Program changes and controllers can affect notes in other tracks that use the same channel.
- The editor's SMPTE fallback and 255-track loader limit are documented in [MIDI Editor](MIDI-Editor#file-format-and-large-file-limitations). Do not assume the converter, player, collector, and editor have identical compatibility limits.

## Nonstandard ranges and recovery

The converter exposes extended key/velocity handling for unusual inputs. Values beyond ordinary MIDI ranges can be rejected or misinterpreted by other software. The [Cut and Transpose](Cut-and-Transpose) tool's **Cut down to 128** option is intended to restrict keys to the standard 0–127 range.

SysEx and controller events can be essential to a particular file's sound. Removing them may improve compatibility with one receiver while changing the intended playback on another. Make that choice explicitly in [Other MIDI settings](Other-MIDI-settings).

Source references: [conversion processor](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/SAFC_InnerModules/single_midi_processor_2.h) and [editor file I/O](https://github.com/DixelU/SAFC/blob/c72562d42f89b6240a5ac2389468e8ea965aa459/_SAFC_/SAFC_InnerModules/midi_editor.h). This page describes SAFC behavior; it is not a complete MIDI specification.
