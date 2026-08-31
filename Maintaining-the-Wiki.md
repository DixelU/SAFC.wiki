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

## Documentation baseline

This revision was checked against application release [v1.9.0.0](https://github.com/DixelU/SAFC/releases/tag/v1.9.0.0) and development commit [`c72562d`](https://github.com/DixelU/SAFC/commit/c72562d42f89b6240a5ac2389468e8ea965aa459). The latest-release status was checked on 31 August 2026.

Source inspection supports the described controls and known limitations. It does not replace GUI tests, synth/device tests, clean-machine builds, or real-file save/load validation. In particular, avoid publishing performance comparisons without a reproducible benchmark.
