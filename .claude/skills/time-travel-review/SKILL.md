---
name: time-travel-review
description: |
  Analyze .NET code across time dimensions - historical patterns from git history,
  future predictions using evolution simulation, archaeology of deleted code,
  and 4D temporal synthesis.

  Use for legacy codebases, technical debt analysis, bug prediction.
  Triggers on: "time travel", "historical analysis", "predict bugs", "evolution"

  Best for: Legacy modernization, understanding technical debt patterns
compatibility: Task, Bash(git), Grep, Read
metadata:
  estimated-agents: 6-12
  estimated-time: 10-20 minutes
  dotnet-focus: true
---

# Time-Traveling Code Review

Execute multi-dimensional temporal analysis: past (git), present (static), future (prediction).

## Step 1: Validate and setup

If target is a GitHub PR, use WebFetch to fetch the diff. If local repo, verify git is available.

```bash
mkdir -p .temporal-review
```

## Step 2: Launch Archaeologist Agent

Use the Agent tool:
- **description:** "Archaeologist deleted code"
- **run_in_background:** true
- **prompt:** Include full code context, then:

> You are the Temporal Archaeologist Agent.
>
> Read .claude/agents/temporal-archaeologist.md
>
> Mission: Excavate deleted code and assess risk.
> - What security logic was deleted without replacement?
> - What validation was removed?
> - Were error handling patterns lost?
> - Did route/config registration move correctly?
>
> If git available, run: git log --diff-filter=D --summary
> Otherwise analyze the diff for deleted files/methods.
>
> Write to .temporal-review/archaeological-findings.json

## Step 3: Launch Historian Agent

Use the Agent tool:
- **description:** "Historian commit patterns"
- **run_in_background:** true
- **prompt:**

> You are the Temporal Historian Agent.
>
> Read .claude/agents/temporal-historian.md
>
> Mission: Analyze change patterns and identify risks.
> - Hot spots (frequently changed files)
> - Bug-prone areas
> - Author expertise distribution
> - Code churn velocity
>
> If git available, run: git log --format="%H|%an|%ad|%s" --date=short
> Otherwise analyze the PR context for migration patterns.
>
> Write to .temporal-review/historical-findings.json

## Step 4: Launch Present Observer Agent

Use the Agent tool:
- **description:** "Present Observer analysis"
- **run_in_background:** true
- **prompt:**

> You are the Present Observer Agent.
>
> Read .claude/skills/shared/dotnet-security.md
> Read .claude/skills/shared/dotnet-performance.md
>
> Mission: Analyze current code state.
> - Anti-patterns in the new code
> - Security vulnerabilities
> - Performance concerns
> - Architectural issues
>
> Write to .temporal-review/present-findings.json

## Step 5: Launch Prophet Agent (after Archaeologist + Historian)

Use the Agent tool:
- **description:** "Prophet bug predictions"
- **run_in_background:** true
- **prompt:**

> You are the Temporal Prophet Agent.
>
> Read .claude/agents/temporal-prophet.md
> Read .claude/skills/shared/dotnet-security.md
>
> Mission: Predict future bugs based on patterns.
> For each prediction include:
> - Bug type, confidence (0.0-1.0), time to incident
> - Evidence from the code
> - Recommendation
>
> Write to .temporal-review/prophetic-findings.json

## Step 6: Launch Synthesizer Agent (after all others complete)

Use the Agent tool:
- **description:** "Synthesizer correlate findings"
- **prompt:**

> You are the Temporal Synthesizer Agent.
>
> Read .claude/agents/temporal-synthesizer.md
> Read all temporal findings:
> - .temporal-review/archaeological-findings.json
> - .temporal-review/historical-findings.json
> - .temporal-review/present-findings.json
> - .temporal-review/prophetic-findings.json
>
> Correlate past → present → future. Build timeline.
>
> Write final report to .temporal-review/temporal-report.md

## Step 7: Present results

Output the temporal report.

## References

- Agent definitions: .claude/agents/temporal-{archaeologist,historian,prophet,synthesizer}.md
- Git techniques: references/git-archaeology.md
- Prediction models: references/prediction-models.md
