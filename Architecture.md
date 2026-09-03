# Architecture

SpaceDonkey is a **distributed momentum-exchange transport network** built around an equatorial planetary backbone.

The payload does not ride one elevator, one tether, or one vehicle all the way to orbit. It moves through a sequence of locally achievable states:

**approach → capture → powered ride → timed release → free flight → next capture**

Repeat until the final release state is orbital.

The proposal deliberately separates two questions that are often fused together:

1. **How is a planetary ring or ring-station backbone supported?**
2. **What should we do with that backbone once we have it?**

SpaceDonkey is primarily about the second question. Ring stations, orbital rings, skyhooks, electromagnetic launch systems, motors, guidance, regenerative braking, and active control all have prior art. We should borrow them aggressively.

> **Borrow everything we can. Throw out the parts that are not true.**

## Architecture invariant

A hard global transition should be decomposed into enough bounded local transitions that the payload retains useful next moves.

We therefore optimize for **grace**, not merely maximum throw.

A good stage does not place the payload on one perfect trajectory. It places the payload inside a region from which several useful continuations remain reachable.

## System layers

```text
EARTH
  │
  │ optional torque / centering / power coupling
  ▼
EQUATORIAL BACKBONE
  │
  ├── Ring Station A ── Donkey A1 / A2 / ...
  ├── Ring Station B ── Donkey B1 / B2 / ...
  ├── Ring Station C ── Donkey C1 / C2 / ...
  └── ...

PAYLOAD ROUTE

first capture
     ↓
Donkey → free flight → Donkey → free flight → Donkey → ... → orbit
```

The backbone carries structure, timing, power, and reaction loads. The Donkeys perform local momentum exchange. Free flight connects stages. Earth may serve as the ultimate momentum reservoir without being required to carry the ring's full structural weight.

## Architecture pages

- [[Architecture - Backbone Contract|Architecture-Backbone-Contract]]
- [[Architecture - Ring Stations|Architecture-Ring-Stations]]
- [[Architecture - Earth Coupling|Architecture-Earth-Coupling]]
- [[Architecture - Donkey Stage|Architecture-Donkey-Stage]]
- [[Architecture - Capture and Release|Architecture-Capture-and-Release]]
- [[Architecture - Free Flight and Routing|Architecture-Free-Flight-and-Routing]]
- [[Architecture - Power and Energy|Architecture-Power-and-Energy]]
- [[Architecture - Angular Momentum|Architecture-Angular-Momentum]]
- [[Architecture - Control and Timing|Architecture-Control-and-Timing]]
- [[Architecture - Atmosphere and Terminals|Architecture-Atmosphere-and-Terminals]]
- [[Architecture - Failure and Recovery|Architecture-Failure-and-Recovery]]
- [[Architecture - Construction and Growth|Architecture-Construction-and-Growth]]
- [[Architecture - Borrowed Technology|Architecture-Borrowed-Technology]]
- [[Architecture - Kill Criteria|Architecture-Kill-Criteria]]

## What is deliberately not frozen

The architecture does **not** yet require one final answer for:

- passive compression ring versus dynamically supported orbital ring;
- anchored versus free-centered backbone;
- rigid arm versus tether versus translated capture carriage;
- exact stage count;
- exact ring altitude;
- exact first-stage launch method;
- exact momentum-return mechanism.

Those are implementation choices and kill tests, not dogma.

What is frozen enough to test is the **interface** between them: a stable planetary backbone supplies powered momentum-exchange stages whose reachable-state envelopes overlap enough to form a robust route to orbit.

See also [[The Idea]], [[Prior Art|Prior-Art]], and [[Kill Tests|Kill-Tests]].
