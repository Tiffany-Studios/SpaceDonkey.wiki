# Architecture - Control and Timing

SpaceDonkey should be controlled hierarchically.

No single fast controller needs to command the entire planet-sized machine at servo frequency.

## Control layers

### Global backbone control

Slow dynamics: ring centering, global modes, phase relative to Earth, thermal expansion, momentum balance, traffic allocation.

### Station control

Local structural state, energy storage, Donkey scheduling, neighboring-station coordination, fault isolation.

### Donkey servo control

Fast dynamics: motor torque, tether/arm state, capture carriage trajectory, release timing, local vibration suppression.

### Payload guidance

State estimation, approach correction, attitude, capture handshake, post-release navigation.

## Shared timing

The network is fundamentally phase-sensitive. Every useful capture is a rendezvous between moving objects.

Therefore timing error must be treated as a physical state variable, not merely a software detail.

## Predict, then correct locally

Long-horizon route planning should predict a capture corridor. Local sensing should close the final error.

The intended pattern is:

**global prediction → local acquisition → mechanical certainty**.

## Authority boundaries

A local Donkey controller may reject an unsafe capture even if a global route planner requested it. A station may safe its hardware without permission from a planetary optimizer.

This is both a reliability feature and an alignment feature: recursive capability should not silently acquire recursive authority.

Related: [[Architecture - Failure and Recovery|Architecture-Failure-and-Recovery]].

## Prior art
<!-- prior-art-citations-v1 -->

Precision timing is not speculative overhead. NASA's MXER simulation work studies a roughly 100 km spinning tether with a 6–7 minute period and notes that payload capture near perigee occurs within a window of only a few seconds; the study targeted tip-position prediction errors on the order of one meter. [MXER Simulation Study](https://ntrs.nasa.gov/citations/20060051892)

NASA's broader MXER development program therefore included high-accuracy propagator/predictor software alongside catch mechanisms, tether materials, and electrodynamic systems. [MXER status, 2006](https://ntrs.nasa.gov/citations/20060047739)

HASTOL likewise performed detailed rendezvous and capture simulation because tether-tip state and vehicle state must match within a narrow envelope. [HASTOL Phase II Final Report](https://www.niac.usra.edu/files/studies/final_report/391Grant.pdf)

SpaceDonkey's control hypothesis is not that timing stops mattering; it is that **more stages and larger state-space overlap may make precision failure less catastrophic.**
