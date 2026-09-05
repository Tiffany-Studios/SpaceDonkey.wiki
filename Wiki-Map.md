# Wiki Map

This page, a human map, exposes the SpaceDonkey wiki as a network of related ideas.

It is **not a reading order**.

Pages can belong to several regions at once. Arrows below describe useful relationships, not ownership or hierarchy.

---

## The whole thing

[[Why]]
→ why bother

[[The-Idea]]
→ what the ridiculous proposal actually is

[[The-Ring]]
+
[[The-Donkeys]]
→ the two central physical objects

[[Grace-and-State-Space]]
+
[[Energy-and-Angular-Momentum]]
→ why it might work, and where the bookkeeping gets ugly

[[Architecture]]
→ how the pieces fit together

[[Kill-Tests]]
→ how we find out that it does not work

[[Research-Roadmap]]
→ what to test next

---

## The central question

[[The-Idea]]

depends on:

* [[The-Ring]]
* [[The-Donkeys]]

motivated by:

* [[Grace-and-State-Space]]

constrained by:

* [[Energy-and-Angular-Momentum]]

challenged by:

* [[Kill-Tests]]

The basic wager is simple:

> Do not require one impossible road to orbit. Create enough reachable states that a payload can keep finding another legal move.

---

# Physical system

## Backbone

[[Architecture]]
→ [[Architecture-Backbone-Contract]]
→ [[Architecture-Ring-Stations]]
→ [[Architecture-Earth-Coupling]]
→ [[Architecture-Angular-Momentum]]
→ [[Energy-and-Angular-Momentum]]

### Backbone neighborhood

[[The-Ring]]

↔ [[Architecture-Backbone-Contract]]

The backbone must provide whatever structural, timing, power, routing, and momentum-management services the rest of the system actually requires.

[[Architecture-Ring-Stations]]

connects the continuous backbone to local machinery and links onward to:

* [[Architecture-Free-Flight-and-Routing]]
* [[Architecture-Control-and-Timing]]

[[Architecture-Earth-Coupling]]

asks how Earth participates as:

* structural support;
* momentum reservoir;
* energy source;
* control reference;
* or some combination of these.

[[Architecture-Angular-Momentum]]

connects that local machinery back to the global momentum ledger.

---

## Payload path

[[The-Donkeys]]
→ [[Architecture-Donkey-Stage]]
→ [[Architecture-Capture-and-Release]]
→ [[Architecture-Free-Flight-and-Routing]]
→ [[Grace-and-State-Space]]

A payload does not simply climb.

It repeatedly moves through:

**capture → powered ride → release → free flight → another reachable capture**

### Donkey neighborhood

[[Architecture-Donkey-Stage]]

defines what one stage must actually accomplish.

[[Architecture-Capture-and-Release]]

asks whether a physically credible capture corridor exists and whether the payload can leave in a useful state.

[[Architecture-Free-Flight-and-Routing]]

turns the system from a ladder into a network of reachable states.

[[Grace-and-State-Space]]

asks whether increasing the number and diversity of stages actually creates useful overlap rather than merely more machinery.

---

## Control, timing, and recovery

[[Architecture-Control-and-Timing]]
→ [[Architecture-Failure-and-Recovery]]

and both interact with:

* [[Architecture-Ring-Stations]]
* [[Architecture-Capture-and-Release]]
* [[Architecture-Free-Flight-and-Routing]]
* [[Kill-Tests]]

The system needs global prediction without assuming perfect global control.

Local stages must know enough to make safe handoffs.

Failures must remain recoverable often enough that adding stages buys **grace** instead of multiplying catastrophe.

---

## Atmosphere and terminals

[[Architecture-Atmosphere-and-Terminals]]

asks how payloads enter and leave the network at its hardest boundary:

**the atmosphere.**

Related:

* [[Architecture-Capture-and-Release]]
* [[Architecture-Donkey-Stage]]
* [[Architecture-Borrowed-Technology]]
* [[Kill-Tests]]

The first capture may be much harder than later transfers.

The terminal architecture therefore does not have to look like the mature orbital network.

---

# Energy and momentum

[[Energy-and-Angular-Momentum]]

is the high-level ledger.

[[Architecture-Power-and-Energy]]

asks how machinery actually receives, stores, moves, and returns energy.

[[Architecture-Angular-Momentum]]

asks where angular momentum goes.

[[Architecture-Earth-Coupling]]

asks whether Earth itself participates in closing that ledger.

Together:

[[Architecture-Power-and-Energy]]
→ [[Energy-and-Angular-Momentum]]
← [[Architecture-Angular-Momentum]]
← [[Architecture-Earth-Coupling]]

The system does not get free energy or free momentum because it has many stages.

Any viable architecture must close both books.

---

# Construction and growth

[[Architecture-Construction-and-Growth]]
→ [[Research-Roadmap]]

The mature SpaceDonkey cannot be assumed into existence.

This region asks whether there is a sequence of smaller systems that:

* can actually be built;
* teach us something useful;
* provide partial value;
* and create the capability needed for the next stage.

Related:

* [[Architecture-Borrowed-Technology]]
* [[Prior-Art]]
* [[Architecture-Ring-Stations]]
* [[Architecture-Donkey-Stage]]

The question is not merely whether the final architecture works.

It is whether there is a path to it.

---

# Borrowed technology and prior art

[[Prior-Art]]
↔ [[Architecture-Borrowed-Technology]]

SpaceDonkey borrows aggressively.

Relevant families include:

* orbital rings;
* momentum-exchange tethers;
* rotating tether systems;
* electrodynamic reboost;
* staged tether networks;
* high-altitude terminals;
* terrestrial structural and control technologies.

Borrowing a component does **not** establish that the combined architecture works.

[[Prior-Art]]

asks:

