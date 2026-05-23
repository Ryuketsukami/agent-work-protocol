# Example: a response header under the protocol

The protocol asks the agent to open each response with one short labelled line
per open item, in the order **Q · A · P · E · X**. Here's what that looks like
in practice on a non-trivial task.

---

**Task:** "Add rate limiting to the public API."

**Agent's response top:**

```
Q1 — per-IP or per-API-key limiting? Recommend per-key; the API requires auth and
     keys are the billable unit.
A1 — "the public API" assumed the routes under `routes/public/*` (the only ones
     without an internal-auth guard), not the admin API.
P1 — a fixed-window counter will allow 2x burst at window edges; recommend a
     sliding-window or token-bucket instead. One extra dependency (or ~40 lines).
E1 — you didn't ask for a 429 retry-after header, but clients will need it. Surface
     only — say the word and I'll add it.
X1 — exempted the analyzer's "function too long" finding on `_check_limit`; the
     branches are distinct limit tiers, not logic forks. Override to refactor.
```

Then the agent proceeds with the work that *isn't* blocked — `Q1` halts the
limiter-key design, but it can still scaffold the middleware and tests around the
parts that are settled.

---

### Why this matters

- **Q1** stops the agent from silently guessing a design decision you'd have to unwind.
- **A1** records an interpretation of a vague phrase so a wrong reading surfaces now, not at review.
- **P1** is pushback *before* implementing — a sentence of trade-off plus a recommendation.
- **E1** names scope creep and refuses to build it without a yes.
- **X1** flags a judgment call the agent already made, so you can sanity-check it before it merges.

The full taxonomy and halting rules are in [`../PROTOCOL.md`](../PROTOCOL.md) §4.
