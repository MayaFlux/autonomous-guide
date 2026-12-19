# MayaFlux autonomous guide

An agent skill for working with [MayaFlux](https://github.com/MayaFlux/MayaFlux): how the framework thinks, the idioms that build, which thread runs what, where files and shaders are found, live coding with Lila, and how to check a piece without hearing or seeing it. It is written for AI coding agents (Claude Code, Codex, Copilot and others that read `SKILL.md` skills) working with a person on a MayaFlux project.

The guide is versioned with MayaFlux, not with any tool. Each statement was read from the MayaFlux source and tests at the release it names, and every code snippet was compiled against that release in a stock project. The current content targets **MayaFlux 0.6.0** and marks development line differences.

## Install into a project

Copy the `mayaflux/` folder into the agent's skill directory of the project:

| Agent | Destination |
| --- | --- |
| Claude Code | `.claude/skills/mayaflux/` |
| Codex | `.agents/skills/mayaflux/` |
| Copilot | `.github/skills/mayaflux/` |

```sh
git clone --depth 1 https://github.com/MayaFlux/autonomous-guide.git /tmp/mayaflux-guide
mkdir -p .claude/skills
cp -R /tmp/mayaflux-guide/mayaflux .claude/skills/mayaflux
```

```powershell
git clone --depth 1 https://github.com/MayaFlux/autonomous-guide.git "$env:TEMP\mayaflux-guide"
New-Item -ItemType Directory -Force .claude\skills | Out-Null
Copy-Item -Recurse "$env:TEMP\mayaflux-guide\mayaflux" .claude\skills\mayaflux
```

To update, replace the folder with a newer copy. Local edits are yours to keep or merge.

[Weave](https://github.com/MayaFlux/Weave) installs its own skill (`mayaflux-weave`) for Weave's commands, installation and shell setup. It also carries a snapshot of this guide for offline use, which may lag behind this repository.

## Versions

There is one guide at a time, on `main`, for the newest stable MayaFlux; there are no per-version folders. `mayaflux/SKILL.md` states the MayaFlux release it targets, and points the agent to [mayaflux.org/releases](https://mayaflux.org/releases/) and [MayaFlux's GitHub releases](https://github.com/MayaFlux/MayaFlux/releases) when a project's SDK differs.

Each published state is a tag named for that release and the guide's revision against it, `v<mayaflux version>-<n>` (for example `v0.6.0-1`, then `v0.6.0-2` for a correction), with a GitHub release whose notes say what changed. Pin a tag to keep a guide that matches an older SDK:

```sh
git clone --depth 1 --branch v0.6.0-1 https://github.com/MayaFlux/autonomous-guide.git /tmp/mayaflux-guide
```

## Layout

- `mayaflux/SKILL.md`: the entry point and routing table.
- `mayaflux/references/`: one file per area (essentials, graphics, compute and analysis, input and interfaces, live coding, verifying a piece, design guide, project context, creative projects, diagnostics, community modules and projects, community exports).
- `mayaflux/scripts/measure_audio.py`: measures a WAV file (duration, peak, RMS, silences, channel correlation) with the Python standard library.

## Changing it

Keep every claim traceable to the MayaFlux source or tests at the release it names, mark development line differences, and compile every snippet against that release before publishing. No em dashes or en dashes as punctuation.

## License

The guide is licensed in two parts:

- **Code**: every code block in the Markdown files and everything under `mayaflux/scripts/` is under the [Zero-Clause BSD licence](LICENSE-CODE) (0BSD). Copy it into any project with no conditions.
- **Text**: everything else is under [Creative Commons Attribution-ShareAlike 4.0 International](LICENSE-TEXT) (CC BY-SA 4.0). Share and adapt it with attribution to the MayaFlux autonomous guide and a link to this repository, under the same licence.

Copyright (C) 2026 MayaFlux contributors.
