---
name: abmantis-review-loop
description: Loop subagent reviews and main-agent fixes until no new issues remain. Use when asked for a review loop after implementation.
---

# Review Loop

- Spawn a fresh adversarial subagent to review the changes. Give it only what to review, no other context.
- Evaluate reported issues. Fix valid ones yourself.
- Repeat until only previously rejected issues are reported (max 5 rounds).
- Report fixes made, reported issues left unaddressed (with reasons), and whether the 5-round limit was hit.
