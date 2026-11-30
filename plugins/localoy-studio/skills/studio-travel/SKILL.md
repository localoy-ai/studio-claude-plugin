---
name: studio-travel
description: >-
  Make a travel film (reel, vlog cut, trip montage) in Localoy Studio from a
  folder of footage and a music track, in code mode: hear and scan the clips,
  cut them on the music's beats, title, grade, check frames, export. Use when
  the person points at a folder of trip or place footage and wants a film
  made from it.
---

# Travel film from a footage folder

Read the `studio` skill first: it has the code-mode rules (`studio-run`,
batches, cues, paid actions). This is the workflow, in four batches.

Travel cuts are music-led: the music is the clock, the pictures change on
its bars, and the film reads with no voice. Make every choice for this trip's
footage; nothing here is specific to one place.

## 0. Look at the folder (no Studio call)

`ls` the folder: the videos, the music (`.mp3`, `.wav`, `.m4a`), and any
`*.studio.json` already there. If other projects exist, or another agent may
be working in the folder, work in a sibling folder of your own (never a
subfolder: Studio reads subfolders as footage) with symlinks to the files
you'll use (`ln -s ../trip/clip.mp4 clip.mp4`), never copies.

Settle from the request, or pick and say so: size (a reel is `reel-9x16`;
`reel-720` renders faster and smaller for a draft), length (a reel 15–45 s),
and which music.

## 1. Hear the material (batch 1)

```json
[{"action": "new", "name": "trip", "preset": "reel-9x16"},
 {"action": "add", "file": "music.mp3", "at": 0, "from": 0, "to": 30, "role": "music", "volume": 0.8, "fade_out": 1.5},
 {"action": "beats", "id": "c1"},
 {"action": "scenes", "file": "beach.mp4"},
 {"action": "scenes", "file": "temple.mp4"}]
```

- `beats` gives the tempo and the beat times on the timeline, every fourth
  (a bar) starred. Cut on bars (or every two beats for a faster section).
- `scenes {file}` says where a clip's shots change, so a cut never lands
  across a camera cut inside the clip.
- If people talk in the footage and the film should use their words, run
  `paper_edit {folder: "."}` (held: it uses a little AI credit) instead and cut those clips by its line numbers
  (`add {line: N, at}`). Pure scenery needs no transcription.
- To choose moments by eye, place a candidate and `look` at it (step 3)
  before exporting anything.

## 2. Cut on the beat (batch 2)

One `add` per shot: `at` = a bar time, `from`/`to` = the moment in the clip,
length = to the next bar. `mute: true` on footage under music, unless its
own sound (waves, a street) should be heard: then `volume` 0.2–0.4.

```json
[{"action": "add", "file": "road.mov", "at": 0, "from": 14.5, "to": 17.18, "mute": true},
 {"action": "add", "file": "temple.mp4", "at": 2.68, "from": 4.2, "to": 4.96, "mute": true,
  "transition": {"kind": "zoom", "seconds": 0.4}, "cue": "scene change: the road arrives at the temple"},
 {"action": "edit", "id": "c1", "to": 11.6},
 {"action": "edit", "id": "video", "grade": "warm"},
 {"action": "text", "at": 0.3, "to": 2.5, "text": "Slow days", "position": "middle",
  "font": "display", "size": 96, "style": "plain", "animate": "rise", "animate_out": "fade"}]
```

Editing rules that hold for any trip:

- **Fill every slot.** A clip shorter than its slot (a 2.1 s clip on a
  2.28 s bar) leaves a black gap before the next shot. Know each clip's
  length first (`scenes {file}` or `show` after adding it) and give a short
  clip a shorter slot, or `speed` it to fit.

- **Open strong**: the most striking moving shot first, 1.5–2.5 s. Then
  establish the place, then details (food, hands, faces, textures), then
  movement (walking, transport), then the payoff (view, sunset). End on a
  shot that holds 0.6–1.4 s, with the music faded out on it.
- **Shots 1.5–3 s** on most beats; vary them: wide, close, wide. Never two
  near-identical frames back to back.
- **Mostly hard cuts.** A dissolve between every shot reads as a slideshow:
  Studio's check flags it. Use a transition only where its cue is true (a
  change of place, time passing, an energy shift with the music), at most a
  few per film.
- **Wide footage in a tall frame** keeps about a third of the width. Check
  with `framing {id}` and set `focus [x, y]` where the subject is, or
  `fit: "blur"` for a view that must be seen whole.
- **Words** (`text`; if export says they "were set by hand", put them in
  an edl as the `studio` skill shows): one short title (2–4 words) on the opening, place names as small
  lower text when they help. Text height 7–10% of the frame height (about
  130–190 px in a 1920 tall frame); keep it in the middle safe area.
- **Grade**: one look for the whole film (`edit {id: "video", grade}`);
  `grade` lists them. Golden, warm, soft-film, teal-orange suit most travel;
  check skin and sky with `look`.
- **Sound**: the music carries it. No whoosh on every cut. An `sfx` only on
  a real on-screen moment (a shutter, a bell), with its cue.

## 3. Check, then export (batch 3)

```json
[{"action": "look", "at": [1.2, 5.0, 9.8]},
 {"action": "export", "name": "trip"}]
```

The export is held the first time with its cost (see the `studio` skill):
ask the person, then run it with `--approve-cost`. Open the `look` frames
with Read before asking: a cut-off
subject or a word over a face goes back to step 2 (`edit {id, from, focus}`).
Then follow the `studio-export` skill to read the scene check and revise.

## Report

Where the film is (`<folder>/videos/<name>.mp4`), its length and size, the
music and shots used, and what Studio's scene check still lists as short.
