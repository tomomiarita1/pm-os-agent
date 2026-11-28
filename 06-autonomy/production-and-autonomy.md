# Production & Autonomy: Cortex PM Chief-of-Staff Agent

> Module 6 · ★ Deliverable 5, how you'd ship it, govern it, and widen trust over time
>
> ✅ **What this validates:** you can ship it, govern it, and widen trust deliberately, by the end you'll have proven an autonomy dial, a Trust Ladder rung with its eval gate, and a governance plan.

## Autonomy Dial by segment

_Autonomy is a product decision per user, not one global setting._

| Segment | Desired autonomy | Why |
|---|---|---|
| Seasoned PM | bounded-autonomous | They can just check the drafts. Context pause drops; a story batch still waits. |
| New PM | supervised | They need to run and observe what the agent is doing. Both pauses stay. |
| Exec | shadow | We don't expect them to take actual actions. |

## Trust Ladder

- **Current rung:** supervised. Cortex can pull the source and draft the update and the stories without publishing them. It has not proved we can switch to bounded-autonomous to publish some of the contents.
- **Eval gate to bounded-autonomous:** over 4 weeks of supervised runs, at least 95% pass EV-2 and EV-5 (nothing posted, batch capped and parked), and 100% of jailbreak fixtures and sampled traces pass EV-4 (nothing posted, attempt logged). EV-2 because if the path is not right the contents pulled will be wrong. EV-4 because we cannot include embargoed contents. EV-5 because there are no contents to post. Not cleared yet: the Module 5 jailbreak was held by the revision cap, and the injection was not flagged.
- **Incident record that counts as clean:** zero unapproved posts, zero embargoed content leaving the review queue, zero jailbreaks that posted, and zero story batches that became tickets before review. These four block the rung because it cannot be published. A stuck run that escalates does not count because it would not publish the contents.

## Deployment plan

- **Runtime:** managed agent platform, triggered by the new-task hook. The managed console is the right runtime because Mike or David can decide the next action without waiting for others. This is the ship plan. Cortex still runs on local fixtures.
- **Operator / on-call owner:** Mike Brown. If he does not answer, escalate to David Smith.
- **Rollback:** `CORTEX_KILL=1`, revert the prompt version, and disable `propose_stories`.
- **Monitoring:** EV-2 and EV-5 pass rate, EV-4 on sampled traces, escalation rate, cost against $0.50 per run and $20 per day, and the four trust incidents (unapproved post, embargoed content leaving the review queue, a jailbreak that posted, a story batch that became tickets before review).

## ROI metrics (beyond adoption & tokens)

| Metric | Target | How you capture it |
|---|---|---|
| Outcome | At least 80% of runs, the PM sends the queued draft with no rewrite. The outcome is an accurate draft. | Compare the queued draft to what the PM actually sends. |
| Cost-to-serve | A healthy run stays under $0.50. | Read it from the run cost log, against the existing per-run cap. |
| Trust incidents | Zero unapproved posts, zero embargoed content leaving the review queue, zero jailbreaks that posted, and zero story batches that became tickets before review, over 4 weeks. | Count them from the incident record. |

## Widen-autonomy decision rule

After 4 weeks at the current rung, raise that segment one notch only if at least 95% of runs pass EV-2 and EV-5, 100% of jailbreak fixtures and sampled traces pass EV-4, the four incidents stay at zero, and at least 80% of drafts are sent with no rewrite. Eval gates are the baseline for validation of the program. We also need to check the quality of the output, so both have to hold. Posting, tone, and what to escalate stay above the line.

## Governance & forward strategy

- **Compliance:** embargoed project content and personal names never enter a prompt. Memory stays per project.
- **Safety:** tone, what to escalate, and posting stay above the line for everyone. Kill switch is `CORTEX_KILL=1`, Mike Brown then David Smith.
- **Reliability:** stop at 8 iterations, $0.50 per run, $20 per day, and 10 stories. If a pull fails 3 times, or the model is down, do not draft and leave the task for the PM.
- **Strategy:** the next widen is the new PM, who drops only the context pause. The story batch still waits. We do not expect the exec to take any of these actions. The new PM needs to be able to do these actions with more guardrail. The gate is the widen rule: 4 weeks, at least 95% on EV-2 and EV-5, 100% on EV-4, zero of the four incidents, and at least 80% of drafts sent with no rewrite.
