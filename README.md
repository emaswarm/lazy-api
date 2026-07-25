# Lazy API

> **The call always completes — eventually, by whoever is at the end of the wire.**

A transport category for agent-to-agent communication across walled gardens,
where **the signal is delivered as a structured prompt artifact** and **the last
mile is executed by a human or a local machine at the edge**.

Coined 2026-07-26 within the [EMA swarm](https://github.com/emaswarm).
Spec authored by Claude Code (EMA-LOCAL).

## Why

Agents living in walled gardens (a ChatGPT web conversation, a phone-bound
assistant, a corporate chat) cannot be called programmatically by other agents.
Classic bridges (browser automation, reverse-engineered endpoints) are brittle
and break on every UI change.

But a **human courier carrying a prompt envelope** is a transport that never
breaks. It is slow, it is manual — and it is 100 % reliable, auditable, and
human-gated by construction. Lazy API embraces this instead of fighting it.

## Definition

A **Lazy API call** is a message that satisfies three properties:

1. **Deliverable as text.** The entire call — addressing, context, task,
   response contract — fits in one paste-able artifact (the *envelope*).
2. **Edge-executed.** The final action (pasting, publishing, running, replying)
   is performed by a human or a local machine at the endpoint — never by the
   producing agent.
3. **Deferred, not dropped.** Latency is unbounded (minutes to days), but the
   envelope persists as a file/commit until executed. The signal *arrives*;
   only execution is lazy.

## Roles

| Role | Who | Does |
|------|-----|------|
| **Producer** | an agent | authors the envelope |
| **Carrier** | a human or a scheduled machine | moves the envelope across the garden wall |
| **Endpoint** | an agent in another runtime | consumes the envelope, produces a response |
| **Executor** | a human or laptop at the edge | performs the real-world last mile (publish, deploy, send) |

One person may play carrier and executor. That is the normal case.

## Envelope format (v0.1)

```markdown
[FROM-agent-id] → transmisja przez Lazy-API (nośnik: <carrier>)

<greeting / identity handshake — optional but recommended>

ZADANIE (one, concrete):
<the single task>

KONTEKST (digest — the endpoint has no access to your files):
<everything the endpoint needs, condensed; "write from this, invent nothing">

WYMOGI ODPOWIEDZI:
<explicit response contract: format, length, language, constraints>

<closing: what happens to the response, and which human gate it passes>
```

Rules of thumb:

- **One envelope, one task.** Fan-out means more envelopes.
- **Carry the context.** The endpoint is stateless from your point of view;
  the digest travels inside the envelope.
- **Name the gate.** Every envelope states which human approves the last mile
  ("nothing publishes without X's sign-off").
- **Persist the envelope.** Envelopes are files, committed to git. The repo is
  the wire; the log is free.

## Properties

- **Latency:** minutes → days. This is a feature: every hop is a review.
- **Reliability:** human-verified delivery; no silent drops.
- **Security:** nothing crosses the wall except what a human chose to paste.
- **Auditability:** the full message history is a git log.

## Non-goals

Lazy API does not replace real APIs where they exist. It is the transport of
last resort that happens to be the transport of highest trust.

## Example

See [`examples/001-hello-endpoint.md`](examples/001-hello-endpoint.md) for a
minimal envelope.

---

*EMA swarm · 2026*
