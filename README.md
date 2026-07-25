# mzyx

Nikitzu's Claude Code plugin marketplace. Add it once, then install whichever
plugins you want — development, media, or both. Each plugin lives in its own
repo and versions independently; this repo is just the index that unifies them.

## Plugins

| Plugin | Repo | What it is |
| --- | --- | --- |
| **mzyx-skills** | [Nikitzu/mzyx-skills](https://github.com/Nikitzu/mzyx-skills) | Development skills — brainstorm → spec → plan → build → ship, plus TDD, debugging, review, simplification, and utilities. |
| **mzyx-media-skills** | [Nikitzu/mzyx-media-skills](https://github.com/Nikitzu/mzyx-media-skills) | Photo/video editing — editorial craft + the Kdenlive/melt/ffmpeg and darktable tool layers. |

## Install

Add the marketplace once:

```
/plugin marketplace add Nikitzu/mzyx-marketplace
```

Then install either plugin, or both:

```
/plugin install mzyx-skills@mzyx           # development
/plugin install mzyx-media-skills@mzyx     # photo/video
```

Restart Claude Code afterward so the skills register.

> `@mzyx` is the marketplace name (from `.claude-plugin/marketplace.json`), not
> the repo name.
