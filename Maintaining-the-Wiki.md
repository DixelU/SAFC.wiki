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

The current screenshot set was captured on **31 August 2026** from the maintainer's local **Windows x64 v1.9.1.0 development build**, based on the source revision below. The maintainer disabled the anniversary popup before the capture. This build is newer than the published v1.9.0.0 release.

The PNGs are real captures of the application client area at **904 × 881 pixels**. The editor and player were maximised inside SAFC. The application pixels were not retouched or replaced with generated UI. Settings and MIDI output devices shown belong to the capture machine; they are not recommended defaults or bundled synthesizers.

| Asset in this wiki repository | Used on |
| --- | --- |
| `images/v1.9.1.0/main.png` | [Home](Home#main-merge-window-reference) |
| `images/v1.9.1.0/editor.png` | [MIDI Editor](MIDI-Editor) |
| `images/v1.9.1.0/editor-chopper.png` | [Chopper](Editor-Tools#chopper--altu) |
| `images/v1.9.1.0/editor-lfo.png` | [LFO](Editor-Tools#lfo--alto) |
| `images/v1.9.1.0/player.png` | [Simple Player](Simple-Player) |
| `images/v1.9.1.0/file-properties.png` | [Per-file properties](Props.-and-sets.) |
| `images/v1.9.1.0/midi-info.png` | [MIDI Info Collector](MIDI-Info-Collector) |
| `images/v1.9.1.0/global-settings.png` | [Global settings](Global-Settings) |

[Download SAFC-wiki-demo.mid](https://raw.githubusercontent.com/wiki/DixelU/SAFC/examples/SAFC-wiki-demo.mid) to reproduce the examples. It is an original CC0 demonstration pattern: format 1, **480 PPQ**, four tracks (conductor, melody, chords, bass), and **52 notes**. It contains a tempo change halfway through its four bars. The Chopper and LFO images show separate, unaccepted previews of this file. The player image was taken after a brief playback and pause.

Store new screenshots and sample assets in this wiki repository so cloning it retrieves the documentation and its images together. These pages embed PNGs using their full `https://raw.githubusercontent.com/wiki/DixelU/SAFC/` asset URLs. Give a new version its own directory, add meaningful alt text and captions, and check that images actually render on GitHub after pushing. See GitHub's [wiki image documentation](https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content#adding-images).

Screenshots establish what was displayed during those interactions. They do not prove every edit tool, export path, MIDI output device, or large-file workflow. In this capture the collector's tempo and polyphony graphs worked, while its bottom NPS panel remained disabled. Older remote illustrations are retained as versioned historical references.

## Documentation baseline

This revision was checked against application release [v1.9.0.0](https://github.com/DixelU/SAFC/releases/tag/v1.9.0.0) and development commit [`c72562d`](https://github.com/DixelU/SAFC/commit/c72562d42f89b6240a5ac2389468e8ea965aa459). The latest-release status was checked on 31 August 2026.

Source inspection supports the described controls and known limitations. It does not replace GUI tests, synth/device tests, clean-machine builds, or real-file save/load validation. In particular, avoid publishing performance comparisons without a reproducible benchmark.
