---
name: one-for-all
description: |
  Ultimate mega-orchestration combining Fractal, Time-Travel, Personality, and Democracy
  reviews. Spawns 250+ agents for comprehensive 5-dimensional analysis with conflict
  resolution and unified recommendations.

  Use for: Critical pre-production releases, regulatory compliance, comprehensive audits.
  Triggers on: "one for all", "comprehensive", "all workflows", "mega review"

  WARNING: 60-120 minute execution time, 250+ agents
compatibility: Task, Grep, Read, Bash(git), Skill
metadata:
  estimated-agents: 250-300
  estimated-time: 60-120 minutes
  dotnet-focus: true
---

# One For All: Ultimate Mega-Orchestration

Combine ALL 4 workflows for comprehensive 5-dimensional .NET analysis.

## Usage

```bash
/one-for-all path/to/repo

# WARNING: This launches 250+ agents and runs for 60-120 minutes
# Only use for critical releases, security audits, or regulatory compliance
```

## Implementation

### Phase 1: Foundation (Parallel Workflows)

Launch 3 workflows simultaneously using Skill tool:

```typescript
// Validate environment
if (!isGitRepository()) {
  throw new Error("one-for-all requires git repository for temporal analysis");
}

console.log("🚀 ONE FOR ALL: Launching comprehensive analysis...");
console.log("⏱️  Estimated time: 60-120 minutes");
console.log("🤖 Estimated agents: 250-300");
console.log("");

mkdir -p .one-for-all

// Phase 1: Launch 3 workflows in parallel
console.log("📊 PHASE 1: Foundation Analysis (Parallel)");

const fractalTask = Skill({
  skill: "fractal-review",
  args: targetPath
});

const temporalTask = Skill({
  skill: "time-travel-review",
  args: targetPath
});

const personalityTask = Skill({
  skill: "personality-review",
  args: targetPath
});

console.log("  ✓ Fractal Review (40-100 agents): Architecture → Line");
console.log("  ✓ Time-Travel Review (6 agents): Past → Present → Future");
console.log("  ✓ Personality Review (13 agents): 12 personalities + Mediator");
console.log("");
console.log("⏳ Waiting for Phase 1 completion...");

// Wait for all Phase 1 workflows
await TaskOutput({ task_id: fractalTask.id, block: true });
await TaskOutput({ task_id: temporalTask.id, block: true });
await TaskOutput({ task_id: personalityTask.id, block: true });

console.log("✅ Phase 1 complete");
console.log("");

// Aggregate Phase 1 results
const phase1Results = {
  fractal: parseResults(".fractal-review/fractal-report.md"),
  temporal: parseResults(".temporal-review/temporal-report.md"),
  personality: parseResults(".personality-review/personality-report.md")
};

// Write aggregated context for Phase 2
Write(".one-for-all/phase1-context.json", JSON.stringify(phase1Results));
```

### Phase 2: Democratic Synthesis (Sequential)

Launch democracy review WITH Phase 1 context:

```typescript
console.log("🗳️  PHASE 2: Democratic Synthesis (Sequential)");
console.log("  → Citizens will vote on Phase 1 findings");
console.log("  → 100+ citizen agents + campaigns + debates + supreme court");
console.log("");

const democracyTask = Task({
  subagent_type: "general-purpose",
  description: "Democracy workflow with context",
  prompt: `
You are orchestrating the Democracy Review workflow.

**Context Available:**
You have access to Phase 1 results:
- Fractal findings: ${phase1Results.fractal.criticalIssues.length} critical issues
- Temporal findings: ${phase1Results.temporal.predictions.length} predictions
- Personality findings: ${phase1Results.personality.unanimous.length} unanimous

**Instructions:**
1. Execute the full democracy workflow from .claude/skills/democracy-review/SKILL.md
2. Citizens should vote on the COMBINED findings from all 3 Phase 1 workflows
3. Use Phase 1 evidence in campaign and debate phases
4. Supreme Court should reference cross-workflow agreement in rulings

**Enhanced Voting:**
For each finding, citizens see:
- Fractal evidence (hierarchical confirmation)
- Temporal evidence (historical patterns)
- Personality consensus (12 perspectives)

This multi-dimensional evidence increases confidence in democratic decisions.

**Output:** Full democracy report to .democracy-review/democracy-report.md
  `
});

// Block democracy on Phase 1 completion
TaskUpdate({
  taskId: democracyTask.id,
  addBlockedBy: [fractalTask.id, temporalTask.id, personalityTask.id]
});

await TaskOutput({ task_id: democracyTask.id, block: true });

console.log("✅ Phase 2 complete");
console.log("");
```

### Phase 3: Meta-Analysis & Synthesis (Sequential)

```typescript
console.log("🧠 PHASE 3: Meta-Analysis & Conflict Resolution");
console.log("");

const metaAnalysis = Task({
  subagent_type: "general-purpose",
  description: "Meta-analysis and synthesis",
  prompt: `
You are the Meta-Analysis Agent for One For All orchestration.

**Mission:** Synthesize all 4 workflow results into unified recommendations.

