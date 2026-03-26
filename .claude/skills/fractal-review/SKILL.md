---
name: fractal-review
description: |
  Hierarchical code review analyzing .NET code at multiple levels of granularity:
  L0 (System Architecture) → L1 (Module) → L2 (Component) → L3 (Method) → L4 (Line).

  Spawns 40-100 specialized agents drilling down from architectural patterns to
  micro-optimizations. Findings bubble up through consensus algorithm.

  Use when you need comprehensive multi-level analysis. Triggers on:
  "fractal review", "hierarchical analysis", "multi-level code review", "deep analysis"

  Best for: Critical system reviews, architectural validation, .NET security audits
compatibility: Task, Grep, Read, Bash(git)
metadata:
  estimated-agents: 40-100
  estimated-time: 15-30 minutes
  dotnet-focus: true
---

# Fractal Code Review Swarm

Execute hierarchical .NET code analysis across 4 levels with specialized agents.

## Step 1: Identify target

Determine what code to review from the arguments. If a GitHub PR URL is given, use WebFetch to get the diff. If a local path, use Glob to find *.cs files.

```bash
mkdir -p .fractal-review
```

## Step 2: Launch L0 — Architecture Agent

Use the Agent tool:
- **description:** "L0 Architecture Analysis"
- **run_in_background:** true
- **prompt:** Include the full code context (PR diff or file contents), then:

> You are the Fractal Architect Agent (L0 - System Architecture).
>
> Read your agent definition: .claude/agents/fractal-architect.md
> Read shared knowledge: .claude/skills/shared/dotnet-patterns.md
>
> Analyze:
> 1. Module boundaries and layered architecture
> 2. DI configuration and middleware pipeline
> 3. Authentication/authorization architecture
> 4. Database access patterns (EF Core)
> 5. Missing infrastructure
>
> Write findings to .fractal-review/findings-L0.json using schema from templates/findings-schema.json
> Include drill_down_targets for L1.

## Step 3: Launch L1 — Component Agent

Use the Agent tool:
- **description:** "L1 Component Analysis"
- **run_in_background:** true
- **prompt:**

> You are the Fractal Component Agent (L1 - Class/Component Design).
>
> Read .claude/agents/fractal-component.md
> Read .claude/skills/shared/dotnet-patterns.md
>
> Analyze each class/component:
> 1. SOLID compliance
> 2. Class responsibilities and cohesion
> 3. Coupling between components
> 4. Interface design
>
> Write findings to .fractal-review/findings-L1.json
> Include trace_to_parent linking to L0 findings.
> Include drill_down_targets for L2.

## Step 4: Launch L2 — Molecular Agent

Use the Agent tool:
- **description:** "L2 Method Analysis"
- **run_in_background:** true
- **prompt:**

> You are the Fractal Molecular Agent (L2 - Method Implementation).
>
> Read .claude/agents/fractal-molecular.md
> Read .claude/skills/shared/dotnet-performance.md
>
> Analyze methods:
> 1. Cyclomatic complexity
> 2. Async/await patterns
> 3. LINQ efficiency, EF Core N+1 queries
> 4. Error handling
>
> Write findings to .fractal-review/findings-L2.json

## Step 5: Launch L3 — Atomic Agent

Use the Agent tool:
- **description:** "L3 Line-Level Security"
- **run_in_background:** true
- **prompt:**

> You are the Fractal Atomic Agent (L3 - Line-Level Analysis).
>
> Read .claude/agents/fractal-atomic.md
> Read .claude/skills/shared/dotnet-security.md
>
> Analyze individual lines:
> 1. SQL injection, XSS, CSRF
> 2. Null reference risks
> 3. Disposal patterns
> 4. Secrets exposure
>
> Write findings to .fractal-review/findings-L3.json

## Step 6: Wait for all agents, then aggregate

After all 4 agents complete, read all findings files and build evidence chains:

- 4-level evidence (L0→L1→L2→L3) = 100% confidence — CRITICAL
- 3-level = 75% — HIGH
- 2-level = 50% — MEDIUM
- 1-level = 25% — LOW

Generate final report to .fractal-review/fractal-report.md with:
- Executive summary (top 5 critical)
- Findings by consensus level
- Evidence chains
- Prioritized recommendations

## References

- Agent definitions: .claude/agents/fractal-{architect,component,molecular,atomic}.md
- Knowledge base: .claude/skills/shared/dotnet-{security,performance,patterns,antipatterns}.md
- Schema: templates/findings-schema.json
- Algorithm: references/consensus-algorithm.md
- Level definitions: references/fractal-levels.md
