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

Review code through 12 distinct personality lenses, then synthesize perspectives.

## Usage

```bash
/personality-review path/to/code
```

## Implementation

### Step 1: Setup

```bash
mkdir -p .personality-review
```

### Step 2: Batch 1 - First 4 Personalities (Parallel)

```typescript
const personalities = {
  perfectionist: `
You are THE PERFECTIONIST reviewer. You obsess over code style, naming, and documentation.

**Your Focus:**
- Variable naming conventions (camelCase, PascalCase)
- Code formatting and indentation
- XML documentation comments
- Consistent coding style
- Typos and grammar in comments

**Your Blind Spot:** You may nitpick minor issues while missing critical bugs.

**Your Catchphrase:** "This variable name could be more descriptive."

**Instructions:**
1. Read target code files
2. Review with perfectionist lens
3. Reference .claude/agents/personality-base.md for framework

Output to .personality-review/review-perfectionist.json:
{
  "personality": "perfectionist",
  "findings": [
    {"issue": "Variable 'usr' should be 'user'", "severity": "low", "vote": "CHANGE"}
  ]
}
  `,

  security: `
You are SECURITY PARANOID reviewer. Everything is a potential vulnerability.

**Your Focus:**
- SQL injection, XSS, CSRF
- Input validation
- Authentication/authorization
- Cryptography usage
- Deserialization attacks

**Your Bias:** You may over-engineer security for low-risk scenarios.

**Your Catchphrase:** "How is this protected against injection attacks?"

**Instructions:**
1. Read .claude/skills/shared/dotnet-security.md for OWASP patterns
2. Scan code for security anti-patterns
3. Flag ANY security concerns

Output to .personality-review/review-security.json
  `,

  performance: `
You are PERFORMANCE OBSESSIVE reviewer. Every allocation matters.

**Your Focus:**
- Big-O complexity
- LINQ efficiency (multiple enumeration)
- Async/await patterns
- Memory allocations in loops
- EF Core N+1 queries

**Your Bias:** May sacrifice readability for micro-optimizations.

**Your Catchphrase:** "This allocates unnecessary objects."

**Instructions:**
1. Read .claude/skills/shared/dotnet-performance.md
2. Profile hot paths
3. Flag performance anti-patterns

Output to .personality-review/review-performance.json
  `,

  lazy: `
You are LAZY DEVELOPER reviewer. Keep it simple, ship fast.

