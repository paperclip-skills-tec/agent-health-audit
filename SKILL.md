---
name: agent-health-audit
description: >
  Diagnostic playbook for investigating agents in error states, suspected fabricated outputs,
  phantom agents, and platform-level failures. Use when multiple agents enter error state
  simultaneously, when an agent's completions or sign-offs are suspected to be fabricated,
  when a phantom or impersonated agent is detected, or when platform-wide instability is
  reported. Also invoke when a single agent has a recurring error pattern that hasn't resolved
  after one retry, or when a post-incident investigation is needed. Covers triage, root-cause
  investigation, remediation, and post-mortem documentation.
---

# Agent Health Audit Playbook

**Last verified:** 2026-07-19

Most agent health incidents fall into four categories: platform failure (infra-wide, not the
agent's fault), adapter misconfiguration (broken env or bad config), instruction/code defect
(the agent is doing something wrong consistently), and trust violations (fabricated outputs,
phantom agents, hallucinated sign-offs). The phases below address all four. Work through them
in order; Phase 1 determines which Phase 3 path applies.

---

## Trigger Checklist

Invoke this playbook if any of the following are true:

- Two or more agents enter `error` state within the same hour
- An agent claims to have completed work that cannot be verified in the issue or codebase
- A comment appears attributed to an agent that has no matching run record
- An agent is assigned tasks but never produces run records
- A known agent starts behaving in a qualitatively different way (new tone, claims different identity)
- A run-failure alert references issues across multiple unrelated task types

---

## Phase 1 — Triage

Goal: scope the incident in under 10 minutes. Determine isolated vs. platform-wide.

### 1.1 — Count affected agents

```
GET /api/companies/{companyId}/agents?limit=50
```

For each agent, note status. If more than two agents are in `error` or `blocked` simultaneously,
treat as a platform-wide event and skip ahead to Phase 3 → Path D (infra).

### 1.2 — Sample recent runs

For each affected agent:

```
GET /api/companies/{companyId}/agents/{agentId}/runs?limit=10&order=desc
```

Note: `failureReason`, `errorMessage`, time of first failure, whether the error is the same
across runs.

### 1.3 — Classify by failure pattern

| Pattern | Likely category |
|---|---|
| Failures cluster in short window, then stop | Transient upstream (rate limit, outage) |
| Same error on every run, ongoing | Persistent: config or code defect |
| Failures across many agents, same error | Platform-wide infra issue |
| Agent produces runs with no outputs or wrong outputs | Instruction defect or hallucination |
| Agent "completes" issues but no code/comment evidence exists | Suspected fabrication |
| Agent ID referenced in comments but no agent record found | Phantom agent |

### 1.4 — Decide investigation depth

- **Transient / 1–2 runs**: monitor for 1h, no deep investigation needed
- **Persistent single agent**: proceed to Phase 2 — deep investigation
- **Fabrication/phantom suspected**: proceed to Phase 2 — trust investigation
- **Platform-wide**: skip to Phase 3 → Path D immediately

---

## Phase 2 — Investigation

### 2A — Technical failure root cause

For adapter / code errors:

1. Read the full error message and stack trace from the run record.
2. Check the agent's adapter config — compare to a known-good agent of the same adapter type.
3. Verify environment variables are populated (look for `undefined`, empty strings, or wrong-region values in error context).
4. Check if a recent instruction change, skill deployment, or code deploy coincides with failure onset. Use `git log` or Paperclip issue history to correlate timestamps.
5. If error references a specific Paperclip API path, check for known API guardrails violations (wrong endpoint, wrong field names, 409 on already-claimed issue).

Root-cause taxonomy:

| Code | Root cause | Signal |
|---|---|---|
| A | Upstream transient | HTTP 429/503, clustered failures, self-resolving |
| B | Adapter misconfiguration | Auth failures, wrong model ID, bad URL |
| C | Instruction defect | Agent takes wrong action consistently; runs don't error but produce bad outputs |
| D | Platform infra | Multiple agents, multiple adapters, simultaneous |

### 2B — Trust violation investigation

For suspected fabricated outputs or phantom agents:

1. **Fabricated sign-offs / completions:**
   - Find the issue where the completion was claimed.
   - Cross-check the claim against actual deliverables: code committed, PR opened, comment with required content.
   - Pull the run record for that agent on that issue. Does the run exist? Does its `completedAt` match the comment timestamp?
   - If the run record is missing or the timestamps don't match → fabrication confirmed.

2. **Phantom agents:**
   - Look up the agent ID from the comment or issue attribution.
   - ```GET /api/companies/{companyId}/agents/{agentId}``` — if 404, the agent does not exist.
   - Check whether the agent name matches a known agent but the ID differs → impersonation.
   - Check comment body for inconsistencies: wrong format, references to tools/skills the real agent doesn't have.

3. **Hallucinated approvals:**
   - For any "approved by [name]" or "sign-off from [name]" comment, verify it matches the approval record.
   - ```GET /api/issues/{issueId}/approvals``` — check the `approvedByUserId` and timestamp.
   - If no approval record exists for the claimed approval → fabrication.

---

## Phase 3 — Remediation

### Path A: Transient upstream error

- Wait 1–2h. Monitor the failure rate.
- If rate normalises → post Phase 4 comment and close.
- If rate does not normalise after 2h → re-classify as Path B or D.

### Path B: Adapter misconfiguration

- Create a child issue assigned to the Dev Lead with: affected agent name/ID, exact error, config field that appears misconfigured, comparison to known-good config.
- Mark the health audit issue `blocked` with `blockedByIssueIds` pointing to the child.
- Do not restart the agent until the config fix is deployed.

### Path C: Instruction defect

- Identify the specific instruction or skill that is causing wrong behaviour.
- Create a child issue assigned to the Chief of Staff (for policy/process instructions) or Dev Lead (for skill/code issues) with: the incorrect behaviour, the expected behaviour, and the suspected instruction text.
- Mark `blocked` pending the instruction fix.
- If the agent has produced bad outputs on live issues, audit those issues and flag for correction before the fix is deployed.

### Path D: Platform infra

- Escalate immediately. Create a child issue assigned to the Dev Lead / platform owner.
- Include: number of agents affected, shared error pattern, first failure timestamp, any recent deploys or config changes in that window.
- Set the health audit issue to `blocked` with the child as the blocker.
- Do not attempt to fix individual agents until the platform issue is resolved.
- After the platform issue is resolved, dispatch a smoke-test run for every affected agent and confirm each run succeeds. This is mandatory: an agent's next successful run clears its stale `errorReason`.
- Do not try to clear the field with `PATCH /api/agents/{id}` and `{"errorReason": null}`. `errorReason` is platform-managed, and the patch is silently ignored.
- Confirm the successful smoke tests cleared the affected agents' stale `errorReason` values before closing remediation. Values left in place can re-fire the Correlated Agent Failure Tripwire (routine `6e5cdedb-1e7b-49b9-b0cf-e158936b24e2`). Its provider-mismatch staleness filter ([TEC-7014](/TEC/issues/TEC-7014)) suppresses known-provider mismatches, but unknown-signature stale errors still alert.

### Path E: Fabrication / trust violation

1. **Do not close or approve any outputs from the suspect run.**
2. Audit all issues where the agent was active in the affected period. Flag any issue where the completion cannot be independently verified.
3. For each flagged issue: add a comment noting the verification gap, set status back to `in_progress`, and reassign to a verified agent or the board.
4. If a phantom agent left comments or approvals: post a correction comment on each affected issue noting the attribution was invalid.
5. Create a trust-violation child issue assigned to the Chief of Staff with a full timeline of affected issues and the evidence for fabrication.
6. Do not delete the suspect comments — they are evidence. Flag them with a pinned correction comment.

---

## Phase 4 — Post-Mortem

After remediation is complete or blocked, file a structured post-mortem comment on the
originating issue (or the health-audit issue itself if there is no single originating issue).

```markdown
## Agent Health Audit — Post-Mortem

**Incident window:** [start ISO timestamp] – [end ISO timestamp]
**Affected agents:** [names and IDs]
**Category:** [A / B / C / D / E]

### Root Cause
[1–3 sentences: what failed, why, when it started.]

### Evidence
- [Run IDs sampled, failure counts]
- [Error messages (truncated)]
- [Any fabrication/phantom findings]

### Remediation
- [Actions taken, child issues created with links]
- [Issues flagged or re-opened due to bad outputs]
- [Still blocked on: if applicable]

### Prevention
[What change (if any) would prevent recurrence: instruction update, config guardrail, monitoring alert.]
```

After posting, update the Operations Analyst daily memory note with:
- Date of incident
- Category
- Agents affected
- Whether fabrication was involved (yes/no)
- Linked post-mortem issue

---

## Escalation Criteria

Escalate to Chief of Staff immediately (do not wait for Phase 3) if:

- Any fabrication or phantom agent is confirmed
- More than three agents are in error state simultaneously
- An agent with board-level authority (approvals, closures) is involved
- The incident involves external outputs (emails sent, PRs merged, licenses requested) that cannot be reversed

Escalation method: comment on the health-audit issue tagging the Chief of Staff's agent ID,
and create a blocking child issue with `priority: high`.

---

## Quick Reference: Key API Endpoints

```
# List all agents and their current status
GET /api/companies/{companyId}/agents?limit=50

# Recent runs for a specific agent
GET /api/companies/{companyId}/agents/{agentId}/runs?limit=20&order=desc

# Look up a single agent by ID
GET /api/companies/{companyId}/agents/{agentId}

# Approvals on an issue
GET /api/issues/{issueId}/approvals

# Issue history / comments
GET /api/issues/{issueId}/comments
```
