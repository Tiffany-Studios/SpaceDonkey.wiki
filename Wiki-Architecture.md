# Wiki Architecture

> **All platforms contain structural bias.**
>
> This page exposes the biases and affordances of GitHub Wiki so they can be used deliberately in SpaceDonkey development rather than silently becoming the development model.

[[Development-Architecture]] describes the development architecture we want.

This page describes the human-facing substrate we currently have.

Those are not the same thing.

---

## Why study the wiki itself?

A tool does not merely store work.

It changes:

- what is easy to say;
- what is difficult to say;
- what gets noticed;
- what becomes authoritative;
- what receives provenance;
- what can be linked;
- what can be reviewed;
- what gets forgotten;
- and who can participate.

GitHub Wiki is therefore part of the experiment.

Before removing its friction, automating it, or replacing it, we should understand what that friction is doing.

> **Do not remove friction before identifying whether it is carrying information.**

---

## 1. The wiki is a graph

A wiki is not fundamentally a folder tree.

Pages link to other pages.

Those links create neighborhoods, alternate paths, hubs, dead ends, and orphaned ideas.

A page may belong simultaneously to several conceptual regions.

For example:

[[Architecture-Capture-and-Release]]

may relate to:

- [[The-Donkeys]]
- [[Grace-and-State-Space]]
- [[Architecture-Free-Flight-and-Routing]]
- [[Architecture-Control-and-Timing]]
- [[Kill-Tests]]

There is no requirement that it have one parent.

That is useful.

The knowledge structure can remain closer to a **hypergraph** than a directory.

---

## 2. Navigation is editorial

GitHub does not automatically make a newly created page part of the human journey.

Creating [[Development-Architecture]] did not automatically place it in the sidebar.

Someone had to decide that it mattered enough to expose.

That means navigation carries judgment.

### The sidebar

`_Sidebar` is the small, curated global map.

It should answer:

> **Where can a confused human go next?**

It should not attempt to enumerate the entire wiki.

### The wiki map

[[Wiki-Map]] exposes much more of the knowledge graph.

It can be denser, stranger, and less prescriptive.

The distinction is intentional:

> **Sidebar = useful doors.**  
> **Wiki Map = visible graph.**

### Local links

Individual pages expose their immediate neighborhoods through contextual links.

Together these provide three navigation scales:

**global orientation → graph exploration → local neighborhood**

---

## 3. The namespace is mostly flat

GitHub Wiki pages appear as a largely flat namespace.

Hierarchy therefore has to be expressed through:

- naming;
- links;
- hubs;
- navigation;
- and human convention.

Our `Architecture-*` pages are an example.

They form a conceptual family:

- [[Architecture-Backbone-Contract]]
- [[Architecture-Ring-Stations]]
- [[Architecture-Earth-Coupling]]
- [[Architecture-Donkey-Stage]]
- [[Architecture-Capture-and-Release]]
- [[Architecture-Free-Flight-and-Routing]]

The hierarchy is real to humans even though it is not enforced by directories.

This is both a limitation and an affordance.

A page can escape its apparent family whenever the graph requires it.

---

## 4. Saving is publishing

The basic human operation is unusually small:

**Edit → Save Page**

There is no requirement that a contributor first understand:

- branches;
- pull requests;
- CI;
- repository layout;
- build tooling;
- agent runtimes;
- or the machine substrate underneath.

That matters.

One of the goals of [[Development-Architecture]] is:

> **Make it increasingly easy for a human to go from “what the hell is this?” to leaving one useful, attributable change behind.**

GitHub Wiki already provides a crude version of that path.

We should understand it before replacing it with something more sophisticated.

---

## 5. Publication creates provenance

A wiki page is simple from the reader's perspective, but its history is still recorded.

Edits accumulate provenance.

That gives the human commons memory without requiring every contributor to manually operate Git.

This creates an interesting asymmetry:

**the interface can remain literary while the substrate remains versioned.**

That is valuable.

A correction does not have to erase the existence of the earlier claim.

A disagreement can remain historically legible.

---

## 6. Orphan pages are possible

Because navigation is authored rather than automatic, pages can exist without becoming discoverable.

This is not purely a defect.

An orphan may indicate:

- unfinished thought;
- forgotten work;
- poor navigation;
- premature specialization;
- or a useful idea that has not yet found its neighborhood.

We should occasionally look for orphans.

But we should not assume every page deserves equal prominence.

**Existence and importance are different properties.**

---

## 7. Links carry semantics

A wiki link is not merely navigation.

It can express relationships such as:

- depends on;
- challenges;
- explains;
- borrows from;
- precedes;
- supplies evidence for;
- is killed by;
- generalizes;
- or disagrees with.

GitHub does not type those edges for us.

Humans supply the meaning through prose and placement.

For now, that looseness may be useful.

