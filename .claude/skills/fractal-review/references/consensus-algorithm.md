# Consensus Algorithm

How fractal findings bubble up and gain confidence through hierarchical agreement.

## Core Principle

A finding gains confidence when detected at multiple levels:
- **4-level evidence** (L0→L1→L2→L3): 100% confidence - CRITICAL
- **3-level evidence**: 75% confidence - HIGH
- **2-level evidence**: 50% confidence - MEDIUM
- **1-level evidence**: 25% confidence - LOW

## Trace Chains

Each finding at L1+ must trace to parent level:

```json
{
  "id": "FRAC-L3-007",
  "trace_to_parent": "FRAC-L2-003",
  "issue": "SQL injection on line 45"
}
```

Building full chain:
- L0: Architecture lacks input validation layer (FRAC-L0-001)
  - L1: UserController directly constructs queries (FRAC-L1-002)
    - L2: CreateUser() method uses string concatenation (FRAC-L2-003)
      - L3: Line 45 has SQL injection vulnerability (FRAC-L3-007)

## Aggregation Process

1. **Extract all findings** from L0-L3 JSON files
2. **Build trace chains** by following trace_to_parent links
3. **Calculate confidence** based on chain depth
4. **Calculate severity** (highest in chain wins)
5. **Prioritize** by confidence × severity

## Priority Formula

```typescript
priority = confidence_score * severity_multiplier

confidence_score = (levels_detected / 4) * 100
severity_multiplier = {
  critical: 4,
  high: 3,
  medium: 2,
  low: 1
}
```

## Example

Finding: SQL Injection in UserController.cs:45

- L0: Flagged (no validation layer)
- L1: Flagged (UserController pattern)
- L2: Flagged (CreateUser method)
- L3: Flagged (specific line)

**Result:**
- Confidence: 100% (4/4 levels)
- Severity: Critical
- Priority: 400 (100 × 4)
- Action: FIX IMMEDIATELY
