# ADR-0003: Temporal Analysis Approach

**Status:** Accepted

**Date:** 2026-03-23

---

## Context

The Time-Traveling Reviewer workflow needs to analyze code across temporal dimensions:
- **Past**: Git history, deleted code, original intent
- **Present**: Current state, active patterns
- **Future**: Predicted bugs, maintenance burden

**Challenge**: How to structure analysis across three distinct time periods while providing actionable insights?

---

## Decision

Implement **6 specialized temporal agents** running in parallel, followed by sequential synthesis:

1. **Archaeologist**: Recover deleted code using git history
2. **Historian**: Analyze commit patterns and change frequency
3. **Present Observer**: Static analysis of current code
4. **Prophet**: Predict future bugs based on patterns
5. **Parallel Explorer**: Generate alternative implementations
6. **Temporal Synthesizer**: Correlate all temporal findings

**Execution Pattern:**

```
Agents 1-5: Run in parallel (independent analyses)
  ↓
Agent 6: Synthesizer (blocked_by: all parallel agents)
  → Produces temporal-report.md
```

**Rationale:**

- **Parallelism**: Past, present, future analyses are independent → can run simultaneously
- **Specialization**: Each temporal dimension requires different analysis techniques
- **Synthesis**: Final agent correlates findings across time
- **Actionable**: Combines historical data (what happened) with predictions (what will happen)

---

## Consequences

### Positive

✅ **Comprehensive Temporal Coverage**: Past bugs + current state + future risks
✅ **Parallel Efficiency**: 5 agents run simultaneously (within max 3 constraint via batching)
✅ **Pattern Recognition**: Historical bugs predict similar future issues
✅ **Alternative Exploration**: Shows "what if" scenarios based on different approaches

### Negative

⚠️ **Git Dependency**: Requires git repository with commit history
⚠️ **Prediction Accuracy**: Prophet agent predictions are probabilistic, not guaranteed
⚠️ **Complexity**: Correlating 6 different analysis types requires sophisticated synthesis

---

## Implementation Details

**Git Archaeology Commands:**
```bash
git log --follow --diff-filter=D -- "**/*.cs"  # Find deleted files
git show <commit>:<path>  # Recover deleted code
```

**Prophet Pattern Matching:**
- Null reference patterns from history → predict similar risks in current code
- High-change-frequency files → predict as maintenance hotspots

**Synthesis Algorithm:**
```typescript
correlate(historical, present, prophetic) {
  // Find patterns that appear in multiple dimensions
  if (historicalBug.pattern === presentCode.pattern) {
    confidence = 0.9;  // Past bug matches current code
  }
}
```

---

## Related Decisions

- [ADR-0001: Skill-Based Architecture](0001-skill-based-architecture.md)
- [ADR-0006: Conflict Resolution](0006-conflict-resolution-algorithm.md)

---

## Validation

- [ ] Archaeologist recovers deleted code successfully
- [ ] Prophet predictions have >70% accuracy (validated against future commits)
- [ ] Synthesis correlates findings meaningfully
