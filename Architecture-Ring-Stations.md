# Architecture - Ring Stations

The backbone becomes useful through **ring stations**: distributed nodes that host Donkeys and local infrastructure.

A station is not merely a place on a ring. It is a controlled mechanical and electrical interface between the global backbone and local momentum exchange.

## Station functions

A mature station may provide:

- one or more Donkey pivots or carriage tracks;
- local energy storage;
- motor drives and regenerative braking;
- structural load spreading into the backbone;
- precision state estimation;
- capture sensors and communications;
- thermal management;
- local maintenance access;
- traffic coordination;
- emergency safeing.

## Stations need not be identical

SpaceDonkey probably wants **heterogeneous stations**.

Lower stations may favor long, slow, forgiving transfers. Middle stations may maximize reachable-state overlap. Upper stations may prioritize precision, high tip speed, and orbital insertion.

The network should therefore be optimized as a system rather than built from one repeated ideal Donkey.

## Load locality

A central architectural goal is to keep violent dynamics local.

The payload experiences a strong but bounded acceleration at one Donkey. The station spreads the reaction load into the backbone. The global structure should see filtered, distributed loads rather than one planet-sized synchronous jerk.

## Station spacing

Uniform spacing is not required.

Stations should be placed where they create useful overlaps in reachable state space. Dense clusters may exist near difficult transition regions; sparse regions may be sufficient where free-flight corridors are broad.

The correct question is not "how many stations per degree of longitude?"

It is:

> **Where does another station materially enlarge the set of recoverable routes?**

Related: [[Architecture - Free Flight and Routing|Architecture-Free-Flight-and-Routing]], [[Architecture - Control and Timing|Architecture-Control-and-Timing]].

## Prior art
<!-- prior-art-citations-v1 -->

Ring stations are not a SpaceDonkey invention. Birch's orbital-ring work explicitly separates a fast orbital ring from electromagnetically supported skyhooks that can hold station relative to Earth and support hanging infrastructure. [Birch 1982](https://nss.org/wp-content/uploads/Orbital-Rings.pdf)

Meulenberg and Poston later proposed an equatorial ring carrying rotating sling modules, solar power, and station-keeping hardware. [Sling-on-a-Ring, 2011](https://doi.org/10.1016/j.phpro.2011.08.021) Their related LEO Archipelago work treats circumterrestrial rings as reusable infrastructure for communications, transport, and power. [LEO Archipelago](https://arxiv.org/abs/1009.4043)

SpaceDonkey borrows the **station as reusable infrastructure node** and then asks whether many heterogeneous stations can be arranged for reachable-state overlap rather than one/few heroic transfers.
