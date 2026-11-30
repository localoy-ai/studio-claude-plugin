---
name: studio-export
description: >-
  Export a Localoy Studio film and finish it: check frames first, export to
  MP4 (or M4A/WAV sound), read Studio's scene check, revise what it names
  (at most three rounds), and deliver the file with a plain note. Also other
  sizes of the same film. Use when a film is cut and needs exporting,
  re-exporting, checking or a version for another platform.
---

# Export and finish

Read the `studio` skill first (code mode).

## 1. Look before rendering

```json
[{"action": "look", "at": [1.0, 6.0, 11.5], "project": "trip"}]
```

One moment per section, plus the last second. Open the frames with Read.
A face cut off, words off the frame or over a face: fix it first
(`studio-edit`). `look` costs no render time; an export does.

## 2. Export

```json
[{"action": "export", "name": "trip", "project": "trip"}]
```

`studio-run` holds an export the first time and prints what it bills (Studio
credit for a clean file, by the minute; a little AI credit for the scene
check). Tell the person, ask, and only after their yes run it again with
`--approve-cost`. Each export round is a new yes.

- `format`: `mp4` (default) into `videos/`; `m4a` or `wav` (sound only) into
  `audio/`.
- Studio adds its finish: long shots split (3 s max, the opening 2 s), cuts
  moved onto the music's beat, the grade checked so skin and whites stay
  true, loudness to -14 LUFS (what social apps play at).
- An export of the same film, unchanged, returns the file it already made.
- **Export changes the project**: Studio's finish splits long shots (new
  clip ids, e.g. a punch-in `c8`) and its scene check moves B-roll shots to
  better moments in their takes. Run `show` after an export before editing
  by id again.
- A render over about 30 s runs in the background: the result names a task;
  `{"action": "wait", "task": "<id>", "seconds": 300}` waits for it.
- Each export of a 30 s 1080×1920 film is tens of MB. On a full disk, draft
  at `reel-720` and export the full size once.

## 3. Read the scene check

The export result goes on after `Rendered videos/<name>.mp4 …` with
`Scene check: …`:

- **Fixed:** what Studio already moved (a B-roll shot to a better moment).
  Nothing to do.
- **Still to fix:** yours. Fix it (`studio-edit`) and export again.
- **Checks found:** craft notes on the whole film (too many crossfades, no
  hold on the last shot, …). Fix the ones that are true for this film.
- **Sound, measured:** loudness. No need to measure again.

At most three export rounds. Then deliver and say plainly what is still
short; don't loop.

Each round bills again (a save of the same film within 10 minutes pays only
for added length), so export when the cut is ready, not after every small
change.

## 4. Other sizes

`reframe {project, w, h, name}` makes the same film at another size (a 16:9
of a 9:16 reel) as a new project, keeping music, words and timings. Then
export that project.

## Deliver

One short message: the file's full path, length, size (w × h, MB), whether
it came out clean or watermarked and what it cost, and anything the scene
check still lists. Don't open or play the file yourself.
