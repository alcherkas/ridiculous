# ADR-0006: Conflict Resolution Algorithm

**Status:** Accepted

**Date:** 2026-03-23

---

## Context

The "One For All" meta-orchestration combines results from 4 different workflows:
- Fractal Review (hierarchical analysis)
- Time-Travel Review (temporal analysis)
- Personality Review (12 perspectives)
- Democracy Review (100+ votes)

**Challenge**: These workflows will often disagree. How do we resolve conflicts and produce unified recommendations?

**Example Conflicts:**
- Fractal says "add abstraction", Minimalist personality says "keep it simple"
- Temporal shows "this pattern caused bugs before", Democracy votes "keep current approach"
- Security paranoid demands encryption, Performance obsessive says "too slow"

---

## Decision

Implement **Three-Tier Conflict Resolution**:

### Tier 1: Auto-Resolution (>70% Consensus)

If 3+ of 4 workflows agree, **auto-accept** with high confidence:

```typescript
if (agreementCount >= 3) {
  return {
    resolution: "auto-accepted",
    confidence: agreementCount / 4.0,  // 0.75-1.0
    action: "immediate"
  };
}
```

**Example**: SQL injection found by all 4 workflows → CRITICAL, fix immediately

### Tier 2: Weighted Voting (40-70% Consensus)

Apply **category-specific weights** to resolve:

```typescript
const weights = {
  security: {
    fractal: 0.2,      // Structure matters less
    temporal: 0.35,    // Historical CVEs very important
    personality: 0.25, // Expert opinions matter
    democracy: 0.2     // Consensus valuable
  },
  performance: {
    fractal: 0.3,      // Architecture impacts perf
    temporal: 0.25,    // Historical data important
    personality: 0.2,  // Subjective
    democracy: 0.25    // Team consensus
  },
  architecture: {
    fractal: 0.35,     // Hierarchical analysis critical
    temporal: 0.15,    // Past patterns less important
    personality: 0.35, // Very subjective
    democracy: 0.15    // Design by committee risky
  },
  maintainability: {
    fractal: 0.25,
    temporal: 0.2,
    personality: 0.25,
    democracy: 0.3     // Team preference matters most
  }
};

function resolveByWeighting(finding: Finding): Resolution {
  const category = finding.category;
  const w = weights[category];

  const score =
    (fractal_score * w.fractal) +
    (temporal_score * w.temporal) +
    (personality_score * w.personality) +
    (democracy_score * w.democracy);

  if (score > 0.7) return { decision: "accept", confidence: score };
  if (score < 0.4) return { decision: "reject", confidence: 1 - score };
  return { decision: "escalate", confidence: 0.5 }; // Send to Tier 3
}
```

### Tier 3: Meta-Reviewer Arbitration (<40% Consensus)

For hard conflicts, **Meta-Reviewer** applies principles:

1. **Safety First**: Security issues override convenience
2. **Data Beats Opinion**: Temporal historical data > personality preferences
3. **Structural Reality**: Fractal architectural findings trump subjective tastes
4. **Democratic Override**: >90% democratic consensus is very strong signal
5. **Context is King**: .NET/enterprise context informs all decisions

**Output Format**:
```markdown
## Controversial Finding: Repository Pattern Abstraction

**The Disagreement:**
- Fractal (FOR): Architectural consistency
- Temporal (AGAINST): Past abstractions added complexity
- Personality (SPLIT): 6 for, 6 against
- Democracy (AGAINST): 54% voted no

**Meta-Reviewer Verdict:** CONDITIONAL ACCEPTANCE
- Allow current simple implementation
- Require Architecture Decision Record (ADR) documenting decision
- Set trigger: If 3+ data sources emerge, revisit abstraction
- Confidence: 65% (team should discuss)
```

---

## Consequences

### Positive

✅ **Automatic Resolution**: 70%+ of conflicts resolve automatically (Tier 1)
✅ **Category-Specific Logic**: Security weighted differently than architecture
✅ **Transparency**: All resolutions documented with rationale
✅ **Human-Like Reasoning**: Meta-reviewer explains trade-offs

### Negative

⚠️ **Weight Tuning**: Category-specific weights require calibration
⚠️ **Subjectivity**: Meta-reviewer decisions can be debated
⚠️ **Complexity**: Three tiers add implementation complexity