**Inputs Available:**
1. .fractal-review/fractal-report.md
2. .temporal-review/temporal-report.md
3. .personality-review/personality-report.md
4. .democracy-review/democracy-report.md

**Instructions:**

## Step 1: Aggregate Findings

Extract all findings from 4 workflows and cluster similar issues:

- Use semantic similarity (same file + similar description = same issue)
- Use location proximity (same file + nearby lines = related issue)
- Use category matching (both flagged as SQL injection = same concern)

For each cluster, calculate **Cross-Dimensional Confidence**:

confidence = (
  (fractal_flagged ? 0.25 : 0) +
  (temporal_flagged ? 0.25 : 0) +
  (personality_flagged ? 0.25 : 0) +
  (democracy_flagged ? 0.25 : 0)
) * 100

Examples:
- All 4 workflows flag SQL injection → 100% confidence
- Only fractal + temporal flag issue → 50% confidence
- Only personality flags issue → 25% confidence

Write aggregated findings to .one-for-all/unified-findings.json

## Step 2: Conflict Resolution

When workflows DISAGREE, apply three-tier resolution:

**Tier 1: Auto-Resolution (>70% confidence)**
- Accept findings with 3+ workflow agreement
- High confidence, no arbitration needed

**Tier 2: Category-Weighted Voting (40-70% confidence)**

Apply category-specific weights:

Security issues:
  - Temporal: 0.35 (historical CVE data is authoritative)
  - Democracy: 0.25
  - Fractal: 0.2
  - Personality: 0.2

Architecture issues:
  - Fractal: 0.35 (hierarchical analysis is strongest)
  - Personality: 0.35 (diverse perspectives matter)
  - Democracy: 0.2
  - Temporal: 0.1

Performance issues:
  - Temporal: 0.35 (historical data shows real impact)
  - Fractal: 0.25
  - Personality: 0.25
  - Democracy: 0.15

Maintainability issues:
  - Personality: 0.35 (diverse dev perspectives)
  - Democracy: 0.35 (team consensus matters)
  - Fractal: 0.2
  - Temporal: 0.1

Recalculate confidence with category weights.
Accept if weighted_confidence > 0.55

**Tier 3: Meta-Reviewer Arbitration (<40% confidence)**

For hard conflicts, invoke Meta-Reviewer agent:

Read .claude/agents/meta-reviewer.md

Meta-Reviewer applies Constitutional Principles:
1. **Safety First**: Security issues override convenience
2. **Data Beats Opinion**: Historical data > subjective preferences
3. **Structural Reality**: Fractal architectural findings > taste
4. **Democratic Override**: >90% democratic consensus is very strong
5. **Context is King**: .NET/enterprise context informs all decisions

Output arbitration decisions with clear rationale.

Write to .one-for-all/resolved-findings.json

## Step 3: Priority Calculation

For each final finding, calculate priority score:

priority = (severity * 0.4) + (confidence * 0.3) + (urgency * 0.3)

Where:
- severity: critical=100, high=75, medium=50, low=25
- confidence: 0-100 from cross-dimensional agreement
- urgency: from temporal predictions + democratic intensity

Sort findings by priority descending.

## Step 4: Generate Mega Report

Write to .one-for-all/mega-report.md:

# 🎯 ONE FOR ALL: Comprehensive Code Review Report

**Repository:** [name]
**Analysis Date:** [date]
**Duration:** [minutes]
**Agents Deployed:** [count]
**Total Findings:** [count]

---

## 📊 Executive Dashboard

### 🔴 CRITICAL (Immediate Action Required)

[Top 5 findings with 90%+ confidence and critical severity]

