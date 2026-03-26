---
name: democracy-review
description: |
  Democratic code review with 100+ citizen reviewers, voting, campaigns, debates,
  and supreme court appeals. Expertise-weighted voting with structured democratic process.

  Use for consensus building, controversial decisions, democratic validation.
  Triggers on: "democracy", "voting", "consensus", "crowdsourced review"
compatibility: Task, Grep, Read, Bash
metadata:
  estimated-agents: 120-150
  estimated-time: 30-60 minutes
  dotnet-focus: true
---

# Distributed Democracy Code Review

100 citizen reviewers vote on code changes through a full democratic process.

**IMPORTANT: You MUST launch exactly 100 citizen agents. Do not scale down. Do not consolidate citizens into fewer agents. Each citizen is a separate Agent invocation. This is non-negotiable — the democratic process requires 100 independent voices.**

## Step 1: Setup

If target is a GitHub PR, use WebFetch to fetch the diff. Prepare code context.

```bash
mkdir -p .democracy-review
```

## Step 2: Generate 100 citizen profiles

Generate exactly 100 citizen profiles with this distribution:
- 25 Junior (1-3 years, weight: 0.5)
- 40 Mid-Level (4-7 years, weight: 1.0)
- 25 Senior (8-15 years, weight: 1.5)
- 10 Principal (15+ years, weight: 2.0)

Assign each citizen a specialty from: security, performance, architecture, testing, domain, devops, ui, data, ai, infra.

Write profiles to .democracy-review/citizens.json.

## Step 3: Launch 100 citizen voting agents

Launch citizens in batches of 3 (max parallel constraint). That is 34 batches.

Each batch: launch 3 Agent calls with **run_in_background: true**.
Wait for batch to complete, then launch next batch.

**Do NOT consolidate multiple citizens into one agent. Each citizen = one Agent invocation.**

For each citizen agent:
- **description:** "Citizen {id} voting"
- **prompt:** Include full code context, then:

> You are Citizen Reviewer #{id}.
>
> Profile: {level}, {specialty}, {years} years, weight {weight}
>
> Read .claude/agents/democracy-citizen.md
> If specialty is security, also read .claude/skills/shared/dotnet-security.md
> If specialty is performance, also read .claude/skills/shared/dotnet-performance.md
>
> Review the code and vote on each finding:
> - APPROVE: Issue is valid
> - REJECT: Issue is not valid
> - ABSTAIN: Don't have expertise to judge
>
> Include confidence (0.0-1.0) and reasoning for each vote.
>
> Write to .democracy-review/vote-{id}.json

Format:
```json
{
  "citizen_id": 42,
  "expertise": {"level": "senior", "specialty": "security", "weight": 1.5},
  "votes": [
    {"finding_id": "SEC-001", "vote": "APPROVE", "confidence": 0.95, "reasoning": "..."}
  ]
}
```

## Step 4: Launch Moderator (after ALL 100 citizens vote)

Use the Agent tool:
- **description:** "Moderator aggregate votes"
- **prompt:**

> You are the Democracy Moderator Agent.
>
> Read .claude/agents/democracy-moderator.md
> Read all 100 vote files: .democracy-review/vote-*.json
>
> Aggregate with expertise weighting:
> - >70% consensus: AUTO_APPROVE
> - <30%: AUTO_REJECT
> - 30-70%: CONTROVERSIAL — flag for debate
>
> Write to .democracy-review/voting-results.json

## Step 5: Launch Campaign agents (for top 5 controversial)

For each controversial issue, launch TWO agents with **run_in_background: true**:
- **"Pro campaign: {finding_id}"** — build strongest case FOR
- **"Con campaign: {finding_id}"** — build strongest case AGAINST

Write to .democracy-review/campaign-{id}-{pro|con}.json

## Step 6: Launch Debate agents (for top 3 controversial)

For each top-3 issue, launch one agent:
- **description:** "Debate: {finding_id}"
- Read both campaign files, run 2 rounds (opening + rebuttal)
- Write transcript to .democracy-review/debate-{id}.md

## Step 7: Launch Supreme Court (for issues still <55% after debate)

Use the Agent tool:
- **description:** "Supreme Court ruling"
- **prompt:**

> You are the Supreme Court of Code Review (3-justice panel).
>
> Read .claude/agents/democracy-supreme-court.md
> Read debate transcripts and campaign arguments.
>
> Apply Constitutional Principles:
> 1. Security Amendment: Security issues must be fixed
> 2. Performance Clause: Optimizations need measurement
> 3. Maintainability Doctrine: Readability > cleverness
> 4. SOLID Charter: Applied contextually
> 5. Testability Right: Code must be testable
>
> Issue judicial opinions with majority/dissent.
> Write to .democracy-review/democracy-report.md

## Step 8: Present results

Output the democracy report.

## References

- Agent definitions: .claude/agents/democracy-{citizen,moderator,supreme-court}.md
- Voting algorithm: references/voting-system.md
