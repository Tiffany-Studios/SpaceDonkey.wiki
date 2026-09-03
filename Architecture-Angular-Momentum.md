# Architecture - Angular Momentum

Energy can be supplied electrically. Angular momentum still has to balance.

This is one of the architecture's non-negotiable ledgers.

For a payload of mass `m`, specific angular momentum is approximately

$$h = |\mathbf r \times \mathbf v|.$$

For circular orbit,

$$h_{orbit}=\sqrt{\mu R}.$$

A payload leaving Earth's surface already carries some prograde angular momentum from Earth's rotation, but orbital insertion requires much more.

## Local transfer

When a Donkey gives the payload prograde angular momentum,

$$\Delta L_{payload} = -\Delta L_{Donkey+backbone}$$

unless another reservoir participates during the interaction.

A massive backbone may absorb small impulses temporarily. It cannot absorb unlimited outbound traffic without changing state.

## Momentum-management options

The architecture can borrow or combine:

- Earth torque coupling;
- inbound payloads and regenerative return traffic;
- counter-rotating machinery;
- reaction mass where appropriate;
- electrodynamic coupling;
- external orbital momentum reservoirs.

The final design must close this ledger quantitatively.

## Preferred conceptual closure

A sparse Earth-coupled backbone gives a simple system-level path:

**Earth → backbone → Donkey → payload**

Earth is an enormous angular-momentum reservoir. That makes it attractive, not magical: torque, stresses, coupling hardware, and power flow still need engineering.

Related: [[Architecture - Earth Coupling|Architecture-Earth-Coupling]], [[Energy and Angular Momentum|Energy-and-Angular-Momentum]].
