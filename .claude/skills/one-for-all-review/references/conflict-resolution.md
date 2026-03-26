# Three-Tier Conflict Resolution

How One For All resolves disagreements between 4 workflows.

## Overview

When Fractal, Temporal, Personality, and Democracy workflows disagree, apply 3-tier resolution strategy.

## Tier 1: Auto-Resolution (>70% Agreement)

**Criteria:** 3 or 4 workflows agree

**Action:** Accept automatically, no arbitration needed

**Confidence:** High (75-100%)

**Examples:**
- All 4 workflows flag SQL injection → 100% confidence, ACCEPT
- 3/4 workflows flag missing validation → 75% confidence, ACCEPT

## Tier 2: Weighted Voting (40-70% Agreement)

**Criteria:** 2 workflows agree, or disagreement requires domain expertise

**Action:** Apply category-specific weights to calculate final confidence

### Weight Matrix by Category

#### Security Issues
```
Temporal:    0.35  (historical CVE data is authoritative)
Democracy:   0.25  (team security awareness)
Fractal:     0.20  (structural analysis)
Personality: 0.20  (security paranoid perspective)
```

**Rationale:** Historical data (temporal) is strongest predictor of security risks

#### Architecture Issues
```
Fractal:     0.35  (hierarchical architectural analysis)
Personality: 0.35  (diverse perspectives on design)
Democracy:   0.20  (team architectural preferences)
Temporal:    0.10  (historical patterns less relevant)
```

**Rationale:** Structural analysis + expert perspectives dominate architecture

#### Performance Issues
```
Temporal:    0.35  (actual production performance data)
Fractal:     0.25  (method-level complexity analysis)
Personality: 0.25  (performance obsessive + others)
Democracy:   0.15  (citizen performance awareness)
```

**Rationale:** Measured historical performance beats theoretical analysis

#### Maintainability Issues
```
Personality: 0.35  (diverse developer perspectives)
Democracy:   0.35  (team consensus on readability)
Fractal:     0.20  (structural complexity)
Temporal:    0.10  (historical churn less predictive)
```

**Rationale:** Team preferences and readability matter most for maintenance

### Weighted Voting Algorithm

```typescript
function calculateWeightedConfidence(finding) {
  const category = finding.category; // security, architecture, performance, maintainability
  const weights = WEIGHT_MATRIX[category];

  let weightedScore = 0;
  if (fractal.flagged(finding)) weightedScore += weights.fractal;
  if (temporal.flagged(finding)) weightedScore += weights.temporal;
  if (personality.flagged(finding)) weightedScore += weights.personality;
  if (democracy.flagged(finding)) weightedScore += weights.democracy;

  return weightedScore; // 0.0 to 1.0
}

// Accept if weighted confidence >= 0.55 (55%)
if (calculateWeightedConfidence(finding) >= 0.55) {
  return "ACCEPT";
} else {
  return "ESCALATE_TO_META_REVIEWER";
}
```

## Tier 3: Meta-Reviewer Arbitration (<40% Confidence)

**Criteria:** Low agreement or high controversy

**Action:** Human-like arbitration using constitutional principles

**Agent:** `.claude/agents/meta-reviewer.md`

### Constitutional Principles

1. **Safety First**
   - Security issues override convenience
   - When in doubt, choose safer option
   - Example: Security warns but others don't → investigate thoroughly

2. **Data Beats Opinion**
   - Temporal historical data > personality preferences
   - Measured performance > theoretical complexity
   - Example: Temporal shows no bugs in 18 months → lower priority

3. **Structural Reality**
   - Fractal architectural findings > subjective taste
   - If code violates architectural pattern → address regardless of opinions
   - Example: Fractal detects layer violation → fix even if others say it works

4. **Democratic Override**
   - >90% democratic consensus is very strong signal
   - Team maintainability preferences matter
   - Example: 95% of citizens agree code is unreadable → refactor for team

5. **Context is King**
   - .NET/enterprise best practices inform decisions
   - SOLID principles are foundational
   - Consider team size, system criticality, timeline
   - Example: Startup with 3 devs ≠ Enterprise with 50 devs

### Meta-Reviewer Decision Template

```markdown
## Controversial Finding: [Issue]

**The Disagreement:**
- Fractal: [Position + evidence]
- Temporal: [Position + evidence]
- Personality: [Position + breakdown]
- Democracy: [Vote % + debates]

**Meta-Reviewer Verdict:** [ACCEPT / REJECT / CONDITIONAL]

**Decision:** [Clear 1-sentence statement]

**Rationale:**
[Apply constitutional principles]
- Which principle applies here?
- What does .NET best practice say?
- What is the actual risk vs cost?
- What would a senior architect decide?

**Conditions:** [If conditional acceptance]
- Revisit if [triggering condition]
- Document as technical debt

**Confidence:** [0-100%]
- <70%: Team should discuss before implementing
```

## Example Resolution

### Case: Repository Pattern

**Disagreement:**
- Fractal: APPROVE (architectural layer separation)
- Temporal: NEUTRAL (no historical data either way)
- Personality: SPLIT 6-6 (Enterprise/SOLID vs Lazy/Startup)
- Democracy: 48% approve, 52% reject (close vote)

**Weighted Confidence:**
```
Category: Architecture
Fractal: 0.35 × 1 = 0.35 (flagged)
Personality: 0.35 × 0.5 = 0.175 (split)
Democracy: 0.20 × 0.48 = 0.096 (48% voted yes)
Temporal: 0.10 × 0 = 0 (neutral)
Total: 0.621 (62%)
```

**Tier 2 Result:** Above 55% threshold → ACCEPT

**But Meta-Reviewer considers context:**

**Constitutional Principles Applied:**
- **Data Beats Opinion:** No temporal data supporting need
- **Context is King:** Single data source (SQL Server), no plans for alternatives
- **Structural Reality:** Would improve architecture BUT at cost of complexity

**Meta-Reviewer Verdict:** CONDITIONAL REJECTION

**Rationale:**
While Repository pattern is architecturally sound (hence fractal approval), YAGNI principle applies. Single data source doesn't justify abstraction layer. SOLID principles are guidelines, not laws - apply when beneficial.

**Condition:** Revisit when adding 2nd data source (cache, NoSQL, external API)

**Confidence:** 60% (team should discuss)

---

## Workflow Priority in Arbitration

When meta-reviewer must choose:

1. **Security issues:** Temporal > Others (historical CVEs matter most)
2. **Architecture:** Fractal > Others (structural analysis is authoritative)
3. **Team concerns:** Democracy > Others (maintainers' opinions matter)
4. **Performance:** Temporal > Others (measured data beats theory)
