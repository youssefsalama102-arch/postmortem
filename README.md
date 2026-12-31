# incident-postmortem-writer (`postmortem`)

A reusable agent skill (`SKILL.md`) for turning raw outage notes, alert dumps, deploy logs, and Slack threads into clear, blameless engineering incident postmortems and root cause analyses (RCAs).

## What It Does

- Standardizes post-incident writeups around severity, impact, and customer-facing symptoms.
- Reconstructs chronological UTC timelines while calling out missing timestamps or unknowns explicitly.
- Separates contributing factors from root cause using systems, tooling, and process framing instead of blame.
- Captures what went well alongside what slowed mitigation.
- Produces actionable **Prevent**, **Detect**, and **Mitigate** follow-ups with owners, target timeframes, and verifiable completion criteria.
- Includes a customer-safe summary when external comms are needed.

## Repository Structure

```text
.
├── README.md
└── SKILL.md
