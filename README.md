# Poquito-Pong-Una-Te

A two-player Pong game by poquitoware. The ball is a hummingbird, the court is poker felt, and the host, Big Beak, is cocky and foul-mouthed.

## How it plays

- **Bets:** Before each match, each player picks who they are backing and scrolls a stake from $0 to $200 in $5 steps. When both bets are locked in, the match serves. The result updates both ledgers.
- **Journal:** Whenever the lead moves by 3 points from the last checkpoint, the player who just scored has to log a journal entry before play continues.
- **Gamification:** XP, levels, daily journal quest and streak, and 14 trophies.
- **Sound:** All synthesized with the Web Audio API. A crowd cheer plays at the end of each game, and a 10-second mariachi-style tune plays every minute or two.
- **Modes:** Same device (touch your half of the court, or W/S and the arrow keys), or online in a shared room.

Nothing is saved. Reloading the page clears all bets, journal entries and XP.

## Files

`index.html` is the whole game: HTML, CSS and JavaScript in one file, no build step. Open it in a browser to play on one device.

## Online play

Online play uses the Claude artifact `room` capability, so it only works when the page is published as a Claude artifact with `capabilities: {room: {}}`. Both players must be signed in and have access to the artifact. Opened as a plain file, the Online option reports that it can't reach the live room, and Same device mode still works.

## Responsible gambling

This is a tracker. No real money moves. If gambling stops being fun, call 1-800-GAMBLER.
