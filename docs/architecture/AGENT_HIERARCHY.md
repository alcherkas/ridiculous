# Agent Hierarchy

This document describes how skills orchestrate subagents, the role of each agent type, and the execution patterns used to work within Claude Code's constraints.

---

## Table of Contents

- [Orchestration Patterns](#orchestration-patterns)
- [Fractal Review Agents](#fractal-review-agents)
- [Temporal Review Agents](#temporal-review-agents)
- [Personality Review Agents](#personality-review-agents)
- [Democracy Review Agents](#democracy-review-agents)
- [Meta-Orchestration Agents](#meta-orchestration-agents)
- [Constraint Solutions](#constraint-solutions)

---

## Orchestration Patterns

### Pattern 1: Sequential Hierarchy (Fractal)

Each level completes before the next begins, with results passed forward:

```
Main Skill (SKILL.md)
  │
  ├── TaskCreate: Level 0 (Architecture Agent)
  │   └── Output: findings-L0.json
  │
  ├── TaskCreate: Level 1 (Component Agent) [blocked_by: L0]
  │   ├── Input: findings-L0.json
  │   └── Output: findings-L1.json
  │
  ├── TaskCreate: Level 2 (Molecular Agent) [blocked_by: L1]
  │   ├── Input: findings-L1.json
  │   └── Output: findings-L2.json
  │
  └── TaskCreate: Level 3 (Atomic Agent) [blocked_by: L2]
      ├── Input: findings-L2.json
      └── Output: findings-L3.json

Consensus Aggregator (Main Skill)
  ├── Input: findings-L0.json, findings-L1.json, findings-L2.json, findings-L3.json
  └── Output: fractal-report.md
```

**Advantage:** Simulates fractal depth while respecting no-nesting constraint

### Pattern 2: Parallel + Synthesis (Temporal)

Multiple agents run in parallel, results synthesized sequentially:

```
Main Skill
  │
  ├── TaskCreate (Parallel):
  │   ├── Archaeologist → archaeological-findings.json
  │   ├── Historian → historical-findings.json
  │   └── Prophet → prophetic-findings.json
  │
  └── TaskCreate: Synthesizer [blocked_by: all parallel tasks]
      ├── Input: all findings files
      └── Output: temporal-report.md
```

**Advantage:** Maximum parallelism for independent analyses

### Pattern 3: Batched Parallel (Personality)

Large agent counts split into batches of 3 (max parallel constraint):

```
Main Skill
  │
  ├── Batch 1 (Parallel):
  │   ├── Perfectionist → review-1.json
  │   ├── Security → review-2.json
  │   └── Performance → review-3.json
  │
  ├── Batch 2 (Parallel, blocked_by: Batch 1):
  │   ├── Lazy → review-4.json
  │   ├── Enterprise → review-5.json
  │   └── Startup → review-6.json
  │
  ├── Batch 3 (Parallel, blocked_by: Batch 2):
  │   ├── Test → review-7.json
  │   ├── SOLID → review-8.json
  │   └── Minimalist → review-9.json
  │
  ├── Batch 4 (Parallel, blocked_by: Batch 3):
  │   ├── Legacy → review-10.json
  │   ├── Innovation → review-11.json
  │   └── Academic → review-12.json
  │
  └── Mediator [blocked_by: Batch 4]
      ├── Input: review-1.json ... review-12.json
      └── Output: personality-report.md
```

**Advantage:** Handles large agent counts efficiently

### Pattern 4: Multi-Phase (Democracy)

Complex workflows with multiple phases:

```
Main Skill
  │
  ├── Phase 1: Citizen Generation (Single Task)
  │   └── Output: citizens.json (100 profiles)
  │
  ├── Phase 2: Initial Voting (33 batches of 3)
  │   ├── Batch 1: [Citizen 0-2] → votes-batch-1.json
  │   ├── Batch 2: [Citizen 3-5] → votes-batch-2.json
  │   └── ...
  │   └── Batch 33: [Citizen 99] → votes-batch-33.json
  │
  ├── Phase 3: Vote Aggregation
  │   ├── Input: All vote batches
  │   └── Output: controversial-issues.json
  │
  ├── Phase 4: Campaigns (For top 5 issues)
  │   ├── Pro Campaign Issue 1 → campaign-pro-1.json
  │   ├── Con Campaign Issue 1 → campaign-con-1.json
  │   └── ...
  │
  ├── Phase 5: Debates (Top 3 issues)
  │   └── Moderator → debate-transcripts.json
  │
  ├── Phase 6: Referendum (33 batches again)
  │   └── ...
  │
  └── Phase 7: Supreme Court (If needed)
      └── Output: democracy-report.md
```

**Advantage:** Orchestrates complex multi-stage processes

---

## Fractal Review Agents

### Level 0: Architecture Agent

**File:** `.claude/agents/fractal-architect.md`

**Role:** System-level analysis

**Focus Areas:**
- Module boundaries and dependencies
- Layered architecture (API, Business, Data)
- Cross-cutting concerns (logging, caching, security)
- Technology stack choices
- Authentication/authorization architecture

**Input:** Codebase file paths

**Output:**
```json
{
  "level": "architecture",
  "scope": "entire_system",
  "findings": [
    {
      "severity": "high",
      "category": "architecture",
      "issue": "API layer directly accesses database, bypassing business layer",
      "evidence": "Controllers/*.cs reference DbContext directly",
      "recommendation": "Introduce repository pattern or mediator",
      "drill_down_targets": ["Controllers/UserController.cs"]
    }
  ]
}
```

### Level 1: Component Agent

**File:** `.claude/agents/fractal-component.md`

**Role:** Class and interface design

**Focus Areas:**
- SOLID principles adherence
- Class responsibilities
- Interface contracts
- Component coupling
- Dependency injection patterns

**Input:** findings-L0.json + drill_down_targets

**Output:** Similar JSON with component-level findings

### Level 2: Molecular Agent (Method-Level)

**File:** `.claude/agents/fractal-molecular.md`

**Role:** Function implementation analysis

**Focus Areas:**
- Method complexity
- Algorithm efficiency
- Error handling
- Async/await patterns
- Parameter validation

**Input:** findings-L1.json + flagged components

**Output:** Method-level findings with line references

### Level 3: Atomic Agent (Line-Level)

**File:** `.claude/agents/fractal-atomic.md`

**Role:** Line-by-line micro-analysis

**Focus Areas:**
- Variable naming
- Null safety
- Type conversions
- Resource disposal
- Security vulnerabilities (SQL injection, XSS)

**Input:** findings-L2.json + critical methods

**Output:** Line-specific findings

---

## Temporal Review Agents

### Archaeologist Agent

**File:** `.claude/agents/temporal-archaeologist.md`

**Role:** Recover and analyze deleted code

**Commands:**
```bash
git log --diff-filter=D -- "**/*.cs"
git show <commit>:<path>
```

**Output:** Deleted features, removal rationale, patterns

### Historian Agent

**File:** `.claude/agents/temporal-historian.md`

**Role:** Analyze commit patterns and evolution

**Commands:**
```bash
git log --since="2 years ago" --format="%H|%an|%ae|%ad|%s"
git blame -w -C -C -C <file>
```

**Output:** Change hotspots, contributor patterns, evolution trends

### Prophet Agent

**File:** `.claude/agents/temporal-prophet.md`

**Role:** Predict future bugs based on patterns

**Analysis:**
- Pattern matching against known bug signatures
- Complexity metrics correlation with defect density
- Change frequency as risk indicator

**Output:** Bug predictions with confidence scores

### Temporal Synthesizer

**File:** `.claude/agents/temporal-synthesizer.md`

**Role:** Correlate past, present, future insights

**Input:** All temporal agent outputs

**Output:** 4D timeline analysis with recommendations

---

## Personality Review Agents

### Base Personality Template

**File:** `.claude/agents/personality-base.md`

**Structure:**
```yaml
---
name: personality-{type}
personality: {Name}
bias: {Core belief}
---

You are the {Name} reviewer. Your core belief: {bias}.

Review code through your lens:
1. What matters most to you
2. What you prioritize
3. What you criticize
4. What you praise

Output format: {standardized JSON}
```

### The 12 Personalities

1. **Perfectionist Pedant** - Obsesses over style, documentation, naming
2. **Paranoid Security** - Trusts nothing, sees vulnerabilities everywhere
3. **Performance Obsessive** - Micro-optimizes, measures allocations
4. **Lazy Pragmatist** - Simplest solution, YAGNI principle
5. **Enterprise Architect** - Abstract patterns, future-proofing
6. **Startup MVP** - Ship fast, iterate later
7. **Test Fanatic** - 100% coverage, TDD zealot
8. **Error Handling Zealot** - Never trust happy path
9. **SOLID Purist** - Enforces principles religiously
10. **Minimalist** - Delete code, reduce dependencies
11. **Legacy Maintainer** - Backwards compatibility, deprecation warnings
12. **Innovation Pusher** - Latest C# features, modern patterns

### Mediator Agent

**File:** `.claude/agents/personality-mediator.md`

**Role:** Synthesize all personality perspectives

**Algorithm:**
```
1. Extract all findings from 12 personalities
2. Calculate consensus (how many agree on each finding)
3. Identify conflicts (contradictory recommendations)
4. Resolve using .NET best practices
5. Produce balanced recommendations
```

**Output:** Unified review with all perspectives documented

---

## Democracy Review Agents

### Citizen Agent Template

**File:** `.claude/agents/democracy-citizen.md`

**Role:** Individual reviewer with specific expertise

**Attributes:**
- Expertise level: junior|mid|senior|architect
- Specialties: [security, performance, testing, etc.]
- Bias: conservative|moderate|progressive

**Generation:** 100 unique citizens with diverse profiles

### Debate Moderator

**File:** `.claude/agents/democracy-moderator.md`

**Role:** Orchestrate structured debates

**Protocol:**
1. Present controversial issue
2. Pro campaign opening statement
3. Con campaign opening statement
4. Fact-checking phase
5. Pro rebuttal
6. Con rebuttal
7. Summary and vote call

### Supreme Court Agent

**File:** `.claude/agents/democracy-supreme-court.md`

**Role:** Adjudicate disputed decisions

**Input:** Close votes (<60% consensus)

**Process:**
1. Review evidence from both sides
2. Apply constitutional principles (SOLID, security, performance)
3. Issue ruling with rationale
4. Optional dissenting opinion

---

## Meta-Orchestration Agents

### Aggregator Agent

**File:** `.claude/agents/meta-aggregator.md`

**Role:** Merge results from all workflows

**Process:**
```
1. Cluster similar findings (semantic + location similarity)
2. Calculate unified confidence scores
3. Deduplicate redundant findings
4. Rank by priority
```

**Output:** unified-findings.json

### Conflict Resolver Agent

**File:** `.claude/agents/meta-conflict-resolver.md`

**Role:** Resolve workflow disagreements

**Three-Tier Strategy:**
- Tier 1: Auto-accept if >70% consensus
- Tier 2: Weighted voting by category
- Tier 3: Meta-reviewer arbitration

**Output:** resolved-findings.json with resolution rationale

### Meta-Reviewer Agent

**File:** `.claude/agents/meta-reviewer.md`

**Role:** Human-like reasoning for hard conflicts

**Principles:**
1. Safety first (security overrides convenience)
2. Data beats opinion (temporal data > preferences)
3. Structural reality (fractal architecture findings important)
4. Democratic override (>90% consensus wins)
5. Context is king (.NET/enterprise context informs decisions)

---

## Constraint Solutions

### Problem 1: No Nested Subagents

**Constraint:** Subagents cannot spawn other subagents

**Solution:** Sequential task chaining
```
// Instead of: Agent A spawns Agent B which spawns Agent C
// Do: TaskCreate for A, B, C with dependencies

TaskCreate({ id: "task-A", ... })
TaskCreate({ id: "task-B", addBlockedBy: ["task-A"] })
TaskCreate({ id: "task-C", addBlockedBy: ["task-B"] })
```

### Problem 2: Max 3 Parallel Agents

**Constraint:** Claude Code limits parallel execution to 3 agents

**Solution:** Batched execution
```
// For 12 personalities:
Batch 1: TaskCreate [1, 2, 3]
Batch 2: TaskCreate [4, 5, 6], blocked_by: Batch 1
Batch 3: TaskCreate [7, 8, 9], blocked_by: Batch 2
Batch 4: TaskCreate [10, 11, 12], blocked_by: Batch 3
```

### Problem 3: Result Passing Between Agents

**Constraint:** No shared memory between agents

**Solution:** File-based communication
```
// Agent A writes:
await writeJSON("findings-L0.json", results)

// Agent B reads (in next task):
const priorFindings = await readJSON("findings-L0.json")
```

### Problem 4: Context Window Exhaustion

**Constraint:** Loading all content exhausts context

**Solution:** Progressive disclosure
```
// Metadata (always loaded): ~50 tokens
name: fractal-review
description: Hierarchical code review...

// SKILL.md body (loaded on invoke): ~500-5000 tokens
## Orchestration Logic
[Main workflow steps]

// References (loaded on demand): ~2000+ tokens
See references/fractal-levels.md for details
```

---

## Execution Examples

### Example 1: Fractal Review of Single File

```
User: /fractal-review src/UserService.cs

Orchestrator:
  1. Creates Task: Architecture Agent
     - Analyzes UserService.cs in context of system
     - Identifies: "Service directly queries database"
     - Outputs: findings-L0.json

  2. Creates Task: Component Agent (blocked_by: Task 1)
     - Reads findings-L0.json
     - Analyzes UserService class design
     - Identifies: "Violates single responsibility"
     - Outputs: findings-L1.json

  3. Creates Task: Molecular Agent (blocked_by: Task 2)
     - Reads findings-L1.json
     - Analyzes GetUser() method
     - Identifies: "Missing null check, SQL injection"
     - Outputs: findings-L2.json

  4. Creates Task: Atomic Agent (blocked_by: Task 3)
     - Reads findings-L2.json
     - Analyzes line 45: var query = "SELECT * FROM Users WHERE Id = " + userId
     - Identifies: "SQL injection vulnerability"
     - Outputs: findings-L3.json

  5. Aggregator (Main Skill):
     - Reads all findings
     - Builds consensus (all levels agree on SQL injection)
     - Generates fractal-report.md
```

### Example 2: Democracy Review Batching

```
User: /democracy-review src/

Orchestrator:
  Phase 1: Generate 100 Citizens
    Task: Citizen Generator → citizens.json

  Phase 2: Initial Voting (33 batches)
    Batch 1:  Tasks [Citizen 0, 1, 2] (parallel)
    Batch 2:  Tasks [Citizen 3, 4, 5] (parallel, blocked_by: Batch 1)
    ...
    Batch 33: Task [Citizen 99] (blocked_by: Batch 32)

  Phase 3: Aggregate Votes
    Task: Vote Aggregator (blocked_by: all batches) → controversial-issues.json

  [Continue with campaigns, debates, etc.]
```

---

## Performance Characteristics

| Pattern | Parallel Efficiency | Total Tasks | Typical Duration |
|---------|---------------------|-------------|------------------|
| Sequential (Fractal) | 0% (fully serial) | 4-6 | 15-30 min |
| Parallel + Synthesis (Temporal) | 60-70% | 6-8 | 10-20 min |
| Batched (Personality) | 40-50% (4 batches) | 13 | 10-15 min |
| Multi-Phase (Democracy) | 50-60% | 150-200 | 30-60 min |
| Hybrid (One For All) | 55-65% | 200-300 | 60-120 min |

---

## Related Documentation

- **[Overview](OVERVIEW.md)** - System architecture
- **[Data Flow](DATA_FLOW.md)** - How results move between agents
- **[Progressive Disclosure](PROGRESSIVE_DISCLOSURE.md)** - Context management
- **[ADR-0002: Fractal Hierarchy](../adr/0002-fractal-hierarchy-design.md)** - Rationale for sequential levels

---

**Next:** Explore [Data Flow](DATA_FLOW.md) to understand result aggregation patterns.
