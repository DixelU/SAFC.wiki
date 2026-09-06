# Maintaining this wiki

The wiki is a separate Git repository containing Markdown pages. It does not live on a branch of the application's source repository.

## Clone and edit

```powershell
git clone https://github.com/DixelU/SAFC.wiki.git
cd SAFC.wiki
git status
```

Each `.md` file is a wiki page. `Home.md` is the entry page, `_Sidebar.md` is the shared navigation, and `_Footer.md` is the shared footer. Local changes are not public until pushed.

Use relative page links such as `[MIDI Editor](MIDI-Editor)` and keep image captions tied to the version actually shown. Preserve existing filenames when possible: renaming a page can break external links. Some older filenames deliberately retain their original spelling for this reason.

## Review before publishing

1. Pull current wiki changes before starting: `git pull --ff-only`.
2. Check claims against the actual GUI callbacks and implementation, not only comments or release notes.
3. Distinguish the latest published release from newer development commits.
4. Validate JSON examples, internal links, heading anchors, and image URLs. Review `git diff --check` and `git diff`.
5. Stage only the intended Markdown and asset files, commit, and push the wiki's checked-out branch.

Pushing updates the public wiki directly. It is separate from pushing application source. Use your own authorized GitHub credentials; no credentials belong in Markdown files or Git remote URLs.

## Screenshots and demo MIDI

The existing screenshot set was captured on **31 August 2026** from the maintainer's local **Windows x64 v1.9.1.0 development build**, based on [`c72562d`](https://github.com/DixelU/SAFC/commit/c72562d42f89b6240a5ac2389468e8ea965aa459). The maintainer disabled the anniversary popup before the capture. This build is newer than the published v1.9.0.0 release, and older than the upcoming 1.10 interface.

The PNGs are real captures of the application client area at **904 × 881 pixels**. The editor and player were maximised inside SAFC. The application pixels were not retouched or replaced with generated UI. Settings and MIDI output devices shown belong to the capture machine; they are not recommended defaults or bundled synthesizers.

| Asset in this wiki repository | Used on |
| --- | --- |
| `images/v1.9.1.0/main.png` | [Home](Home#main-merge-window-reference) |
| `images/v1.9.1.0/editor.png` | [MIDI Editor](MIDI-Editor) |
| `images/v1.9.1.0/editor-chopper.png` | [Chopper](Editor-Tools#chopper--altu) |
| `images/v1.9.1.0/editor-lfo.png` | [LFO](Editor-Tools#lfo--alto) |
| `images/v1.9.1.0/player.png` | [Simple Player](Simple-Player) |
| `images/v1.9.1.0/properties.png` | [Per-file properties](Props.-and-sets.) |
| `images/v1.9.1.0/midi-info.png` | [MIDI Info Collector](MIDI-Info-Collector) |
| `images/v1.9.1.0/global-settings.png` | [Global settings](Global-Settings) |

[Download SAFC-wiki-demo.mid](https://raw.githubusercontent.com/wiki/DixelU/SAFC/examples/SAFC-wiki-demo.mid) to reproduce the examples. It is an original CC0 demonstration pattern: format 1, **480 PPQ**, four tracks (conductor, melody, chords, bass), and **52 notes**. It contains a tempo change halfway through its four bars. The Chopper and LFO images show separate, unaccepted previews of this file. The player image was taken after a brief playback and pause.

Store new screenshots and sample assets in this wiki repository so cloning it retrieves the documentation and its images together. These pages embed PNGs using their full `https://raw.githubusercontent.com/wiki/DixelU/SAFC/` asset URLs. Give a new version its own directory, add meaningful alt text and captions, and check that images actually render on GitHub after pushing. See GitHub's [wiki image documentation](https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content#adding-images).

Screenshots establish what was displayed during those interactions. They do not prove every edit tool, export path, MIDI output device, or large-file workflow. In this capture the collector's tempo and polyphony graphs worked, while its bottom NPS panel remained disabled. Older remote illustrations are retained as versioned historical references.

### Capturing the OpenGL interface

Window-capture tools can fail on SAFC's OpenGL window even while the application is visible on the desktop. During the 6 September review, Windows Graphics Capture returned `SetIsBorderRequired failed` with `0x80004002` (interface not supported). No new screenshot set was captured in this review.

For a subsequent capture, a fallback is to bring SAFC to the foreground and copy its visible desktop client rectangle with GDI (`Graphics.CopyFromScreen` / `BitBlt`). Obtain the client size with `GetClientRect` and its screen origin with `ClientToScreen`, using DPI-aware coordinates. Keep the window fully visible and unobscured: this method captures the pixels actually on the desktop, including any overlapping window. Inspect each PNG before publishing it. A successful capture of a title bar or blank client area is not a usable OpenGL screenshot.

Capture new 1.10 images in a separate `images/v1.10.0.0/` directory. The useful additions are the **Tools...** menu, **Open MIDI or archive**, player, **SYNCore setup**, and **Render MP4** settings/progress. Use the existing demo MIDI and label the actual development binary and capture date. Do not present the older 1.9.1.0 screenshots as these new dialogs.

## Documentation baseline

The 1.10 documentation was reviewed on **6 September 2026** against development commit [`e863e16`](https://github.com/DixelU/SAFC/commit/e863e1680b59d3f357e2f356d27f818c4afed96e). The executable resource identifies version **1.10.0.0**. GitHub's latest-release API still reported [v1.9.0.0](https://github.com/DixelU/SAFC/releases/tag/v1.9.0.0) on that date.

The maintainer's checkout also contained pending changes in the embedded SYNCore output, player, video-export code, and SYNCore submodule. The review included those changes. In particular, preserving dense embedded MIDI bursts and forwarding the player's overlap mode to MP4 preview/output are pending behavior beyond the linked `e863e16` source. Pages identify this scope rather than implying those changes already appear in that commit. Public source links use the committed baseline; recheck pending details against the eventual 1.10 release before removing development labels.

The earlier conversion and editor-tool material was reviewed against `c72562d`; its existing source links and screenshots retain that baseline where the behavior did not change. The 1.10 pass updates entry points, player/archive operation, synthesis, rendering, build instructions, and relevant failure handling. It does not claim a fresh GUI or audio test of every pre-existing guide.

Source inspection supports the described controls and known limitations. It does not replace GUI tests, synth/device tests, clean-machine builds, or real-file save/load validation. In particular, avoid publishing performance comparisons without a reproducible benchmark.
