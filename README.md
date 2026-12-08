# Neon Harbor Pinball

A three-ball harbor table in a single HTML file. There's a lighthouse in the
middle of the playfield, two little sailboats riding the swell under it, and
a wireform ramp that sweeps over the name board like it owns the place. It's
the sister table to Neon Harbor City — same harbor, smaller boat.

I built it for the make.fun bounty *"Make the best pinball game"*, mostly
because I wanted a table that feels like the machine in the corner of my old
neighborhood arcade: the one with the sticky right flipper and a ramp shot
nobody could hit twice in a row. This one has no sticky flipper. I checked.

Open `index.html` and play. No build step, no downloads, nothing to fetch —
the whole table, artwork and sounds included, lives in that one file.

## Playing it

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Any static host works too; the play link is just the hosted `index.html`.

| Action | Keys | Touch / mouse |
| --- | --- | --- |
| Left flipper | `←`, `Z`, `A` | tap left half of the table |
| Right flipper | `→`, `M`, `/` | tap right half of the table |
| Plunger | hold `Space` or `↓`, release to launch | hold the **LAUNCH** button |
| Nudge | `N` | — |
| Pause | `P` | — |
| Sound on/off | `S` | **SOUND** button |
| Start / restart | `Enter` | **START** button or tap the table |

The plunger is pressure-sensitive, and the table tells you so: PULL is
painted down the launch lane. A full pull loops the top arc and drops the
ball through the rollover lanes. Ease off early and the ball trickles
through the middle lane instead — that's the skill shot, worth +250, and
the middle lamp pulses while it's live so you can see the window closing.

## What's on the table

The physics is the part I fussed over most. The ball runs at 240 physics
steps per second so it can't tunnel through a wall at speed, and the
flippers feed their real surface velocity into the ball — dead passes,
cradle shots, and last-instant tip saves all behave the way your instincts
expect. The ball's trail even warms from blue to amber to pink as it picks
up speed, which is a small thing, but you start reading speed off it
without noticing.

The rules grew around the artwork. Every lit rollover lane and every dock
target lights one letter of the HARBOUR inserts above the flippers; light
all seven and the harbor pays 1500. The three dock targets on the left are
the greedy shot: clear the bank for +1000, a multiplier step, and
multiball. Lighting all three top lanes steps the multiplier too, up to
×5 — there's a little ladder of lamps down the right side so you can watch
it climb. The harbor ramp carries the ball back to the left inlane for
500, every second ramp starts multiball (up to three balls, with proper
ball-to-ball collisions), and during multiball the ramp's jackpot lamp
lights and the shot pays 1000.

A few kindnesses are built in. Drain within eight seconds of launch and
the ball-save lamp between the flippers hands the ball back. If a ball
ever settles somewhere strange, a gentle ball-search nudge frees it. Three
balls, instant restart, high score kept in `localStorage`. There's also a
demo mode where the table plays itself — aimed tip shots, cradle shots,
center-gap saves — which started life as my testing harness and turned out
to be fun to just watch.

The sounds are small WebAudio recipes, no samples: each pop bumper rings
its own bell pitch (left low, right high), the plunger is a spring twang
with a noise tick, flippers click like real switches, and the ramp rattles
as the ball climbs. And yes, the playfield is a little scuffed — faint
wear arcs around the bumpers and flippers, the way a loved table gets.
The two cream cards at the drain are the house rules, same as real
tables wear on their aprons.

One more feel thing: a real cabinet shudders a little when a pop bumper
fires, and a big shot lands with a tiny beat of weight. So the table
shakes in proportion to the hit, freezes for a few frames on the big
moments, and score popups pop in with a slight overshoot. None of it
touches the physics; it's all presentation, but it's the difference
between a simulation and a machine. (If your system asks for reduced
motion, the shaking politely switches itself off.)

## Scoring, for the score-chasers

| Shot | Points |
| --- | --- |
| Skill shot (middle lane off the plunge) | 250 |
| Pop bumper | 100 × multiplier |
| Slingshot | 50 |
| Rollover lane | 50 × multiplier |
| Dock target | 150 × multiplier |
| Dock bank clear | +1000, multiplier +1, multiball |
| HARBOUR complete (7 letters) | 1500 |
| Ramp | 500 × multiplier |
| Ramp during multiball (jackpot) | 1000 × multiplier |

## Poking at the code

The table logic in the first script inside `index.html` never touches the
DOM, so the tests can run it headlessly in Node. The suite checks the
plunger, flippers, bumpers, dock targets, ramp, drain and game over, then
lets the demo player loose for five simulated minutes watching for NaNs,
out-of-bounds balls, and stuck balls, and finally renders a frame to
`tests/screenshot.png`:

```bash
node tests/sim-test.js
python3 tests/render_png.py tests/frame-ops.json tests/screenshot.png
```

That simulation caught real bugs along the way — a drain gap hiding behind
the target bank, a ramp the demo player could never reach — so it earned
its keep.

## License

Original code and artwork, written for this bounty. MIT-style use is fine —
if you remix the table, I'd love to see what you do with it.
