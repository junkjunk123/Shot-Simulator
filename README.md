# Shot Simulator

Interactive side-view simulator for a robot ball shooter. Open `index.html` in any browser (or the GitHub Pages link) and change the sliders; the trajectory, air time and hit/miss update live. Press **Play** to animate the ball.

## What it models

- **Quadratic air drag** on the ball (RK4, 1 ms steps), from its drag coefficient, diameter and mass.
- **Backspin lift** as a fraction of gravity (undershooter backspin).
- **Robot speed toward the goal** added to the ball's horizontal launch speed.
- **Shooter maps**, assumed linear:
  - exit speed = `aF × flywheel command + bF`
  - launch angle = `θ0 + θ1 × hood position`

## Outputs

Whether the shot scores (or misses high/low and by how much), air time to the goal, height at the goal, exit speed, launch angle, apex height, entry angle, and the linear-drag closed-form air time for comparison.

## Calibrating

The default shooter-map numbers are placeholders chosen so the default shot scores. To calibrate, set the flywheel command and hood position to a static shot you've taken, then adjust `aF`, `bF`, `θ0` and `θ1` until the simulated shot lands where the real ball did.

Values are remembered in your browser; **Copy values** copies them as text.
