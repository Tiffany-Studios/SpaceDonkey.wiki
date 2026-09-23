# Architecture - Free Flight and Routing

Free flight is not dead time between machines. It is a first-class part of the architecture.

After release, the payload follows a ballistic or lightly controlled trajectory until another capture opportunity becomes reachable.

## State-space staircase

A minimal payload state is

$$S=(\mathbf r,\mathbf v,t).$$

A route is a sequence

$$S_0 \xrightarrow{D_1} S_1 \xrightarrow{flight} S_2 \xrightarrow{D_2} \cdots \xrightarrow{D_N} S_{orbit}.$$

Altitude need not increase monotonically.

A payload may rise, coast, fall, dive, or change direction if doing so improves the next rendezvous.

We are climbing through **reachable position-velocity-time states**, not floors of a tower.

## Network, not ladder

The intended mature system is not necessarily:

`D1 → D2 → D3 → D4`.

It should look more like a graph:

```text
       D4 ─── D7
      /  \   /  \
D1 ─ D2   D5    D9 → orbit
      \  /   \  /
       D3 ─── D8
```

A missed capture may therefore become a reroute rather than a mission loss.

## Grace as overlap

For stage `i`, let `R_i` be its release reachable set and `C_j` the capture set of a later stage.

Useful routing requires substantial intersections:

$$R_i \cap C_j \neq \varnothing.$$

The stronger design objective is not mere non-empty intersection but **large, robust overlap under uncertainty**.

That is the core reason to investigate high stage count.

## Tethered Continuation

A free-flight stage should not be treated as an isolated point in space.

A Donkey exists in relation to the stages that may follow it: capture opportunities, alternate routes, recovery paths, and downstream release windows. Those continuations should remain locally legible without requiring the whole system to behave like one rigid machine.

L.G. Meredith's *Rhobots in Space* offers a useful analogy. A waiting rhobot is joined to its continuation by a tethering cable, but the continuation follows with damped lag rather than rigidly. The result is a system in which the present can move while still **dragging its future behind it**.

For SpaceDonkey, the principle is not literal cabling. It is **soft structural continuity**:

> **Keep the next reachable states attached to the current one without forcing global rigidity.**

This suggests several routing principles:

- downstream options should remain explicit;
- local stages may move independently while preserving continuity;
- different kinds of links should remain distinguishable;
- route crossings should not imply interaction;
- slack, damping, buffering, and alternate paths are features rather than defects;
- handoff should occur only when the local capture conditions are actually satisfied.

Free flight is therefore not disconnection. It is **coupled freedom**: each stage moves locally while preserving enough structure for the next valid move to remain reachable.

Related: [[Grace and State Space|Grace-and-State-Space][Architecture-Capture-and-Release][Architecture-Donkey-Stage]].

## Prior art
<!-- prior-art-citations-v1 -->

Sequential transfer between rotating tethers is not novel by itself. Kazanskii's 2026 *Space-Clock Elevator* numerically studies multiple rotating tethers at different orbital radii connected by intermediate elliptical free-flight nodes, with payloads transferred sequentially through the system. [Space-Clock Elevator](https://arxiv.org/abs/2604.11221)

HASTOL also relies on a ballistic vehicle trajectory into a timed tether rendezvous rather than permanent attachment from launch onward. [HASTOL Phase II Final Report](https://www.niac.usra.edu/files/studies/final_report/391Grant.pdf)

SpaceDonkey's target is narrower: use **many overlapping capture/release envelopes** so free flight becomes a routing resource, including alternate catches and recoverable misses, rather than merely a prescribed transfer arc between a small number of nodes.

L.G. Meredith, [Rhobots in Space](https://github.com/F1R3FLY-io/publications/blob/main/rhobots-in-space/rhobots-in-space-v0.6.pdf), 2026.* builds and runs terms in rho calculus. Rhobots are spatial embodiments of processes in the rho calculus. They occupy a world, carry payloads, encounter one another, exchange those payloads, and continue processing. Space itself carries part of the meaning! Depth represents continuation and scale represents quotation.