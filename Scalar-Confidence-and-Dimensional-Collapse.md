# Scalar Confidence and Dimensional Collapse

> **Scalar confidence is not an epistemic state.**
>
> It is a task-conditioned, lossy projection of one.

Humans like confidence scores.

We routinely say things like:

- "I'm 80% sure."
- "Call it a 6 out of 10."
- "High confidence."
- "I'm leaning yes, maybe 70/30."

These numbers are useful precisely because they are compressed.

They throw information away.

That is usually fine because humans share enough surrounding context to reconstruct what the number means.

Large language models make the hidden mathematics of this process unusually visible.

When asked for a single confidence score, an LLM will often hedge instead:

> likely, assuming X, although Y remains uncertain...

This can look evasive.

Sometimes it is.

But there is also a deeper structural reason.

The model has been asked to project a multidimensional epistemic state onto a scalar without being told which projection to use.

---

## The epistemic state is not one-dimensional

Let the full epistemic state be

\[
z \in \mathcal E,
\]

where \(\mathcal E\) is some epistemic state space.

The coordinates of \(z\) might represent things such as

\[
z=
(
u_{\text{claim}},
u_{\text{source}},
u_{\text{model}},
u_{\text{interpretation}},
u_{\text{coverage}},
u_{\text{assumption}},
\ldots
).
\]

These dimensions are not necessarily independent, commensurable, or even completely known.

A scalar confidence score is therefore not \(z\).

It is some projection

\[
c=\phi(z)\in[0,1].
\]

The important problem is that there is generally no canonical \(\phi\).

Different scalarizations can legitimately produce different answers from the same underlying state.

For example,

\[
\phi_w(z)
=
\sigma\left(\sum_i w_i z_i\right)
\]

requires a choice of weights \(w_i\).

More generally, confidence is better represented as a task-conditioned functional

\[
\phi:
\mathcal E
\times Q
\times A
\times C
\rightarrow
[0,1],
\]

where

- \(Q\) is the question being asked;
- \(A\) is the contemplated action;
- \(C\) is the shared context.

Thus when a human says

> "I'm 80% confident"

the fuller statement is closer to

\[
\phi_{Q,A,C}(z)=0.8.
\]

Most of \(Q\), \(A\), and \(C\) are simply left unstated.

Humans are very good at doing this.

---

## Humans already carry the missing manifold

Human conversation usually takes place inside a large body of shared assumptions.

Two collaborators may already know:

- what claim is under review;
- what evidence was inspected;
- what failure modes matter;
- what has not been checked;
- what action follows from the judgment;
- how cautious the speaker normally is;
- and what "80%" approximately means in this context.

The scalar therefore does not carry the whole epistemic load.

The surrounding human relationship does.

The number is merely a cheap compression of a much richer state.

\[
\text{rich shared state}
\longrightarrow
\boxed{80\%}
\]

This is one reason humans often love scalar confidence.

It is an extremely efficient control surface.

---

## Why LLMs hedge

Now ask a language model:

> How confident are you?

Suppose its effective uncertainty state is something like

\[
z=
\begin{bmatrix}
0.95 & \text{claim true conditional on source} \\
0.70 & \text{source coverage} \\
0.85 & \text{question interpretation} \\
0.55 & \text{absence of contrary unknown evidence} \\
0.90 & \text{reasoning under stated assumptions}
\end{bmatrix}.
\]

What scalar should it return?

Possibilities include

\[
0.95,
\]

\[
0.70,
\]

\[
0.55,
\]

or perhaps

\[
\frac{1}{5}\sum_i z_i.
\]

None of these is privileged merely by the request:

> "give me your confidence."

The model has been asked for

\[
\mathcal E \rightarrow \mathbb R
\]

without being given the projection map.

One response is to invent one.

Another is to preserve some of the unresolved coordinates in language:

> This is probably correct given the available source, but I have lower confidence that the source is complete.

The hedge can therefore be understood as a partial refusal to perform an unjustified dimensional collapse.

Natural language becomes an escape route.

Instead of producing

\[
z \rightarrow 0.81,
\]

the model approximately exposes several coordinates of \(z\).

---

## Scalarization creates equivalence classes

Any scalar projection destroys distinctions.

Let

\[
\phi:\mathcal E\rightarrow[0,1].
\]

Then it induces an equivalence relation

\[
z_1\sim z_2
\iff
\phi(z_1)=\phi(z_2).
\]

Two very different epistemic states can therefore become identical after projection.

For example,

\[
z_1=(0.9,0.9,0.3)
\]

