# mzyx

Nikitzu's Claude Code plugin marketplace. Add it once, then install whichever
plugins you want: development, presentation or media. Each plugin lives in its own
repo and versions independently; this repo is just the index that unifies them.

## Plugins

| Plugin | Repo | What it is |
| --- | --- | --- |
| **mzyx-skills** | [Nikitzu/mzyx-skills](https://github.com/Nikitzu/mzyx-skills) | Development skills: brainstorm, spec, plan, build and ship, with test-driven development, root-cause debugging, UI design and pull request review. |
| **mzyx-media-skills** | [Nikitzu/mzyx-media-skills](https://github.com/Nikitzu/mzyx-media-skills) | Photo/video editing — editorial craft + the Kdenlive/melt/ffmpeg and darktable tool layers. |
| **mzyx-presentation-skills** | [Nikitzu/mzyx-presentation-skills](https://github.com/Nikitzu/mzyx-presentation-skills) | Presentations — build a deck that is a real, responsive web app: live data, interactive components, click-builds, synced presenter mode. |

## Install

Add the marketplace once:

```
/plugin marketplace add Nikitzu/mzyx-marketplace
```

Then install any of them:

```
/plugin install mzyx-skills@mzyx           # development
/plugin install mzyx-media-skills@mzyx     # photo/video
/plugin install mzyx-presentation-skills@mzyx   # presentations
```

Restart Claude Code afterward so the skills register.

> `@mzyx` is the marketplace name (from `.claude-plugin/marketplace.json`), not
> the repo name.
