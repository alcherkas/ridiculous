---
name: time-travel-review
description: |
  Analyze .NET code across time dimensions - historical patterns from git history,
  future predictions using evolution simulation, archaeology of deleted code,
  and 4D temporal synthesis.

  Use for legacy codebases, technical debt analysis, bug prediction.
  Triggers on: "time travel", "historical analysis", "predict bugs", "evolution"

  Best for: Legacy modernization, understanding technical debt patterns
compatibility: Task, Bash(git), Grep, Read
metadata:
  estimated-agents: 6-12
  estimated-time: 10-20 minutes
  dotnet-focus: true
---

# Time-Traveling Code Review

Execute multi-dimensional temporal analysis: past (git), present (static), future (prediction).

## Usage

```bash
/time-travel-review path/to/repo
```

## Implementation

### Step 1: Validate Git Repository

```bash
if ! git rev-parse --git-dir > /dev/null 2>&1; then
  echo "ERROR: Not a git repository. Time-travel requires git history."
  exit 1
fi

mkdir -p .temporal-review
```

### Step 2: Phase 1 - Parallel Temporal Agents

Launch 3 agents in parallel (Batch 1):

```typescript
// BATCH 1: Archaeologist, Historian, Present Observer
const archaeologist = Task({
  subagent_type: "general-purpose",
  description: "Archaeologist: Recover deleted code",
  prompt: `
You are the Temporal Archaeologist Agent.

**Mission:** Excavate deleted code from git history.

**Commands to run:**
1. git log --diff-filter=D --summary --format="%H|%an|%ad|%s" --date=short
2. For significant deletions, use: git show COMMIT_HASH:path/to/deleted/file

**Reference:** Read .claude/agents/temporal-archaeologist.md

**Analysis:**
- Identify deleted validation logic, security checks, error handling
- Determine if deletion was justified or risky
- Check if current code reintroduces patterns from deleted code

**Output:** Write to .temporal-review/archaeological-findings.json:
{
  "agent": "archaeologist",
  "deleted_files": [...],
  "risky_deletions": [
    {
      "file": "UserValidator.cs",
      "deleted_in": "abc123",
      "deleted_date": "2024-06-15",
      "reason": "Refactoring",
      "current_risk": "Input validation removed, may reintroduce XSS",
      "recommendation": "Restore validation or add to current code"
    }
  ]
}
  `
});

const historian = Task({
  subagent_type: "general-purpose",
  description: "Historian: Analyze commit patterns",
  prompt: `
You are the Temporal Historian Agent.

**Mission:** Identify hot spots and bug-prone areas from commit history.

**Commands:**
1. git log --format="%H|%an|%ad|%s" --date=short --since="1 year ago"
2. git log --numstat --format="%H|%s"
3. git shortlog -sn

**Reference:** Read .claude/agents/temporal-historian.md

**Metrics to calculate:**
- Hot spots: Files with >10 commits in 6 months
- Bug density: Files with high "fix" commit frequency
- Churn rate: Total lines changed over time
- Author diversity: >3 authors = knowledge fragmentation

**Output:** Write to .temporal-review/historical-findings.json
  `
});

const presentObserver = Task({
  subagent_type: "general-purpose",
  description: "Present Observer: Current state analysis",
  prompt: `
You are the Present Observer Agent.

**Mission:** Analyze current code state without temporal context.

**Instructions:**
1. Use Glob to find all *.cs files
2. Use Read to examine key files
3. Focus on .NET patterns: async/await, LINQ, EF Core queries
4. Reference .claude/skills/shared/dotnet-security.md
5. Reference .claude/skills/shared/dotnet-performance.md

**Output:** Write to .temporal-review/present-findings.json with:
- Current anti-patterns
- Security vulnerabilities
- Performance concerns
- Architectural issues
  `
});
```

Wait for Batch 1, then launch Batch 2 (Prophet, Synthesizer preparation):

```typescript
// BATCH 2: Prophet (needs historical context for predictions)
const prophet = Task({
  subagent_type: "general-purpose",
  description: "Prophet: Predict future bugs",
  prompt: `
