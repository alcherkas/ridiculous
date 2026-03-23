# Data Flow

This document describes how data moves through the system, from initial code analysis through final report generation.

---

## Overview

The Ridiculous Code Review System uses **structured JSON outputs** at each stage, enabling:
- **Composability**: Outputs from one agent feed into the next
- **Traceability**: Every finding tracks back to its source
- **Aggregation**: Results merge across multiple dimensions
- **Debugging**: Intermediate outputs can be inspected

---

## Core Data Structures

### Finding Schema

All agents produce findings in a standardized format:

```typescript
interface Finding {
  // Identity
  id: string;                    // Unique identifier
  source_workflow: 'fractal' | 'temporal' | 'personality' | 'democracy';
  source_agent: string;          // e.g., "fractal-architect", "security-paranoid"

  // Location
  file_path: string;             // Relative path from repository root
  line_number?: number;          // Optional for architecture-level findings
  scope: string;                 // "Namespace.Class.Method" or "file.cs"

  // Classification
  severity: 'critical' | 'high' | 'medium' | 'low';
  category: 'security' | 'performance' | 'architecture' | 'maintainability' | 'testing';

  // Content
  issue: string;                 // What's wrong
  evidence: string;              // Code snippet or reference
  recommendation: string;        // How to fix

  // Metadata
  confidence: number;            // 0.0-1.0, agent's confidence in finding
  impact: number;                // 0-100, estimated impact score
  urgency: number;               // 0-100, how soon to fix

  // Relationships
  related_findings: string[];    // IDs of related findings
  trace_to_parent?: string;      // For hierarchical (fractal) findings
}
```

### Workflow Result Schema

Each workflow produces a standardized result document:

```typescript
interface WorkflowResult {
  workflow: string;
  timestamp: string;
  execution_time_seconds: number;
  agent_count: number;

  findings: Finding[];

  metadata: {
    total_findings: number;
    by_severity: { critical: number; high: number; medium: number; low: number; };
    by_category: { [key: string]: number };
    confidence_avg: number;
  };

  workflow_specific?: any;  // Varies by workflow
}
```

---

## Fractal Review Data Flow

### Stage 1: Architecture Analysis (L0)

```
Input:
  - File paths from codebase
  - Directory structure

Agent: fractal-architect
Process:
  1. Analyze module boundaries
  2. Map dependencies
  3. Identify architectural patterns
  4. Flag critical components for deeper review

Output (findings-L0.json):
{
  "workflow": "fractal",
  "level": "architecture",
  "findings": [
    {
      "id": "FRAC-L0-001",
      "severity": "high",
      "category": "architecture",
      "issue": "API layer directly accesses DbContext",
      "drill_down_targets": ["Controllers/UserController.cs"]
    }
  ]
}
```

### Stage 2: Component Analysis (L1)

```
Input:
  - findings-L0.json
  - Drill-down targets from L0

Agent: fractal-component
Process:
  1. Read findings-L0.json
  2. Focus on flagged components
  3. Analyze class design
  4. Identify methods for L2 review

Output (findings-L1.json):
{
  "workflow": "fractal",
  "level": "component",
  "findings": [
    {
      "id": "FRAC-L1-001",
      "trace_to_parent": "FRAC-L0-001",
      "file_path": "Controllers/UserController.cs",
      "issue": "Controller has 8 responsibilities (SRP violation)",
      "drill_down_targets": ["GetUser", "CreateUser", "DeleteUser"]
    }
  ]
}
```

### Stage 3: Method Analysis (L2)

```
Input:
  - findings-L1.json
  - Flagged methods

Agent: fractal-molecular
Process:
  1. Analyze method implementations
  2. Check async patterns
  3. Validate error handling
  4. Flag critical lines

Output (findings-L2.json):
{
  "workflow": "fractal",
  "level": "method",
  "findings": [
    {
      "id": "FRAC-L2-001",
      "trace_to_parent": "FRAC-L1-001",
      "scope": "UserController.GetUser",
      "line_number": 45,
      "issue": "SQL injection vulnerability",
      "drill_down_targets": ["line 45"]
    }
  ]
}
```

