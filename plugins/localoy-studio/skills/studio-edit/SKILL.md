---
name: studio-edit
description: >-
  Change an existing Localoy Studio film in code mode: read its timeline,
  then retime, trim, swap, reorder, re-grade, retitle or remix it in one
  batch, check the frames and export again. Use when the person has a
  Studio project (<name>.studio.json) and wants something in it changed.
---

# Edit an existing film

Read the `studio` skill first (code mode, cues, paid actions).

## 1. Find the project and read it once

```bash
ls "/path/to/folder"/*.studio.json
studio-run - -C "/path/to/folder" <<'EOF'
[{"action": "show", "project": "trip"}]
EOF
```

`show` lists every clip: `c4 video temple.mp4, 4.96s to 7.25s (its 4.2s
to 6.49s), muted, transition dissolve 0.5s`. The timeline times come first,
the source times in brackets. Texts are `t<n>`. Put `"project": "<name>"` on
every action when the folder has more than one project.

If the person points at the Studio pane, their reference names the id:
`[Studio picture c47 · …]` is clip c47, `[Studio caption t20 …]` is text t20,
`[Studio at 12.4s: …]` is that moment.

## 2. One batch for the whole change

| Change | Action |
|---|---|
| Another moment of the same clip, same place | `editor {hand: {op: "slip", id, at: <source s>}}` or `edit {id, from, to}` |
| Longer/shorter | `editor {hand: {op: "length", id, len, ripple: true}}` |
| Move the cut between two shots | `editor {hand: {op: "roll", id, at}}` |
| Reorder | `editor {hand: {op: "order", id, index}}` |
| Split | `cut {id, at}` |
| Delete and close the gap | `remove {ids: [...]}` then, if needed, `editor {hand: {op: "extract", at, to}}` |
| Replace a shot | `remove {ids: ["c5"]}` + `add {file, at, from, to}` |
| Hold a frame | `freeze {id, at, for}` |
| Frame the crop | `edit {id, focus: [x, y]}`, `edit {id, fit: "blur"}` |
| Speed | `edit {id, speed: 0.5}` |
| Grade the film | `edit {id: "video", grade: "golden"}` |
| Clip effects | `edit {id, effects: ["vignette:0.3", "grain:0.1"]}` |
| Transition | `edit {id, transition: {kind, seconds}, cue: "…"}`; `edit {id, transition: {kind: "cut"}}` removes it |
| Words | `text {id: "t7", text: "…"}`, `text {at, to, text, …}` |
| Music level / loudness | `edit {id: "c1", volume: 0.6}`, `editor {hand: {op: "mix", part: "music", volume}}` |
| Cut music on a bar | `editor {hand: {op: "musicedit", edit: "cut", by, at}}` |
| Balance every shot's exposure | `editor {hand: {op: "match", on: true}}` |
| Same film, other size | `reframe {project, w, h, name}` (a new project) |
| Take back the last change | `undo` |

Exact fields for any of these: `studio-run --describe <word>`.

Example: tighten the open, swap the fourth shot, warmer grade, check:

```json
[{"action": "edit", "id": "c2", "from": 15.0, "to": 17.0, "project": "trip"},
 {"action": "remove", "ids": ["c5"], "project": "trip"},
 {"action": "add", "file": "market.mp4", "at": 7.25, "from": 3, "to": 5.3, "mute": true, "project": "trip"},
 {"action": "edit", "id": "video", "grade": "golden", "project": "trip"},
 {"action": "look", "at": [1, 8], "project": "trip"}]
```

## 3. Look, then export

Open the `look` frames with Read. When they're right, export (the
`studio-export` skill): a new export of the same name replaces the file.
