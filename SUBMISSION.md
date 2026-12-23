# Booth Blitz — Devpost Submission Draft

## Project name

Booth Blitz

## Tagline

The 60-second expo floor challenge — hit the targets, dodge the bombs, chase the ×5 combo.

## Inspiration

Expo floors are loud, crowded, and fast — in Las Vegas, Berlin, or Austin, the games that work at a booth are the ones anyone can understand in five seconds and finish in one minute. Booth Blitz is built for that moment: a passerby steps up mid-conversation, plays one round, and immediately wants to beat the score the person before them left on the board. No tutorial, no account, no waiting — just reflexes, a leaderboard, and sixty seconds on the clock.

## What it does

Targets spawn at random positions inside a bounded arena and drift as they age; click or tap to hit them. Blue targets are worth +10, smaller gold targets +25, and bombs cost 15 points — avoid them. The combo is the game: every 8 hits in a row raises your multiplier, up to ×5, while a miss or a bomb resets it to ×1, so accuracy matters as much as speed. Spawn rate, drift speed, and target lifetime all ramp up as the clock runs down. A booth-ready HUD shows score, time, accuracy, and best combo; the end screen grades your round (900+ earns an S), explains what to chase next, and saves your name to a local top-5 leaderboard. The whole game is one self-contained HTML file with zero network requests, so it runs on any booth machine — venue Wi-Fi cannot ruin a round.

## How I built it

Booth Blitz was built and verified with WebStorm (JetBrains IDE): formatted with its built-in formatter and analyzed with headless code inspection, then played end to end in a browser. The game itself is vanilla HTML, CSS, and JavaScript — no frameworks, no CDN, no external fonts or images. A `requestAnimationFrame` loop drives drifting targets that bounce off the arena walls and show lifetime bars, so players can read at a glance which target is about to vanish. Sound is synthesized live with the WebAudio API (a brighter blip for gold, a low thud for bombs, with a mute toggle), scores live in `localStorage`, and nothing leaves the player's browser. Keyboard play is built in (Space to start, P/Esc to pause, M to mute), with visible focus states and a reduced-motion mode.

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
