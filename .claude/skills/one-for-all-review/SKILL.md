---
name: one-for-all-review
description: |
  Ultimate mega-orchestration combining Fractal, Time-Travel, Personality, and Democracy
  reviews. Each workflow manages its own agent count and execution strategy.
  Results are synthesized through conflict resolution and unified recommendations.

  Use for: Critical pre-production releases, regulatory compliance, comprehensive audits.
  Triggers on: "one for all", "comprehensive", "all workflows", "mega review"

  WARNING: Long execution time. Agent count determined by individual workflows.
compatibility: Task, Grep, Read, Bash(git), Agent
metadata:
  estimated-time: 60-120 minutes
  dotnet-focus: true
---

# One For All: Ultimate Mega-Orchestration

Combine ALL 4 workflows for comprehensive 5-dimensional .NET analysis.

## Step 1: Prepare target

Determine what code to review from the arguments.
- If GitHub PR URL: use WebFetch to get the diff and PR metadata
- If local path: use Glob to find *.cs files

```bash
mkdir -p .one-for-all
```

## Step 2: Phase 1 — Launch 3 workflow agents in parallel

**IMPORTANT: The `Skill` tool is sequential (inline expansion) — it cannot run workflows in parallel. Use `Agent` with `run_in_background: true` instead.**

Launch all 3 as background agents in a SINGLE message (one tool call block):

```
Agent (run_in_background: true, description: "Fractal Review"):
  Read .claude/skills/fractal-review/SKILL.md, then execute it fully for <target>

Agent (run_in_background: true, description: "Time-Travel Review"):
  Read .claude/skills/time-travel-review/SKILL.md, then execute it fully for <target>

Agent (run_in_background: true, description: "Personality Review"):
  Read .claude/skills/personality-review/SKILL.md, then execute it fully for <target>
```

Each agent reads its own SKILL.md and executes the full workflow including spawning its own sub-agents. Do NOT override their agent counts or execution patterns.

Wait for all 3 to complete. They will produce:
- `.fractal-review/fractal-report.md`
- `.temporal-review/temporal-report.md`
- `.personality-review/personality-report.md`

## Step 3: Phase 2 — Launch Democracy Review agent

After Phase 1 completes, launch Democracy as a background agent with Phase 1 context included in the prompt:

```
Agent (run_in_background: true, description: "Democracy Review"):
  Read .claude/skills/democracy-review/SKILL.md, then execute it fully for <target>.
  Include Phase 1 report summaries so citizens can vote on combined findings.
  IMPORTANT: The skill requires exactly 100 citizen agents — follow its batching instructions exactly.
```

The democracy workflow manages its own citizen count (100 agents), batching (batches of 3), campaigns, debates, and court process.

It will produce: `.democracy-review/democracy-report.md`

## Step 4: Phase 3 — Meta-Analysis

Launch a single Meta-Reviewer agent to synthesize all 4 workflow reports.

Use the Agent tool:
- **description:** "Meta-Reviewer mega report"
- **prompt:**

> You are the Meta-Analysis Agent for One For All orchestration.
>
> Read .claude/agents/meta-reviewer.md
>
> Read all workflow reports:
> 1. .fractal-review/fractal-report.md
> 2. .temporal-review/temporal-report.md
> 3. .personality-review/personality-report.md
> 4. .democracy-review/democracy-report.md
>
> **Aggregate findings.** Cluster similar issues across workflows.
>
> Calculate Cross-Dimensional Confidence:
> - 4/4 workflows flagged = 100%
> - 3/4 = 75%, 2/4 = 50%, 1/4 = 25%
>
> **Apply three-tier conflict resolution** (see references/conflict-resolution.md):
> - Tier 1 (>70%): Auto-accept
> - Tier 2 (40-70%): Category-weighted voting
> - Tier 3 (<40%): Meta-reviewer arbitration using Constitutional Principles
>
> **Calculate priority:** (severity × 0.4) + (confidence × 0.3) + (urgency × 0.3)
>
> **Write mega report** to .one-for-all/mega-report.md using templates/mega-report-template.md

## Step 5: Present results

Output the mega report.

## References

- Meta-reviewer: .claude/agents/meta-reviewer.md
- Conflict resolution: references/conflict-resolution.md
- Report template: templates/mega-report-template.md