It lets the human graph evolve before we force it into a machine ontology.

---

## 8. The wiki has weak mechanical authority

The wiki itself does not naturally behave like the executable repository.

It does not provide the same native development loop of:

**branch → PR → CI → merge**

That weakness is interesting.

Human prose can be published without first satisfying a machine gate.

A speculative claim can remain visible.

A refuted historical idea can remain visible.

A minority objection can remain visible.

The executable layer can challenge those things without automatically deleting them.

This supports the distinction in [[Development-Architecture]]:

> **The wiki carries human meaning, synthesis, disagreement, and priorities.  
> The repository underneath carries executable evidence.**

---

## 9. Friction marks an authority boundary

Some operations that are easy in the repository are awkward across the wiki boundary.

That has already been annoying.

It may also be informative.

Difficulty crossing the boundary forces us to ask:

- Who is acting?
- With whose credentials?
- On which surface?
- Is the action literary or mechanical?
- Is this evidence or authorship?
- Should this transition be automatic at all?

A seamless system could erase those questions before we notice them.

Therefore:

> **Tool difficulty does not grant permission to redefine the task.**

And:

> **An awkward boundary should be characterized before it is automated away.**

---

## 10. The wiki is optimized for humans imperfectly

GitHub Wiki is not a perfect human commons.

It still assumes familiarity with GitHub.

Its navigation is primitive.

Its structural conventions are largely manual.

Its editing interface exposes only some of the underlying graph.

Its affordances were not designed specifically for collective scientific reasoning.

Good.

That gives us something concrete to study.

We can ask which limitations should eventually be:

- preserved;
- improved;
- automated;
- made visible;
- or abandoned.

The answer should come from observed use rather than architectural fashion.

---

## 11. Machine access is environment-specific

A public page does not have one universal machine-readable surface.

This wiki can be approached through several paths:

- the rendered GitHub Wiki page;
- the `raw.githubusercontent.com/wiki/` representation;
- the separate `SpaceDonkey.wiki.git` repository;
- a previously retrieved or locally checked-out copy;
- or conversational memory of earlier work.

These paths are not equivalent.

A particular model environment may be able to use one while being unable to use another.

Even the same model may have different access in another interface, session, tool harness, or permission context.

Therefore:

> **A model name does not specify an access capability.**

And:

> **Failure to retrieve one representation is not proof that the underlying artifact is inaccessible.**

This distinction became visible while reading [[Development-Architecture]].

Direct retrieval of both the raw URL and the rendered wiki page failed in one environment. The environment could nevertheless query and clone the separate `.wiki.git` repository, then read the exact Markdown file from the checked-out revision.

The raw link helped identify the correct owner, repository, and filename.

It did not itself provide the contents.

That difference matters because machine fluency can conceal provenance.

A model may:

- read the current page directly;
- read an older copy;
- reconstruct material from prior conversation;
- infer likely contents from nearby files;
- or fail to retrieve anything.

Those states can produce similarly confident prose.

They are not the same epistemic event.

When the distinction matters, a machine should identify:

- which representation it accessed;
- which operation succeeded or failed;
- whether the content was current;
- and what receipt anchors the claim of access.

Useful receipts may include:

- an exact wiki filename;
- a repository revision;
- a retrieval path;
- or a clearly reported tool failure.

> **Do not confuse familiarity with retrieval.**

And:

> **A failed access path should cause rerouting or an explicit limitation, not fabricated continuity.**

The awkwardness is informative.

It reveals that “the machine can read the wiki” is not a property of the model alone. It is a relationship among the model, its environment, its tools, the artifact, and the path used to reach it.

---

## Current working model

```text
                     SIDEBAR
                curated human doors
                       │
                       ▼
                     PAGES
          claims · explanations · history
          speculation · disagreement · prior art
             ↙         ↓          ↘
       local links   Wiki Map    search/history
             ↘         ↓          ↙
                  HUMAN GRAPH
                       │
                       ▼
             Development Architecture
                       │
                       ▼
             executable substrate
```

The important point is not that GitHub Wiki is ideal.

It is that **we know which layer we are standing on.**

---

## Questions to keep open

As we use the wiki, record observations here.

In particular:

- What makes a page discoverable?
- What makes someone comfortable editing?
- Which navigation structures actually get used?
- When does a page become too large?
- When should one page split into several?
- Which orphan pages are mistakes, and which are productive?
- How does visible disagreement affect participation?
- What kinds of provenance matter to humans?
- Which machine annotations help?
- Which machine annotations distort human writing?
- What happens when people start writing for the checker?
- Which annoying seams turn out to be protective?
- Which access paths are available in each machine environment?
- What receipt should support a machine’s claim that it read the current page?

These are development questions.

The wiki itself is part of the apparatus.

---

**Related:** [[Development-Architecture]] · [[Wiki-Map]]