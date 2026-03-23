# ADR-0004: Personality Mediation Strategy

**Status:** Accepted

**Date:** 2026-03-23

---

## Context

The Personality Disorder Review involves 12 different reviewer personalities with conflicting viewpoints:
- Perfectionist wants documentation, Lazy Pragmatist wants minimal code
- Enterprise Architect wants abstractions, Minimalist wants simplicity
- Security Paranoid sees risks everywhere, Startup MVP wants to ship fast

**Challenge**: How to synthesize 12 potentially contradictory perspectives into actionable recommendations?

---

## Decision

Use a **Mediator Agent** that applies weighted consensus and conflict resolution strategies:

**Mediation Algorithm:**

1. **Extract Findings**: Collect all findings from 12 personalities
2. **Calculate Consensus**: Count how many personalities agree on each finding
3. **Classify Issues**:
   - **Unanimous (12/12)**: Immediate action required
   - **Strong Consensus (8-11/12)**: High priority
   - **Majority (7/12)**: Consider carefully
   - **Split (<7/12)**: Document as controversial, no forcing

4. **Resolve Conflicts**: When personalities disagree:
   - Apply .NET best practices as tiebreaker
   - Document both perspectives
   - Provide conditional recommendations ("If X, do Y; if Z, do W")

5. **Produce Balanced Output**:
   - Consensus findings (what most agree on)
   - Contested issues (legitimate trade-offs)
   - Dissenting opinions (valuable minority perspectives)

**Batched Execution** (due to max 3 parallel constraint):
```
Batch 1: [Perfectionist, Security, Performance, Lazy] → parallel
Batch 2: [Enterprise, Startup, Test, Error] → parallel (blocked_by: Batch 1)
Batch 3: [SOLID, Minimalist, Legacy, Innovation] → parallel (blocked_by: Batch 2)
Mediator: Synthesize all → personality-report.md (blocked_by: Batch 3)
```

---

## Consequences

### Positive

✅ **Balanced Perspective**: Avoids single-viewpoint bias
✅ **Highlights Trade-offs**: Contested issues show legitimate design decisions
✅ **Educational**: Developers learn multiple ways to think about code
✅ **Consensus Validation**: 12/12 agreement = high-confidence finding

### Negative

⚠️ **Mediation Complexity**: Resolving 12 opinions requires sophisticated logic
⚠️ **Potential Overload**: 12 personalities may produce too many findings
⚠️ **Execution Time**: 3 batches + mediation takes ~10-15 minutes

---

## Mediation Examples

**Unanimous Agreement:**
```markdown
### SQL Injection Vulnerability (12/12 personalities agree)
**Finding**: Line 45 uses string concatenation in SQL query
**Recommendation**: Use parameterized queries
**Consensus**: CRITICAL - Fix immediately
```

**Contested Issue:**
```markdown
### Repository Pattern Abstraction (Split 6-6)
**For**: Perfectionist, Enterprise, SOLID, Test, Academic, Legacy
  - Rationale: Better testability, follows DIP

**Against**: Lazy, Minimalist, Startup, Performance, Security, Innovation
  - Rationale: Over-engineering for simple CRUD, EF Core already abstracts

**Mediator Resolution**: Current simple implementation appropriate.
  Consider abstraction if 3+ data sources emerge.
```

---

## Related Decisions

- [ADR-0001: Skill-Based Architecture](0001-skill-based-architecture.md)
- [ADR-0006: Conflict Resolution](0006-conflict-resolution-algorithm.md)

---

## Validation

- [ ] All 12 personalities produce distinct perspectives
- [ ] Mediator successfully resolves >90% of conflicts
- [ ] Controversial issues documented with both sides
- [ ] Unanimous findings have >95% accuracy
