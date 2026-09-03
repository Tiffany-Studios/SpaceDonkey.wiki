# Architecture - Power and Energy

SpaceDonkey moves much of the propulsion machinery off the payload and into reusable infrastructure.

That is the energy architecture.

## Energy path

```text
generation / storage
        ↓
    backbone
        ↓
   ring station
        ↓
   Donkey motor
        ↓
     payload
```

During capture or deceleration, the arrows may partially reverse through regenerative systems.

## Why external machinery matters

A rocket must carry much of the machinery and reaction mass used to accelerate itself. SpaceDonkey asks whether stationary or repeatedly reusable external machinery can perform many of those transfers instead.

This does **not** remove the orbital energy requirement.

For circular orbit at radius `R`, specific orbital energy remains

$$\epsilon=-\frac{\mu}{2R}.$$

The infrastructure only changes **how the required energy is delivered**.

## Three efficiencies

We should keep three different questions separate:

1. **transfer efficiency** — electrical/mechanical energy reaching the payload;
2. **recharge efficiency** — recovering and restoring Donkey state;
3. **system efficiency** — including ring maintenance, drag, thermal control, station losses, and downtime.

A beautiful transfer efficiency can still hide a terrible full system.

## Power versus energy

Many stages may lower instantaneous demand per stage while increasing total infrastructure. Recharge can occur slowly between payloads if traffic is low, or continuously across many distributed stations at high throughput.

The key architectural advantage is that peak payload power does not have to be generated onboard.

Related: [[Energy and Angular Momentum|Energy-and-Angular-Momentum]].

## Prior art
<!-- prior-art-citations-v1 -->

Reusable tether systems have long separated the high-power transfer event from slower facility recharge. NASA's MXER concept gives orbital energy to a payload during momentum exchange and proposes rebuilding the facility state through electrodynamic reboost without propellant. [MXER design concept](https://ntrs.nasa.gov/citations/20060005548) [A Model for Dynamic Simulation and Analysis of Tether Momentum Exchange](https://ntrs.nasa.gov/citations/20020046691)

*Sling-on-a-Ring* likewise treats the ring as infrastructure for momentum and electrical-power storage and includes solar-power hardware. [Meulenberg & Poston 2011](https://doi.org/10.1016/j.phpro.2011.08.021)

SpaceDonkey borrows the reusable-infrastructure logic while leaving the exact power source, storage technology, and recharge cadence open to engineering trade study.
