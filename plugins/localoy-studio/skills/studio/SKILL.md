---
name: studio
description: >-
  Drive Localoy Studio, the video editor, in code mode: write a small JSON
  batch of Studio actions and run it with `studio-run` in one Bash command,
  reading back a short summary. Use for any video or sound work in Studio:
  starting a project, placing clips, music, text, transitions, grades,
  checking frames, exporting. The other studio-* skills are the workflows
  built on this one.
---

# Localoy Studio in code mode

Studio (the desktop app) does all the editing and rendering. You plan the
edit and send it Studio's actions in batches. Work done this way runs on the
person's own Claude plan; Studio's built-in agent (Fizz) is not used.

## Before the first batch

```bash
studio-run --where
```
It must say `Studio running: yes` and `signed in: yes`. If not, ask the
person to open Localoy Studio (and sign in there), then go on. It also shows
their AI credit and Studio credit. (`studio-run` is on PATH from this plugin. If it isn't,
call it by its full path, `<plugin>/bin/studio-run`.)

## One step = one batch = one command

Write the batch to a file in the scratchpad (or pipe it on stdin) and run it
against the film's folder. The folder holds the footage, the project
(`<name>.studio.json`) and the exports (`videos/`).

```bash
studio-run - -C "/path/to/footage" <<'EOF'
[{"action": "new", "name": "lisbon", "preset": "reel-9x16"},
 {"action": "add", "file": "music.mp3", "at": 0, "role": "music"},
 {"action": "beats", "id": "c1"}]
EOF
```

- Each action prints `[i/n] action … — ok|ERROR` and its useful lines. Long
  timeline dumps are cut down to one header line. The full text goes to the
  log file whose path is printed last; `grep` it if you need more.
- The batch **stops at the first error** and says how many actions didn't
  run. Fix that action and send only it and the ones after it. (`-k` runs
  past errors.)
- `look` frames are saved as image files and their paths printed: open them
  with Read to see the picture.
- `show` prints the timeline (clip ids, times, source in/out). Use it once
  when you need ids, not after every change. `--full` prints everything.
- Plan in steps whose results the next step needs: e.g. step 1 starts the
  project, places the music and asks for its `beats`; step 2 cuts the clips
  on those beat times, then `look`, then `export`. Put as much in one batch
  as the next decision allows.

## Facts that save a failed batch

- Every action works on the **newest project in the folder**. When a folder
  holds several projects, or someone else (Fizz, another session) may be
  working in it, put `"project": "<name>"` on every action, or work in a
  sibling folder of your own (not a subfolder: Studio reads subfolders as
  footage) with symlinks to the footage, which cost no disk.
- Clip ids are `c1, c2, …` in the order things are added to a new project;
  texts are `t<n>` from the same counter. So a batch can use the id of a
  clip it added a few lines earlier.
- Times are seconds on the timeline. `add {file, at, from, to}`: `from`/`to`
  pick the part of the source. `for` is a picture's length.
- A **transition needs a cue** on the same action, or Studio refuses it:
  `"transition": {"kind": "dissolve", "seconds": 0.5}, "cue": "scene change: street to temple"`.
  Cues start with `opening:`, `ending:`, `scene change:`, `time passes:` or
  `energy shift:`. Without a reason, use a plain cut. Most cuts stay cuts.
- `sfx` also needs a cue (`on screen: …`, `reveal: …`, `brand: …`). No
  whoosh on every cut.
- Wide footage in a tall frame: the cover crop keeps about a third of the
  width. `framing {id}` says what a crop keeps without exporting; `focus
  [x, y]` moves it; `fit: "blur"` shows the whole frame.
- `export` renders into `videos/<name>.mp4`. Studio adds its finish (beat
  snapping, long shots split, grade check, loudness to -14 LUFS) and then
  runs a **scene check** of every shot. Read what it says is still to fix.
- Export also changes the project (long shots split into new ids, B-roll
  moved to better moments). `show` after an export before editing by id.
- `undo` puts back the project as it was before the last change.

## Words on screen: `text`, or the edit decision list

