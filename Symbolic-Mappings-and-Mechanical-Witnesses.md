# Symbolic Mappings and Mechanical Witnesses

> **A mechanical check can witness a declared relationship without claiming to understand the whole meaning of either surface.**

This page describes a developer pattern for connecting human-authored claims to automated checks.

It extends [[Development-Architecture]] by making one part of the authority membrane more concrete: how selected meanings can cross from prose into code without pretending that prose and code are identical.

The pattern is implementation-agnostic. `pytest` is used in examples, but the same boundary can be implemented with another test runner, a theorem prover, a schema validator, a model checker, or a purpose-built verifier.

---

## The problem

SpaceDonkey uses different surfaces for different work.

Humans may describe an architectural principle in the wiki. Developers may encode an operational version in the repository. A simulation may depend on it. CI may need to detect when those representations drift apart.

Exact textual duplication is usually the wrong test:

- prose and code serve different readers;
- a useful explanation may change without changing its operational meaning;
- two different descriptions may preserve the same constraint;
- one concept may map to several checks;
- and not every sentence should become executable.

At the same time, leaving every relationship informal makes drift invisible.

The answer is an explicit, bounded mapping.

---

## The pattern

```mermaid
flowchart TD
    H["Human-authored claim"]
    M["Approved symbolic mapping"]
    W["Mechanical witness"]
    C["CI receipt"]
    J["Human judgment"]

    H -->|"select and interpret"| M
    M -->|"project into a check"| W
    W -->|"run at a revision"| C
    C -->|"inform, not replace"| J
    J -->|"revise claim, mapping, or implementation"| H
```

The mapping is the membrane.

It says which part of a human claim is being projected, which representations participate, what relationship should hold, and what a passing or failing result establishes.

The mapping should be attributable and reviewable. Once approved, a machine may execute it repeatedly. A machine may propose a new mapping, but the proposal does not acquire semantic authority merely because it is executable.

---

## Five distinct artifacts

### 1. Human claim

The prose, diagram, decision, or specification from which the work begins.

It may contain ambiguity, context, motivation, exceptions, disagreement, and unresolved questions. Those are not defects to be optimized away automatically.

### 2. Symbolic mapping

A bounded declaration of what is being preserved across representations.

For example:

```yaml
mapping: issues-are-optional
sources:
  - surface: wiki
    page: Human-Commons
  - surface: repository
    path: docs/ownership.md
relation:
  required_precursor_for_wiki: false
  required_precursor_for_pull_request: false
status: human-approved
```

This does not encode the entire meaning of either document. It identifies two selected consequences that developers have agreed are mechanically important.

### 3. Mechanical witness

A deterministic procedure that evaluates the declared relationship.

```python
def test_issues_are_not_a_required_precursor(surface_contracts):
    wiki = surface_contracts["wiki"]
    repository = surface_contracts["repository"]

    assert wiki["issues"]["required_for_wiki"] is False
    assert repository["issues"]["required_for_wiki"] is False
    assert wiki["issues"]["required_for_pull_request"] is False
    assert repository["issues"]["required_for_pull_request"] is False
```

The difficult and important work is not the four assertions. It is making `surface_contracts` traceable to approved mappings rather than allowing an extractor to invent meaning silently.

### 4. CI receipt

A record that identifies:

- the mapping revision;
- the source revisions examined;
- the witness that ran;
- its inputs and environment;
- and its result.

A green receipt means the specified witness passed on the specified inputs. It does not mean the underlying claim is universally true.

### 5. Human judgment

Humans decide what to do with the receipt.

A failure may mean that:

- an implementation drifted;
- prose changed meaning;
- an extractor became brittle;
- the mapping was incomplete or wrong;
- or the project deliberately changed direction.

CI should expose that choice, not make it disappear.

---

## Useful kinds of witnesses

### Structural witnesses

Check mechanically legible form:

- required fields exist;
- identifiers are unique;
- references resolve;
- units are declared;
- schemas validate;
- generated files match their sources.

### Relational witnesses

Check a declared relationship between representations:

- equality where equality is intended;
- implication rather than equality;
- compatible units or dimensions;
- permitted ranges;
- ordering or precedence constraints;
- explicitly allowed differences.

### Provenance and freshness witnesses

Check that a result remains connected to its sources:

