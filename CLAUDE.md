# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Poquito-Pong-Una-Te is a two-player Pong betting/journal game by poquitoware. The whole app is one self-contained `index.html` (inline CSS and JS, no build step, no dependencies except Google Fonts). Keep it a single file unless told otherwise. `PROJECT_INSTRUCTIONS.md` holds the full product rules (bets, journal breaks, Big Beak's voice, online protocol, working agreements). Read it before changing gameplay or tone.

It ships two ways: this GitHub repo, and a Claude artifact (slug `f7c623df-77e2-4ff0-9673-7a5b9762e464`) that must keep `capabilities: {room: {}}` declared. After a code change, commit here and republish the artifact with the artifact tools. Declare capabilities before publishing; a new version reloads every open view and empties live rooms.

## Running and testing

- Play locally: open `index.html` in a browser (or `python3 -m http.server` and visit it). Same-device mode works offline; Online mode only works inside the published artifact, where `window.claude.use('room')` exists.
- There is no test suite, linter or package.json in the repo. Logic changes are checked headlessly before publishing with a throwaway jsdom harness: stub the canvas 2D context, fake `AudioContext`, and fake `window.claude.use('room')` with an in-memory bus so two or three windows share one room. Use it to exercise local play, online host/guest/spectator play, bets, journal breaks and the end-of-game cheer.

## Working agreements

- When the user asks questions about the code, answer all of them before changing anything, and wait for their OK before writing code.
- Nothing is persisted (no localStorage). Do not add saving unless asked.
- Style: Bungee for display, Rubik for body, felt-green palette, design tokens in the `:root` block.
- Big Beak (the host) is cocky and foul-mouthed ("fuck ya" in most lines) but never mocks real money losses. Keep the footer's 1-800-GAMBLER line and the "no real money moves" note.

## Code architecture (inside the single `<script>` IIFE)

**Profiles and seats.** Four profile objects `A,B,C,D` (`mkProf`) and a seat array `P=[...]`. `mode` is `local | joining | host | guest | spec`; `me` is this browser's seat online. `setSeats()` maps profiles to seats: local uses `A,B`; online puts this browser's own profile `A` at seat `me` and a `remote:true` profile in the other seat; spectators see `C,D`. `mine(i)` gates every write: XP, achievements, ledger and journal are only tracked for your own seat(s), and remote players' XP/net arrive as `rxp`/`rnet`.

**Game state machine.** `G` holds all match state; `G.phase` is `lobby -> playing <-> journal -> over -> lobby` (plus local-only `paused`). Court physics run in fixed logical units (`W=800,H=500`); `layout()`/`S()` map those to the canvas and rotate to a vertical court in portrait. `sim(dt)` runs only in `local` and `host` modes. The match starts when both bet slips (`SL[0..1]`, stake 0 to 200 in steps of 5) are locked. `point()` triggers a journal break when `|diff - G.ref| >= 3`, then resets `G.ref`. Online, the host auto-resumes a journal break when the guest publishes `jd === G.jn` or after a 95 s timeout (`G.jt`).

**Side effects are separated from state.** `fx*` functions (`fxStart`, `fxPoint`, `fxJournal`, `fxEnd`, `fxLobby`) do sound, host lines, XP and bet settlement. Local/host call them from the sim; guests and spectators call them from `transitions(prev, cur)` when a new host snapshot arrives. Settlement in `fxEnd` is keyed by match id (`G.mid`) through the `settled` Set, so each browser settles a match exactly once.

**Online protocol (presence only, no event topics).** Room name `ppu-<code>`. `pollRoster()` filters peers with `presence.g==='ppu'`, sorts by join time `t` then `id`; index 0 is host, 1 is guest, the rest watch. Seat changes reset the match to the lobby. Host publishes snapshot `s` (`snapshot()`, about 30/s while playing, 4/s otherwise). Guest publishes `py`, `slip` and `jd`. Everyone publishes `g,id,t,nm,xp,net` (`pubMeta`). Guests extrapolate the ball between snapshots in `applyRemote()`.
- Everything received is untrusted: run it through `cleanS`, `cleanSlip`, `cleanName` and `clamp`, and never put remote values into `innerHTML` (use `textContent` or `esc()`).
- Pass presence patches as fresh objects/copies; the platform may freeze them.

**UI.** Tabs `pong | bets | journal | trophies` each have a `render*` function that rebuilds its card from profile data. Host speech is `say(key, vars)` picking from the `L` line table. `ACH` lists the 14 trophies and `checkAch` awards them. Audio is all Web Audio: `beep`, `cheer` (noise crowd), and `mariachi` (an original tune scheduled every 70 to 140 s by `schedMusic`, also on the Música button). Audio starts only after a user gesture.
