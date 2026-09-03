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