### Stage 4: Line Analysis (L3)

```
Input:
  - findings-L2.json
  - Critical lines

Agent: fractal-atomic
Process:
  1. Line-by-line analysis of flagged code
  2. Variable naming
  3. Null safety
  4. Security patterns

Output (findings-L3.json):
{
  "workflow": "fractal",
  "level": "line",
  "findings": [
    {
      "id": "FRAC-L3-001",
      "trace_to_parent": "FRAC-L2-001",
      "line_number": 45,
      "evidence": "var query = \"SELECT * FROM Users WHERE Id = \" + userId",
      "issue": "String concatenation in SQL query enables injection",
      "recommendation": "Use parameterized queries: @userId parameter"
    }
  ]
}
```

### Stage 5: Consensus Aggregation

```
Input:
  - findings-L0.json
  - findings-L1.json
  - findings-L2.json
  - findings-L3.json

Aggregator Process:
  1. Build trace hierarchy (L0 → L1 → L2 → L3)
  2. Calculate consensus (all levels agree on SQL injection)
  3. Consolidate evidence from all levels
  4. Prioritize by severity + consensus

Output (fractal-report.md):
# Fractal Review Report

## Critical Findings
### SQL Injection Vulnerability
- **Consensus:** All 4 levels agree
- **Trace:**
  - L0: Architecture violation (direct DB access)
  - L1: Component issue (controller coupling)
  - L2: Method vulnerability (unsafe query)
  - L3: Line-level evidence (string concatenation)
```

---

## Temporal Review Data Flow

### Parallel Phase: Multiple Temporal Agents

```
Archaeologist → archaeological-findings.json
Historian → historical-findings.json
Present Observer → present-findings.json
Prophet → prophetic-findings.json
Parallel Explorer → alternative-implementations.json
```

**Example Archaeologist Output:**
```json
{
  "workflow": "temporal",
  "agent": "archaeologist",
  "deleted_code": [
    {
      "file": "PaymentProcessor.cs",
      "deleted_commit": "abc123",
      "date": "2024-06-15",
      "reason": "Performance issues, replaced with async version",
      "original_code": "..."
    }
  ]
}
```

**Example Prophet Output:**
```json
{
  "workflow": "temporal",
  "agent": "prophet",
  "predictions": [
    {
      "file": "OrderService.cs",
      "line": 67,
      "bug_type": "null_reference",
      "confidence": 0.85,
      "rationale": "Similar pattern caused 3 bugs in commit history"
    }
  ]
}
```

### Synthesis Phase: Temporal Synthesizer

```
Input: All temporal agent outputs

Synthesizer Process:
  1. Correlate past bugs with current code
  2. Identify patterns across time
  3. Predict future issues
  4. Generate timeline visualization

Output (temporal-report.md):
# Temporal Analysis Report

## Timeline View
Past (2023-2025):
  - PaymentProcessor refactored 3 times (performance issues)
  - AuthService had 2 security patches

Present (2026):
  - Current implementation stable
  - Technical debt: ~45 hours

Future Predictions:
  - OrderService: 85% chance of null reference bug
  - UserRepository: async refactor likely needed
```

---

## Personality Review Data Flow

### Batch 1-4: Personality Agents

Each personality produces a review:

```json
{
  "workflow": "personality",
  "personality": "security-paranoid",
  "overall_rating": 3,  // 1-10 scale
  "perspective": "Nothing is safe. Trust no input.",
  "findings": [
    {
      "issue": "All user inputs must be validated",
      "severity": "critical",
      "recommendation": "Add DataAnnotations to all DTOs"
    }
  ]
}
```

### Mediation Phase: Conflict Resolution

