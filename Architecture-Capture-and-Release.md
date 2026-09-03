# Architecture - Capture and Release

Capture should be a **merge, not a jump**.

The Donkey meets the payload on a trajectory that already makes their relative state small. Guidance then removes residual error, and a mechanical interface carries the real transfer load.

## Nominal sequence

**approach → electromagnetic/active guidance → acquire → mechanical lock → powered ride → timed unlock → separation**

## Relative-energy constraint

If payload and capture device have relative velocity `Δv`, the relative kinetic energy is

$$E_{rel}=\frac12 m |\Delta v|^2.$$

That quadratic is unforgiving.

Magnets, robotics, and clever control cannot turn a wildly mismatched intercept into a gentle capture. The route geometry must first make `Δv` small.

> **The swing does the acceleration. The magnet does the forgiveness.**

## Capture corridor

A stage has a set of states from which capture is physically acceptable:

$$\mathcal C_i = \{(\mathbf r,\mathbf v,t): \|\Delta\mathbf r\|\le r_{max},\; \|\Delta\mathbf v\|\le v_{max},\; \text{load limits satisfied}\}.$$

The network is viable only if useful free-flight trajectories repeatedly intersect these corridors with margin.

## Release is equally important

The goal is not merely to fling the payload fast. Release must place it inside a useful **outgoing reachable set**.

Timing, direction, structural recoil, payload attitude, and next-stage geometry all matter.

A good release leaves options.

Related: [[Architecture - Free Flight and Routing|Architecture-Free-Flight-and-Routing]], [[Grace and State Space|Grace-and-State-Space]].

## Prior art
<!-- prior-art-citations-v1 -->

Capture is already recognized as a central difficulty in rotating-tether systems. The HASTOL team treated rendezvous and grapple engagement as key technical issues requiring detailed simulation. [HASTOL Phase II Final Report](https://www.niac.usra.edu/files/studies/final_report/391Grant.pdf)

NASA's MXER design work specifically calls out reliable, lightweight catch/release mechanisms and tolerance to position and velocity error as development requirements. [MXER design concept](https://ntrs.nasa.gov/citations/20060005548) A later MXER dynamics study describes a roughly 100 km tether spinning with a 6–7 minute period and a payload-capture window of only a few seconds, with position prediction on the order of a meter. [MXER Simulation Study](https://ntrs.nasa.gov/citations/20060051892)

Those results are exactly why SpaceDonkey treats **grace** as a first-class architectural variable rather than assuming precision rendezvous becomes easy merely because guidance is good.
