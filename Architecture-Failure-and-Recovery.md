# Architecture - Failure and Recovery

A thousand-stage architecture is useless if one missed stage means death.

Reliability must come from **routes and recovery**, not only from making every component perfect.

## Failure classes

### Capture miss

Payload passes outside the capture corridor or the stage rejects acquisition.

Preferred response: continue on a known safe free-flight trajectory and target another reachable stage or terminal.

### Donkey unavailable

Motor, tether, capture mechanism, or local controller is offline.

Preferred response: route planner removes its reachable edges from the graph.

### Station fault

Local structure, timing, power, or thermal system degraded.

Preferred response: isolate station and widen exclusion region.

### Backbone disturbance

Global geometry or timing departs from safe bounds.

Preferred response: stop captures, park Donkeys, recover backbone before resuming traffic.

## Reliability scaling

If a route required `N` compulsory stages with independent success probability `p`, naive mission success would scale like

$$P = p^N.$$

That is exactly why a high-stage-count architecture must **not** behave like a brittle serial chain.

The network needs alternate edges, skipped stages, recapture opportunities, and safe terminal states.

## Fail safe, not merely fail operational

A Donkey should default to a state that does not sweep unexpectedly through traffic. Capture should require positive agreement. Loss of coordination should reduce authority rather than increase it.

Related: [[Kill Tests|Kill-Tests]], [[Architecture - Free Flight and Routing|Architecture-Free-Flight-and-Routing]].
