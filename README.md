# Neon Pinball

A fast, juicy 2D pinball game that runs entirely in the browser — one HTML
file, zero dependencies, no build step. Built for the make.fun bounty
*"Make the best pinball game"*.

## Play

Open `index.html` in any modern browser, or serve the folder statically:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Any static host works (GitHub Pages, Netlify, …) — the play link is just the
hosted `index.html`.

## Controls

| Action | Keys | Touch / mouse |
| --- | --- | --- |
| Left flipper | `←`, `Z`, `A` | tap left half of the table |
| Right flipper | `→`, `M`, `/` | tap right half of the table |
| Plunger | hold `Space` or `↓`, release to launch | hold the **LAUNCH** button |
| Nudge | `N` | — |
| Pause | `P` | — |
| Sound on/off | `S` | **SOUND** button |
| Start / restart | `Enter` | **START** button or tap the table |

The plunger is pressure-sensitive: a full pull loops the top arc into the
rollover lanes, a soft pull drops the ball short — skill shots matter.

## Features

- **Real physics feel** — gravity, wall restitution, drag, terminal
  velocity, and 240 Hz sub-stepping so the ball never tunnels through walls.
  Flippers carry angular momentum: contact-point surface velocity is fed
  into the ball, so tip shots and dead passes behave like a real table.
- **3 pop bumpers** with kick impulse, flash rings, particles and WebAudio
  blips (100 pts × multiplier).
- **3 drop targets** — clear the bank for +1000, a multiplier step, and
  **MULTIBALL**.
- **3 rollover lanes** at the top — light all three to raise the score
  multiplier (up to ×5).
- **Wireform ramp** — shoot the right-side funnel and the ball rides the
  ramp back to the left inlane (+500 × multiplier; +1000 jackpot during
  multiball). Every 2nd ramp starts multiball (up to 3 balls, with
  ball-to-ball collisions).
- **Slingshots, inlanes/outlanes, ricochet posts** and a one-way gate at
  the plunger-lane exit.
- **Ball save** — drain within 8 seconds of launch and the ball comes back.
- **Anti-stuck ball search** — if a ball ever settles somewhere odd it gets
  a gentle nudge; a safety net respawns it if physics ever goes numeric.
- **3 balls per game**, game-over screen, instant restart, and a persistent
  high score (`localStorage`).
- **Demo mode** — an AI plays the table (aimed tip shots, cradle shots,
  center-gap saves), handy for attract mode and testing.
- **Presentation** — neon table rendered on canvas with a pre-rendered
  static layer for 60 fps, ball trails, score popups, particles, flashing
  lamps, responsive layout for phone and desktop, and synthesized WebAudio
  sound effects with a mute toggle. All graphics are drawn in code; no
  external assets.

## Scoring

| Shot | Points |
| --- | --- |
| Pop bumper | 100 × multiplier |
| Slingshot | 50 |
| Rollover lane | 50 × multiplier |
| Drop target | 150 × multiplier |
| Target bank clear | +1000, multiplier +1, multiball |
| Ramp | 500 × multiplier |
| Ramp during multiball (jackpot) | 1000 × multiplier |

## Development & tests

The simulation core in `index.html` is DOM-free, so it can be exercised
headlessly. The test suite extracts the game scripts, runs feature tests
(plunger, flippers, bumpers, targets, ramp, drain/game-over), a 5-minute
AI demo simulation checking for NaNs, out-of-bounds balls and stuck balls,
and renders a frame to `tests/screenshot.png`:

```bash
node tests/sim-test.js
python3 tests/render_png.py tests/frame-ops.json tests/screenshot.png
```

## License

Original code and artwork, written for this bounty. MIT-style use is fine.
