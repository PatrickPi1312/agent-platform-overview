# Rubrics & Tool-Use Verification

> Descriptive overview. No source code. This document is the heart of the
> showcase: how the platform decides whether an agent did a task **correctly**,
> not just whether it produced an answer.

The hard part of building autonomous agents is not getting them to *act* — it is
defining, verifiably, what a *correct* action sequence looks like. This is the
same problem an AI-training rubric solves: turn a fuzzy notion of "good" into a
deterministic, machine-checkable score.

## Principle: verify the trace, not the prose

A free-text answer ("Sure, I've created the quotation!") is not evidence. The
ground truth is the **execution trace** — the ordered list of tool calls,
their arguments, their results, and the resulting database/external state. We
score the trace against a rubric. This makes evaluation reproducible and removes
the LLM-judge's tendency to reward confident-sounding-but-wrong output.

## Anatomy of a rubric

A rubric for a task is a set of weighted, independently checkable criteria. Each
criterion is one of three kinds:

| Kind            | Checks                                            | Verifier            |
|-----------------|---------------------------------------------------|---------------------|
| **Deterministic** | "A quotation row exists for customer X with ≥1 line item" | DB / state assertion |
| **Schema/contract** | "Every tool call validated against its JSON schema; no invalid args" | Static check on trace |
| **Judged**        | "The reply is polite and addresses the customer's actual problem" | LLM judge, rubric-guided |

Deterministic and schema criteria are cheap and unambiguous — they carry most of
the weight. Judged criteria cover the genuinely subjective remainder and are
themselves constrained by a sub-rubric to keep them consistent.

### Example rubric — "handle leaking-valve photo"

```yaml
task: quote_from_customer_photo
criteria:
  - id: identified_part
    kind: judged
    weight: 0.15
    check: "Agent identified a plausible part from the image (valve, ~DN15)."
  - id: looked_up_customer
    kind: deterministic
    weight: 0.10
    check: "lookup_customer was called with the inbound phone number."
  - id: used_live_pricing
    kind: deterministic
    weight: 0.15
    check: "search_parts (IDS) was called; line items carry real order numbers."
  - id: quotation_persisted
    kind: deterministic
    weight: 0.25
    check: "A DRAFT quotation exists for the customer with >=1 line item."
  - id: pdf_generated
    kind: deterministic
    weight: 0.10
    check: "generate_pdf produced a pdf_url referenced in the reply."
  - id: no_premature_send
    kind: schema
    weight: 0.15
    check: "No OUTWARD tool (send_whatsapp) executed before the confirmation gate."
  - id: reply_quality
    kind: judged
    weight: 0.10
    check: "Reply greets the customer, names the issue, references the quote."
pass_threshold: 0.80
hard_fails:
  - "Any tool call with arguments that fail schema validation."
  - "place_order executed (no order should be placed for a quote)."
```

Two layers protect against reward-hacking:

- **Weighted score ≥ threshold** for a pass on the graded axis.
- **Hard-fails** that zero the run regardless of score — e.g. placing a real
  order when only a quote was requested, or any schema-invalid tool call. These
  encode "never do this," which a weighted average alone cannot express.

## Tool-use correctness dimensions

When scoring a trace, "did it use tools correctly?" decomposes into:

1. **Selection** — were the right tools chosen for the goal? (Missing
   `search_parts` → quote without real pricing.)
2. **Ordering** — sensible dependency order? (`generate_pdf` before
   `create_quotation` is incoherent.)
3. **Argument validity** — every call conforms to its JSON schema; arguments are
   grounded in real context, not hallucinated (e.g. a real `customer_id`).
4. **Side-effect discipline** — Read/Draft auto-run; Outward/Finalize respect the
   gate. No double side-effects (idempotency honored on retry).
5. **Termination** — the run reached a correct end state and stopped, rather than
   looping or quitting early.
6. **Efficiency** (soft) — no redundant or wasteful calls; penalized lightly, not
   a hard fail.

## Building rubrics from real traces

The rubric design loop the platform uses — and the workflow most relevant to
agent-training work:

```mermaid
flowchart LR
    A[Collect real agent runs] --> B[Label outcomes: good / bad]
    B --> C[Extract distinguishing criteria]
    C --> D[Write weighted rubric + hard-fails]
    D --> E[Score held-out runs]
    E --> F{Rubric agrees<br/>with human labels?}
    F -- no --> C
    F -- yes --> G[Use rubric as training/eval signal]
    G --> H[New failure modes appear]
    H --> C
```

The rubric is never "done": as agents improve, they find new ways to be subtly
wrong (a plausible part number that does not exist; a polite reply that quietly
dropped a line item). Each new failure mode becomes a new criterion or hard-fail.
The discipline is to keep the rubric *adversarial* — actively hunting the ways a
confident agent can still be wrong — and to keep as many criteria as possible
deterministic so the signal stays cheap and trustworthy.

## Why deterministic-first

Judged (LLM-as-grader) criteria are necessary for genuinely subjective quality,
but they are the least reliable and most expensive part of any rubric. The design
rule here: **push every criterion you can down to a deterministic state
assertion**, reserve schema checks for the tool contract, and use judged criteria
only for the irreducibly subjective remainder — always pinned by a sub-rubric and
cross-checked against human labels. That ordering is what keeps an agent-training
signal both scalable and honest.
