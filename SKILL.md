---
name: incident-postmortem-writer
description: Write blameless engineering incident postmortems and root cause analyses. Use when the user asks for an incident report, postmortem, RCA, outage summary, SEV-1/SEV-2 writeup, or timeline reconstruction after a production incident.
---

# incident-postmortem-writer

Turn raw logs, Slack threads, and timeline notes into a clear, actionable, blameless incident postmortem.

## When to Use

- Writing a post-incident review after a production outage, degradation, or near-miss
- Summarizing raw alerts, chat transcripts, or deploy histories into a stakeholder-ready RCA
- Standardizing follow-up action items with owners, priorities, and verification criteria

## Steps

1. Establish severity, impact, and customer-facing symptoms first so readers immediately know what broke and who was affected.
2. Reconstruct a chronological UTC timeline covering detection, escalation, mitigation, and full recovery. Note gaps or unknowns explicitly rather than guessing.
3. Separate the contributing factors from the root cause. Frame every cause around systems, tooling, and process gaps instead of individual mistakes.
4. Document what worked well (detection, rollbacks, comms) alongside what slowed resolution.
5. List concrete action items categorized as Prevent, Detect, or Mitigate. Every item needs a clear owner, target timeframe, and a verifiable done state.
6. Include a brief customer-safe summary if external communication is needed.

## Gotchas

- Do not turn an incident report into a blame assignment or performance review; if human error occurred, identify the missing guardrail or UI affordance.
- Avoid vague action items like "investigate latency" or "improve monitoring"; specify the exact alert, runbook, or test to add.
- Keep timestamps consistent in UTC (and note local time only if helpful for context).
