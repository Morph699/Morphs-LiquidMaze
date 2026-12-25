<img width="832" height="1248" alt="image" src="https://github.com/user-attachments/assets/63363c01-1809-4ba0-8cdf-841594eb9c0f" />

# Morphs LiquidMaze — Hydro-Kinetic Labyrinth
**Baseline Specification & Feature Overview**

**Morphs LiquidMaze** is a zero-dependency, client-side hydro-kinetic physics game and labyrinth puzzle simulator. It combines real-time smoothed-particle / micro-droplet fluid simulation with procedural maze generation, dynamic rotation physics, and native mobile sensor integration.

---

### 1. Fluid Dynamics & Micro-Droplet Physics Engine
Instead of treating liquid as a rigid ball or simple point particle, LiquidMaze simulates fluids as an interactive swarm of cohesive, pressurized micro-droplets (72 to 120 simultaneous droplets based on difficulty):
* **Particle Interactions**: Sub-stepped Euler integration calculating repulsion (pressure push), cohesion (surface tension pull), and velocity dampening (viscosity drag) between neighboring droplets.
* **Segment Collision Detection**: Real-time line-segment clamping with restitution bounce and tangential wall friction, preventing particles from phasing through labyrinth walls during high-speed rotation.
* **7 Distinct Fluid & Heavy Metal Profiles**:
  1. **Water**: Low viscosity, splits cleanly around corners, light cyan glow.
  2. **Mercury**: Ultra-dense liquid heavy metal with high cohesion and shiny reflective bead behavior.
  3. **Gallium**: Dense and slick metallic glide with medium-high surface tension.
  4. **Motor Oil**: Golden, higher internal friction, viscous surface cling.
  5. **Vegetable Glycerine**: Syrupy drag that hugs tight turns and stays bundled.
  6. **Raw Honey**: Sluggish, heavy ooze with slow acceleration and minimal bounce.
  7. **Liquid Nitrogen**: Cryogenic, near-zero friction, fast dispersal, and gaseous dispersion aesthetics.

---

### 2. Sealed Funnel Chamber & Pour Mechanics
* **Sealed Staging Chamber**: Droplets spawn neatly organized inside a dedicated funnel reservoir flush-welded to the outer labyrinth gate.
* **Controlled Valve Release ("💧 Open Valve")**: The barrier gate keeps the fluid payload contained until the player opens the valve, allowing players to survey the maze, calibrate tilt, or set an initial orientation without losing droplets prematurely.
* **Evaporation / Vaporization Buffer**: Stray droplets that bounce outside the boundary during high-speed spins are vaporized and subtracted from the win requirement, preventing impossible soft-locks while keeping the remaining fluid payload in play.

---

### 3. Procedural Maze Architectures
* **Deterministic Generation**: Driven by a custom `mulberry32` pseudo-random generator, allowing reproducible seeds, progressive level increments, and infinite replayability.
* **4 Geometric Morphologies**:
  * **Square**: Classic 4-wall stepped labyrinth.
  * **Circle**: Smooth concentric radial orbits.
  * **Hexagon**: 6-sided angled pathways.
  * **Odd Star**: 7-sided variable-radius perimeter offering irregular channel dynamics.
* **4 Difficulty Tiers**:
  * **Easy**: 3 rings, 72 drops, wider corridor gaps.
  * **Medium**: 4 rings, 96 drops, balanced gate shifts.
  * **Hard**: 5 rings, 108 drops, tight escape channels.
  * **Insane**: 6 rings, 120 drops, micro-channel clearance.
* **Top & Bottom Entry Options**: Choose whether the reservoir feeds from the top (`-90°`) or bottom (`+90°`).

---

### 4. Input & Control Systems
* **Hardware Tilt / Gyroscope Integration**:
  * Reads `DeviceOrientationEvent` with dynamic screen orientation remapping (handles Portrait, Landscape Left, and Landscape Right automatically).
  * Smooth exponential moving average filter to strip sensor jitter.
  * Single-tap **⌖ Zero Tilt** calibration to establish a level baseline regardless of how the device is held.
* **Pointer-Capture Rotation Drive Bar**:
  * Wide touch buttons (`⟲ Rotate Left` and `Rotate Right ⟳`) utilizing HTML5 `setPointerCapture` to maintain continuous rotation even if fingers slide off the button boundaries.
* **Full Keyboard Support**: Arrow keys (`←`/`→`) and `A`/`D` for rotation; `Space`/`Enter` to release the valve; `F11` for fullscreen.

---

### 5. Audio, Haptic & Telemetry Telemetry
* **Synthesized Web Audio**: Pure programmatic audio (no external audio files needed):
  * Dynamic harmonic scale chimes that rise in pitch as the core fills with fluid.
  * Low-frequency mechanical valve release cues and multi-step victory fanfare.
* **Haptics**: Tactile vibration pulses triggered on high-speed wall impacts, valve drops, and core captures.
* **Real-Time HUD Strip**:
  * Active droplets in core vs total active count (with evaporation tally).
  * High-precision millisecond stopwatch (`00:00.0`).
  * Current Level and real-time degrees-of-rotation indicator.
  * Active sensor display (`Keys + Touch` or `Tilt + Keys`).

---

### 6. Mobile Ergonomics & Clean Viewport Management
* **Collapsible Options Panel**: Floating Action Button (`⌄ Hide Options` / `^ Options`) at the bottom right that collapses the controls and fluid switcher, giving the canvas maximum screen real estate on mobile screens.
* **Immersive Fullscreen Engine**: Built-in fullscreen mode with dedicated exit pill and hardware back-button interception (`history.pushState`).
* **52px Safe-Zone Buffer**: Optional hazard-striped notch buffer protecting header controls on devices with camera cutouts and punch-holes.

---

### 7. Canonical Morphs Suite Architecture
* **Full 11-Theme Studio**: Handcrafted 10-token CSS palettes (*Nordic Frost* default, *Slate*, *Stealth*, *Matrix*, *Cyber Yellow*, *Cyberpunk Pink*, *Dracula*, *Blood Matrix*, *Solarized Ocean*, *Sunset Amber*).
* **#11 Theme Mixer**: Live dual-palette linear RGB blending slider with automatic WCAG contrast-ratio inversion.
* **Font Scaling**: Instant adjustment between Small (11px), Medium (13px), and Large (15px).
* **Master Factory Reset (Pure-RAM)**: Cleans all `localStorage`, `sessionStorage`, active audio contexts, and caches, reverting the entire game back to factory defaults without triggering any jarring page reloads (`window.location.reload()` is strictly eliminated).
* **Zero-Plaintext Developer Relay**: Dynamically reconstructed support relay and direct donation channels.
