# Booth Blitz

A 60-second arcade aim-and-reaction mini-game, built as an event-booth game for the **Cloud9 x JetBrains hackathon**. No installs, no accounts, no network — open the file and play.

## How to run

Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari). That's it — no server, build step, or internet connection needed. The game is a single self-contained file: all CSS and JavaScript are inline, and all artwork is inline SVG/CSS (zero external requests).

## How to play

1. Click **Start** (or press `Space`).
2. **Click / tap the blue targets** — each one is worth **+10** points.
3. **Gold targets** are smaller and vanish faster, but worth **+25** points.
4. **Never click the bombs** — they cost **15** points and reset your combo to ×1. Clicking empty space also breaks the combo.
5. Chain hits without missing to raise your **combo multiplier up to ×5**.
6. You have **60 seconds**. Grades: **S ≥ 900, A ≥ 650, B ≥ 400, C below**.

Keyboard: `Space` start / resume · `P` pause · `M` mute.

## Features

- 60-second timed round with a live progress bar and HUD (score, time, accuracy, best combo).
- Three target types — standard (+10), golden (+25, ~12% of spawns), bomb (−15, avoid).
- Combo multiplier ×1–×5 that rewards accuracy and punishes misses and bombs.
- Difficulty ramp: spawn rate, target drift speed, and target lifetime all tighten as the round progresses.
- Drifting targets with a visible lifetime bar, hit feedback (pop animation, floating `+10`/`+25` text), and WebAudio sound effects with a mute toggle.
- Pause (button, `P`, or auto-pause when the tab is hidden).
- End screen with final score, accuracy, best combo, grade, and a **top-5 local leaderboard** with name entry (stored in `localStorage`, pre-filled with "Player").
- Persistent best score shown on the start screen.
- Fully self-contained: vanilla HTML/CSS/JS, no CDN, no external fonts or images, no tracking.

## Design

Minimalist and premium, per the project standard: light neutral background (`#fafaf9`), generous whitespace, 1px hairline borders instead of heavy cards, a single restrained accent (deep steel blue `#2456c8`), large light-weight headings, and clear hierarchy. Game-semantic colors only: gold (`#c9a227`) for golden targets and muted red (`#b3382e`) for bombs. No gradients, no neon, no glow.

## Honest limitations

- **Scores are local only** — the leaderboard and best score live in the browser's `localStorage`, so they don't sync across devices and reset if browser data is cleared.
- **No online multiplayer or global leaderboard** — this is a single-player, offline booth game by design.
- **Sound requires a user gesture** — browsers block audio until you click/tap once; the first click initializes the WebAudio context.
- **Difficulty tuning is heuristic** — grade thresholds (S ≥ 900, A ≥ 650, B ≥ 400) were set so a decent player reaches B/A; very skilled players may find S reachable and very new players may find the late-round ramp steep.
