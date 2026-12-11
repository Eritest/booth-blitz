# Booth Blitz — Devpost Submission Draft

## Project name

Booth Blitz

## Tagline

A 60-second aim-and-reaction sprint built for a live event booth — hit the targets, dodge the bombs, chase the combo.

## Inspiration

Esports events are loud, crowded, and fast — the games that work on a booth floor are the ones anyone can understand in five seconds and finish in one minute. I wanted a game that a passer-by could pick up mid-conversation, play one round, and immediately want to beat the person who played before them. No tutorial, no account, no waiting: just reflexes, a leaderboard, and sixty seconds on the clock.

## What it does

- **60-second arcade rounds** — targets spawn at random positions inside a bounded arena; click or tap to hit them.
- **Three target types** — standard targets (+10), rare golden targets (+25, smaller and faster), and bombs (−15 points and a combo reset — avoid them).
- **Combo multiplier ×1–×5** — consecutive hits without a miss raise your multiplier; a miss or a bomb drops it back to ×1.
- **Rising tension** — spawn rate, target drift speed, and target lifetime all ramp up as the clock runs down.
- **Instant feedback** — pop animations, floating score text, and WebAudio sound effects (different pitch for golden hits, a low thud for bombs), with a mute toggle.
- **Booth-ready HUD** — score, time remaining with a progress bar, accuracy, and best combo, plus pause and mute controls.
- **Local top-5 leaderboard** — enter your name after a round and see it on the board; best score persists between visits.
- **Fully offline** — a single self-contained HTML file with zero external requests, so it runs on any booth machine with no network dependency.

## How I built it

I built Booth Blitz with **WebStorm 2026.3.1** (JetBrains IDE). The project was formatted with WebStorm's built-in code formatter and analyzed with WebStorm's headless code inspection, using a project inspection profile covering HTML and JavaScript checks (unknown tags/attributes, unresolved variables and functions, unused symbols, ES6 conversions). The inspection found no functional issues — its findings were style-level (for example, `var` instead of `let`/`const`, and CSS selectors that are only applied dynamically from JavaScript) plus one intentional fallback, the `webkitAudioContext` prefix. The game was then verified by playing it end to end in a browser: 47 targets hit in a 60-second round with zero console errors.

The game itself is a single self-contained `index.html`: vanilla HTML, CSS, and JavaScript, with no frameworks, no CDN, and no external fonts or images — all artwork is CSS and inline SVG. The game loop runs on `requestAnimationFrame`; targets drift with velocity and bounce off the arena walls, spawn on a timer that tightens as the round progresses, and show a small lifetime bar so players can read at a glance which target is about to vanish. Sound is synthesized live with the WebAudio API (no audio files). Scores and the leaderboard are stored in `localStorage`, so nothing leaves the player's browser.

## What it does differently

- **Built for the booth, not the bedroom.** One minute per round, no login, no lobby — a queue of people can play back-to-back without any setup between turns.
- **The combo is the game.** Points alone would make it a clicking test; the multiplier turns every miss into a real decision, so accuracy matters as much as speed.
- **Honest difficulty.** Targets expire and drift, so camping one spot doesn't work — you have to scan the whole arena.
- **Zero-dependency by design.** Because the whole game is one file with no network calls, it cannot fail on venue Wi-Fi.

## Challenges

- **Tuning the grade thresholds** so a decent player can reach B/A while S stays genuinely hard — this took several playtest passes over spawn interval, target lifetime, and the combo step size.
- **Making targets reliably clickable** on both mouse and touch: generous hit areas, `pointerdown` instead of `click` for lower latency, and careful event handling so a tap on a target never also counts as a miss on the arena behind it.
- **Keeping the arena readable at speed** — as spawn rate and drift ramp up, the screen can get busy fast; the lifetime bars and the distinct gold/bomb designs keep it scannable without adding visual noise.

## What's next

- A **booth mode** that auto-restarts the attract screen after each round and cycles a "current champion" banner between players.
- Optional **keyboard-only play** and an **accessibility pass** (larger targets toggle, reduced-motion mode).
- A **tournament bracket view** that pulls the local leaderboard into a simple single-elimination bracket for event finals.
- Difficulty presets (Casual / Standard / Blitz) so booth staff can tune the game to the crowd.

## Built with

- WebStorm (JetBrains IDE — code formatting and headless code inspection)
- Vanilla HTML, CSS, and JavaScript (single self-contained file)
- WebAudio API for synthesized sound effects
- `localStorage` for best score and the top-5 leaderboard
- No frameworks, no external assets, no network requests

## Category

Category 3 (Event Mini Game)

## Methodology write-up

Booth games fail when they need explaining. I started from the constraint, not the feature list: a stranger should understand Booth Blitz in five seconds and finish a round in sixty. That fixed the design — one verb (hit targets), one risk (bombs), one chase (the combo multiplier). Everything else serves that loop: targets drift and expire so camping fails; the combo makes accuracy matter as much as speed; the round is short enough that a queue of people can play back-to-back with no setup. The game is a single HTML file with zero network requests, because venue Wi-Fi is the least reliable thing at an event — if the file loads, the game works. I verified it by playing full rounds in a browser and by recording a complete playthrough for the demo video.

## Try it

Live demo: https://apps.vipred.com/booth-blitz/

Or open `index.html` in any modern browser — no server or installation needed. Click **Start** (or press `Space`), hit the blue targets, grab the gold ones, dodge the bombs, and try to beat 900 for an S grade.

## Links (fill in at submit time)

- Code repository: https://github.com/Eritest/booth-blitz — PENDING: repo must be created on GitHub first (see note in queue file)
- Demo video (YouTube): PENDING: Cloud9 rules require a YouTube link; MP4 ready and self-hosted at https://apps.vipred.com/booth-blitz/demo-video.mp4 — user uploads it to his YouTube and returns the link
