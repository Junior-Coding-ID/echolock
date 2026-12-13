# ECHOLOCK — The Lost Cartography

[![make.fun bounty](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/Junior-Coding-ID/echolock/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/Junior-Coding-ID/echolock/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)

*Pulse the unknown. Find the signal. Unlock the way home.*

An original maze-cartography game. You cannot see the whole labyrinth — but
every **Echo Pulse** reveals nearby corridors, fills your persistent chart
map (unknown → scanned → visited), and freezes the pursuing **Warden**.
Wake every **Signal Relay** on a floor to unlock its golden exit, then
escape. Three floors, one chart, timed and counted.

## Play

Open `game/index.html` in desktop Chrome. No network, no build step.

- **WASD / arrow keys** — move (hold to keep moving)
- **SPACE** — Echo Pulse (radius 3 corridor steps, cooldown 6 moves)
- **E** — activate an adjacent Signal Relay
- **Click** — step to an adjacent cell; click yourself to pulse
- **R** — restart the expedition

## Systems

- Seeded recursive-backtracker mazes with ~12% braided loops, BFS-validated
  connectivity, exit placed at the farthest reachable cell.
- Three floors: 15×11 (2 relays), 17×13 (3 relays, Warden every 4 moves),
  19×13 (3 relays, Warden every 3 moves).
- The Warden patrols a deterministic loop, telegraphs its next cell, and
  freezes for 2 moves when caught in a pulse. Collision costs +5s and sends
  you back to your last relay; three collisions lose the chart.
- HUD: TIME, STEPS, RELAYS, PULSE. Sidebar: live chart map with
  CHARTED %, objective checklist, Warden status, controls.
- Tiny WebAudio bleeps; zero external assets.

Screenshots are genuine renders of the game's own code, reached by really
playing its logic (BFS auto-walk, real pulses, real relay activation) via
`?shot=cover|title|warden|win`.

MIT licensed. Built for the make.fun "best maze game" competition.