1. **SQL Injection in UserController.cs:45**
   - **Cross-Dimensional Evidence:**
     - ✅ Fractal: Flagged at all 4 levels (L0→L1→L2→L3)
     - ✅ Temporal: Same pattern caused CVE in 2024-03
     - ✅ Personality: All 12 personalities agree (unanimous)
     - ✅ Democracy: 98% vote to fix immediately
   - **Confidence:** 100%
   - **Priority:** 100
   - **Evidence Chain:**
     - L0 (Architecture): No input validation layer
     - L1 (Component): UserController directly builds queries
     - L2 (Method): CreateUser() uses string concatenation
     - L3 (Line): \`var query = "SELECT * FROM Users WHERE Id = " + userId;\`
     - Historical: Identical bug in OrderController (2024-03, CVE-2024-1234)
     - Prediction: 95% probability of exploitation within 30 days
   - **Recommendation:** Use parameterized queries or EF Core LINQ

---

## 🎭 Dimensional Summary

### Fractal Analysis (40-100 agents)
- Architecture findings: [count]
- Component findings: [count]
- Method findings: [count]
- Line findings: [count]
- **Highest consensus:** [finding with 4-level agreement]

### Temporal Analysis (6 agents)
- Historical bugs: [count]
- Current issues: [count]
- Future predictions: [count]
- **Most concerning trend:** [recurring pattern]

### Personality Analysis (13 agents)
- Unanimous findings: [count]
- Strong consensus: [count]
- Contested issues: [count]
- **Biggest disagreement:** [split finding]

### Democratic Analysis (100+ citizens)
- Auto-approved: [count]
- Auto-rejected: [count]
- Debated issues: [count]
- Supreme Court rulings: [count]
- **Most controversial:** [close vote]

---

## 🎯 Prioritized Action Plan

### Phase 1: Critical Security Fixes (Week 1)
[All findings with priority > 90]

### Phase 2: High-Impact Issues (Week 2-3)
[Findings with priority 70-90]

### Phase 3: Architecture Improvements (Month 2)
[Long-term improvements]

### Phase 4: Technical Debt (Month 3+)
[Nice-to-have improvements]

---

## ⚖️ Conflict Resolution Log

[List findings where workflows disagreed, show resolution]

### Contested Finding: Repository Pattern

**The Disagreement:**
- Fractal: APPROVE (violates architecture layer separation)
- Temporal: NEUTRAL (no historical evidence either way)
- Personality: SPLIT (6 for, 6 against)
- Democracy: 48% approve, 52% reject (close vote)

**Meta-Reviewer Verdict:** CONDITIONAL ACCEPTANCE

**Rationale:**
While the Repository pattern is generally sound architecture (SOLID principles),
this application has a single data source (SQL Server via EF Core) with no planned
alternatives. The Pragmatic Override principle applies here - adding abstraction
increases cognitive load without current benefit.

**Condition:** Revisit if team adds second data source (cache, NoSQL, API) within
6 months. If requirements change, this recommendation should be reevaluated.

**Confidence:** 60%

---

## 📈 Metrics & Statistics

### Cross-Dimensional Insights

| Category | Fractal | Temporal | Personality | Democracy | Avg Confidence |
|----------|---------|----------|-------------|-----------|----------------|
| Security | 15      | 12       | 15          | 14        | 93%            |
| Performance | 23   | 18       | 20          | 15        | 72%            |
| Architecture | 8   | 3        | 10          | 6         | 65%            |
| Maintainability | 12 | 5      | 18          | 14        | 68%            |

### Agreement Analysis
- Perfect agreement (4/4 workflows): 23 findings
- Strong agreement (3/4 workflows): 45 findings
- Split decision (2/4 workflows): 31 findings
- Outlier findings (1/4 workflows): 18 findings

### Workflow Performance
- Fractal: 45 minutes, 67 agents
- Temporal: 18 minutes, 6 agents
- Personality: 22 minutes, 13 agents
- Democracy: 95 minutes, 127 agents
- **Total:** 180 minutes, 213 agents

---

## ✅ Validation

This report synthesizes:
- ✅ Hierarchical structural analysis (Fractal)
- ✅ Historical and predictive temporal data (Time-Travel)
- ✅ Diverse expert perspectives (Personality)
- ✅ Democratic validation and consensus (Democracy)

**Confidence in recommendations:** [average]%

---

*Generated by One For All v1.0 - The most ridiculously over-engineered code review system ever created.*

---

End of mega report generation.
  `
});

// Block meta-analysis on democracy completion
TaskUpdate({
  taskId: metaAnalysis.id,
  addBlockedBy: [democracyTask.id]
});

await TaskOutput({ task_id: metaAnalysis.id, block: true });
```

### Phase 4: Present Results

```bash
echo "✅ ONE FOR ALL COMPLETE"
echo ""
echo "📄 Final Report: .one-for-all/mega-report.md"
echo ""
cat .one-for-all/mega-report.md
```

## Priority Formula

```typescript
priority = (severity_score * 0.4) + (confidence * 0.3) + (urgency * 0.3)

// severity_score
critical = 100
high = 75
medium = 50
low = 25

// confidence: 0-100 from cross-workflow agreement
confidence = (workflow_count / 4) * 100

// urgency: from temporal + democratic analysis
urgency = (
  temporal_risk_score * 0.6 +  // Future prediction confidence
  democratic_intensity * 0.4    // How strongly citizens feel
)
```

## When to Use One For All

✅ **Appropriate for:**
- Critical pre-production releases
- Security audits before deployment
- Regulatory compliance reviews (medical, financial, government)
- Legacy modernization decisions
- Merger/acquisition code due diligence

❌ **Not appropriate for:**
- Routine code reviews (use individual workflows)
- Small bug fixes
- Prototypes and experiments
- Time-sensitive hotfixes

## .NET-Specific Integration

All 4 workflows reference shared utilities:
- **Security:** `.claude/skills/shared/dotnet-security.md` (OWASP Top 10)
- **Performance:** `.claude/skills/shared/dotnet-performance.md` (Async, LINQ, EF Core)
- **Patterns:** `.claude/skills/shared/dotnet-patterns.md` (SOLID, DI)
- **Anti-patterns:** `.claude/skills/shared/dotnet-antipatterns.md`

See `references/orchestration-strategy.md` for coordination details.
See `references/aggregation-algorithm.md` for clustering logic.
See `references/conflict-resolution.md` for three-tier resolution strategy.