```
Input: review-1.json ... review-12.json

Mediator Process:
  1. Extract all findings
  2. Calculate consensus (how many personalities agree)
  3. Identify conflicts (contradictory recommendations)
  4. Resolve using .NET best practices

Output (personality-report.md):
# Personality Review Report

## Unanimous Agreement (12/12)
- SQL injection fix (all personalities agree)

## Strong Consensus (8+/12)
- Add input validation (10/12)

## Contested (Split)
### Issue: Add Repository Pattern Abstraction
- **For (6):** Perfectionist, Enterprise, SOLID, Test, Academic, Legacy
- **Against (4):** Lazy, Minimalist, Startup, Performance
- **Neutral (2):** Security, Innovation

**Mediator Resolution:**
  Current simple implementation is appropriate.
  Consider if 3+ data sources emerge.
```

---

## Democracy Review Data Flow

### Phase 1: Citizen Voting (Batched)

100 citizens vote, batched into 33 groups of 3:

```json
// votes-batch-1.json
{
  "batch": 1,
  "citizens": [
    {
      "id": 0,
      "expertise": "senior-security",
      "votes": {
        "security": 3,
        "performance": 7,
        "maintainability": 6,
        "testability": 5,
        "style": 8
      }
    }
    // ... citizens 1, 2
  ]
}
```

### Phase 2: Vote Aggregation

```
Input: votes-batch-1.json ... votes-batch-33.json

Aggregator Process:
  1. Combine all votes
  2. Weight by expertise
  3. Calculate variance (high variance = controversial)
  4. Identify top 5 controversial issues

Output (controversial-issues.json):
{
  "controversial": [
    {
      "issue": "Add Repository Pattern",
      "votes_for": 52,
      "votes_against": 48,
      "variance": 6.2,  // High variance = controversial
      "trigger_debate": true
    }
  ]
}
```

### Phase 3: Debate & Referendum

(Similar JSON structures for campaigns, debates, final votes)

### Phase 4: Supreme Court (If Needed)

```json
{
  "case": "Repository Pattern Abstraction",
  "plaintiff": "Pro-Abstraction Campaign",
  "defendant": "Anti-Abstraction Campaign",
  "votes": { "for": 52, "against": 48 },
  "ruling": "Upheld Status Quo",
  "rationale": "Current implementation appropriate for scale"
}
```

---

## One For All Data Flow (Meta-Orchestration)

### Phase 1: Parallel Workflow Execution

```
fractal-review → fractal-results.json
time-travel-review → temporal-results.json
personality-review → personality-results.json
```

### Phase 2: Democracy with Context

```
Input:
  - fractal-results.json
  - temporal-results.json
  - personality-results.json

democracy-review → democracy-results.json
  (Citizens vote on findings from Phase 1)
```

### Phase 3: Aggregation

```
Input: All workflow results

Aggregator Process:
  1. Cluster similar findings across workflows
  2. Calculate cross-dimensional confidence:
     confidence = (temporal_consistency * 0.3) +
                  (personality_agreement * 0.3) +
                  (democratic_consensus * 0.4)
  3. Deduplicate
  4. Rank by priority

Output (unified-findings.json):
[
  {
    "id": "UNI-001",
    "issue": "SQL injection in UserController",
    "cross_dimensional_evidence": {
      "fractal": "Found at all 4 levels",
      "temporal": "Similar CVE in 2024",
      "personality": "12/12 personalities agree",
      "democracy": "100/100 citizens vote to fix"
    },
    "confidence": 0.98,
    "priority": 97
  }
]
```

### Phase 4: Conflict Resolution

