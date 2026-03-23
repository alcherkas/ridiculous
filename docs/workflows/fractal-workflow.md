# Fractal Code Review Workflow

**Type:** Hierarchical multi-level analysis
**Estimated Agents:** 40-100
**Estimated Duration:** 15-30 minutes
**Best For:** Architectural validation, comprehensive security audits, critical system reviews

---

## Overview

The Fractal Code Review Swarm analyzes code at **four levels of granularity**, drilling down from system architecture to individual lines. Each level focuses on progressively finer details, with findings from higher levels guiding lower-level analysis.

**Fractal Hierarchy:**
```
L0: System Architecture → Module boundaries, technology stack, architectural patterns
  ↓
L1: Component Design → Classes, interfaces, component coupling
  ↓
L2: Method Implementation → Functions, algorithms, error handling
  ↓
L3: Line-Level Details → Syntax, variable naming, micro-optimizations
```

---

## Level Definitions

### L0: Architecture Analysis

**Agent:** `fractal-architect`
**Scope:** Entire system
**Focus:**
- Module boundaries and dependencies
- Layered architecture (API → Business → Data)
- Cross-cutting concerns (logging, caching, security)
- Authentication/authorization architecture
- Technology stack choices (EF Core vs Dapper, etc.)

**Output:**
```json
{
  "level": "architecture",
  "findings": [
    {
      "severity": "high",
      "issue": "API layer directly accesses DbContext, bypassing business layer",
      "drill_down_targets": ["Controllers/UserController.cs"]
    }
  ]
}
```

### L1: Component Analysis

**Agent:** `fractal-component`
**Scope:** Classes and interfaces flagged by L0
**Focus:**
- SOLID principles adherence
- Class responsibilities (Single Responsibility Principle)
- Interface design and contracts
- Component coupling and cohesion
- Dependency injection patterns

**Output:**
```json
{
  "level": "component",
  "findings": [
    {
      "trace_to_parent": "FRAC-L0-001",
      "file_path": "Controllers/UserController.cs",
      "issue": "Controller has 8 responsibilities (SRP violation)",
      "drill_down_targets": ["GetUser", "CreateUser", "DeleteUser"]
    }
  ]
}
```

### L2: Method Analysis (Molecular)

**Agent:** `fractal-molecular`
**Scope:** Methods flagged by L1
**Focus:**
- Method complexity (cyclomatic complexity)
- Algorithm efficiency
- Async/await patterns
- Error handling
- Parameter validation
- Return value handling

**Output:**
```json
{
  "level": "method",
  "findings": [
    {
      "trace_to_parent": "FRAC-L1-001",
      "scope": "UserController.GetUser",
      "line_number": 45,
      "issue": "SQL injection vulnerability",
      "drill_down_targets": ["line 45"]
    }
  ]
}
```

### L3: Line Analysis (Atomic)

**Agent:** `fractal-atomic`
**Scope:** Critical lines flagged by L2
**Focus:**
- Variable naming conventions
- Null safety
- Type conversions
- Resource disposal (IDisposable)
- Security vulnerabilities (SQL injection, XSS)
- Performance micro-optimizations

**Output:**
```json
{
  "level": "line",
  "findings": [
    {
      "trace_to_parent": "FRAC-L2-001",
      "line_number": 45,
      "evidence": "var query = \"SELECT * FROM Users WHERE Id = \" + userId",
      "issue": "String concatenation in SQL query enables injection",
      "recommendation": "Use parameterized query: context.Users.FirstOrDefault(u => u.Id == userId)"
    }
  ]
}
```

---

## Execution Flow

### Sequential Task Chain

```
Main Skill (fractal-review/SKILL.md)
  │
  ├─ Task 1: Architecture Agent
  │    Input: Target file paths
  │    Output: findings-L0.json
  │    Duration: ~5 minutes
  │
  ├─ Task 2: Component Agent (blocked_by: Task 1)
  │    Input: findings-L0.json + drill_down_targets
  │    Output: findings-L1.json
  │    Duration: ~4 minutes
  │
  ├─ Task 3: Molecular Agent (blocked_by: Task 2)
  │    Input: findings-L1.json + drill_down_targets
  │    Output: findings-L2.json
  │    Duration: ~3 minutes
  │
  └─ Task 4: Atomic Agent (blocked_by: Task 3)
       Input: findings-L2.json + drill_down_targets
       Output: findings-L3.json
       Duration: ~2 minutes

Consensus Aggregator (Main Skill)
  Input: findings-L0.json, findings-L1.json, findings-L2.json, findings-L3.json
  Output: fractal-report.md
  Duration: ~1 minute
```

**Total Duration:** ~15 minutes for focused analysis, ~30 minutes for comprehensive

---

## Consensus Algorithm

### Building Trace Chains

Findings at each level link to parent findings, creating evidence chains:

```
FRAC-L0-001: "API layer bypasses business layer"
  │
  ├─ FRAC-L1-001: "UserController tightly coupled to DbContext"
  │   │
  │   ├─ FRAC-L2-001: "GetUser() has SQL injection risk"
  │   │   │
  │   │   └─ FRAC-L3-001: "Line 45: string concatenation in SQL"
```

### Confidence Calculation

```typescript
function calculateConsensus(chain: Finding[]): number {
  const levels = chain.length; // How many levels found this issue
  const confidence = levels / 4.0; // Normalize to 0-1

  return confidence; // 0.25, 0.5, 0.75, or 1.0
}
```

**Interpretation:**
- **1.0 (All 4 levels)**: CRITICAL - All levels agree
- **0.75 (3 levels)**: HIGH - Strong consensus
- **0.5 (2 levels)**: MEDIUM - Moderate agreement
- **0.25 (1 level)**: LOW - Single level only