You are the Temporal Prophet Agent.

**Mission:** Predict future bugs based on historical patterns.

**Instructions:**
1. Read .temporal-review/historical-findings.json
2. Read .temporal-review/present-findings.json
3. Read .claude/agents/temporal-prophet.md

**Pattern matching:**
- If historical bugs show "NullReferenceException in UserService"
- And current code has similar patterns (FirstOrDefault without null check)
- Then predict high probability of same bug

**Output:** Write to .temporal-review/prophetic-findings.json:
{
  "agent": "prophet",
  "predictions": [
    {
      "file": "OrderService.cs",
      "line": 67,
      "bug_type": "NullReferenceException",
      "confidence": 0.87,
      "evidence": "Same pattern caused bugs in commits abc, def, ghi",
      "recommendation": "Add null check before accessing properties"
    }
  ]
}
  `
});

// Block prophet on historical data
TaskUpdate({ taskId: prophet.id, addBlockedBy: [archaeologist.id, historian.id, presentObserver.id] });
```

### Step 3: Phase 2 - Temporal Synthesis

```typescript
const synthesizer = Task({
  subagent_type: "general-purpose",
  description: "Synthesizer: Correlate temporal findings",
  prompt: `
You are the Temporal Synthesizer Agent.

**Mission:** Correlate past, present, and future findings into coherent timeline.

**Instructions:**
1. Read all temporal findings:
   - .temporal-review/archaeological-findings.json
   - .temporal-review/historical-findings.json
   - .temporal-review/present-findings.json
   - .temporal-review/prophetic-findings.json

2. Read .claude/agents/temporal-synthesizer.md for synthesis algorithm

**Correlations to find:**
- **Past → Present:** Did historical bugs get fixed or just moved?
- **Present → Future:** Are current patterns similar to past bug patterns?
- **Cross-temporal cycles:** Bugs that recur every N months
- **Evolution tracking:** How has code quality changed over time?

**Output:** Write to .temporal-review/temporal-report.md:

# Temporal Code Review Report

## Executive Timeline

**Repository:** [repo name]
**Analysis Date:** [date]
**Git History Depth:** [N commits, M months]

---

## 🔴 Critical Temporal Patterns

### Recurring Bug Pattern: Null Reference Exceptions
- **First occurrence:** 2024-01-15 (UserService.cs)
- **Subsequent occurrences:** 2024-06-20, 2024-11-03
- **Current risk:** FOUND in OrderService.cs:67 (85% confidence)
- **Pattern:** FirstOrDefault() calls without null checks
- **Recommendation:** Implement nullable reference types across project

---

## 🕐 Timeline Visualization

[Create ASCII timeline showing key events]

---

## 📊 Temporal Metrics

- **Hot Spots:** [List files with high churn]
- **Stable Modules:** [Files with no bugs in 12+ months]
- **Knowledge Fragmentation:** [Files with >3 authors]
- **Deleted Code Risks:** [Critical deletions]

---

## 🔮 Predictions (Next 6 Months)

[List high-confidence predictions with evidence]

---

## ✅ Recommended Actions

1. [Prioritized list based on temporal evidence]
  `
});

// Block synthesizer on all temporal agents
TaskUpdate({
  taskId: synthesizer.id,
  addBlockedBy: [archaeologist.id, historian.id, presentObserver.id, prophet.id]
});
```

### Step 4: Present Results

```bash
cat .temporal-review/temporal-report.md
```

## .NET-Specific Temporal Patterns

Analyze evolution of:
- **Framework migrations:** .NET Framework → Core → 6 → 8+
- **Async adoption:** Sync → async/await conversion patterns
- **Security patches:** Response time to CVE announcements
- **Performance regressions:** Degradation over time
- **Dependency updates:** NuGet package evolution

References:
- `.claude/skills/shared/dotnet-security.md`
- `.claude/skills/shared/dotnet-performance.md`

See `references/git-archaeology.md` for git techniques.
See `references/prediction-models.md` for bug prediction algorithms.