Studio 0.2.1 exports words typed with `text {at, to, text, …}` as they are.
Newer Studio builds refuse an export of a cut film (three or more shots) whose
words were typed by hand ("… word(s) on screen (t7) were set by hand, so they
skip the style pack's design"): there the words go in one edit decision list,
and the style pack sets them. When export says that:

1. `remove {ids: ["t7"]}` the typed texts.
2. Ask the person once how they write the name the film ends on (their
   brand, channel or trip), exactly as they say it, then keep it:
   `brand {name: "…"}`. Never take the spelling from a transcript or a logo.
   No name: end on their logo file alone.
3. Send the whole picture as one `edl` (held by the cost gate: Studio's
   picture model checks every beat). `packs` lists the style packs.

```json
{"action": "edl", "edl": {
  "concept": "slow autumn days on the road", "pack": "city-editorial",
  "beats": [{"from": 0, "to": 2.68, "shot": "road.mov 14.5-17.18", "words": "Slow days"},
            {"from": 2.68, "to": 4.96, "shot": "temple.mp4 4.2-6.48"}],
  "title": {"text": "Slow days", "from": 0.3, "to": 2.5},
  "end": {"name": "Mira Travels", "line": "more on the channel", "from": 9.6, "to": 12.0}}}
```

- `title` and each of `supers` are objects `{text, from, to}`, never a
  plain string; a title is at most 8 words.
- `end` holds 2 to 5 s, after the last beat, and needs `logo` or the kept
  `name`.
- Studio checks every beat and refuses the whole list with notes when one
  can't stand: fix those beats and send the whole edl again. It builds the
  beats as written, replacing the hand-placed shots.

## What bills: studio-run holds it until the person says yes

Most editing is free and runs on this computer: cutting, text, grades,
transitions, effects, `sfx` from the sound pack, `beats`, `scenes`,
`framing`, `look`, `show`, `undo`, sound-only export.

These bill the person's Localoy account, and `studio-run` **holds** them:

| Action | Bills |
|---|---|
| `export` (mp4) | **Studio credit** by the minute of film for a clean file (without enough credit it comes out watermarked); plus a little AI credit for the scene check's picture questions |
| `paper_edit`, `edl`, `sculpt` | a little AI credit (Studio's transcription or picture model) |
| `voice`, `music`, `picture`, `video`, `character`, `film`, `storyboard`, `final_cut` | AI credit, a paid make each |

When a batch reaches one, it runs everything before it, then stops with
`— HELD: bills the Localoy account, not run`, the price and the balance,
read from Studio (exit code 3):

```
[4/4] export name="trip" — HELD: bills the Localoy account, not run
  Clean export of 11.6 s: about $0.02 of Studio credit (Clean exports $0.10 a minute; $4.98 left). Charged at the export.
  export asks Studio's picture model about the shots: a small amount of AI credit ($23.99 left).
```

Then: **tell the person those lines in your own words and ask.** Only after
their yes, run the held action (and any after it) again with
`--approve-cost`. A yes covers that action only; ask again for the next
export or make. If they say no, stop there: the cut is saved in the project.
Never pass `--approve-cost` on a first try, and never to get past a hold the
person hasn't seen. Draft with `look` (free) and export once the cut is
ready.

## Never

- Never render, cut or transcode with your own ffmpeg or scripts. Studio
  renders and exports everything itself.
- Never edit `<name>.studio.json` by hand. Use actions.
- Never copy footage around; disks fill up. Use symlinks if you need a work
  folder.

## Action cheat sheet

Exact fields come from Studio itself, always current for the installed
version: `studio-run --describe transition` prints only the sentences of its
action reference that mention "transition" (any words; no words prints all
of it, about 6k tokens, so ask for what you need). An unknown action's
error lists every valid action.

| Need | Actions |
|---|---|
| Project | `new {name, preset}` (reel-9x16, reel-720, portrait, square, wide-16x9, wide-720p, or `w,h,fps`), `show`, `undo`, `reframe {w, h, name}` (same film, new size) |
| Hear footage | `paper_edit {folder}` (numbered script of speech; names clips with no speech), `scenes {file}` (where a video's shots change), `framing {id}` |
| Place | `add`, `edit {id, …}`, `cut {id, at}`, `move {id, at, layer}`, `remove {ids}`, `freeze {id, at, for}`, `tighten {id}` |
| Words | `text {at, to, text, position, size, font, style, animate}`, `captions {id}` (for a voice) |
| Look | `edit {id: "video", grade}`; `grade` lists looks; `transitions` lists kinds; per clip `effects`, `speed`, `motion`, `transition` |
| Sound | `add {file, role: "music", volume}`, `beats {id}`, `sfx {kind, at, cue}`, `editor {hand: {op: "loudness", target: -14}}` |
| Style packs | `packs` lists them; `edl {edl: {pack, beats, …}}` builds the picture from an edit decision list |
| Library | `library {query}` lists ready-made motion pieces; `library {use, slots, at}` places one |
| Check | `look {at: [s, s, s]}` (frames as the export renders them) |
| Deliver | `export {name, format: mp4 \| m4a \| wav}` |
| Editor buttons | `editor {hand: {op, …}}`: split, duplicate, order, roll, slip, length, lift, extract, match, mix, musicedit, … |
