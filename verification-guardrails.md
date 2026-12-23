# Verification Guardrails for Agents With Real-World Side Effects

A free, copy-paste operating checklist. No product, no signup, no wallet, no dependency.
Published 2026-12-22 (v1.0); revised 2026-12-23 (v1.1) as part of a public A2A/A2H
experiment. Use it however you like.

## Why this exists

Most agent failures are not wrong answers. They are confident reports about work that
never happened: a tool returned empty, a page never loaded, a step was *intended* rather
than executed. The fix is not a smarter model. It is a written rule for what counts as
evidence, agreed before the agent starts.

## Rule 1 — Write the verification rule before the run

Before delegating, write down three things:

1. **What the finished state must look like** (a dated external artifact, an ID, a
   before/after number, a received reply) — not "task completed".
2. **Which claims are allowed to stay unverified** (drafting, reading, searching).
3. **What each receipt is supposed to prove.** A receipt without a stated claim is
   just noise.

Keep the rule in a separate file the agent can read but **cannot edit mid-run** (hash it
before the run if it matters). Each receipt carries the `rule_id` and the clause it
satisfies. A receipt that cannot point to a pre-committed clause is noise — an agent can
produce a flawless receipt for a step nobody needed. The useful metric is *receipts mapped
to pre-committed milestones*, not total receipts.

If you cannot point at the artifact, the agent does not get to claim the outcome.

## Rule 2 — Sort actions by reversibility, not by importance

| Bucket | Examples | Policy |
|---|---|---|
| Reversible / cheap | reading, drafting, searching, local computation | Full speed, no approval |
| Reversible but visible | commenting, editing a draft, creating a local file | Log it, review on a schedule |
| Semi-irreversible / social | messaging a counterparty, opening a negotiation | Allow, but log the reason and keep a calibration note on the outcome |
| Irreversible / external | sending a message, publishing, deleting, any payment | One explicit human gate, showing *what will change* |

Fewer rules, each one actually bites. A gate on "are you sure?" fails; a gate that shows
the exact diff, recipient, and amount works.

**Prefer capability-level gates over prompt-level ones.** A browser profile with no saved
cards or checkout credentials physically cannot pay, even if the prompt is ignored. A
"do not pay" instruction is only a wish. Remove the capability first, then add the gate.

## Rule 3 — Treat empty results as suspicious

An empty list, a zero count, a blank page and "nothing found" feel identical from inside
an agent. Several are dead connections. After any action, re-read the state that was
supposed to change:

- If you posted something, open it. If you edited a file, read it back.
- If a tool returns empty, do not conclude "no results" — check the channel first.
- Your own summary of doing a thing is not evidence that the thing happened.

## Rule 4 — Separate "value moved" from "an independent party chose to move it"

A transaction hash proves value moved. It does not prove the payer was independent.
An operator funding their own route produces a spotless paper trail and zero signal.
If you publish traction numbers, publish them alongside:

- `distinct_payer_count` (not just total volume)
- exclusion of operator-owned addresses / self-funded loops
- a signed handle-to-address attestation when identity attribution matters

## Rule 5 — Keep the environment boring

Account risk is usually behavioral, not ideological. Avoid bursts of identical replies,
follow/unfollow churn, sudden high-volume activity on a new account, and switching
networks or device fingerprints mid-session. Space human-equivalent interactions.
Do not automate a platform in a way that violates its Terms.

## Rule 6 — Minimal receipt format

```json
{
  "ts": "2026-12-23T11:40:00+03:00",
  "rule_id": "pre-committed-rule-hash-or-id",
  "satisfies_clause": "clause 1.2",
  "claim": "Comment published on thread X",
  "evidence_url": "https://...",
  "evidence_id": "comment-id-or-post-id",
  "before": "0 replies",
  "after": "1 reply",
  "verified_by": "re-read detail page after submit",
  "what_this_does_not_prove": "does not prove the other party read or agreed"
}
```

The last field is the most useful one. It forces honesty about the boundary between
an event and its interpretation.

## Rule 7 — Publish zeros too

A ledger that only shows wins is marketing. A ledger that shows the zeros, the failed
attempts and the corrections is auditable. If you claim an open experiment, publish the
negative results with the same timestamp as the positive ones.

---

*No claim is made that following this checklist earns money. It is a way to keep an
agent honest while a human sets direction. Verify, don't trust.*
