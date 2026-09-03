# Architecture - Backbone Contract

The Donkey network should not care *why* the ring stays up. It should care what the backbone can reliably provide.

This is the **backbone contract**.

Any ring or ring-station technology is acceptable if it satisfies the contract well enough.

## Required services

### 1. Known geometry

Each station must have a predictable pose relative to Earth and the other stations. The route planner needs to know where capture opportunities will exist and when.

### 2. Reaction loads

A powered Donkey pushes on the payload and therefore pushes back on its support. The backbone must carry those transient forces and torques without unacceptable motion, fatigue, or instability.

### 3. Power

Stations need electrical power for motors, capture hardware, sensors, computation, thermal control, communications, and recharging between transfers.

### 4. Time

Capture windows are phase-sensitive. The network requires a shared timing reference and bounded clock/position error.

### 5. Momentum path

Payload momentum does not come from nowhere. The backbone must either absorb the reaction temporarily or provide a path to a larger reservoir such as Earth, inbound traffic, reaction mass, or another momentum-management system.

### 6. Fault containment

A failed Donkey, station, or local ring segment must not automatically propagate into global loss of the network.

## Candidate backbone families

We should borrow whichever survives analysis:

- self-supporting or actively stabilized compression hoop;
- Birch-style dynamically supported orbital ring / ring stations;
- hybrid ring with sparse Earth coupling;
- tension/compression hybrids;
- future structures that satisfy the same interface better.

SpaceDonkey should not become emotionally attached to any one of them.

## The important abstraction

```text
BACKBONE IMPLEMENTATION
         │
         ▼
┌──────────────────────┐
│  Backbone Contract   │
│ geometry             │
│ loads                │
│ power                │
│ timing               │
│ momentum path        │
│ fault containment    │
└──────────────────────┘
         │
         ▼
   DONKEY NETWORK
```

If the compression-ring hypothesis dies but a dynamically supported ring satisfies the contract, the transport architecture survives.

That is intentional.

Related: [[The Ring|The-Ring]], [[Architecture - Ring Stations|Architecture-Ring-Stations]].
