# Magnetic microrobot rig simulator

**[▶ Open the live simulator](https://joseashlin-commits.github.io/microrobot-sim/)**. It runs in any modern browser with nothing to install.

A live 3D simulator of the test rig for my UCL third-year project (PROJ0315UG, *magnetically actuated swimming miniature robots for vascular interventions*). It models Helmholtz coils, a pulsatile gear-pump flow loop, clear resin phantoms and four millimetre-scale helical robots. You can change any setting, steer the robot and see the physical consequences straight away.

![Simulator overview: nested Helmholtz coils around a clear phantom, with the gear pump, coil drivers, high-speed camera, live monitor and oil reservoir](images/hero.jpg)

## What it does

- **The full rig in 3D, to scale:** wound coil pairs on printed bobbins, phantom on an LED backlight, gear pump, reservoir, tubing, overhead high-speed camera, coil drivers and DAQ. Orbit and zoom freely, use the camera presets, show or hide components, X-ray the coils or pull the assembly apart with the exploded view.
- **Magnetic field overlays:** flux lines of each coil pair, and a map of field uniformity in the channel plane, both from the same field that drives the robot.
- **Four robots from CAD:** H1–H4 are loaded from their STL files. Their propulsion was computed from the real geometry (see below).
- **Three phantoms:** a straight channel, an S-bend, and a bifurcation.
- **2-axis or 3-axis coils:** steer the robot's rotation axis with the dial or arrow keys. With two axes the field can only spin about the channel axis, which is exactly why a third pair is needed to choose a branch.
- **Everything adjustable:**
  - **Coils:** field or direct currents, frequency, and each pair's radius, turns, wire size, spacing and driver current and voltage limits.
  - **Pump:** waveform (including a physiological-shaped pulse), flow, pulsatility, rate and slew lag.
  - **Fluid:** viscosity and density.
  - **Magnets:** size, shape and grade.
- **Lab tools:**
  - **Frequency sweep:** measures speed from the tracked robot inside the camera's field of view and detects step-out.
  - **Calibration:** paste in measured data and it fits speed and magnetic-moment correction factors.
  - **CSV export** of sweeps and run logs.
- **A simulated high-speed camera** (803 fps): a backlit image rendered from the CAD geometry, with centroid tracking.
- **Two lighting looks** (dark studio and bright lab), and automatic quality so it runs on modest laptops.
- **Missions and demos:** timed navigation tasks, plus one-click scenarios for step-out, steering, flow washout and driver voltage limits.
- **Resets and diagnosis:**
  - **Standard conditions:** identical for every robot.
  - **Best settings:** the fastest reliable setting for each robot within lab limits (3–10 mT, ≤ 30 Hz, 20% below step-out, 10% below driver voltage).
  - **"Why isn't it moving?":** a diagnosis line with one-click fixes.

![The four robots, H1 to H4, from their CAD files, each with its assumed magnet and a dial showing the magnet lagging the field](images/robots.jpg)

![Three nested coil pairs around the phantom](images/coils-3-axis.jpg)

## The physics

| Part | Model |
|---|---|
| Coil field | Exact off-axis field of each circular loop (Biot–Savart, elliptic integrals), on a 1 mm grid. Gives field uniformity and the gradient pull on the robot, not just the centre value. |
| Coil electrics | Resistance from wire length (temperature-corrected), self plus mutual inductance per pair, and current-controlled drivers with current and voltage limits, so the field drops once V = I·\|Z\| reaches the limit. Lumped thermal model for heating. |
| Robot propulsion (H1–H4) | Propulsion matrix (axial drag *A*, coupling *B*, rotational drag *C*) solved from each STL with a boundary-element Stokes-flow method (regularised Stokeslets, up to 5,600 surface points). |
| Robot propulsion (custom) | Resistive force theory with Lighthill coefficients, for exploring thin-helix designs. |
| Magnetic drive | Magnetic torque *mB* balances rotational drag. Speed is linear in frequency up to step-out, after which the magnet slips (mean rate ω − √(ω² − ω_so²)). |
| Flow | The pump waveform is split into 8 harmonics, each with a first-order lag (pump slew limit) and its own Womersley velocity profile. Branches split by Poiseuille resistance. |
| Walls | Wall-constrained tilt, so a misaligned field weakens the drive. Optional Haberman–Sayre confinement drag. |

## Checks

| Check | Result |
|---|---|
| BEM drag on a sphere vs the exact Stokes result | Translation within 0.2%, rotation within 0.6% |
| BEM mesh convergence on the four robots | Drag *A*, *C* within 1%; coupling *B* uncertain by 10–50% (robot-dependent) |
| Helix handedness from the mesh vs the sign of *B* from the BEM | Agree for all four robots |
| Coil current and resistance vs my hand calculations (10 mT, 500 turns, 0.6 mm wire) | 40 mm pair 0.89 A, 15.3 Ω; 50 mm draft pair 1.11 A, 19.1 Ω: identical |
| ±1% uniform-field region, 40 mm pair | ±15.5 mm, consistent with my Biot–Savart estimate of ±15 mm |
| Sweep tool vs model step-out (H2) | Detected between 23 and 29 Hz; model 24.9 Hz |

**Not yet validated against experiment.** These are predictions until I have measured speed against frequency for each robot.

## Predictions for the four robots

In 1000 cSt silicone oil at 10 mT, with free-space hydrodynamics:

| Robot | Length × outer diameter | Helix | Speed per Hz | Step-out* |
|---|---|---|---|---|
| H1 | 6.31 × 2.61 mm | 2-start, left-handed, shallow ridges | 0.043 mm/s | ~98 Hz |
| H2 | 3.30 × 2.08 mm | 3-start, left-handed, large blades | 0.40 mm/s | ~25 Hz |
| H3 | 3.65 × 1.79 mm | 3-start, right-handed | 0.086 mm/s | ~49 Hz |
| H4 | 1.98 × 2.61 mm | 3-start, right-handed | 0.23 mm/s | ~79 Hz |

\*Step-out depends directly on the magnet, which isn't in the CAD. The assumed magnets fill each cavity: Ø2×2 mm, Ø0.5×3 mm, Ø1×1 mm cylinders, and a Ø1.5 mm sphere, all N42 NdFeB.

![Frequency sweep in the Lab tab: speed rises with frequency and collapses past step-out](images/frequency-sweep.jpg)

## What it flagged about the real rig

- **The gear pump's head is oversized:** the flow rates the robots can beat (about 0.5–3.5 mL/min) are below 0.1% of its ~3.9 L/min range.
- **The 40 mm coil pair is tight:** it leaves about a 23 mm gap, which limits phantom width.
- **The draft coil set could not be built:** with 500 turns of 0.6 mm wire, a 50 mm outer pair collides with the 40 mm inner pair. It needs a radius of at least 60.4 mm, so the simulator now uses 61 mm. The draft is still available as a preset.
- **A larger outer pair needs a bigger supply:** the 61 mm pair takes 31.6 V for 10 mT even at DC, and about 40 V at 30 Hz, so 30 V drivers aren't enough. The simulator assumes 48 V.
- **H2 propels about 10× faster per hertz than H1,** because of its blade geometry.

![Flux lines of both coil pairs, and field uniformity in the channel plane](images/field.jpg)

## Assumptions and limits

- Magnet sizes and grades, the third coil pair and the 48 V drivers are assumed; phantom shapes are idealised.
- The pump, drivers, bottle, monitor and gantry are generic models, not the exact lab equipment.
- The BEM is free-space (no walls). There's no floor friction or helix–core interaction, and the fluid is Newtonian.
- Flow at bends and junctions is a 1D approximation, not CFD.
- Inertia is neglected: check the live Reynolds number readout.

## Using it

- **Online:** open the link at the top.
- **Offline:** download `index.html` and double-click it. It's one self-contained file with the 3D library built in.
- **Keyboard:** ← → steer (3-axis), ↑ ↓ reverse, Space toggles the field, `[` `]` change frequency, `P` toggles present mode.

## How it was built

I specified the simulator, supplied the rig design, coil calculations and robot CAD, and checked its outputs against my own calculations. The code and the boundary-element computation were written with Claude (Anthropic), an AI assistant, working from my specification. Built with three.js.

— Ashlin Jose, MEng Mechanical Engineering, UCL
