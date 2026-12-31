# 冰壶智谋局 · Curling Tactics

![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)
![rank](https://make.fun/badge/best-curling-game-20261228-2125/zwenn66/curling-tactics/rank.svg)
![reward](https://make.fun/badge/best-curling-game-20261228-2125/zwenn66/curling-tactics/reward.svg)

An original, complete curling game in a single self-contained HTML file,
built for the make.fun bounty
[Make the best curling game](https://make.fun/bounty/best-curling-game-20261228-2125)
($100 USDC, 50 paid places).

## Play it

Open `game/index.html` in a desktop browser (Chrome recommended). No build
step, no downloads, no network requests, no external assets — all art is
drawn by the game's own code and all sound is synthesized with WebAudio.

`game/index.html?demo=1` loads a staged mid-match position (end 4, score
3:2, stones from both teams in the house, a visible brush trail, hammer with
red) — that is the position used for the entry screenshots.

## The game

Top-down sheet with the house, tee/back/hog lines and the free guard zone.
You play red against an AI opponent over configurable ends (2/4/6/8) and
stones per end (4/6/8), with full end/hammer/score tracking, hog-line and
out-of-bounds rules, and free-guard-zone protection (the standard five-stone free guard zone (first five stones of the end
deliveries protect the opponent's guard stones; a violation restores the
guard and voids the delivered stone).

### Innovation: the ice remembers

- **Ice-trace memory grid** — brushing and sliding write into a friction
  grid covering the sheet. Traced ice is slicker (up to −38% friction) and
  curls more, shown as an orange heat map. Traces persist within an end and
  35% survive the resurfacing between ends, so early stones pave lines that
  later stones — yours or the AI's — can ride or must avoid.
- **Rhythm + side brushing** — after delivery, alternate `A`/`D` (about
  every 260 ms) for peak brushing efficiency with combo bonuses; holding a
  side brushes that side and bends the stone's line. Brushing spends stamina;
  `Space` is a sprint brush. Sweep sound is band-passed white noise whose
  pitch follows brush intensity.
- **Ice-temperature drift** — the sheet warms as stones are delivered,
  friction falls and the ice visibly warms in colour, so the same weight
  travels farther late in an end.
- **Three physically distinct shots** — Guard (low speed, curl damped,
  end-of-slide braking for precise placement), Draw (amplified curl, most
  brush-sensitive, for pinpoint house placement) and Take-out (faster
  delivery, extra collision impulse to clear stones).
- **Transparent AI with tactical memory** — the AI announces its intent and
  reasoning, reads stone clusters and guard blockages, weighs hammer, score
  and remaining ends, and remembers which shot type you favour (≥45% of 3+
  deliveries) to counter it: clearing your draws early, removing your
  guards, or spreading out against your take-outs. It brushes its own stones
  and never fouls the free guard zone.
- **Between-end tactic cards + ice conditions** — pick one of three tactics
  each end (precision guide showing the full predicted landing spot, power
  brushing, or attacking play) under a random ice condition (fast / slow /
  big-curl / standard).
- **Golden landing ratings, combos and highlight moments** — placements are
  rated (golden / precise / excellent), consecutive precise shots build a
  combo (display only, never affects the official score), and decisive
  last stones, chain collisions and near-button draws trigger slow-motion
  highlight banners.
- **Blueprint-contour visuals** — deep-teal blueprint sheet with fine grid,
  contour rings around the house, glowing brush trails, and a resurfacing
  machine (Zamboni) animation sweeping the sheet between ends.

### Controls (keyboard + mouse)

| Input | Action |
| --- | --- |
| Mouse move | Aim |
| Drag / hold and release | Set power and deliver |
| `1` / `2` / `3` | Guard / Draw / Take-out |
| `Q` / `E` | Curl direction |
| Mouse wheel | Fine power adjustment |
| `A` / `D` alternating | Rhythm brushing |
| Hold `A` or `D` | Brush left / right to bend the line |
| `Space` | Sprint brush (stamina) / deliver |

The predicted path is simulated with the same physics as the real slide
(ice temperature, ice traces, shot profile, guard braking) up to the
stopping point, excluding brushing and collisions; only the precision-guide
tactic card shows it in full, other cards show the first 65%.

## Repository layout

```
main.ts                  Node 22 entrypoint: hands the entry in (see below)
vendor/makefun-game.ts   make.fun kit library, copied unchanged (see below)
game/index.html          the whole game — markup, styles, logic, art, sound
screenshots/             3–4 real renders of the game (see screenshots/README.md)
LICENSE                  MIT
```

## Handing the entry in (make.fun)

`main.ts` (Node 22.18+, standard library only) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` there with
`buildDossier` from the vendored kit library:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`vendor/makefun-game.ts` is copied byte-for-byte from the official kit
starter (`starter/vendor/makefun-game.ts`) and is never edited; it is the
only non-original file in the entry and is not part of the game.

## Licence

MIT — see `LICENSE`. Game design, names, text, art and sounds are original
to this entry.
