# Development Architecture

> **SpaceDonkey is a project to discover and build a sustainable platform for access to space.**
>
> This page describes how humans and machines collaborate while doing that work.

## The idea

SpaceDonkey is not meant to converge immediately on one heroic mechanism.

Rings, tethers, Donkeys, terminals, capture systems, momentum-return mechanisms, construction methods, and even major architectural assumptions may change as evidence improves.

The project should survive the failure of any particular mechanism.

That requires a development environment capable of doing the same thing.

We want a system where:

- humans can explore, explain, disagree, remember, and redirect the project;
- machines can calculate, simulate, retrieve, test, criticize, and implement;
- evidence can kill bad mechanisms without erasing the history that produced them;
- increasing machine capability does not silently become increasing machine authority.

The working architecture is simple:

**Humans write the world. Machines keep the ledger.**

---

```mermaid
flowchart TB

    subgraph H["HUMAN COMMONS"]
        direction LR
        P["People"]
        W["Wiki<br/>Meaning · history · hypotheses<br/>Prior art · disagreement · priorities"]
        M["Movement<br/>Accumulated human attention"]

        P -->|"read · question · edit"| W
        W -->|"participation compounds"| M
        M -->|"redirects attention"| W
    end

    subgraph B["AUTHORITY MEMBRANE"]
        direction LR
        Q["Claims · questions · priorities"]
        U["Underwriting<br/>Evidence · warnings · receipts<br/>Figures · proposals"]
    end

    subgraph Z["ZOMBIE HYPERGRAPH"]
        direction LR
        A["Agents<br/>Claude · GPT · future models"]
        R["Retrieval<br/>Papers · prior art · references"]
        S["Simulations<br/>Parameters · models · experiments"]
        C["CI / Mechanical Witnesses<br/>Units · reproducibility · regression"]
        E["Executable Evidence<br/>Code · data · generated figures"]

        A <--> R
        A <--> S
        A <--> C
        R --> E
        S --> E
        C --> E
        E --> A
    end

    subgraph X["EXECUTABLE COLLAPSE"]
        direction LR
        BR["Many candidate branches"]
        PR["Pull Request<br/>Proposed executable change"]
        HG["Human Gate"]
        MAIN["Shared executable record"]

        BR --> PR
        PR --> HG
        HG -->|"accept"| MAIN
        HG -.->|"reject / revise"| BR
    end

    W -->|"what should be examined?"| Q
    Q --> A

    E --> U
    U -->|"challenge · support · illuminate"| W

    M ==>|"MOVES THE GRAPH"| A

    E --> BR
    MAIN -->|"new affordances"| W

    A -.->|"may propose, not impersonate"| U
    W -.->|"may prioritize, not repeal physics"| S

    classDef human fill:#fff7df,stroke:#8a6d3b,stroke-width:2px;
    classDef membrane fill:#eef6ff,stroke:#356a9a,stroke-width:2px;
    classDef zombie fill:#f2f2f2,stroke:#555555,stroke-width:2px;
    classDef collapse fill:#f6efff,stroke:#6b4c8a,stroke-width:2px;
    classDef record fill:#effaf1,stroke:#3a7d44,stroke-width:3px;

    class P,W,M human;
    class Q,U membrane;
    class A,R,S,C,E zombie;
    class BR,PR,HG collapse;
    class MAIN record;
```

> **Humans determine what matters. Evidence constrains what survives. Machines expand what can be checked.**
>
> The lower layer **underwrites** the [[Human Commons]]; it does not silently become its author.

## The human surface

The GitHub Wiki is the human-facing commons of SpaceDonkey.

It is where people write:

- what SpaceDonkey is trying to accomplish;
- the current architectural model;
- prior art and history;
- hypotheses and speculation;
- explanations and intuitions;
- disagreements and unresolved questions;
- reasons for pursuing or abandoning a direction.

The wiki is allowed to contain uncertainty.

It is even allowed to contain things that later turn out to be wrong.

Scientific history is useful partly because failed ideas remain legible.

The goal is not to make every reader become a software engineer before they can contribute.

The goal is:

> **Make it increasingly easy for a human to go from “what the hell is this?” to leaving one useful, attributable change behind.**

A useful contribution might be a source, a correction, a better explanation, an objection, a new question, a historical connection, or an architectural idea.

Enough useful humans may eventually form a movement capable of changing what the project investigates.

That is intentional.

### The Human Surface in practice

[![Watch: The Human Surface](https://img.youtube.com/vi/-fDHRKB-9n8/hqdefault.jpg)](https://www.youtube.com/shorts/-fDHRKB-9n8)

*Watch: [The Human Surface](https://www.youtube.com/shorts/-fDHRKB-9n8)*

---

## The machine surface

Below the wiki lives the executable machinery.

The repository may contain:

- models and parameter files;
- simulations;
- generated engineering figures;
- unit and dimensional checks;
- reference data;
- reproducible experiments;
- CI;
- agent tooling;
- retrieval systems;
- critics and evaluators;
- orchestration and other supporting software.

This layer may become complicated.

That is fine.

Models, runtimes, harnesses, agents, tools, evaluators, and orchestrators may eventually form a large branching computational graph.

The human interface does not need to become that graph.

The complexity exists to support the project, not to require every human contributor to inhabit it.

---

## Different surfaces carry different kinds of authority

There is no requirement that one file or repository contain every kind of "truth."

Instead, different surfaces carry different responsibilities.

### Wiki

The wiki records the current human model of the project:

**What do we presently mean?**

### Repository

The repository records executable evidence:

**What can we presently calculate, reproduce, generate, or mechanically check?**

### CI

CI provides mechanical witnesses:

**Do specified checks succeed on specified inputs?**

A green check is evidence about the check.

It is not a declaration that an argument is true.

A red check is evidence that something defined by that check failed.

It is not automatically a judgment on the entire project.

For the developer pattern that projects selected human claims into bounded,
machine-checkable contracts, see [[Symbolic-Mappings-and-Mechanical-Witnesses]]

### Pull requests

Pull requests propose changes to the executable record.

They are a natural collapse boundary between many possible machine-side branches and the smaller set of changes humans choose to integrate.

A PR should answer something like:

> Given the present state of the project, should this executable change become part of the shared record?

PRs therefore do not need to be the primary way humans participate in SpaceDonkey.

Humans can contribute meaning above.

Agents can help translate that pressure into implementation below.

---

## The membrane

The interesting part is the boundary between these layers.

A human wiki edit may eventually trigger:

1. citation checks;
2. dimensional checks;
3. simulations;
4. prior-art retrieval;
5. contradiction searches;
6. agent criticism;
7. proposed figures;
8. proposed implementation changes.

Those processes may branch heavily underneath.

Their results should return to humans as **evidence, warnings, receipts, questions, or proposals**.

They should not silently rewrite what a human meant.

A useful invariant is:

> **Machines may challenge human claims without impersonating the humans who made them.**

Likewise:

> **Human attention may choose what deserves investigation without voting physical law into existence.**

Humans determine what matters.

Evidence constrains what survives.

Machines increase how much can be checked.

These are different jobs.

---

## Machine underwriting

Initially, machine analysis should be advisory.

A wiki edit may cause the machinery below to produce a report without changing the wiki at all.

Later, carefully bounded machine underwriting may be useful.

For example, machines might maintain clearly identified evidence blocks:

```text
Human claim remains here.

[Machine evidence]
Citation status: supported
Dimensional check: pass
Simulation status: unresolved
Evidence revision: abc123
```