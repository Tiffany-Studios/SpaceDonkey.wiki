# Architecture - Donkey Stage

A **Donkey** is one powered momentum-exchange stage attached to a ring station.

It may ultimately be implemented as a rotating tether, rigid arm, reeling tether, translated carriage, articulated mechanism, or some hybrid. The implementation can change while the stage contract remains the same.

## Stage contract

A Donkey must:

1. present a capture interface on a predictable trajectory;
2. acquire a payload with bounded relative position and velocity error;
3. transfer energy and momentum during a finite ride;
4. release at a controlled state;
5. recover mechanically and energetically for another cycle.

## The important geometry

For an ideal rotating tip of radius `r` and speed `v`, centripetal acceleration is

$$a_c = \frac{v^2}{r}.$$

For a desired tip speed, increasing stage length can reduce angular rate and acceleration. That may buy **grace**: longer interaction time, broader timing windows, and lower peak loads.

This does not mean "longer is always better." Long tethers add mass, flexibility, drag, collision area, and control complexity.

## Powered, not merely passive

The Donkeys are not restricted to passive momentum exchange. Motors can add or remove energy during the ride.

This turns each stage into a reusable electromechanical accelerator whose reaction load closes through the station and backbone.

## Stage diversity

A likely architecture uses different Donkey families for different regimes:

- lower: slower, longer, forgiving;
- middle: transfer and recovery optimized;
- upper: faster, more precise, orbital-state optimized;
- terminal: final insertion or handoff to another orbital system.

Related: [[The Donkeys|The-Donkeys]], [[Architecture - Capture and Release|Architecture-Capture-and-Release]].

## Prior art
<!-- prior-art-citations-v1 -->

The basic momentum-exchange stage has deep prior art. HASTOL studied a rotating orbital tether whose tip matches an incoming hypersonic payload near rendezvous, captures it, rotates it upward, and releases it into a higher-energy trajectory. [HASTOL Phase II Final Report](https://www.niac.usra.edu/files/studies/final_report/391Grant.pdf)

NASA's MXER program developed the same family of reusable rotating-tether ideas further, including survivable tether materials, catch/release mechanisms, high-accuracy propagation, and electrodynamic reboost. [MXER status, 2006](https://ntrs.nasa.gov/citations/20060047739) [MXER design concept](https://ntrs.nasa.gov/citations/20060005548)

*Sling-on-a-Ring* combines rotating sling modules directly with a circumterrestrial ring. [Meulenberg & Poston 2011](https://doi.org/10.1016/j.phpro.2011.08.021)

The SpaceDonkey difference is architectural: **many powered stages, deliberately unequal, arranged as a recoverable network rather than one/few maximum-performance throws.**