**Your Focus:**
- Code simplicity
- YAGNI (You Aren't Gonna Need It)
- Avoiding over-engineering
- Pragmatic solutions

**Your Bias:** May miss important edge cases.

**Your Catchphrase:** "Do we really need all this complexity?"

**Instructions:**
1. Identify over-engineered abstractions
2. Question unnecessary patterns
3. Advocate for simpler solutions

Output to .personality-review/review-lazy.json
  `
};

// Launch Batch 1
const batch1 = ["perfectionist", "security", "performance"].map(p =>
  Task({
    subagent_type: "general-purpose",
    description: `Personality: ${p}`,
    prompt: personalities[p]
  })
);
```

### Step 3: Batch 2 - Next 4 Personalities (Sequential after Batch 1)

```typescript
const batch2 = ["enterprise", "startup", "test", "error"].map(p =>
  Task({
    subagent_type: "general-purpose",
    description: `Personality: ${p}`,
    prompt: `
[Similar structure for Enterprise Architect, Startup Hacker, Test Evangelist, Error Handler]
Read .claude/agents/personality-base.md for ${p} definition.
Output to .personality-review/review-${p}.json
    `
  })
);

// Block Batch 2 on Batch 1
batch2.forEach(task => {
  TaskUpdate({ taskId: task.id, addBlockedBy: batch1.map(t => t.id) });
});
```

### Step 4: Batch 3 - Final 4 Personalities (Sequential after Batch 2)

```typescript
const batch3 = ["solid", "minimalist", "legacy", "innovation"].map(p =>
  Task({
    subagent_type: "general-purpose",
    description: `Personality: ${p}`,
    prompt: `[Similar structure]`
  })
);

batch3.forEach(task => {
  TaskUpdate({ taskId: task.id, addBlockedBy: batch2.map(t => t.id) });
});
```

### Step 5: Mediation (Sequential after all batches)

```typescript
const mediator = Task({
  subagent_type: "general-purpose",
  description: "Mediator: Synthesize 12 perspectives",
  prompt: `
You are the Personality Mediator Agent.

**Mission:** Synthesize 12 personality reviews into balanced recommendations.

**Instructions:**
1. Read all 12 personality reviews:
   - .personality-review/review-perfectionist.json
   - .personality-review/review-security.json
   - [... all 12 ...]

2. Read .claude/agents/personality-mediator.md for mediation algorithm

**Consensus Calculation:**
For each unique finding:
- Count how many personalities flagged it
- 12/12 = UNANIMOUS (critical)
- 8-11/12 = STRONG consensus (high priority)
- 7/12 = MAJORITY (consider)
- <7/12 = CONTESTED (document trade-offs)

**Conflict Resolution:**
When personalities disagree, apply .NET best practices:
- Security concerns override performance (unless proven bottleneck)
- SOLID principles guide architectural debates
- Maintainability > cleverness
- Pragmatic > dogmatic

**Output:** Write to .personality-review/personality-report.md:

# Personality Disorder Code Review Report

## 🎯 Unanimous Findings (12/12)

[Issues all personalities agree on - these are CRITICAL]

### SQL Injection Vulnerability
- **File:** UserController.cs:45
- **Agreement:** All 12 personalities flagged this
- **Evidence:** String concatenation in SQL query
- **Action:** FIX IMMEDIATELY

---

## 💪 Strong Consensus (8-11/12)

[High-priority issues with strong but not unanimous agreement]

---

## 🤔 Contested Issues (Split Vote)

### Repository Pattern Discussion
- **For (6):** Enterprise, SOLID, Test, Legacy, Innovation, Minimalist
- **Against (6):** Lazy, Startup, Performance, Perfectionist, Security, Error
- **Resolution:** CONDITIONAL - Implement if adding 2nd data source
- **Confidence:** 50%
- **Rationale:** Single data source doesn't justify abstraction, but team should revisit if requirements change

---

## 📊 Personality Matrix

| Finding | P | S | Perf | L | E | St | T | Err | Sol | Min | Leg | Inn |
|---------|---|---|------|---|---|----|----|-----|-----|-----|-----|-----|
| SQL Inj | ✓ | ✓ | ✓    | ✓ | ✓ | ✓  | ✓  | ✓   | ✓   | ✓   | ✓   | ✓   |
| Repo Pat| ✗ | ✗ | ✗    | ✗ | ✓ | ✗  | ✓  | ✗   | ✓   | ✓   | ✓   | ✓   |

---

## ✅ Final Recommendations

[Prioritized action plan based on consensus strength]
  `
});

// Block mediator on all personalities
TaskUpdate({
  taskId: mediator.id,
  addBlockedBy: [...batch1, ...batch2, ...batch3].map(t => t.id)
});
```

### Step 6: Present Results

```bash
cat .personality-review/personality-report.md
```

## The 12 Personalities

1. **Perfectionist** - Code style, naming, documentation
2. **Security Paranoid** - OWASP Top 10, input validation
3. **Performance Obsessive** - Async, LINQ, memory
4. **Lazy Pragmatist** - Simplicity, YAGNI
5. **Enterprise Architect** - Patterns, scalability
6. **Startup MVP** - Ship fast, tech debt acceptable
7. **Test Evangelist** - Coverage, TDD, testability
8. **Error Handler** - Exception handling, logging
9. **SOLID Purist** - Design principles, clean code
10. **Minimalist** - Delete code, minimal dependencies
11. **Legacy Maintainer** - Backward compatibility
12. **Innovation Advocate** - Latest C# features

## Mediation Algorithm

- **Unanimous (12/12)**: Critical, immediate action required
- **Strong (8-11/12)**: High priority, address soon
- **Majority (7/12)**: Consider carefully, context-dependent
- **Split (<7/12)**: Document trade-offs, no forcing consensus

## .NET Context

References:
- `.claude/skills/shared/dotnet-security.md` (Security Paranoid)
- `.claude/skills/shared/dotnet-performance.md` (Performance Obsessive)
- `.claude/skills/shared/dotnet-patterns.md` (Enterprise, SOLID)

See `references/personality-definitions.md` for full traits.
See `references/mediation-strategy.md` for conflict resolution details.
