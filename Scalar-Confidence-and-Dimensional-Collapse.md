### Confidence as graceful compression

Grace does not require preserving every dimension at every interface.

Sometimes a system needs to collapse a rich state into a small human-readable signal in order to act. A confidence score is one example:

\[
z \in \mathcal{E}
\longrightarrow
c \in [0,1].
\]

The scalar is useful because it is lossy. The danger is forgetting what was lost.

A graceful system therefore preserves the richer witness while allowing a simpler control surface:

\[
z
\longrightarrow
(c,W),
\]

where \(c\) is the compressed judgment and \(W\) preserves enough structure to recover why that judgment was made.

This is especially visible in LLMs, which often hedge when asked for a scalar because the projection from a multidimensional uncertainty state has not been specified.

See [[Scalar-Confidence-and-Dimensional-Collapse]].

> **Preserve the witness. Compress the judgment.**