# ADR-0002: Fractal Hierarchy Design

**Status:** Accepted

**Date:** 2026-03-23

**Deciders:** Architecture Team

---

## Context

The Fractal Code Review Swarm workflow aims to analyze code at multiple levels of granularity:
- **L0**: System architecture
- **L1**: Module/component design
- **L2**: Method implementation
- **L3**: Line-level details

**The Challenge:**
A true fractal would involve agents spawning sub-agents recursively (Architecture Agent → Component Agents → Method Agents → Line Agents). However, **Claude Code does not allow nested subagents** - a subagent cannot spawn another subagent.

**Alternatives Considered:**

### Alternative 1: Single Monolithic Agent
- One agent analyzes all levels sequentially
- **Pros:** Simple, no orchestration complexity
- **Cons:** Loses fractal nature, no specialization per level, context overwhelm

### Alternative 2: Parallel Agents Per Level
- Spawn 4 agents in parallel (Architecture, Component, Method, Line)
- **Pros:** Faster execution
- **Cons:** Line agent can't use architecture findings (no dependency), loses hierarchical context

### Alternative 3: Sequential Task Chaining with Dependencies
- Create 4 sequential tasks, each blocked by the previous
- Each level reads previous findings from files
- **Pros:** Simulates hierarchy, focuses analysis based on prior levels
- **Cons:** Slower than parallel (but necessary for correct dependencies)

---

## Decision

We will implement the Fractal Review using **Sequential Task Chaining** where each level completes before the next begins, with findings passed forward via JSON files.

**Implementation Pattern:**

```
Main Skill (SKILL.md)
  ↓
Task 1: Architecture Agent
  Output: findings-L0.json
  ↓ (blocks Task 2)
Task 2: Component Agent
  Input: findings-L0.json
  Output: findings-L1.json
  ↓ (blocks Task 3)
Task 3: Molecular Agent (Method-level)
  Input: findings-L1.json
  Output: findings-L2.json
  ↓ (blocks Task 4)
Task 4: Atomic Agent (Line-level)
  Input: findings-L2.json
  Output: findings-L3.json
  ↓
Consensus Aggregator (Main Skill)
  Input: All findings files
  Output: fractal-report.md
```

**Key Mechanisms:**

1. **Task Dependencies:**
   ```typescript
   TaskCreate({ id: "L0-arch", ... });
   TaskCreate({ id: "L1-comp", addBlockedBy: ["L0-arch"] });
   TaskCreate({ id: "L2-method", addBlockedBy: ["L1-comp"] });
   TaskCreate({ id: "L3-line", addBlockedBy: ["L2-method"] });
   ```

2. **File-Based Communication:**
   ```typescript
   // L0 writes:
   await writeJSON("findings-L0.json", { findings: [...], drill_down_targets: ["UserController.cs"] });

   // L1 reads:
   const priorFindings = await readJSON("findings-L0.json");
   const targets = priorFindings.drill_down_targets;
   ```

3. **Focused Drill-Down:**
   Each level identifies "hotspots" for the next level to analyze:
   - L0: Flags problematic modules
   - L1: Flags problematic classes
   - L2: Flags problematic methods
   - L3: Analyzes flagged lines only

4. **Consensus Aggregation:**
   Final stage builds "trace chains" showing how findings connect across levels:
   ```
   L0: "API layer directly accesses database"
     ├─ L1: "UserController tightly coupled to DbContext"
     │   ├─ L2: "GetUser() has SQL injection risk"
     │   │   └─ L3: "Line 45: string concatenation in SQL query"
   ```

---

## Consequences

### Positive

✅ **Simulates Fractal Hierarchy**
- Even though subagents don't nest, the sequential flow creates hierarchical analysis
- Each level builds on previous level's findings

✅ **Focused Analysis**
- Lower levels only analyze areas flagged by higher levels
- Prevents wasted effort analyzing unproblematic code
- Scales better than analyzing everything at every level

✅ **Traceability**
- Every finding has `trace_to_parent` linking to higher-level finding
- Clear lineage from architecture down to specific lines

✅ **Specialization**
- Each level can have specialized agents with appropriate focus
- Architecture agent thinks about system design, not variable naming
- Atomic agent focuses on security/syntax, not architectural patterns

✅ **Evidence Building**
- Findings gain confidence when all 4 levels agree
- SQL injection found at L0 (architecture), L1 (component), L2 (method), L3 (line) = CRITICAL

