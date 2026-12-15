# Kembar di Dermaga Senja — Spot the Difference

An original spot-the-difference game for the make.fun bounty
**best-spot-the-difference-game-20261215-0400**
("Make the best spot the difference game").

[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![Rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/tulankganteng/best-spot-the-difference-game-20261215-0400/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![Reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/tulankganteng/best-spot-the-difference-game-20261215-0400/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

## The game

Two harbours at dusk, painted side by side — near-identical twins.
Somewhere between them, things have quietly changed: a sail turned
blue, the dock cat vanished, a lantern went missing from the string,
the market sign reads something else. Find every difference before
the lanterns go out.

- **Five harbours, rising difficulty** — Dermaga Senja (7
  differences), Pasar Pagi (8), Kebun Teh Hujan (9), Stasiun Malam
  (10) and Pelabuhan Fajar (12), each with its own palette: dusk
  purple, market morning, rainy tea-green, station midnight, dawn
  rose. Sixteen kinds of difference rotate through them — sails,
  flags, moons, clocks, chimney smoke, jumping fish, a bright new
  star, a buoy that lost its stripe…
- **A real game loop** — a countdown scaled to the level, combo
  scoring (×1–×5, reset by a wrong click), an 8-second penalty for
  guessing, three hints per level that pulse a dashed ring around a
  hidden difference for −50 points, progress dots, a big
  "still to find" counter, time-bonus scoring, and a persistent
  best score.
- **Markers that teach** — every find rings BOTH pictures in green
  with a ✓ badge and names what changed ("the dock cat vanished"),
  so the pair stays readable as the counter falls.
- **Alive, but fair** — gulls flap, lanterns sway, boats bob, the
  cat's tail flicks and a fish jumps, identically on both sides, so
  motion never fakes a difference. Everything is drawn and
  synthesized at runtime: canvas-painted harbours, WebAudio chimes,
  no images, no network.
- **Controls** — mouse click on either picture; or keyboard only:
  arrows move the brass reticle, Tab swaps picture, Enter marks,
  H hint, R restart, M mute, 1–5 jump to a level. Seeded screenshot
  staging via `?shot=play|hint|win|title&level=N`.

## Layout

- `game/` — the playable game as static files (`game/index.html`,
  no build step, no network requests).
- `main.ts` — the hand-in program: copies `game/` and
  `screenshots/` to `/output` and writes `dossier.json` via
  `vendor/makefun-game.ts`.
- `screenshots/` — 4 real renders of the game (mid-hunt with green
  markers and differences still hiding, a hint pulse, the dawn
  harbour finale, the level-complete card).
- `shots.json` — the screenshot staging queries used to take them.

Run locally: `node serve.ts`, then open http://localhost:8080.
Hand in locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.

## License

MIT — see `LICENSE`.
