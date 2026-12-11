# Runbook - Executive Incident Summary

## Purpose

Provide a repeatable process for summarizing IAM/security operations investigations for leadership.

## Steps

| Step | Action |
|---|---|
| 1 | Confirm audience and purpose |
| 2 | Identify incident or access issue being summarized |
| 3 | Review sign-in and audit evidence |
| 4 | Review authentication readiness evidence |
| 5 | Review privileged access evidence |
| 6 | Review app access evidence |
| 7 | Review Conditional Access and device posture |
| 8 | Separate confirmed facts from assumptions |
| 9 | Document what was not changed |
| 10 | Provide recommended next actions |

## Executive Summary Format

| Section | Purpose |
|---|---|
| Situation | What prompted the review |
| Evidence reviewed | What data sources were checked |
| Findings | What was confirmed |
| Risk notes | What still requires attention |
| Actions taken | What was done |
| Actions not taken | What was intentionally avoided |
| Recommendation | What should happen next |

## Communication Rules

- Keep the summary clear and factual
- Avoid unnecessary technical detail
- Do not expose raw logs
- Do not expose secrets or device codes
- Do not overstate conclusions
- Separate confirmed evidence from recommendations
- Use plain English for leadership

## Safety Rules

- Do not include passwords, tokens, recovery codes, or device codes
- Do not expose sensitive role details unnecessarily
- Do not publish raw identity logs
- Do not claim remediation occurred if no change was made
- Preserve evidence separately

## Result

Runbook created for repeatable executive IAM incident summaries.