---

## .NET-Specific Analysis

### L0: Architecture-Level .NET Patterns

- **Layered Architecture**: API → Business → Data separation
- **Dependency Injection**: Service registration (Transient, Scoped, Singleton)
- **Middleware Pipeline**: Authentication, authorization, exception handling order
- **Configuration**: appsettings.json structure, IOptions pattern
- **Data Access**: EF Core vs Dapper vs ADO.NET choices

### L1: Component-Level .NET Patterns

- **Controllers**: Thin controllers, action method design
- **Services**: Business logic organization, service interfaces
- **Repositories**: Repository pattern implementation (if used)
- **DTOs**: Data Transfer Objects, AutoMapper usage
- **Validators**: FluentValidation or DataAnnotations

### L2: Method-Level .NET Patterns

- **Async/Await**: Proper async method signatures, ConfigureAwait
- **LINQ**: Deferred execution, multiple enumeration risks
- **Entity Framework**: N+1 queries, AsNoTracking for read-only
- **Exception Handling**: Specific vs broad catches
- **Logging**: ILogger usage, structured logging

### L3: Line-Level .NET Patterns

- **Null Safety**: Nullable reference types (C# 8+)
- **String Operations**: StringBuilder vs concatenation
- **Collections**: List<T> initialization, capacity hints
- **Using Statements**: Resource disposal
- **Security**: Input validation, output encoding

---

## Report Format

**Output:** `fractal-report.md`

```markdown
# Fractal Code Review Report

**Target:** src/Controllers/UserController.cs
**Date:** 2026-03-23
**Levels Analyzed:** L0, L1, L2, L3
**Total Findings:** 23 (5 critical, 8 high, 7 medium, 3 low)

---

## Executive Summary

This hierarchical analysis found 5 critical issues requiring immediate attention,
with strong consensus (3-4 levels agreeing) on security vulnerabilities.

---

## Critical Findings (All 4 Levels Agree)

### 1. SQL Injection Vulnerability
**Consensus:** 100% (All levels)
**Severity:** CRITICAL
**Confidence:** 1.0

**Evidence Chain:**
- **L0 (Architecture):** API layer directly accesses database
- **L1 (Component):** UserController tightly coupled to DbContext
- **L2 (Method):** GetUser() constructs SQL with string concatenation
- **L3 (Line 45):** `var query = "SELECT * FROM Users WHERE Id = " + userId`

**Recommendation:**
```csharp
// Replace with:
var user = context.Users.FirstOrDefault(u => u.Id == userId);
```

**Impact:** Trivial to exploit, grants full database access
**Priority:** Fix immediately before next deployment

---

## High-Confidence Findings (3 Levels Agree)

[Continue with findings that have 0.75 consensus...]

---

## Medium-Confidence Findings (2 Levels Agree)

[Continue with 0.5 consensus findings...]

---

## Single-Level Findings

[Low-confidence findings from only 1 level...]

---

## Metrics

- **Levels Completed:** 4/4
- **Files Analyzed:** 1 (UserController.cs)
- **Methods Analyzed:** 8
- **Lines Reviewed:** 342
- **Execution Time:** 14 minutes
- **Consensus Distribution:**
  - All 4 levels: 5 findings
  - 3 levels: 8 findings
  - 2 levels: 7 findings
  - 1 level: 3 findings
```

---

## Usage Examples

### Example 1: Single File Review

```bash
/fractal-review src/Controllers/UserController.cs
```

**Expected Output:**
- L0: Analyzes UserController in context of overall architecture
- L1: Analyzes UserController class design
- L2: Analyzes all public methods
- L3: Analyzes critical lines flagged by L2

### Example 2: Directory Review

```bash
/fractal-review src/Authentication/
```

**Expected Output:**
- L0: Analyzes authentication module architecture
- L1: Analyzes all classes in directory
- L2: Focuses on methods flagged by L1
- L3: Analyzes specific security-critical lines

### Example 3: Entire Project

```bash
/fractal-review src/
```

**Expected Output:**
- Full system analysis (may take 30+ minutes)
- L0: High-level architecture of entire application
- L1-L3: Drill down on hotspots identified by L0

---

## Integration with Other Workflows

**Combine with Time-Travel Review:**
```
Fractal finds architectural issues → Time-Travel shows when they were introduced
```

**Combine with Personality Review:**
```
Fractal provides structural analysis → Personalities debate solutions
```

**Part of One For All:**
```
Fractal provides hierarchical evidence → Aggregated with other workflows
```

---

## Optimization Tips

### Focused Analysis
For large codebases, target specific areas:
```bash
/fractal-review src/PaymentProcessing/  # Focus on critical module
```

### Drill-Down Targeting
L0 findings guide lower levels - clean architecture at L0 means less L1-L3 analysis needed.

### Progressive Execution
If L0 finds no major issues, L1-L3 complete quickly (minimal drill-down targets).

---

## Validation Criteria

**Success Metrics:**
- [ ] All 4 levels execute successfully
- [ ] Trace chains link findings across levels
- [ ] High-consensus findings (3-4 levels) have >90% accuracy
- [ ] Drill-down targeting reduces analysis scope effectively
- [ ] Report is actionable (clear recommendations)

---

## Related Documentation

- **[ADR-0002: Fractal Hierarchy Design](../adr/0002-fractal-hierarchy-design.md)** - Architectural decision
- **[Agent Hierarchy](../architecture/AGENT_HIERARCHY.md)** - Orchestration patterns
- **[Data Flow](../architecture/DATA_FLOW.md)** - Result aggregation

---

**Next:** See [temporal-workflow.md](temporal-workflow.md) for time-based analysis.
