# Snake Game

A level-based Snake game designed to feel more rewarding with each level,
with realistic physics in how it moves and plays.

Eat 5 glowing orbs to level up through eight neon worlds. The snake has
momentum: it drifts through turns, turns wider the faster and longer it
gets, and scrubs speed on hard turns. Boost with stamina (Shift, the BOOST
button, or push the stick/drag to the edge) — grip drops while boosting, so
speed is a risk. Brake (the BRAKE pedal, hold B, or right mouse button) to
shed speed, kill drift and tighten your turn to escape corners — it is
free to use, but your combo clock keeps ticking. Orbs vacuum in when
close, the golden orb flees and
bounces off walls, and skimming hazards earns near-miss bonuses. Chain
quick bites for combo multipliers up to ×5 and fill the dopamine meter to
trigger Fever Mode.

## Controls

The snake steers through a full 360° in fine digitised 1° steps
(360 possible directions), so it curves smoothly in any direction,
diagonals included. Controls are tuned for low latency: small deadzones,
the freshest pointer sample, and fast turn response with just enough
momentum to keep the physics feel.

- **Touch:** drag anywhere on the board — a floating stick appears under
  your thumb — or use the thumb stick below the board.
- **Mouse:** the snake follows your pointer, or drag to steer.
- **Keyboard:** arrow keys or WASD (combine keys for diagonals),
  Q/E for fine turns, Space to pause.

There is also a Speed button cycling Normal → Chill → Turbo, a sound
toggle, pause and restart, and a last-second save window before a crash.

## Play

**Play it online:** https://chrisgodfrey47.github.io/snake-game/

No download needed — it runs directly in your browser. Alternatively, open
`index.html` locally in any modern browser. The game is a single
self-contained HTML file with no build step and no dependencies, and it is
kept lightweight so it does not burden the hardware.

## Licence

MIT — see [LICENSE](LICENSE).