---

## Example Resolutions

### Example 1: Clear Consensus (Tier 1)

**Finding**: SQL Injection in UserController.cs

**Evidence**:
- Fractal (L0-L3): Found at all levels
- Temporal: Similar CVE in 2024 commit history
- Personality: 12/12 personalities agree (unanimous)
- Democracy: 100/100 citizens vote to fix (100% consensus)

**Resolution**:
- Tier: 1 (Auto-Accept)
- Confidence: 100%
- Action: CRITICAL - Fix immediately

### Example 2: Weighted Resolution (Tier 2)

**Finding**: Add Input Validation Layer

**Evidence**:
- Fractal: Architectural layer missing (supports)
- Temporal: Past bugs from missing validation (supports strongly)
- Personality: 10/12 support, 2 neutral
- Democracy: 78% vote yes

**Category**: Security
**Weights**: {fractal: 0.2, temporal: 0.35, personality: 0.25, democracy: 0.2}

**Calculation**:
```
score = (0.8 * 0.2) + (0.95 * 0.35) + (0.83 * 0.25) + (0.78 * 0.2)
      = 0.16 + 0.3325 + 0.2075 + 0.156
      = 0.856 (85.6%)
```

**Resolution**:
- Tier: 2 (Weighted Voting)
- Decision: ACCEPT
- Confidence: 86%
- Action: HIGH priority

### Example 3: Meta-Reviewer (Tier 3)

**Finding**: Use Entity Framework vs Dapper

**Evidence**:
- Fractal: Inconsistency (mixing ORMs) - suggests EF everywhere
- Temporal: EF migrations were painful in past - suggests Dapper
- Personality: 6 for EF, 6 for Dapper (split)
- Democracy: 52% for consistency (EF), 48% for performance (Dapper)

**Category**: Architecture
**Weights**: {fractal: 0.35, temporal: 0.15, personality: 0.35, democracy: 0.15}

**Calculation**:
```
score = (0.7 * 0.35) + (0.3 * 0.15) + (0.5 * 0.35) + (0.52 * 0.15)
      = 0.245 + 0.045 + 0.175 + 0.078
      = 0.543 (54.3%)
```

**Too close to call (40-60 range) → Escalate to Tier 3**

**Meta-Reviewer Decision**:
```markdown
## Ruling: CONDITIONAL ACCEPTANCE

**Analysis:**
- Fractal concern (consistency) is valid
- Temporal data (past EF pain) is also valid
- Personalities legitimately split
- Democracy slight preference for consistency

**Decision**: Allow Dapper for performance-critical paths
- Require ADR documenting this architectural decision
- Create abstraction layer (IDataAccess) for future unification
- Set boundary: <5% of data access via Dapper, rest EF
- Review quarterly

**Rationale**:
Performance needs are real, but architectural consistency also matters.
Compromise allows both, with guardrails.

**Confidence**: 65% (team discussion recommended)
```

---

## Calibration Strategy

**Initial Weights** (as shown above) are educated guesses.

**Calibration Process**:
1. Run reviews on known codebases with established best practices
2. Compare resolutions to expert human reviews
3. Adjust weights to maximize agreement with experts
4. Iterate until >85% agreement

**Validation Metrics**:
- Tier 1 auto-resolution rate: Target >70%
- Tier 2 weighted resolution accuracy: Target >85%
- Tier 3 meta-reviewer decisions align with team: Target >80%

---

## Related Decisions

- [ADR-0001: Skill-Based Architecture](0001-skill-based-architecture.md)
- [ADR-0002: Fractal Hierarchy](0002-fractal-hierarchy-design.md)
- [ADR-0003: Temporal Analysis](0003-temporal-analysis-approach.md)
- [ADR-0004: Personality Mediation](0004-personality-mediation-strategy.md)
- [ADR-0005: Democratic Voting](0005-democratic-voting-mechanism.md)

---

## Validation

- [ ] Tier 1 resolves >70% of findings automatically
- [ ] Tier 2 weighted voting has >85% accuracy
- [ ] Tier 3 meta-reviewer decisions are transparent and reasonable
- [ ] Category-specific weights calibrated against expert reviews
- [ ] All resolutions documented with rationale
