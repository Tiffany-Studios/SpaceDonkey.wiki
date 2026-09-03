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
