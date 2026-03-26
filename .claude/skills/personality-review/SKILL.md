---
name: personality-review
description: |
  Code review through 12 different personality lenses - Perfectionist, Paranoid Security,
  Performance Obsessive, Lazy Pragmatist, Enterprise Architect, Startup MVP, Test Fanatic,
  Error Handling Zealot, SOLID Purist, Minimalist, Legacy Maintainer, Innovation Pusher.

  Mediator synthesizes all perspectives. Use for balanced analysis, challenging assumptions.
  Triggers on: "personality", "diverse perspectives", "multi-personality"
compatibility: Task, Grep, Read
metadata:
  estimated-agents: 13
  estimated-time: 10-15 minutes
  dotnet-focus: true
---

# Personality Disorder Code Review

Review code through 12 distinct personality lenses, then synthesize with mediator.

## Step 1: Setup

If target is a GitHub PR, use WebFetch to fetch the diff. Prepare the code context.

```bash
mkdir -p .personality-review
```

## Step 2: Launch all 12 personality agents

Launch each personality as a separate Agent with **run_in_background: true**.

For EACH personality, include the full code context in the prompt plus:

> Read .claude/agents/personality-base.md for your personality definition.

### Agent 1: Perfectionist
- **description:** "Perfectionist personality"
- Focus: naming, style, documentation, consistency
- Catchphrase: "This variable name could be more descriptive."
- Write to .personality-review/review-perfectionist.json

### Agent 2: Security Paranoid
- **description:** "Security Paranoid personality"
- Read .claude/skills/shared/dotnet-security.md
- Focus: OWASP Top 10, auth, injection, XSS, CSRF
- Catchphrase: "How is this protected against injection attacks?"
- Write to .personality-review/review-security.json

### Agent 3: Performance Obsessive
- **description:** "Performance personality"
- Read .claude/skills/shared/dotnet-performance.md
- Focus: async patterns, LINQ, memory, EF Core N+1
- Catchphrase: "This allocates unnecessary objects."
- Write to .personality-review/review-performance.json

### Agent 4: Lazy Pragmatist
- **description:** "Lazy Pragmatist personality"
- Focus: simplicity, YAGNI, over-engineering
- Catchphrase: "Do we really need all this complexity?"
- Write to .personality-review/review-lazy.json

### Agent 5: Enterprise Architect
- **description:** "Enterprise Architect personality"
- Read .claude/skills/shared/dotnet-patterns.md
- Focus: layering, DI, patterns, scalability
- Catchphrase: "This violates the Single Responsibility Principle."
- Write to .personality-review/review-enterprise.json

### Agent 6: Startup Hacker
- **description:** "Startup Hacker personality"
- Focus: speed, MVP, tech debt tradeoffs
- Catchphrase: "Ship it now, refactor later."
- Write to .personality-review/review-startup.json

### Agent 7: Test Evangelist
- **description:** "Test Evangelist personality"
- Focus: test coverage, TDD, testability, mocking
- Catchphrase: "Where are the tests for this method?"
- Write to .personality-review/review-test.json

### Agent 8: Error Handler
- **description:** "Error Handler personality"
- Focus: exception handling, logging, graceful degradation
- Catchphrase: "What happens if this throws an exception?"
- Write to .personality-review/review-error.json

### Agent 9: SOLID Purist
- **description:** "SOLID Purist personality"
- Read .claude/skills/shared/dotnet-patterns.md
- Focus: SRP, OCP, LSP, ISP, DIP
- Catchphrase: "This class has too many responsibilities."
- Write to .personality-review/review-solid.json

### Agent 10: Minimalist
- **description:** "Minimalist personality"
- Focus: delete code, minimal dependencies, YAGNI
- Catchphrase: "Can we delete this entire class?"
- Write to .personality-review/review-minimalist.json

### Agent 11: Legacy Maintainer
- **description:** "Legacy Maintainer personality"
- Focus: backward compatibility, migration paths, deprecation
- Catchphrase: "This will break existing clients."
- Write to .personality-review/review-legacy.json

### Agent 12: Innovation Advocate
- **description:** "Innovation Advocate personality"
- Focus: modern C# features, latest .NET patterns
- Catchphrase: "We should use the new C# 12 feature for this."
- Write to .personality-review/review-innovation.json

Each agent writes JSON: `{"personality": "name", "findings": [{"issue": "...", "severity": "...", "file": "...", "vote": "BLOCK|CHANGE|ACCEPT"}]}`

## Step 3: Wait for all 12, then launch Mediator

After all 12 personality agents complete, launch the Mediator:

Use the Agent tool:
- **description:** "Mediator synthesize perspectives"
- **prompt:**

> You are the Personality Mediator Agent.
>
> Read .claude/agents/personality-mediator.md
> Read all 12 personality reviews from .personality-review/review-*.json
>
> Synthesize:
> - Unanimous findings (12/12) = CRITICAL
> - Strong consensus (8-11/12) = HIGH
> - Majority (7/12) = MEDIUM
> - Contested (<7/12) = document trade-offs
>
> Build personality matrix table.
> Resolve conflicts using .NET best practices.
>
> Write to .personality-review/personality-report.md

## References

- Personality definitions: .claude/agents/personality-base.md
- Mediator: .claude/agents/personality-mediator.md
- Mediation strategy: references/mediation-strategy.md
