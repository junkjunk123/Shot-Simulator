# Biobuzz Pollen Trajectory Simulator

Interactive simulator for the robot's ball shooter. Open `index.html` in any browser (or the GitHub Pages link), change the sliders, and the shot updates live. Press **Play** to animate the robot and the ball.

**Math writeup:** [docs/math.pdf](docs/math.pdf) (LaTeX source in `docs/math.tex`) derives every model below.

## Views and modes

- **View:** *2D: height vs range* (side view) or *3D: with turret* (drag to rotate, scroll to zoom, double-click to reset the camera).
- **Aim:** *Lead (auto)* solves the turret yaw so the ball arrives at the goal centre sideways, accounting for robot motion (shoot-on-the-move lead); *Point at goal* aims straight at the goal; *Manual* adds your own yaw offset.
- **Robot motion:** *Simple* uses a constant robot velocity and spin at release. *Kinematic model* starts the robot from an initial velocity with a drive input and runs the team's drive model for a release delay, so the shot launches from where the robot actually is and how fast it is moving. Presets: accelerating from rest, braking from top speed, cruising at top speed, spinning.
- **Goal model:** *BIOBUZZ cell (manual)* is the default. It models the upward-facing cell from the Competition Manual (section 9.6.2, Figures 9-9 to 9-11): a pentagonal opening 20 in wide, with 7.61 in sides and a 14 in apex, 12.04 in deep. Its bottom edge sits 53.5 in above the tiles and it leans back 30° from vertical, so its top is at 65.6 in. The ball scores when its centre crosses the opening at least one ball radius inside the rim. *Simple window* is the team's earlier calibration: a vertical 10 in × ±3.8 in rectangle centred at 53.5 in.

Every input group has an info blurb explaining what it does and when it applies.

## What it models

- **Ball flight:** full quadratic air drag (RK4, 1 ms steps) from the ball's drag coefficient, diameter and mass, plus backspin lift as a fraction of gravity.
- **Shooter maps (linear):** exit speed = `aF × flywheel command + bF`; launch angle = `θ0 + θ1 × hood position`.
- **Launch velocity:** exit velocity along the turret's aim + the robot's velocity + the spin contribution from the turret's offset from the robot centre.
- **Drive model:** per axis (forward, strafe, turn), the speed relaxes toward `input × top speed` with `dv/dt = −e / (b + 2a|e|)`, blending brake and accel coefficients by input, with mecanum input saturation and rotating-frame effects. Defaults come from the team's SOTM tuning.

## Outputs

Whether the shot scores (or misses high, low, left or right, and by how much), air time, height and sideways position at the goal, exit speed, launch angle, turret yaw relative to the robot, lead angle, robot speed at release, apex height and entry angle.

## Calibrating

The shooter-map defaults are placeholders chosen so the default shot scores. Set the flywheel command and hood position to a static shot you've taken, then adjust `aF`, `bF`, `θ0` and `θ1` until the simulated shot lands where the real ball did.

Distance to the goal is measured along the floor from the robot's starting centre to the cell's bottom edge (lip), or to the window plane; the turret sits `tx` inches forward of it (default −1.96, i.e. behind).

Values and modes are remembered in your browser; **Copy values** copies them as text.