### Negative

⚠️ **Sequential Execution**
- Each level must wait for previous to complete
- Total time = sum of all levels (~15-30 minutes)
- Cannot parallelize like truly independent agents

⚠️ **File I/O Overhead**
- Findings passed via JSON files on disk
- Potential for file corruption or race conditions
- Must ensure atomic writes

⚠️ **Dependency Chain Fragility**
- If L1 fails, L2 and L3 cannot proceed
- Need error handling and graceful degradation

### Mitigation Strategies

**For Sequential Slowness:**
- Make each level's analysis efficient
- Cache intermediate results for resume capability
- Provide progress updates so users know what's happening

**For File I/O:**
- Use atomic writes (write to temp, then rename)
- Add file locking if needed
- Validate JSON schema on read

**For Dependency Fragility:**
- Each level should handle missing prior findings gracefully
- If L0 fails, L1 can still analyze all components (just not focused)
- Final report should indicate which levels completed

---

## Design Details

### Drill-Down Targeting

Each level specifies what the next level should focus on:

```json
{
  "level": "architecture",
  "findings": [
    {
      "id": "FRAC-L0-001",
      "issue": "API layer bypasses business layer",
      "drill_down_targets": ["Controllers/UserController.cs", "Controllers/OrderController.cs"]
    }
  ]
}
```

### Trace Hierarchy

Findings link to parent findings:

```json
{
  "level": "component",
  "findings": [
    {
      "id": "FRAC-L1-001",
      "trace_to_parent": "FRAC-L0-001",
      "file_path": "Controllers/UserController.cs",
      "drill_down_targets": ["GetUser", "CreateUser"]
    }
  ]
}
```

### Consensus Calculation

Final aggregator builds chains and calculates confidence:

```typescript
function calculateConsensus(findings: Finding[]): ConsensusResult {
  // Build trace chains
  const chains = buildTraceChains(findings);

  for (const chain of chains) {
    const levels = chain.length; // How many levels found this issue
    const confidence = levels / 4.0; // Normalize to 0-1

    chain.root.consensus = {
      levels_agreeing: levels,
      confidence: confidence,
      evidence_chain: chain.map(f => f.evidence)
    };
  }

  // Sort by consensus then severity
  return chains.sort((a, b) => {
    if (a.root.consensus.confidence !== b.root.consensus.confidence) {
      return b.root.consensus.confidence - a.root.consensus.confidence;
    }
    return severityScore(b.root.severity) - severityScore(a.root.severity);
  });
}
```

---

## Validation

**Success Criteria:**
- [ ] All 4 levels execute in sequence
- [ ] Each level reads previous level's findings
- [ ] Drill-down targeting reduces analysis scope
- [ ] Consensus aggregator builds complete trace chains
- [ ] High-confidence findings have evidence from all 4 levels

**Test Cases:**

1. **Single-file analysis:**
   - L0 identifies architectural violation
   - L1 focuses on that file's components
   - L2 analyzes flagged methods
   - L3 examines specific lines
   - All levels agree → high confidence

2. **Clean code:**
   - L0 finds no major issues
   - L1-L3 have minimal drill-down targets
   - Fast execution (no deep analysis needed)

3. **Level failure:**
   - L1 fails mid-execution
   - L2 should handle gracefully (analyze all methods, not focused)
   - Report indicates partial completion

---

## Related Decisions

- [ADR-0001: Skill-Based Architecture](0001-skill-based-architecture.md) - Foundation
- [ADR-0006: Conflict Resolution Algorithm](0006-conflict-resolution-algorithm.md) - Consensus aggregation

---

## References

- [Claude Code Task Tool Documentation](https://code.claude.com/docs/en/agents-and-tools/task-tool)
- [Agent Hierarchy Documentation](../architecture/AGENT_HIERARCHY.md)
- [Data Flow Documentation](../architecture/DATA_FLOW.md)

---

## Notes

The key insight is that **sequential chaining with focused drill-down** achieves the fractal goal (hierarchical analysis) while respecting Claude Code's constraint against nested subagents.

The trade-off (sequential slowness) is acceptable because:
1. Each level's focused analysis is faster than analyzing everything
2. Users invoking fractal review expect thorough analysis (time is acceptable)
3. Progress updates keep users informed during execution