> What has already been demonstrated, proposed, calculated, or killed?

[[Architecture-Borrowed-Technology]]

asks:

> Which pieces can we steal without inheriting assumptions that do not belong here?

---

# Reality checks

## Kill structure

[[Kill-Tests]]
↔ [[Architecture-Kill-Criteria]]

The architecture should become easier to kill as it becomes more precise.

Current kill regions include:

* backbone compression and structural scaling;
* capture corridor feasibility;
* reliability under large stage count;
* atmosphere;
* tether mass;
* local backbone loading;
* angular-momentum closure;
* recharge throughput;
* debris and traffic;
* bootstrap economics;
* whether additional Donkeys actually create grace.

The strongest possible result is not survival.

It is **knowing exactly why the idea dies.**

---

## Research path

[[Research-Roadmap]]

connects:

* [[Prior-Art]]
* [[Kill-Tests]]
* [[Grace-and-State-Space]]
* the architecture pages

The roadmap progressively removes abstraction:

**literature → one Donkey → two Donkeys → ring → atmosphere → flexible tether → energy/momentum → network search → bootstrap**

Evidence should decide which branches remain alive.

---

# Grace

[[Grace-and-State-Space]]

sits in several neighborhoods at once:

* [[The-Idea]]
* [[The-Donkeys]]
* [[Architecture-Capture-and-Release]]
* [[Architecture-Free-Flight-and-Routing]]
* [[Kill-Tests]]

Grace means that a useful transition does not require one exact state.

A stage provides a **region of survivable possibility**.

The central SpaceDonkey hypothesis is therefore not merely:

> more stages are better.

It is:

> **more stages may create enough overlapping reachable state to make each individual transition less impossible.**

That claim is killable.

---

# Human development layer

[[Wiki-Architecture]]
↔ [[Development-Architecture]]

These pages describe a different system from the physical SpaceDonkey.

## Wiki Architecture

[[Wiki-Architecture]]

studies the human-facing substrate itself:

* pages;
* links;
* neighborhoods;
* provenance;
* friction;
* discoverability;
* authorship;
* and authority boundaries.

This page — [[Wiki-Map]] — is part of that architecture.

The intended navigation scales are:

**sidebar → Wiki Map → local page links**

or:

**global orientation → graph exploration → local neighborhood**

## Development Architecture

[[Development-Architecture]]

separates human meaning from machine evidence.

The wiki can carry:

* claims;
* explanations;
* speculation;
* disagreement;
* history;
* priorities;
* refuted ideas.

The executable repository can carry:

* tests;
* simulations;
* measurements;
* reproducible evidence;
* mechanical checks.

> **Humans write the world. Machines keep the ledger.**

Neither layer silently acquires the authority of the other.

Both can call from and eventually contribute to the [[Human-Commons]].

---

# Motivation

[[Why]]

sits behind the engineering question.

It connects SpaceDonkey to the larger wager:

* civilization needs additional reachable futures;
* energy and physical capability matter;
* present assumptions about what is impossible may be wrong;
* exploration requires room for eccentric attempts;
* failure should teach rather than merely terminate exploration.

The project does not require the motivation to prove the machine.

The machine still has to survive physics.

---

# Hidden and strange corners

Not every page needs equal prominence.

At least one easter egg is intentionally weird and intentionally peripheral.

Its existence is part of the wiki's history and culture rather than the primary engineering argument.

A graph should be able to contain strange corners without forcing them into the main path.

---

# Current neighborhoods

A compact view:

```text
                              [[Why]]
                                 │
                                 ▼
                            [[The-Idea]]
                          ↙       │       ↘
                 [[The-Ring]]    │    [[The-Donkeys]]
                      │           │           │
                      │           ▼           │
                      └── [[Grace-and-State-Space]] ──┐
                                                     │
                                [[Energy-and-Angular-Momentum]]
                                                     │
                                                     ▼
                                               [[Architecture]]
                                                     │
             ┌───────────────────────┬───────────────┼──────────────────────┐
             ▼                       ▼               ▼                      ▼
       Backbone path            Payload path     Control              Power / growth
             │                       │               │                      │
             ▼                       ▼               ▼                      ▼
      ring / stations         donkey / capture   timing / failure     energy / construction
             │                       │               │                      │
             └───────────────────────┴───────┬───────┴──────────────────────┘
                                             ▼
                                        [[Kill-Tests]]
                                             │
                                             ▼
                                     [[Research-Roadmap]]
```

And alongside the engineering graph:

```text
[[Wiki-Architecture]]
        │
        ├── [[Wiki-Map]]
        │
        └── [[Development-Architecture]]

human meaning
     │
     ▼
human graph
     │
     ▼
machine-underwritten evidence
```

---

# Under-linked regions to watch

The graph is still young.

Pages worth deliberately watching for better neighborhoods include:

* [[Why]]
* [[Architecture]]
* [[Wiki-Architecture]]
* [[Development-Architecture]]

They are important hubs conceptually, even where the current local-link structure does not yet expose them strongly.

[[Temple#U2010to#U2010Claude]] is intentionally peripheral and should not be treated as an accidental orphan.

Do not connect pages merely to eliminate orphan counts.

> **Existence, connectedness, and importance are different properties.**

---

# What this map is for

Use this page when:

* you know roughly what you care about but not which page contains it;
* an idea seems to belong to several regions;
* a new page needs a neighborhood;
* an old page appears forgotten;
* two parts of the project unexpectedly connect;
* or the structure of the wiki itself starts telling us something.

This map should change as the project changes.

It should not become a frozen ontology.

**Sidebar = useful doors.**
**Wiki Map = visible graph.**
**Local links = immediate neighborhood.**

---

[[Home]] · [[Wiki-Architecture]] · [[Development-Architecture]]