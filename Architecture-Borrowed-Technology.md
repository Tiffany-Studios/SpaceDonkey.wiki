# Architecture - Borrowed Technology

SpaceDonkey is not a purity project.

We should steal every lawful, physically demonstrated advantage from prior engineering and discard inherited assumptions that do not survive our architecture.

## Technology families to borrow

### Planetary and orbital rings

Ring stations, moving-mass orbital rings, active stabilization, distributed structures, and their literature on global modes and construction.

### Momentum-exchange tethers

Skyhooks, MXER, HASTOL, motorized tethers, tether deployment and capture timing.

### Electromagnetic machinery

Maglev bearings, linear motors, magnetic capture/guidance, high-power drives, regenerative braking.

### Space power

Solar, nuclear, storage, power beaming where justified, high-voltage distribution, thermal rejection.

### Guidance and autonomy

Precision navigation, distributed state estimation, collision avoidance, fault detection, trajectory optimization.

### Materials and structures

High-specific-strength fibers, composites, compression members, active structures, vibration control, robotic inspection.

## What borrowing does not mean

Prior art is evidence that a component or idea has been studied. It is not proof that every assumption around it is correct.

For every borrowed subsystem ask:

1. What capability does it actually demonstrate?
2. What assumptions did its original architecture require?
3. Which of those assumptions remain necessary here?
4. What measurements would prove the borrowed claim wrong?

## Examples

A Birch ring may teach us useful ring-station mechanics without forcing us to inherit the exact Birch support architecture.

HASTOL may teach us rendezvous and tether dynamics without forcing us to use one enormous throw.

MXER may teach us how narrow capture windows become, motivating the opposite design pressure: **more stages to buy more grace**.

The inheritance rule is simple:

> **Take the capability. Re-test the premise.**

Related: [[Prior Art|Prior-Art]].

## Prior-art map
<!-- prior-art-citations-v1 -->

SpaceDonkey is intentionally an integration project. The correct question is not "did anyone ever imagine a ring or tether?" but **which demonstrated or seriously analyzed capability can we inherit without inheriting assumptions that do not survive our architecture?**

| Capability we want | Prior art | What we borrow | What remains open |
|---|---|---|---|
| Planetary ring + Earth-stationary stations | [Birch, *Orbital Ring Systems and Jacob's Ladders — I* (1982)](https://nss.org/wp-content/uploads/Orbital-Rings.pdf) | Ring-scale infrastructure, ring stations/skyhooks, separation between moving support and stationary utility structure | Which support architecture best satisfies the SpaceDonkey backbone contract |
| Vehicle-to-rotating-tether rendezvous | [Boeing/TUI HASTOL Phase II (2001)](https://www.niac.usra.edu/files/studies/final_report/391Grant.pdf) | Velocity-matched capture, grapple dynamics, atmospheric/terminal trades | Whether many smaller transfers can widen operational margins |
| Reusable momentum-exchange tether | [NASA MXER design concept](https://ntrs.nasa.gov/citations/20060005548) | Catch/release, high-specific-strength tether, reusable facility, electrodynamic reboost | Stage geometry and recharge scheme for a dense network |
| Precision tether dynamics | [NASA MXER Simulation Study](https://ntrs.nasa.gov/citations/20060051892) | High-fidelity propagation and the empirical seriousness of second-scale capture windows | Whether overlap/redundancy can turn precision from a single point of failure into a routable constraint |
| Ring with rotating sling modules | [Meulenberg & Poston, *Sling-on-a-Ring* (2011)](https://doi.org/10.1016/j.phpro.2011.08.021) | Direct ring+sling integration, energy/momentum storage, atmospheric pickup concept | High stage count, independent powered stages, graceful routing |
| Multi-purpose circumterrestrial ring infrastructure | [Meulenberg & Balaji, *LEO Archipelago*](https://arxiv.org/abs/1009.4043) | Rings as reusable planetary infrastructure rather than one-purpose vehicles | SpaceDonkey's particular transport network and backbone contract |
| Multiple sequential rotating tethers + free-flight nodes | [Kazanskii, *Space-Clock Elevator* (2026)](https://arxiv.org/abs/2604.11221) | Sequential multi-tether transfer and free-flight handoffs | Very high stage count as a deliberate trade for grace, recovery, route diversity, and bounded local loads |

### What we are **not** claiming

We are not claiming invention of orbital rings, ring stations, skyhooks, rotating tethers, momentum exchange, electrodynamic reboost, atmospheric tether rendezvous, ring-mounted slings, or sequential multi-tether transport.

### What we are testing

The narrower SpaceDonkey hypothesis is:

> **Can a planetary backbone carrying many independently powered momentum-exchange stages create enough reachable-state overlap, capture grace, redundancy, and recoverability that Earth-to-orbit becomes a network-routing problem rather than one heroic launch or one heroic tether encounter?**

If prior art already solves a subsystem better, we should use it. If an inherited assumption is false, we should delete it.
