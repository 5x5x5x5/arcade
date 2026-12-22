# arcade

Vibe coded games. Every game is a single static HTML file — no build step, no dependencies.

**Play: https://danielsiegle.com/arcade/**

The root `index.html` is the landing page that lists the games.

## Penelope's Waffle Match (`waffle-match/`)

A match-3 diner. Fill the order on the ticket before the syrup runs out.

Two modes, picked from the title card:

- **Waffle Rush** — each level is an order (e.g. `🧇 0/12`) and a syrup bar that drains.
  Fill the order and it's "Order up!", leftover syrup cashes in at 10 points a second,
  and the next order is bigger with less time. Run dry and it's "Out of syrup!" — the run
  ends with your score, orders served, and a best score kept in `localStorage`.
- **Cozy mode** — the same orders and levels with no timer and no losing, which is the
  game as it was before.

Either way:

- Swipe a tile toward a neighbor, or tap a tile and then a neighbor, to swap. Bad swaps wobble back — no penalty.
- Stuck? After a few idle seconds a possible move starts to pulse (`HINT_AFTER`).
- Five tiles: 🐱 🧇 🚕 🗽 🍎. Matches of 4+ and cascades trigger toasts ("Purr-fect!", "Big Apple Bonus!").
- Every order tile you match pours a little syrup back (`+1.5s`), so playing well buys time.
- The cat on the ticket gets progressively happier as the order fills.
- A cascade that lands right after the buzzer still counts — if it finishes the order, the level clears.
- The clock pauses when the tab is hidden.
- Out of moves? It announces "Fresh waffles!" and reshuffles itself.
- Sound toggle in the HUD. Works on phone or tablet; add it to the home screen for a full-screen version.

Difficulty knobs, in the block marked `Difficulty knobs` at the top of the `<script>`:

- `BASE_TIME` / `TIME_DROP` / `MIN_TIME` — seconds on level 1, seconds lost per level, and the floor.
- `ORDER_BASE` / `ORDER_STEP` — tiles to collect on level 1 and how many more each level adds.
  From level 3 the order splits across two tile types, from level 6 across three.
- `TIME_BONUS` — seconds back per order tile matched. The single biggest kid-friendliness dial.
- `TYPES` — adding a sixth emoji makes matches rarer and the game harder.
- `HINT_AFTER` — idle seconds before a hint pulses. Raise it for less hand-holding.

## Puppy Chase 3D (`puppy-chase/`)

You're the cat; chase the pups around a 3D park. No timer, no losing.

- Drag anywhere (or arrow keys / WASD) to run. The camera swings behind you, and
  dog-face bubbles at the screen edges point to off-screen pups.
- Pups flee when you get close, but you're faster.
- The lawn is checkered and the park has a pale border, so you can see your speed
  and where the edge is. Catches throw off a burst of sparkles.
- Each catch is a bone for the score. Every 5 catches adds another pup, up to 6.
- The 3D is a dependency-free sprite scaler: emoji billboards perspective-projected
  onto a ground plane, camera trailing the cat. No WebGL, no libraries.

Difficulty knobs, at the top of the `<script>`: `CAT_SPEED`, `DOG_FLEE` (the gap
between them is how hard catching is), `FLEE_RADIUS`, and `START_DOGS`/`MAX_DOGS`.

## Waffle Snake (`waffle-snake/`)

Classic snake, except the snake is a stack of waffles glued together with syrup.

- Swipe, use the on-screen pad (touch devices), or arrow keys / WASD. Space pauses.
- Toppings grow the stack by one: 🧈 🍓 🫐 🍌. Golden syrup 🍯 is worth three.
- Edges wrap around; the only way to lose is biting your own waffles.
- The stack glides between cells, and the game pauses itself if you switch tabs.
- Best stack is saved on the device. Milestone toasts at 10, 20, 30, 45 and 60.

