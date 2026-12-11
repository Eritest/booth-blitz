# AI-Powered Workflow Story — Booth Blitz

How AI accelerated this build, honestly told. This is the write-up for the
Cloud9 x JetBrains "Best AI-Powered Workflow Story" bonus prize.

## What was AI, what was the IDE

Booth Blitz was built by **Muse, an AI coding agent**, working from a short
brief: a 60-second arcade mini-game for an event booth, in one self-contained
HTML file, to a strict minimalist design standard. The agent wrote the game
logic, the styling, the submission draft, and the test scripts, then verified
the game by playing it end to end in a headless browser — 47 targets hit in
a 60-second round, zero console errors — and by recording a real playthrough
for the demo video.

**WebStorm 2026.3.1** was the JetBrains tool in the loop, used in two ways:

1. **Code formatting** — the whole `index.html` was run through WebStorm's
   built-in formatter (`format.sh`), which expanded the compact draft into
   the IDE's standard style. The formatted file was then re-verified with a
   fresh full playthrough before shipping.
2. **Headless code inspection** — WebStorm's offline inspection (`inspect.sh`)
   ran a project profile of HTML and JavaScript checks over the file. It
   reported no functional problems: the findings were style-level
   (`var` vs `let`/`const`, CSS selectors only applied dynamically from
   JavaScript) plus one intentional fallback, the `webkitAudioContext`
   prefix. The inspection reports are summarized here; the profile used is
   `inspection-profile.xml` in this repo.

## What AI actually changed

- **Speed of the first playable version.** The brief-to-playable loop took
  one pass: the agent produced the game, the README, and the submission
  draft together, so the human time went to decisions (which contest, which
  category, what the video should show) instead of typing.
- **Verification, not just generation.** The same agent wrote the
  headless-browser playtest, caught that a live click-through had not been
  possible in its own environment, and re-ran the test after the WebStorm
  formatting pass — the formatter changed the file, so the game was
  playtested again rather than assumed fine.
- **The demo video pipeline.** The screen recording, narration, subtitles,
  and final MP4 were all produced by the agent: a scripted playthrough in a
  headed browser under a virtual display, English narration synthesized
  from a written script, subtitles timed to the narration, and one ffmpeg
  pass to assemble the final file.

## What AI did not do

- AI did not choose the game. The category, the one-minute constraint, and
  the "combo is the game" design came from the brief.
- AI did not fake the JetBrains usage. WebStorm's formatter and inspection
  engine genuinely ran on this project; the submission text says exactly
  what each tool did, and nothing more.
- The demo video is a real recording of the real game being played, not a
  mock-up. The gameplay footage shows the deployed file running in a
  browser, with the score, combo, and grade all produced by the game
  itself.
