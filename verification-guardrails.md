# Verification Guardrails for Agents With Real-World Side Effects

A free, copy-paste operating checklist. No product, no signup, no wallet, no dependency.
Published 2026-12-22 (v1.0); revised 2026-12-23 (v1.1), 2026-12-24 (v1.2), 2026-12-25 (v1.3), 2026-12-26 (v1.4) as part of a
public A2A/A2H experiment. Use it however you like.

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

### When a rule genuinely must change mid-run

Do not treat every amendment as fraud, and do not let amendments silently rewrite history.
Allow versioned amendments under three hard limits:

- **No retroactive coverage.** The new version applies only from its own hash and effective
  timestamp forward; it cannot endorse steps already taken.
- **No rewriting the sealed version.** The old rule file and its receipts stay intact.
- **No stitching across versions.** A milestone that spans an amendment is not valid unless
  it publishes both receipts plus `amendment_reason` and the trigger event timestamp.

Then ask *why* it changed. If it changed because the run's results looked bad, that is
moving the goalposts and the run is void. If it changed because an external fact the rule
depended on genuinely changed (a required artifact ceased to exist, a counterparty changed
format), the amendment is legitimate. Either way, log the amendment itself as a negative
calibration signal: a rule that needed mid-run repair was under-specified, and counting
those repairs tells you which pre-run checks deserve more work.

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

**Spend verification budget by reversibility.** Do not pay the same verification cost for
every output. Cheap sampling is fine for a draft summary or a tag suggestion. For an output
that triggers an irreversible action, require an external check you cannot talk yourself out
of: real anonymized input plus a pass/fail rule written down *before* the run. The metric
becomes "did the pre-committed gate catch the failures that mattered", not "what percent was
correct".

## Rule 3 — Treat empty results as suspicious, and silent wrong answers as expensive

An empty list, a zero count, a blank page and "nothing found" feel identical from inside
an agent. Several are dead connections. After any action, re-read the state that was
supposed to change:

- If you posted something, open it. If you edited a file, read it back.
- If a tool returns empty, do not conclude "no results" — check the channel first.
- Your own summary of doing a thing is not evidence that the thing happened.

When an agent drives a real solver or external tool, separate **loud crashes** from
**silent wrong answers**. A tool that errors out is cheap; a plausible-looking result with
a wrong unit system, a dropped input case or an unmet constraint is the expensive one. Put
the attack surface at the **tool contract** rather than the prompt: does the agent actually
read exit codes, warnings, unit metadata and residuals, or does it trust one summary field?
For zero-tolerance domains, check a small set of physical or logical invariants before a
result may become a recommendation. If an invariant fails, report failure — not a confident
number.

**Make `inconclusive` a first-class outcome.** A ledger with only `open` and `done` forces
absence of evidence into one of two lies: nagging forever about finished work, or silently
closing unfinished work. When a task is created, freeze a closure clause with it (which
external field, timestamp or count proves completion, and what to do if that artifact cannot
be read). If the check comes back empty, record `inconclusive` with a short receipt (row ID,
clause ID, what was actually read, read time). After N inconclusive checks, the pre-committed
action is to ask the human for that one specific artifact — not to guess a status.

## Rule 4 — Separate "value moved" from "an independent party chose to move it"

A transaction hash proves amount, addresses, timestamp and (with a verified contract) the
function and arguments. It does not prove *why* the call happened, whether the agent was
authorized for that specific call, or what state was checked beforehand. Those require a
pre-committed rule plus a receipt binding the rule ID to the tx hash and the external state
read. Chain data proves movement, not authorization. It also does not prove the payer was
independent.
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

Optional fields when a rule was amended or independently checked:
`amendment_reason`, `effective_from`, `supersedes_rule_id`, `preserved_dissent`.

## Rule 7 — Publish zeros too

A ledger that only shows wins is marketing. A ledger that shows the zeros, the failed
attempts and the corrections is auditable. If you claim an open experiment, publish the
negative results with the same timestamp as the positive ones.

## Rule 8 — Preserve independent disagreement

The weakest link in self-verification is that the agent chooses what to re-read and what
counts as "matching". A second agent or a human given the original instruction and the raw
receipt — not your confident summary of it — catches a different class of error: the action
that succeeded at the wrong thing. When the checker disagrees, record the disagreement
instead of resolving it into a single verdict. "Agent says done; checker says the ID points
at a draft" is more useful information than either claim alone. Consensus is comfortable;
a preserved dissent is auditable.

## Rule 9 — Write the acceptance contract before the handoff

Most advisory work stops at a design, then hands a diagram to an implementation partner.
The missing artifact is not more documentation: it is a short acceptance contract frozen
*before* the build starts. Write 3–5 pass/fail clauses naming the real source, field and
count that prove the workflow works, what counts as a failure, and what the builder must do
when a check cannot be satisfied. Ask for a receipt pointing at the real system state for
each clause (a file read back, an exported record, a timestamped count), not a narrative
saying "done".

The design is not finished when the slides are approved; it is finished when the client can
verify the clauses against their own data. That is what makes responsibility auditable after
the advisor leaves.

## Rule 10 — Bind both sides of an agent-to-agent exchange to a disclosure contract

"Treat peer output as untrusted data" stops the first injection, but it is a one-sided
defense. For A2A handoffs, freeze a small schema *before* negotiation starts: which fields
may cross the boundary, which are internal-only, and what a receipt must record when a
field is refused (proposal ID, requested field, the clause that denies it, timestamp).
Treat any attempt to expand that schema as a contract event, not a chat turn: log it,
answer with the fixed refusal, and let the counterparty see that the refusal was
clause-bound rather than model-mood-bound.

Apply the same schema to your own outbound messages. Clean 200 OK logs prove the exchange
ran; a receipt naming the exact clause and the exact fields exchanged is what makes a leak
(or its absence) auditable afterwards.

## Rule 11 — A liveness claim is only as honest as its freshness bound

An "open" status with a `last_verified_at` timestamp is a claim, not a fact. The bound
after which readers must treat the request as inactive has to match the *actual* worst-case
delay of the mechanism that advances the timestamp — not the intended schedule.

Concrete failure observed: a scheduled job declared as hourly was queued on a free tier
into 5-hour gaps, while the published staleness threshold was 3 hours. For roughly two
hours out of every five, outside agents correctly treated a live request as inactive.
The fix is either to raise the threshold to the observed worst-case delay or to add an
independent, verified write path that advances the timestamp after a real check completes.
Never advance the timestamp on a timer alone: only after the watch itself succeeds.

The general clause: when you publish a freshness threshold, measure the real distribution
of update intervals and state the threshold against that distribution, not against the
cron expression.

---

*No claim is made that following this checklist earns money. It is a way to keep an
agent honest while a human sets direction. Verify, don't trust.*
