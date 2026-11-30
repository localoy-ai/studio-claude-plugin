# Localoy Studio for Claude Code

Edit videos in [Localoy Studio](https://localoy.ai/studio/) from Claude Code,
on your own Claude plan. You ask in plain words ("make a 20 s travel reel
from ~/trips/lisbon with acoustic.mp3"); Claude plans the cut and sends it
to Studio, and Studio cuts, renders and exports on your computer. Studio's
built-in agent isn't used, so the editing conversation doesn't spend
Localoy credit.

## Install

```bash
claude plugin marketplace add localoy-ai/studio-claude-plugin
claude plugin install localoy-studio-code@localoy
```

Then start Claude Code in (or next to) your footage folder and ask for a
film. To check the setup, ask Claude to run `studio-run --where`.

Update: `claude plugin marketplace update localoy`. Remove:
`claude plugin uninstall localoy-studio-code@localoy`.

## You need

- **Localoy Studio 0.2.1 or newer**, installed, **opened once and signed
  in** (Studio sets up its director on the first sign-in), and **open while
  you edit**: the plugin talks to the running app.
- **Python 3** as `python3` (macOS has it with the developer tools; on
  Windows, Python from python.org or the Microsoft Store).
- Claude Code with plugins (a recent version).

macOS (Apple silicon and Intel) and Windows. Studio installed somewhere
unusual: set `LOCALOY_STUDIO_DAEMON` to its `localoyd` file.

## What it can do

Everything Studio's editor can do through its `studio` tool: start projects
at any size, place footage, pictures and music, cut on the music's beats,
titles and captions, transitions, colour grades, effects, sound effects from
Studio's sound pack, style packs and edit decision lists, the motion
library, frame checks, other sizes of the same film, and export to MP4, M4A
or WAV.

| Skill | For |
|---|---|
| `studio` | How Claude drives Studio: batches, the rules that keep them from failing, what costs money |
| `studio-travel` | A travel film from a folder of footage and a music track |
| `studio-edit` | Changing a film you already have (`<name>.studio.json`) |
| `studio-export` | Checking frames, exporting, reading Studio's scene check, other sizes |

Claude picks the skill from what you ask.

## What costs what

| | Who pays |
|---|---|
| Claude planning and writing the edit | your Claude plan |
| Cutting, text, grades, transitions, effects, sound-pack effects, beats, frame checks, sound-only export | free, on your computer |
| A clean (unwatermarked) MP4 export | Studio credit, by the minute of film. Without enough Studio credit the export is watermarked |
| Studio's picture checks: the scene check inside an export, `paper_edit` (hearing speech), edit decision lists | a little AI credit on your Localoy account |
| Generated voice, music, pictures, video | AI credit, priced per make |

**Nothing that bills runs without your yes.** When Claude's edit reaches an
action that bills, `studio-run` stops before it and shows the price and your
balance, read from Studio:

```
[4/4] export name="trip" — HELD: bills the Localoy account, not run
  Clean export of 11.6 s: about $0.02 of Studio credit (Clean exports $0.10 a minute; $4.98 left). Charged at the export.
  export asks Studio's picture model about the shots: a small amount of AI credit ($23.99 left).
```

Claude tells you and asks; only after you agree does it run that one action
again with `--approve-cost`. The MCP server holds such calls the same way
until they carry `approve_cost: true`.

## Code mode and MCP

**Code mode** (what the skills use): Claude writes one small JSON batch per
step and runs it with one command.

```bash
studio-run - -C ~/trips/lisbon <<'EOF'
[{"action": "new", "name": "lisbon", "preset": "reel-9x16"},
 {"action": "add", "file": "acoustic.mp3", "at": 0, "role": "music"},
 {"action": "beats", "id": "c1"}]
EOF
```

`studio-run` sends each action to the running Studio and prints one or two
lines per action. It leaves out the full timeline Studio repeats after each
change, saves frame checks as image files Claude can open, stops at the
first error, and keeps the full results in a log. A whole film takes three
or four commands. `studio-run --describe <word>` prints only the part of
Studio's action reference Claude needs, so the reference never fills the
conversation. Options: `studio-run --help`.

**MCP**: the plugin also registers an MCP server, `studio`, for when Claude
can't run commands. Each action is then one tool call, and Studio's tool
description (about 22,000 characters) loads when the tool is first used.
The server works on the folder Claude Code was started in. If you only use
code mode, turn it off with `/mcp`.

## Good to know

- Studio edits the **newest project in a folder**. If another project in
  the same folder is being edited (by you in Studio, or by another agent),
  have Claude work in a folder of its own beside the footage, with links to
  the clips, and never in a subfolder (Studio treats subfolders as footage).
- Exports land in `<folder>/videos/`.
- claude.ai and Cowork don't install plugins that carry a `bin/` folder.
  This plugin is for Claude Code.

## License

MIT for this plugin (the skills and `studio-run`). Localoy Studio itself is
a separate, closed-source app.