```
Input: unified-findings.json

Resolver Process:
  For each finding:
    if consensus > 0.7: auto-accept
    else if consensus > 0.4: weighted voting
    else: meta-reviewer arbitration

Output (resolved-findings.json):
[
  {
    "id": "UNI-001",
    "resolution": "auto-accepted",
    "rationale": "98% confidence, all workflows agree"
  },
  {
    "id": "UNI-042",
    "resolution": "weighted-voting",
    "category": "architecture",
    "weights_applied": { "fractal": 0.35, "temporal": 0.15, ... },
    "final_score": 0.68,
    "decision": "accept"
  },
  {
    "id": "UNI-087",
    "resolution": "meta-reviewer",
    "conflict": "Fractal vs Personality disagree on abstraction",
    "ruling": "Conditional acceptance with guardrails"
  }
]
```

### Phase 5: Report Generation

```
Input: resolved-findings.json

Generator Process:
  1. Group by priority
  2. Build executive dashboard
  3. Create detailed analyses
  4. Add conflict resolution log
  5. Generate metrics

Output (mega-report.md):
# One For All Mega Review

## Executive Dashboard
[Top 5 critical issues]

## Prioritized Action Plan
### Phase 1: Critical (98% confidence)
- SQL injection fix

### Phase 2: High (85% confidence)
- Add input validation

### Phase 3: Contested (65% confidence)
- Repository pattern abstraction
```

---

## File-Based Communication Patterns

### Pattern 1: Sequential Handoff

```
Agent A:
  await writeJSON("results-A.json", findings)

Agent B (blocked_by: Agent A):
  const priorResults = await readJSON("results-A.json")
  // Process and extend
  await writeJSON("results-B.json", mergedFindings)
```

### Pattern 2: Fan-Out / Fan-In

```
// Fan-Out: Orchestrator spawns parallel agents
Agent A → output-A.json
Agent B → output-B.json
Agent C → output-C.json

// Fan-In: Aggregator reads all
Aggregator:
  const results = [
    await readJSON("output-A.json"),
    await readJSON("output-B.json"),
    await readJSON("output-C.json")
  ]
  const merged = aggregateResults(results)
  await writeJSON("aggregated.json", merged)
```

### Pattern 3: Incremental Accumulation

```
// Each batch appends to shared results
Batch 1:
  await appendJSON("all-votes.json", batch1Votes)

Batch 2:
  await appendJSON("all-votes.json", batch2Votes)

// Aggregator reads full file
Aggregator:
  const allVotes = await readJSON("all-votes.json")
```

---

## Data Validation

### Schema Enforcement

All JSON outputs validated against schemas:

```typescript
// findings-schema.json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["id", "severity", "category", "issue", "recommendation"],
  "properties": {
    "id": { "type": "string", "pattern": "^[A-Z]+-[A-Z0-9]+-[0-9]+$" },
    "severity": { "enum": ["critical", "high", "medium", "low"] },
    // ...
  }
}
```

### Validation Points

1. **Agent Output**: Each agent validates before writing JSON
2. **Aggregator Input**: Validates all inputs before merging
3. **Report Generation**: Validates resolved findings structure

---

## Performance Optimization

### Caching Strategy

```
// Cache intermediate results for resume capability
/tmp/ridiculous-review-{session-id}/
  ├── fractal-results.json  (cached)
  ├── temporal-results.json (cached)
  └── personality-results.json (cached)

// If democracy fails, can resume from Phase 1 results
```

### Streaming Updates

```
// Progress updates written incrementally
progress.json:
{
  "phase": "foundation",
  "completed": ["fractal", "temporal"],
  "in_progress": "personality",
  "pending": ["democracy"]
}
```

---

## Related Documentation

- **[Overview](OVERVIEW.md)** - System architecture
- **[Agent Hierarchy](AGENT_HIERARCHY.md)** - Agent roles and orchestration
- **[Progressive Disclosure](PROGRESSIVE_DISCLOSURE.md)** - Context management
- **[Workflow Docs](../workflows/)** - Detailed workflow specifications

---

**Next:** Explore [Progressive Disclosure](PROGRESSIVE_DISCLOSURE.md) for context management strategy.
