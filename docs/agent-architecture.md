# Agent Architecture — Multi-Step Autonomous Execution

> Descriptive overview. No source code. Tool names are illustrative.

This document describes how the platform's agents take a high-level, often
ambiguous request and turn it into a sequence of verified actions against the
backend and external systems.

## Design goals

1. **One tool contract, many runtimes.** Marlon (Anthropic API), Paula (voice),
   and Werner (local Qwen-32B) all consume the *same* tool catalog. A tool is
   defined once (name, JSON schema, description, side-effect class) and is
   callable regardless of which agent runtime is active. This keeps behavior
   consistent across channels and lets us swap the inference provider without
   rewriting agent logic.
2. **Autonomy with guardrails.** Agents plan and act without a human in the loop
   for low-risk steps, but outward-facing or irreversible actions (sending a
   message to a real customer, finalizing an invoice) pass through an explicit
   confirmation gate.
3. **Every action is observable.** Each tool call, its arguments, and its result
   are logged so a run can be replayed, scored, and used as training signal.

## The tool catalog

Tools are grouped by side-effect class, which drives the guardrail policy:

| Class        | Examples                                   | Default policy             |
|--------------|--------------------------------------------|----------------------------|
| **Read**     | `lookup_customer`, `get_order_status`      | Auto-run, no confirmation  |
| **Draft**    | `create_quotation`, `draft_invoice`        | Auto-run, stored as draft  |
| **Outward**  | `send_whatsapp`, `send_email`, `place_order` | Confirmation gate          |
| **Finalize** | `finalize_invoice`, `book_appointment`     | Confirmation + audit entry |

A tool definition carries: stable name, input JSON schema, human-readable
description (what the agent "sees"), side-effect class, and an idempotency key
strategy where relevant (so a retried `place_order` does not double-order).

## Anatomy of a multi-step run

Example task: *"Customer sent a photo of a leaking valve on WhatsApp — handle
it."*

```mermaid
sequenceDiagram
    participant U as Customer (WhatsApp)
    participant O as Orchestrator
    participant A as Agent (Marlon)
    participant T as Tool Catalog
    participant X as Backend / External APIs

    U->>O: Photo + "this is leaking"
    O->>A: Task + context (customer, history, tools)
    A->>T: analyze_image(photo)
    T->>X: vision model
    X-->>A: "thermostatic valve, ~DN15"
    A->>T: lookup_customer(phone)
    T->>X: SELECT ...
    X-->>A: customer + address + past jobs
    A->>T: search_parts("thermostatic valve DN15")
    T->>X: IDS wholesale lookup
    X-->>A: parts + live prices + order numbers
    A->>T: create_quotation(customer, line_items)
    T->>X: INSERT quotation (DRAFT)
    X-->>A: quotation_id
    A->>T: generate_pdf(quotation_id)
    T->>X: WeasyPrint
    X-->>A: pdf_url
    A->>O: Proposed reply + PDF (OUTWARD → gate)
    O-->>U: (after confirmation) reply + quotation PDF
```

Key points:

- The agent **decomposes** the task itself — nothing in the request named
  "search parts" or "generate PDF". The plan emerges from the goal plus the
  available tools and their descriptions.
- **Read** and **Draft** steps run automatically; the final **Outward** step
  (replying to a real customer) stops at the confirmation gate.
- State flows forward: `quotation_id` from one tool call feeds the next. The
  orchestrator threads results so the agent reasons over concrete data, not
  guesses.

## Orchestration loop

Each agent runs a bounded reason–act loop:

1. **Observe** — assemble context: the task, relevant customer/order records,
   the tool catalog, and the running transcript of prior tool results.
2. **Decide** — the model emits either a tool call (with arguments) or a final
   answer.
3. **Act** — the orchestrator validates the call against the tool's JSON schema,
   applies the side-effect policy (auto / gate), executes it, and appends the
   result to the transcript.
4. **Repeat** until a final answer, a confirmation gate, or a step/again limit.

Guards on the loop: max steps, max wall-clock, repeated-call detection (same
tool + same args twice → likely stuck), and a budget cap. Hitting a guard ends
the run cleanly with a partial result rather than looping.

## Provider switch (Anthropic ↔ local)

Because all three agents share the tool contract, the inference backend is a
configuration choice. A request can be routed to the Anthropic API (Marlon),
the voice pipeline (Paula), or local Qwen-32B (Werner) without changing the
tool layer. This is what makes the local agent a genuine drop-in rather than a
separate codebase — useful for cost control and on-premise/data-residency cases.

## Why this matters for agent training

Every run produces a structured trace: `(context, tool_call, args, result)`
tuples plus the final outcome. These traces are exactly the unit a rubric scores
(see [`rubrics-and-tool-use.md`](rubrics-and-tool-use.md)) — they let us ask, for
any completed run, *did the agent choose the right tools, in a sensible order,
with valid arguments, and reach a correct end state?*