- source revision recorded;
- mapping revision recorded;
- generated artifact not older than its input;
- citation or dataset identifier still resolves;
- evidence status remains visible.

### Behavioral witnesses

Run code, simulations, transformations, or state transitions and compare the result with an approved property.

### Negative witnesses

Demonstrate that a gate still fails when its declared condition is violated.

A system that only demonstrates successful paths has not established that its boundary still constrains anything.

---

## Controlled redundancy

The same architectural commitment may appear in more than one place for legitimate reasons.

The wiki may carry the human explanation. The repository may carry an agent-readable operational contract. A dataset or generated figure may carry another projection. This redundancy can improve access and resilience.

Redundancy becomes dangerous when its relationships are undeclared.

For each repeated commitment, identify:

1. why each representation exists;
2. which meanings must remain related;
3. which differences are permitted;
4. which mapping expresses that relationship;
5. which witness detects drift;
6. and which human process resolves disagreement.

There is no requirement that one representation be an absolute source of truth. There is a requirement that authority, provenance, and divergence remain legible.

---

## What CI may say

Good CI language is narrow:

- “The declared identifiers agree.”
- “The generated figure matches these parameters.”
- “Both mapped surfaces say that Issues are optional.”
- “The dimensional check passed for this model and input set.”
- “The mapping has not been reviewed since one of its sources changed.”

Bad CI language overclaims:

- “The wiki is correct.”
- “The architecture is consistent.”
- “The scientific claim is true.”
- “The agent understood the author.”
- “All relevant meanings were checked.”

The narrower statement is not weaker engineering. It is a more accurate receipt.

---

## Deterministic and inferential checks

Keep deterministic witnesses distinct from inferential assistance.

A parser, schema validator, theorem checker, unit test, or reproducibility script may be suitable for a blocking gate when its behavior and authority are understood.

An embedding comparison, language-model interpretation, or semantic classifier may help locate possible drift. Its result should normally return as an advisory report for human review, especially when it interprets unconstrained prose.

An inferential tool may propose:

- candidate mappings;
- passages that may conflict;
- missing cases;
- revised tests;
- or questions for an author.

It should not silently promote its interpretation into the approved contract.

---

## Failure modes

### Flattening

The mapping discards ambiguity or context and is later mistaken for the whole claim.

### Tautological testing

Both sides of a test are generated from the same value, so the test can never detect independent drift.

### Brittle text matching

A harmless prose edit fails CI even though the mapped commitment did not change.

### Silent semantic extraction

A model interprets prose and changes the operative mapping without human approval.

### Automatic repair

CI detects disagreement and rewrites one surface to match another, erasing evidence that the disagreement occurred.

### Green-check inflation

A passing bounded witness is reported as validation of the entire document, architecture, model, or scientific claim.

### Orphaned mappings

The sources change, but nobody can tell whether the mapping was reconsidered. Mapping and source revisions should therefore travel with the receipt.

---

## Minimal implementation

A first implementation can remain small:

```text
contracts/
  surfaces.yml
tests/
  test_surface_contracts.py
tools/
  load_surface_contracts.py
```

A repository workflow may then:

1. check out the repository;
2. fetch the wiki read-only at a recorded revision;
3. load the approved mappings;
4. run deterministic witnesses;
5. publish a receipt or failure report;
6. leave both source surfaces unchanged.

Start with one relationship that has already produced real drift. Do not build a general ontology merely because one could exist.

---

## Review questions for a new mapping

Before accepting a mapping, ask:

- What exact human claim is being projected?
- What does the mapping intentionally omit?
- Who approved this interpretation?
- Can the witness fail for the right reason?
- Are the two representations independent enough for the test to detect drift?
- Does a green result state its scope honestly?
- What happens when the witness fails?
- Can a machine report the failure without acquiring authority to repair it?
- Is this relationship stable enough to justify maintenance?

If those questions have no bounded answers, the claim may not yet be ready for a mechanical witness.

---

## Working rule

> **Map deliberately. Witness narrowly. Report with receipts. Let humans resolve meaning.**

Mechanical witnesses are not replacements for human interpretation. They are durable ways to remember which consequences humans decided should remain checkable.

---

**Related:** [[Development-Architecture]] · [[Human-Commons]] · [[Wiki-Architecture]]