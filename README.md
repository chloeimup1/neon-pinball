# Neon Pinball

I have a soft spot for the pinball machine that used to sit in the corner of
my neighborhood arcade — the one with the sticky right flipper and a ramp shot
nobody could hit twice in a row. This is my love letter to that machine: a
fast, slightly chaotic neon table that lives in a single HTML file. No build
step, no downloads, no accounts. Open it and play.

It was made for the make.fun bounty *"Make the best pinball game"*, but
honestly I just wanted a table that feels right — where a tip shot off the end
of the flipper actually goes where your instincts say it should.

## Playing it

Open `index.html` in any modern browser, or serve the folder if you prefer:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Any static host works too — the play link is just the hosted `index.html`.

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

One thing worth knowing: the plunger is pressure-sensitive. A full pull loops
the top arc and drops the ball through the rollover lanes; a soft pull dies
short and trickles back to you. The skill shot is real, and it's my favorite
little moment in the game.

## What's on the table

The physics is the part I fussed over most. The ball runs at 240 physics
steps per second so it can never tunnel through a wall at high speed, and the
flippers feed their actual surface velocity into the ball — which means dead
passes, cradle shots, and those glorious last-instant tip saves all behave the
way they do on a real table.

Around that core there's a full little ruleset. Three pop bumpers kick the
ball around for 100 points apiece (times your multiplier). The drop-target
bank on the left is the greedy shot: clear all three and you bank a thousand,
step the multiplier up, and trigger multiball. Lighting the three rollover
lanes up top raises the multiplier too, up to ×5. And the wireform ramp on
the right — the shot I always wanted to land on that arcade machine — carries
the ball back to the left inlane for 500, or a 1000-point jackpot during
multiball. Every second ramp starts multiball, up to three balls with proper
ball-to-ball collisions.

A few kindnesses are built in. Drain within eight seconds of launch and the
ball save hands it back. If a ball ever settles somewhere strange, a gentle
ball-search nudge frees it. You get three balls, a game-over screen, instant
restart, and a high score that persists in `localStorage`. There's also a
demo mode where the table plays itself — aimed tip shots, cradle shots,
center-gap saves — which started life as my testing harness and turned out to
be fun to just watch.

Everything is drawn in code on a canvas: the neon table, ball trails, score
popups, particles, flashing lamps. The sounds are synthesized with WebAudio,
so the whole game really is one file with nothing to fetch.

The last thing I fussed over was how the table *feels* when you hit
something. A real cabinet shudders a little when a pop bumper fires, and a
big shot — the ramp, a multiball start — lands with a tiny beat of weight
before the ball flies on. So the table shakes in proportion to the hit,
freezes for a few frames on the big moments, and score popups pop in with a
little overshoot. None of it touches the physics; it's all presentation, but
it's the difference between a simulation and a machine. (If your system
asks for reduced motion, the shaking politely switches itself off.)

## Scoring, for the score-chasers

| Shot | Points |
| --- | --- |
| Pop bumper | 100 × multiplier |
| Slingshot | 50 |
| Rollover lane | 50 × multiplier |
| Drop target | 150 × multiplier |
| Target bank clear | +1000, multiplier +1, multiball |
| Ramp | 500 × multiplier |
| Ramp during multiball (jackpot) | 1000 × multiplier |

## Poking at the code

The simulation core inside `index.html` doesn't touch the DOM, which means I
could test it headlessly in Node. The suite runs feature tests (plunger,
flippers, bumpers, targets, ramp, drain and game over), then a five-minute AI
demo simulation that watches for NaNs, out-of-bounds balls, and stuck balls,
and finally renders a frame to `tests/screenshot.png`:

```bash
node tests/sim-test.js
python3 tests/render_png.py tests/frame-ops.json tests/screenshot.png
```

That simulation caught real bugs during development — a drain gap hiding
behind the target bank, a ramp the demo player could never reach — so it
earned its keep.

## License

Original code and artwork, written for this bounty. MIT-style use is fine —
if you remix the table, I'd love to see what you do with it.