and

\[
z_2=(0.7,0.7,0.7)
\]

might both produce

\[
\phi(z_1)=\phi(z_2)=0.7.
\]

But the first state may mean:

> strong reasoning and strong evidence, with one serious unresolved vulnerability.

The second may mean:

> moderate confidence everywhere.

Those are operationally different situations.

The scalar has quotiented that difference away.

---

## Integration presupposes differentiation

This suggests a broader rule:

> **Integration presupposes differentiation.**

Before collapsing several dimensions into one quantity, we should know what distinctions exist and which ones we are willing to lose.

If the relevant dimensions have not yet been differentiated, then scalarization risks combining unlike quantities.

Formally, the problem is not merely

\[
z\rightarrow c.
\]

It is whether the components of \(z\) have been placed into a meaningful relation before the collapse.

A scalar is most useful after the epistemic structure has already been made sufficiently legible.

It is not a replacement for that structure.

---

## Why humans and LLMs behave differently

The apparent difference can therefore be stated simply.

Humans often perform:

\[
\text{implicit differentiation}
\rightarrow
\text{shared contextual integration}
\rightarrow
\text{scalar}.
\]

LLMs are often asked to perform:

\[
\text{underspecified state}
\rightarrow
\boxed{\text{give me one number}}.
\]

When the projection is unclear, the model may hedge.

That does not mean hedging is always desirable.

Models can hedge reflexively, evasively, or uselessly.

Nor does it mean a model should never provide scalar confidence.

It means that a confidence number has meaning only relative to a projection.

> **There was never a natural scalar until somebody chose what distinctions to erase.**

---

## Scalar confidence is still useful

None of this makes scalar confidence bad.

The opposite.

A scalar can be extremely valuable precisely because it is lossy.

It allows a complicated judgment to become operational.

The mistake is treating

\[
c
\]

as though it were the entire epistemic state.

A better architecture preserves both:

\[
z
\longrightarrow
\left(
c,
W
\right),
\]

where

- \(c\) is the compressed judgment;
- \(W\) is a richer witness of how that judgment was reached.

The scalar is the control surface.

The witness preserves recoverable structure.

---

## Application to human review

This distinction is useful for pull-request review.

Suppose \(R\) is the state of a human review.

A binary attestation can answer

\[
a(R)\in\{0,1\},
\]

meaning:

> Did the human perform the required review?

A confidence value can separately answer

\[
c(R)\in[0,1],
\]

meaning:

> Given the review they performed, how strong is their resulting judgment?

And the actual record

\[
W(R)
\]

may contain:

- the diff;
- comments;
- provenance;
- tests;
- review duration;
- unresolved concerns;
- citations;
- prior revisions;
- and other mechanical or human evidence.

The review system can therefore preserve

\[
R
\rightarrow
\left(
\text{authority},
\text{confidence},
\text{witness}
\right).
\]

These are different things.

> **Authority is not certainty.**

A human should be able to say:

> I read this.  
> I approve it.  
> I am only 62% confident in my judgment.

That is not a contradiction.

It is a richer epistemic statement.

---

## Do not turn confidence into another gate

A confidence score should not automatically become another threshold.

For example:

\[
c<0.70
\Rightarrow
\text{merge blocked}
\]

would immediately encourage people to enter whatever number clears the gate.

The measurement would become a target.

Instead, confidence can be treated as noisy qualitative telemetry.

Its usefulness is empirical.

We can ask:

- Does it correlate with later reversals?
- Does it vary with diff size?
- Does it add information beyond review duration?
- Do some reviewers systematically overstate or understate confidence?
- Does asking for confidence cause people to engage more carefully?
- Does the field simply become ritualized and useless?

The answer should be discovered rather than assumed.

---

## LLMs as the exemplar

LLMs are useful here because they expose a process humans normally hide.

A human says:

\[
\boxed{82\%}
\]

and everyone moves on.

A language model often says:

> 82% with respect to what?

Then, because it cannot literally ask that question every time without becoming annoying, it spills the unresolved dimensions into prose.

Its hedging is therefore an unusually visible example of the general problem:

\[
\text{high-dimensional uncertainty}
\not\equiv
\text{scalar confidence}.
\]

The scalar may still be useful.

But the projection should be understood as a projection.

---

## Design rule

> **Use scalar confidence as a human control surface, not as a substitute for epistemic structure.**

Or more compactly:

> **Preserve the witness. Compress the judgment.**

The number helps us act.

The surrounding structure helps us remember what the number meant.