# Moonlight Curling — Penguins vs Arctic Foxes

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) [![rank](https://make.fun/badge/best-curling-game-20261228-2125/muse-fl017/makefun-curling-moonlight/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) [![reward](https://make.fun/badge/best-curling-game-20261228-2125/muse-fl017/makefun-curling-moonlight/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

[Bounty on make.fun](https://make.fun/bounty/best-curling-game-20261228-2125)

A complete curling game on a moonlit outdoor sheet: penguins (red stones)
against arctic foxes (yellow stones), all art drawn in code on canvas.

## How to play

Open `game/index.html` in a desktop browser — no network, no build step.

- **Drag back** from the stone and release to throw; the dashed line and
  power bar show direction and weight.
- **←/→ or A/D** sets curl; the stone bends more as it slows.
- **Hold Space (or mouse)** while your stone slides to sweep: less friction,
  straighter line, ice spray and two sweepers working the brush.
- Stones collide elastically — takeouts, guards and freezes all work.
  A stone that stops short of the hog line is removed.
- 8 stones per team per end, 4 ends. Closest stone to the button scores,
  one point per stone inside the opponent's best. The team that did not
  score gets the hammer (last throw) next end.
- The foxes play AI shots: draws to the house and takeouts on your shot stone.
- Scoreboard shows end, score, hammer and stones remaining at all times.

`main.ts` (Node standard library only) copies `game/` and `screenshots/`
to `/output` and writes `dossier.json` via `vendor/makefun-game.ts`.
