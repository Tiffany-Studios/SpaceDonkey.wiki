# Architecture - Atmosphere and Terminals

The hardest part of SpaceDonkey may be where space is not yet space.

Long, fast-moving hardware in dense atmosphere experiences drag, heating, weather, corrosion, acoustic loading, and traffic hazards. The architecture should not assume that a beautiful vacuum tether remains beautiful at 10 km altitude.

## Lower terminal options

The first capture may be reached by:

- conventional rocket or reusable first stage;
- aircraft or air-breathing accelerator;
- electromagnetic ground launch;
- balloon/high-altitude platform;
- a specialized low-altitude Donkey if analysis permits;
- another launch-loop or tether technology.

SpaceDonkey does not require ideological purity about the first kilometer.

## First capture requirement

Whatever delivers the payload must place it inside the first useful capture corridor with acceptable relative velocity and timing error.

That interface is more important than the brand name of the launch method.

## Upper terminal

Likewise, the final Donkey need not inject directly into every destination orbit.

It may release into:

- stable low Earth orbit;
- an elliptical transfer orbit;
- a rendezvous with another orbital transport layer;
- a depot or tug architecture.

The Donkey network is an Earth-to-orbital-state machine, not necessarily the entire Solar System logistics stack.

## Atmospheric kill condition

If all useful low-stage geometries incur unacceptable drag, heating, or safety burden, the ring network should simply begin higher and borrow a different first-stage system.

Related: [[Architecture - Borrowed Technology|Architecture-Borrowed-Technology]].

## Prior art
<!-- prior-art-citations-v1 -->

Atmospheric pickup by rotating tether has already been studied aggressively. HASTOL's Phase II architecture used a hypersonic aircraft on a suborbital trajectory to meet a rotating tether tip at high altitude; the report explicitly trades rendezvous altitude, vehicle speed, aerodynamic drag, heating, and acceleration constraints. [HASTOL Phase II Final Report](https://www.niac.usra.edu/files/studies/final_report/391Grant.pdf)

*Sling-on-a-Ring* proposed rotating slings roughly 600 km long that descend from an orbital ring to about 13 km altitude for aircraft pickup, with split-second release/capture timing. [Meulenberg & Poston 2011](https://doi.org/10.1016/j.phpro.2011.08.021)

SpaceDonkey therefore does **not** assume the first Donkey should begin at sea level. The lower terminal is an optimization problem: conventional launch, aircraft, hypersonic first stage, high-altitude platform, or another bridge to the first safe capture corridor may be better.
