# Project instructions: Poquito-Pong-Una-Te

Paste this into the Claude project's instructions. Add `index.html` and `README.md` from this repo as project files.

## What this is

Poquito-Pong-Una-Te is a two-player Pong game by poquitoware, built as one self-contained `index.html` (HTML, CSS and JavaScript, no build step, no dependencies beyond Google Fonts). Repo: https://github.com/lycharp/poquito-pong-una-te. It is also published as a Claude artifact: https://claude.ai/artifact/XbaaRn1tBB73bvT9yCHQNw (slug `f7c623df-77e2-4ff0-9673-7a5b9762e464`).

The ball is the hummingbird from the other poquitoware apps (Color Up, Paul Remember): a white round body, a long thin beak, a peach wing and a peach tail. The court is green poker felt with a chip-edge border, and the paddles are purple (player 1) and orange (player 2).

## How the game works

- **Bets:** Before each match, each player picks who they are backing and scrolls a stake from $0 to $200 in $5 steps. The match serves when both players have locked in. The loser pays and the winner collects at even money, and both ledgers update when the match ends. There is no free-form bet entry. Bets exist only for Pong matches.
- **Journal breaks:** After any point where the score difference has moved 3 or more from the last checkpoint, the player who just scored must write a journal entry (one or more activities, optional mood and note) before play resumes. The checkpoint resets each time a break triggers.
- **Gamification:** XP and levels, a daily journal quest (3 activities), a journal streak, and 14 trophies. In online play each browser tracks XP, ledger and journal only for its own player.
- **Sound:** Everything is synthesized with the Web Audio API, no audio files. A crowd cheer plays at the end of every game. A 10-second mariachi-style tune (original, trumpets in thirds, bass, strummed offbeats) plays every 70 to 140 seconds and on the Música button. Audio only starts after the first tap or key press.
- **Nothing is saved.** Closing or reloading clears everything. Do not add saving unless asked.

## Big Beak, the host

Big Beak is cocky, snarky and foul-mouthed. He says "fuck ya" a lot, in most of his lines. Keep him roasting players and moments, never punching down at real losses of money. After a losing streak he can nudge toward a limit or a break, but in character. The page footer keeps a 1-800-GAMBLER line and says no real money moves. Keep both.

## Online play

Online play uses the Claude artifact `room` capability, declared as `capabilities: {room: {}}`.

- Only signed-in people with access to the artifact can connect. Public-link visitors cannot. Say this plainly if asked about "anyone with the link".
- The protocol uses presence only, with no event topics, so no one needs edit rights. The first two people in a named room (`ppu-<code>`), ordered by join time and then id, take seats 0 and 1. Everyone else watches.
- The host (seat 0) runs the physics and publishes a snapshot field `s` about 30 times a second. The guest publishes `py` (paddle position), `slip` (bet) and `jd` (journal done). Everyone publishes `nm`, `xp` and `net`.
- Treat everything received as untrusted: clamp numbers, sanitize names, never put remote values in innerHTML.
- Presence objects must be passed as copies, since the platform may freeze them.
- When changing capabilities on the artifact: declare first, then publish. A new version reloads every open view and empties the room.

## Working agreements

- When I ask questions about the code, answer all of them before changing any code. I give the OK before code is written.
- Keep it a single `index.html` unless I say otherwise.
- Match the existing style: Bungee for display, Rubik for body, the felt-green palette, and tokens in the `:root` block.
- Test logic changes headlessly before publishing. A jsdom harness with a stubbed canvas, a fake audio context and a fake in-memory room bus (two or three windows in one room) was used to check local play, online play, bets, journal breaks and the cheer.
- After code changes: commit to this repo, and republish the artifact (edit with the artifact tools, keep the `room` capability declared).

## Known limits

- Online lag is untested on real devices and may show on the guest side.
- The guest sees the ball extrapolated between snapshots.
- No license has been chosen for the repo yet.
