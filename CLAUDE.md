# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Poquito-Pong-Una-Te is a two-player Pong game by poquitoware: the ball is a hummingbird, the court is poker felt, and the host Big Beak heckles the players. It has match bets, journal breaks, XP/levels, a daily quest and streak, 14 trophies, and synthesized sound. `README.md` covers gameplay; `PROJECT_INSTRUCTIONS.md` is the fuller brief (and the text pasted into the Claude project). Read it before changing gameplay or Big Beak's lines.

## Running

There is no build, no package manager and no test suite in the repo. `index.html` holds all of the HTML, CSS and JS; the only external dependency is Google Fonts (Bungee, Rubik). Open it in a browser to play Same device mode. Online mode only works when the page is served as a Claude artifact (see below). Opened as a plain file, Online just reports it can't reach the room.

The game is also published as a Claude artifact: slug `f7c623df-77e2-4ff0-9673-7a5b9762e464` (https://claude.ai/artifact/XbaaRn1tBB73bvT9yCHQNw).

## Working agreements

- When the user asks questions about the code, answer all of them before changing anything. Wait for their OK before writing code.
- Keep it a single `index.html` unless told otherwise.
- Match the existing style: Bungee for display text, Rubik for body text, the felt-green palette, and design tokens in the `:root` block.
- Nothing is saved; reloading clears everything. Don't add persistence unless asked.
- Big Beak is cocky and foul-mouthed ("fuck ya" in most lines). He roasts players and moments but never punches down at real money losses. After a losing streak he can nudge toward a limit or a break, in character. Keep the footer's 1-800-GAMBLER line and its note that no real money moves.
- Test logic changes headlessly before publishing. Earlier work used a jsdom harness with a stubbed canvas, a fake AudioContext and a fake in-memory room bus (two or three windows in one room) to check local play, online play, bets, journal breaks and the cheer. That harness is **not** in the repo, so rebuild it in the scratchpad when needed.
- After code changes: commit to this repo, then republish the artifact (edit it with the artifact tools, keep `capabilities: {room: {}}` declared). When changing capabilities, declare first, then publish. A new version reloads every open view and empties the room.

## Architecture (index.html)

Several `<style>` blocks, then one `<script>` that wraps everything in a strict-mode IIFE. The script is divided by `/* ---------- name ---------- */` banners, so grep for those to find your way around. Key ideas that span sections:

- **Profiles and seats.** `P[0]`/`P[1]` are the two seats, and `setSeats()` maps profile objects into them by `mode` (`local | joining | host | guest | spec`). `A` is always *this browser's* player. Online, `B` is the remote opponent, and spectators use `C`/`D`. `mine(i)` decides whether this browser owns seat `i`. XP, ledger, journal and trophies only change for seats that are `mine`, so in online play each browser tracks just its own player.
- **Engine vs. effects.** In local mode or as online host, the engine functions (`sim`, `point`, `startMatch`, `endMatch`, `journalDone`) run the physics and rules in an 800×500 logical court (`W`,`H`). The `fx*` functions (`fxStart`, `fxPoint`, `fxJournal`, `fxEnd`) apply the visible and stat side effects and run on *every* client. On the guest, `transitions()` derives them from changes between snapshots. Keep rule logic in the engine and per-client consequences in `fx*`.
- **Phases.** `G.phase` drives everything (lobby → playing ↔ journal/paused → end). Always change it through `setPhase()`, which re-renders the overlay, the bet slips and the HUD.
- **Rendering.** `draw()` paints the canvas each `requestAnimationFrame` in `frame()`. `S(x,y)` maps logical coordinates to the screen and swaps the axes in portrait, so draw through it instead of using raw coordinates. The DOM panels (bets ledger, journal, trophies) are re-rendered as HTML strings, and all user text goes through `esc()`.
- **Bets.** `SL[i]` is each seat's slip (backed player `p`, stake `s` from 0 to 200 in steps of 5, locked `l`), chosen with a horizontal scroller. A match starts when both are locked, and bets settle at even money in `endMatch`/`fxEnd`.
- **Journal breaks.** After a point, if the score difference has moved ≥3 from the last checkpoint, the scorer must log an entry (phase `journal`) before play resumes. The checkpoint resets at each break.
- **Sound.** Everything is synthesized with Web Audio (`beep`, `cheer`, `mariachi`, scheduled by `schedMusic` every 70–140 s). `ac()` lazily creates or resumes the context, so audio only starts after the first user gesture.

## Online play (room presence)

The game gets the room via `window.claude.use('room')` and joins `ppu-<code>`. It uses **presence only**, with no event topics, so players don't need edit rights. Only signed-in people with access to the artifact can connect, never public-link visitors.

- Seats: the first two peers by join time `t`, then `id`, take seats 0 and 1 (`pollRoster`). Everyone else watches.
- The host (seat 0) runs `sim` and publishes snapshot field `s` (`snapshot()`) about 30 times a second. The guest publishes `py` (paddle), `slip` (bet) and `jd` (journal done). Everyone publishes `g:'ppu'`, `id`, `t`, `nm`, `xp` and `net`.
- Treat all remote data as untrusted: run it through `cleanS`/`cleanSlip`-style clamping, sanitize names, and never put remote values in `innerHTML` without `esc()`.
- Pass presence objects as fresh copies, because the platform may freeze them.
- Known limits: lag is untested on real devices, and the guest extrapolates the ball between snapshots.
