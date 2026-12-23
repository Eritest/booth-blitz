# Booth Blitz

The 60-second expo floor challenge — hit the targets, dodge the bombs, chase the ×5 combo. Built for the **Cloud9 x JetBrains hackathon** as a live event-booth game: anyone can understand it in five seconds and finish a round in one minute. No installs, no accounts, no network — open the file and play.

Live demo: https://apps.vipred.com/booth-blitz/

## How to run

Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari). That's it — no server, build step, or internet connection needed. The game is a single self-contained file: all CSS and JavaScript are inline, and all artwork is inline SVG/CSS (zero external requests), so venue Wi-Fi cannot ruin a round.

## How to play

1. Click **Start** (or press `Space`).
2. **Click / tap the blue targets** — each one is worth **+10** points.
3. **Gold targets** are smaller and vanish faster, but worth **+25** points.
4. **Never click the bombs** — they cost **15** points and reset your combo to ×1. Clicking empty space also breaks the combo.
5. **The combo is the game:** every 8 hits in a row raises your multiplier, up to **×5**; a miss or a bomb resets it to ×1. Accuracy matters as much as speed.
6. You have **60 seconds**. Grades: **S ≥ 900, A ≥ 650, B ≥ 400, C below** — the end screen explains what to chase next round.

Keyboard: `Space` start / resume · `P` or `Esc` pause · `M` mute. (Typing in the name field never triggers game shortcuts.)

## Features

- 60-second timed round with a booth-ready HUD (score, time, accuracy, best combo) and a live progress bar.
- Three target types — standard (+10), golden (+25, ~12% of spawns), bomb (−15, avoid) — drifting inside a bounded arena with visible lifetime bars.
- Combo multiplier ×1–×5: every 8 consecutive hits raises it; misses and bombs reset it.
- Difficulty ramp: spawn rate, target drift speed, and target lifetime all tighten as the clock runs down.
- Hit feedback (pop animation, floating `+10`/`+25` text) and WebAudio sound effects synthesized live, with a mute toggle.
- Pause (button, `P`/`Esc`, or auto-pause when the tab is hidden).
- End screen with final score, accuracy, best combo, grade-specific advice, and a **top-5 local leaderboard** with name entry (stored in `localStorage`).
- Persistent best score on the start screen, next to house-target scores to chase.
- Accessible: visible focus states, dialog roles, screen-reader score announcements, reduced-motion support, 44px touch targets, no scroll mid-round, no iOS input zoom.
- Fully self-contained: vanilla HTML/CSS/JS, no CDN, no external fonts or images, no tracking — nothing leaves the player's browser.

## Design

Minimalist and premium: light neutral background (`#fafaf9`), generous whitespace, 1px hairline borders instead of heavy cards, a single restrained accent (deep steel blue `#2456c8`), large light-weight headings, and clear hierarchy. Game-semantic colors only: gold (`#c9a227`) for golden targets and muted red (`#b3382e`) for bombs. No gradients, no neon, no glow.

## Honest limitations

- **Scores are local only** — the leaderboard and best score live in the browser's `localStorage`, so they don't sync across devices and reset if browser data is cleared.
- **No online multiplayer or global leaderboard** — this is a single-player, offline booth game by design.
- **Sound requires a user gesture** — browsers block audio until you click/tap once; the first click initializes the WebAudio context.
- **Difficulty tuning is heuristic** — grade thresholds (S ≥ 900, A ≥ 650, B ≥ 400) were set so a decent player reaches B/A; very skilled players may find S reachable and very new players may find the late-round ramp steep.
