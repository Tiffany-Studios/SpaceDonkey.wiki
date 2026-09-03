# Architecture - Earth Coupling

SpaceDonkey distinguishes **support** from **coupling**.

An Earth connection may be valuable even if it does not hold the ring's weight.

## Possible jobs for an anchor or coupling station

### Centering

Keep the backbone correctly located relative to Earth's center and equatorial plane.

### Phase control

Maintain the intended relationship between ring stations and ground longitude.

### Torque exchange

Return angular momentum between the backbone and Earth after outbound or inbound transfers.

### Power

Supply electrical energy from terrestrial generation, at least during early deployment.

### Damping

Remove low-frequency oscillations, drift, and unwanted global modes.

### Maintenance and access

Provide physical interfaces for construction, inspection, replacement, and emergency operations.

## What an anchor does not automatically mean

A sparse tether, electromagnetic coupler, or control station does **not** necessarily mean the ground is carrying the ring's full effective weight.

This distinction matters.

> **An anchor may locate and torque the ring without structurally supporting the ring.**

If analysis later shows that substantial vertical support is unavoidable, then that becomes part of the chosen backbone implementation. But SpaceDonkey should not smuggle it in as an assumption.

## Earth as momentum reservoir

For prograde launches, payload angular momentum must come from somewhere. One elegant closure path is:

```text
Earth → coupling → backbone → Donkey → payload
```

The corresponding change in Earth's rotation would be tiny for ordinary launch traffic, but the accounting remains physically explicit.

Related: [[Architecture - Angular Momentum|Architecture-Angular-Momentum]].