Difficulty knobs, at the top of the `<script>`: `COLS`/`ROWS` (board size),
`START_TICK`, `MIN_TICK` and `SPEEDUP` (how fast it gets), and the `TOPPINGS`
weights (raise 🍯's `w` for more bonus syrup).

## Hyper Stack 4D (`hyper-stack/`)

Falling blocks in a real four-dimensional well, 5 x 11 x 2 x 2.

- The four boards on screen are one well. Left-right boards are the 3rd dimension
  (Z), top-bottom boards are the 4th (W). Gravity pulls down in all of them.
- Pieces start flat in one board. Tap a board (or `A`/`D`, `W`/`S`) to hop there.
- **Z-spin** (`Q`) and **W-spin** (`E`) turn a piece through the extra dimensions so
  it sits in two boards at once; **twist** (`R`) swaps its Z for W. These are true
  quarter turns in the YZ/XZ, YW/XW and ZW planes, with wall kicks.
- A full row in any one board clears. The same row in all four at once is a
  Hyper Clear, worth far more.
- Two skins: the arcade's cozy look and a dark neon cyberpunk one. Switch with the
  🌆 button in the HUD or on the start and pause cards; the choice is remembered.
- **Watch how it works**, on the start and pause cards, plays a short animated
  explainer with sound (`hyper-stack/explainer.html`, which also runs on its own).
- Touch pad on phones and tablets; `←` `→` `↑` `↓` and Space on a keyboard; `P` pauses.

Difficulty knobs, at the top of the `<script>`: `X`/`Y` (board size), `START_TICK`,
`TICK_STEP`, `MIN_TICK` (speed curve) and `LINES_PER_LEVEL`.

## Versor (`versor/`)

A puzzle about quaternions. A *versor* is a unit quaternion, `q = w + xi + yj + zk`,
which holds a 3D rotation: the axis in `(x, y, z)` and half the angle in `w`.

- Turn the cube with the rotations on offer to match the target in as few moves as
  possible. A live readout shows `q` and the axis and angle it stands for.
- Twelve levels teach, in order: turns as multiplication, that order matters
  (`ij = k`, `ji = −k`), building a missing rotation by conjugation, inverses, and the
  120° corner turn `½ + ½i + ½j + ½k`.
- The last four are **spinor** levels. A belt hangs off the cube and twists by `q^s`
  along its length, so `q` and `−q` (the same orientation) look different. There you
  must match the sign as well: a 360° turn is `−1`, and it takes 720° to get home.
- Level 13 is a free-play lab with every move.
- Stars compare your move count with the true minimum, found by breadth-first search
  over the 48 reachable quaternions (the binary octahedral group). Progress is saved.
- Keys: `X` `Y` `Z` `D` (Shift for the inverse), `U` undo, `R` reset.

Levels are plain data in the `LEVELS` array: the moves allowed, plus `start` and
`target` as move sequences. Par is computed, so a new level needs no hand-tuning.

## Lorentz Pong (`lorentz-pong/`)

Pong in a universe where light is slow (`C` = 900 field units a second on an
800-unit court), so special relativity changes how you play. First to 7.

- **Speed limit.** Each hit adds rapidity, not speed, in the paddle's rest frame, so
  the ball approaches light speed and never reaches it. A moving paddle adds to the
  ball by the relativistic velocity-addition formula.
- **Light delay.** In *Paddle's eye* view the ball is drawn at its retarded position:
  the point on its past path whose light is only now reaching your paddle. A ball
  coming at you at 0.8c is really at a fifth of the distance it appears to be. The
  opponent's paddle is seen late too.
- **Radar** rings the ball's true position. Turn it off for the hard version.
  *Lab frame* view drops the light delay and shows everything where it is.
- **Doppler shift.** The ball is blue approaching and red receding, from the exact
  relativistic Doppler factor.
- **Length contraction.** The ball squashes by 1/γ along its motion. So does a
  fast-moving paddle, which makes lunging cost you reach.
- **Time dilation.** The gauges show the ball's own clock falling behind yours.
- Yellow rings are flashes from each hit, spreading at exactly c.
- The opponent plays by the same rules: it only reacts once the ball's light reaches it.

Knobs, at the top of the `<script>`: `C` (lower is more relativistic), `BETA0`,
`KICK`, `BETA_MAX`, `PAD_BETA`, `AI_BETA`, `AI_ERR` and `WIN`.

## Geodesic (`geodesic/`)

Rocks and a ship, in non-Euclidean space. Pick a universe from the title card:

- **Sphere** (curvature +1). Space closes on itself: fly straight and you come home,
  and so do your shots, which can hit you after one lap. The view is an azimuthal
  equidistant map centred on the ship, so the rim is the single point on the far
  side of the world and rocks there smear around it.
- **Saddle** (curvature −1), the hyperbolic plane drawn as a Poincaré disc. There is
  far more room than there looks, paths spread apart, and the rim is infinitely far
  away. Because the plane is infinite, play is kept inside a walled arena.

Under the hood both worlds are the same code. Points are 3-vectors on the unit sphere
or the hyperboloid; the ship stays at the origin and everything else is moved by
isometries (rotations, or Lorentz boosts), then steps along its own geodesic. Rock
outlines are true geodesic shapes, which is why they bend with the geometry.

Each world can be drawn three ways; the 🗺 button (or `V`) cycles them and the choice
is remembered. The game is identical in all of them, only the flattening changes.

- Sphere: **flat map** (equidistant, the whole sphere), **stereographic** (shapes and
  angles true, the far side off-screen) and **glass globe** (orthographic, with the
  far half showing through dimmed).
- Saddle: **Poincaré disc** (angles true), **Klein disc** (geodesics are straight
  lines) and **flat map** (equidistant: distances from the ship are true).

Controls: `←` `→` turn, `↑` thrust, Space fire, `V` map, `P` pause; a touch pad on phones.
Knobs at the top of the `<script>`: `ARENA`, ship handling (`SHIP_ACC`, `SHIP_MAX`,
`TURN`), `BULLET_V`, and the rock tables `ROCK_R`, `ROCK_V`, `ROCK_PTS`.

## Weightsmith (`weightsmith/`)

A puzzle game about weight-space programming: making a neural network compute
something by setting its weights by hand, with no training at all.

- Tap any weight or bias on the network, then drag the slider (steps of 0.5, from −3
  to 3). The tests update live, and tapping a test case shows the value at every neuron.
- **One neuron** (levels 1–8): Wire, Not, And, Or, Nand, a veto, Majority and a
  comparator. A plot shows the neuron for what it is, a straight line cutting the plane.
- **Hidden layers** (9–12): Xor, which no single neuron can do, then equality,
  exactly-one-of-three and parity, built from invented features.
- **ReLU arithmetic** (13–16): absolute value, clamp, max and a tent, drawn against
  the target curve. Each ReLU is one bend.
- Level 17 is a free-play lab with three hidden neurons.
- Stars reward tidy programs: par is the fewest non-zero weights that can do the job.
  Pars for levels 1–12 come from an exact search over the slider's full range.
- The arithmetic for the case being probed is written out under the network.
- A hint button gives a nudge, then a full answer (which earns no stars).
- Keys: `←` `→` change the value, `↑` `↓` or Tab pick a weight, `0` zeroes it.

Levels are data in the `LEVELS` array: network shape, activation, test cases, a target
function, and one reference answer. Pars live in the `PAR` table beside it.

## Weightsmith II (`weightsmith-2/`)

The sequel: still no training, but the networks have hundreds of neurons, so the
puzzles are about **weight sharing**, where a few hand-set numbers are reused everywhere.

- **Convolution** (levels 1–7). One 3×3 kernel runs at every pixel of a 16×16 image:
  copy, shift, edge detection, centre-surround, dilation and erosion. Level 7 is one
  step of Conway's Game of Life from two kernels and an output neuron (23 weights,
  4,744 connections), with a Run button that feeds the network its own output beside
  the real rule.
- **Recurrent** (8–12). One cell reused at every time step: echo, a latch, a counter
  (the latch's weights on a ReLU), a two-in-a-row detector, and running parity.
- **Attention** (13–15). A position table and a content table score every pair of
  tokens, and each token reads the winner: look left, fetch the triangle from
  wherever it is, and "nearest square on the left", which needs both tables added.

Each level shows live tests (images with wrong pixels marked, unrolled timelines, or
attention arcs) and has a hint, then a full answer. The header shows how large a
network the handful of weights defines. Keys are the same as Weightsmith.

Levels are data in `LEVELS`; each names its architecture (`cnn`, `rnn`, `att`), a
target function, and one reference answer.

## Deploying

GitHub Pages serves the repo root of `main` as-is, so every push to `main` republishes the
site. No workflow, no build.

The setting is **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
pointed at `main` and `/ (root)`. The empty `.nojekyll` file keeps Jekyll from mangling the
files on the way out.

## Adding another game

Drop it in its own folder with an `index.html` — `snake/index.html` is served at
`/arcade/snake/`. The whole repo root is published as-is. Then add a card for it
to the `.games` list on the landing page.
