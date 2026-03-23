# Progressive Disclosure Strategy

Progressive disclosure is a key architectural pattern that prevents context window exhaustion by loading content in three tiers: **Metadata → Skill → References**.

---

## The Problem

Claude Code has a context window limit. Loading all skill content simultaneously would:
- Exceed context limits with 5 complex workflows
- Waste tokens on unused content
- Slow down skill discovery

**Example Without Progressive Disclosure:**
```
5 workflows × 5000 tokens each = 25,000 tokens just for skills
+ All references (50+ files × 2000 tokens) = 100,000+ tokens
= Context exhausted before analyzing any code!
```

---

## The Solution: Three-Tier Loading

Content is divided into tiers, loaded progressively as needed:

```
┌─────────────────────────────────────────────────────────────┐
│ TIER 1: METADATA (Always Loaded)                           │
│ ~50-100 tokens per skill                                    │
│ • name: fractal-review                                      │
│ • description: Hierarchical code review...                  │
│ • Loaded: At skill discovery time                          │
│ • Purpose: Help Claude decide when to invoke                │
└─────────────────────────────────────────────────────────────┘
                             │
                             │ (user invokes skill)
                             ▼
┌─────────────────────────────────────────────────────────────┐
│ TIER 2: SKILL.md BODY (Loaded When Invoked)               │
│ ~500-5000 tokens per skill                                  │
│ • Orchestration logic                                       │
│ • Workflow steps                                            │
│ • Loaded: When skill is activated                          │
│ • Purpose: Execute main workflow                            │
└─────────────────────────────────────────────────────────────┘
                             │
                             │ (skill references details)
                             ▼
┌─────────────────────────────────────────────────────────────┐
│ TIER 3: REFERENCES (Loaded On-Demand)                      │
│ ~2000+ tokens per reference file                           │
│ • Detailed algorithms                                       │
│ • .NET-specific patterns                                    │
│ • Loaded: Only when explicitly referenced                   │
│ • Purpose: Deep dive information                            │
└─────────────────────────────────────────────────────────────┘
```

---

## Tier 1: Metadata (Frontmatter)

### Purpose
Enable skill discovery and invocation decisions without loading full content.

### Structure

```yaml
---
name: fractal-review
description: |
  Hierarchical code review analyzing code at multiple levels of granularity:
  L0 (System Architecture) → L1 (Module) → L2 (Component) → L3 (Method) → L4 (Line).

  Use when you need comprehensive multi-level analysis. Triggers on:
  "fractal review", "hierarchical analysis", "multi-level code review", "deep analysis"

  Best for: Critical system reviews, architectural validation, .NET security audits
compatibility: Task, Grep, Read, Bash(git)
metadata:
  estimated-agents: 40-100
  estimated-time: 15-30 minutes
  dotnet-focus: true
---
```

### Token Budget: ~50-100 tokens

### What to Include
✅ **DO Include:**
- Skill name (used in `/slash-command`)
- Clear description of what it does
- Trigger keywords for discovery
- When to use this skill
- Compatibility requirements
- Estimated resource usage

❌ **DON'T Include:**
- Implementation details
- Detailed algorithms
- Example outputs
- Full agent definitions

### Best Practices

**1. Trigger Keywords**
Include keywords Claude might match:
```yaml
description: |
  Triggers on: "fractal", "hierarchical", "multi-level", "deep analysis"
```

**2. Use Cases**
Be explicit about when to use:
```yaml
Best for: Critical system reviews, architectural validation, .NET security audits
```

**3. Resource Estimates**
Help users decide if they have time:
```yaml
metadata:
  estimated-time: 15-30 minutes
```

---

## Tier 2: SKILL.md Body

### Purpose
Provide orchestration logic and workflow execution steps.

### Structure

```markdown
# Fractal Code Review Swarm

You orchestrate a hierarchical code review with 4 levels of analysis.

## Workflow

1. **Analyze Target Structure**
   Identify files and directory structure

2. **Level 0: Architecture Analysis**
   Create task for Architecture Agent to analyze system design
   Output: findings-L0.json

3. **Level 1: Component Analysis** (blocked_by: L0)
   Create task for Component Agent to analyze classes
   Input: findings-L0.json
   Output: findings-L1.json

4. **Level 2: Method Analysis** (blocked_by: L1)
   Create task for Molecular Agent to analyze functions
   Input: findings-L1.json
   Output: findings-L2.json

5. **Level 3: Line Analysis** (blocked_by: L2)
   Create task for Atomic Agent to analyze lines
   Input: findings-L2.json
   Output: findings-L3.json

6. **Consensus Aggregation**
   Merge findings from all levels using consensus algorithm
   See references/consensus-algorithm.md for details

7. **Generate Report**
   Create fractal-report.md using template

## Agent Definitions

Use the following custom agents (defined in .claude/agents/):
- fractal-architect.md
- fractal-component.md
- fractal-molecular.md
- fractal-atomic.md

## .NET-Specific Focus

At each level, prioritize:
- Security (OWASP Top 10)
- Performance (async, LINQ, EF Core)
- Architecture (SOLID, DI patterns)

See references/dotnet-patterns.md for detailed analysis patterns.
```

### Token Budget: ~500-5000 tokens

### What to Include
✅ **DO Include:**
- Main orchestration steps (numbered list)
- Task creation patterns
- Input/output file names
- Agent references
- Brief guidance on what to analyze

❌ **DON'T Include:**
- Full algorithm implementations
- Detailed .NET pattern catalogs
- Complete agent definitions
- Extensive examples

### References Pattern

Use references to point to Tier 3 content:

```markdown
## Consensus Algorithm

The consensus aggregator combines findings from all levels.

**High-level process:**
1. Read findings from L0, L1, L2, L3
2. Build trace hierarchy
3. Calculate agreement scores
4. Prioritize by consensus

For detailed algorithm, see [references/consensus-algorithm.md](references/consensus-algorithm.md)
```

---

## Tier 3: References (On-Demand)

### Purpose
Provide deep-dive information only when needed.

### Structure

**Example:** `references/consensus-algorithm.md`

```markdown
# Consensus Algorithm

Detailed algorithm for aggregating findings across fractal levels.

## Input Format

Each level produces findings-LX.json:
```json
{
  "level": "architecture|component|method|line",
  "findings": [...]
}
```

## Algorithm Steps

### Step 1: Trace Hierarchy

Build parent-child relationships:
```typescript
function buildTraceHierarchy(findings: Finding[]): TraceTree {
  const tree = new TraceTree();

  for (const finding of findings) {
    if (finding.trace_to_parent) {
      tree.addChild(finding.trace_to_parent, finding);
    } else {
      tree.addRoot(finding);
    }
  }

  return tree;
}
```

### Step 2: Calculate Consensus

Count how many levels agree on each issue:
```typescript
function calculateConsensus(tree: TraceTree): ConsensusScore {
  for (const root of tree.roots) {
    const chain = tree.getChain(root);
    const agreementCount = chain.length;  // How many levels found this
    const confidence = agreementCount / 4.0;  // Normalize to 0-1
    root.consensus = { agreementCount, confidence };
  }
}
```

### Step 3: Prioritize

Sort by:
1. Consensus (more levels = higher priority)
2. Severity (critical > high > medium > low)
3. Category (security > performance > maintainability)

```typescript
function prioritize(findings: Finding[]): Finding[] {
  return findings.sort((a, b) => {
    if (a.consensus.confidence !== b.consensus.confidence) {
      return b.consensus.confidence - a.consensus.confidence;
    }
    return severityScore(b.severity) - severityScore(a.severity);
  });
}
```

## Example

**Input:**
- L0: "Architecture violation" (id: FRAC-L0-001)
- L1: "Component coupling" (trace_to: FRAC-L0-001)
- L2: "SQL injection" (trace_to: FRAC-L1-001)
- L3: "String concatenation" (trace_to: FRAC-L2-001)

**Trace Tree:**
```
FRAC-L0-001 (Architecture violation)
  └─ FRAC-L1-001 (Component coupling)
      └─ FRAC-L2-001 (SQL injection)
          └─ FRAC-L3-001 (String concatenation)
```

**Consensus:**
- Agreement: 4 levels (L0, L1, L2, L3)
- Confidence: 1.0 (all levels agree)
- Priority: CRITICAL

**Output:**
High-confidence finding with evidence from all levels.
```

### Token Budget: ~2000+ tokens per file

### What to Include
✅ **DO Include:**
- Complete algorithm implementations
- Code examples
- Detailed explanations
- Edge case handling
- Full examples with inputs/outputs

❌ **DON'T Include:**
- Redundant basic information already in Tier 2
- Unrelated content

---

## Token Budgets by Workflow

| Workflow | Tier 1 (Metadata) | Tier 2 (SKILL.md) | Tier 3 (References) | Total Max |
|----------|-------------------|-------------------|---------------------|-----------|
| fractal-review | 80 | 3,500 | 12,000 (6 files) | 15,580 |
| time-travel-review | 75 | 2,800 | 10,000 (5 files) | 12,875 |
| personality-review | 85 | 2,200 | 8,000 (4 files) | 10,285 |
| democracy-review | 90 | 4,000 | 15,000 (7 files) | 19,090 |
| one-for-all | 100 | 5,000 | 18,000 (8 files) | 23,100 |
| **shared/** | 50 | 0 | 20,000 (4 files) | 20,050 |
| **Total** | 480 | 17,500 | 83,000 | 100,980 |

**Key Insight:** Even with all content loaded, total is ~101K tokens - manageable with selective loading.

---

## Loading Patterns

### Pattern 1: Startup Discovery (Tier 1 Only)

```
Claude Code starts → Loads all SKILL.md frontmatter
  - fractal-review (80 tokens)
  - time-travel-review (75 tokens)
  - personality-review (85 tokens)
  - democracy-review (90 tokens)
  - one-for-all (100 tokens)

Total loaded: 430 tokens
Claude knows about all 5 skills, can decide when to invoke
```

### Pattern 2: Skill Invocation (Tier 1 + Tier 2)

```
User: /fractal-review src/

Claude Code:
  1. Already has Tier 1 (frontmatter) loaded: 80 tokens
  2. Loads Tier 2 (SKILL.md body): 3,500 tokens
  3. Begins execution

Total loaded: 3,580 tokens
Tier 3 references NOT loaded yet
```

### Pattern 3: Reference Loading (Tier 1 + Tier 2 + Specific Tier 3)

```
SKILL.md says: "See references/consensus-algorithm.md for details"

Claude Code:
  1. Tier 1 + Tier 2 already loaded: 3,580 tokens
  2. Loads references/consensus-algorithm.md: 2,500 tokens

Total loaded: 6,080 tokens
Only loaded 1 of 6 reference files
```

### Pattern 4: Shared Utilities (On-Demand)

```
Multiple skills reference shared/dotnet-security.md

First reference:
  - Loads dotnet-security.md: 5,000 tokens

Subsequent references:
  - Already cached, no additional tokens

Efficiency: One load, multiple uses
```

---

## Cross-Referencing Strategy

### Referencing Shared Utilities

```markdown
## Security Analysis

This workflow incorporates .NET-specific security patterns.

See [../shared/dotnet-security.md](../shared/dotnet-security.md) for:
- OWASP Top 10 detection
- SQL injection patterns
- XSS vulnerability checks
- Authentication/authorization validation
```

### Referencing Other Skills

```markdown
## Integration with Other Workflows

This workflow can be combined with:
- [time-travel-review](../../time-travel-review/SKILL.md) for historical context
- [personality-review](../../personality-review/SKILL.md) for diverse perspectives
```

### Referencing Agent Definitions

```markdown
## Agent Roles

This skill uses custom agents defined in .claude/agents/:
- [fractal-architect.md](../../agents/fractal-architect.md) - L0 analysis
- [fractal-component.md](../../agents/fractal-component.md) - L1 analysis
```

---

## File Organization Best Practices

### Keep References Focused

**Good:**
```
references/
├── consensus-algorithm.md        (2,500 tokens - focused topic)
├── fractal-levels.md             (2,000 tokens - level definitions)
├── dotnet-patterns.md            (2,800 tokens - SOLID, DI, patterns)
└── output-format.md              (1,200 tokens - report structure)
```

**Bad:**
```
references/
└── everything.md                 (15,000 tokens - kitchen sink)
```

### Use Clear File Names

✅ **Good:** `consensus-algorithm.md`, `sql-injection-detection.md`
❌ **Bad:** `algo.md`, `security.md`, `misc.md`

### Link Bidirectionally

**In SKILL.md:**
```markdown
For consensus algorithm, see [references/consensus-algorithm.md]
```

**In references/consensus-algorithm.md:**
```markdown
# Consensus Algorithm

Used by: [fractal-review SKILL.md](../SKILL.md)
```

---

## Optimization Techniques

### 1. Lazy Loading Hints

Guide Claude to load only when needed:

```markdown
## Advanced Features

This skill supports custom filtering (optional).

**If you need filtering**, see [references/filtering.md](references/filtering.md)
Otherwise, proceed with default behavior.
```

### 2. Summary Sections

Provide summary in Tier 2, details in Tier 3:

```markdown
## Consensus Algorithm

**Summary:** Combines findings from all levels, prioritizes by agreement.

**Quick version:**
1. Read findings from L0-L3
2. Build trace hierarchy
3. Rank by consensus + severity

**For implementation details:** See [references/consensus-algorithm.md]
```

### 3. Conditional References

Only reference if relevant:

```markdown
## Performance Analysis

Standard async/await analysis is included by default.

**If analyzing Entity Framework specifically:**
  See [references/ef-core-patterns.md](references/ef-core-patterns.md)
```

---

## Measuring Effectiveness

### Metrics to Track

1. **Average Tokens Per Invocation**
   - Goal: <10K tokens per skill invocation
   - Measure: Track actual token usage

2. **Reference Load Rate**
   - Goal: <30% of references loaded per invocation
   - Measure: How often Tier 3 files are accessed

3. **Discovery Efficiency**
   - Goal: Claude finds right skill 90%+ of time
   - Measure: Correct skill invocations vs total

### Example Measurement

```
Invocation: /fractal-review src/UserService.cs

Tokens loaded:
  - Tier 1 (frontmatter): 80 tokens (already in context)
  - Tier 2 (SKILL.md): 3,500 tokens
  - Tier 3 (loaded):
    - consensus-algorithm.md: 2,500 tokens
    - dotnet-security.md: 5,000 tokens (from shared)

Total new tokens: 11,000 tokens
References NOT loaded: 4 of 6 (67% saved)

Result: Efficient! Under 15K token budget.
```

---

## Anti-Patterns to Avoid

### ❌ Anti-Pattern 1: Duplicating Content

**Problem:** Same content in Tier 2 and Tier 3

**Bad:**
```
SKILL.md (Tier 2):
  ## Consensus Algorithm
  [5000 token detailed explanation]

references/consensus-algorithm.md (Tier 3):
  [Same 5000 token explanation]
```

**Good:**
```
SKILL.md (Tier 2):
  ## Consensus Algorithm
  High-level: Combines findings, ranks by agreement.
  See references/consensus-algorithm.md for full algorithm.

references/consensus-algorithm.md (Tier 3):
  [5000 token detailed explanation]
```

### ❌ Anti-Pattern 2: Overly Generic Descriptions

**Problem:** Description doesn't help discovery

**Bad:**
```yaml
description: Does code review stuff
```

**Good:**
```yaml
description: |
  Hierarchical code review analyzing code at multiple levels.
  Triggers on: "fractal", "hierarchical", "multi-level analysis"
  Best for: Architectural validation, security audits
```

### ❌ Anti-Pattern 3: Circular References

**Problem:** Tier 2 → Tier 3 → Tier 2

**Bad:**
```
SKILL.md:
  See references/details.md

references/details.md:
  See SKILL.md for overview
  [which sends you back]
```

**Good:**
```
SKILL.md:
  Brief overview here.
  See references/details.md for full algorithm.

references/details.md:
  [Stands alone, doesn't reference back]
```

---

## Related Documentation

- **[Overview](OVERVIEW.md)** - System architecture
- **[Agent Hierarchy](AGENT_HIERARCHY.md)** - Agent orchestration
- **[Data Flow](DATA_FLOW.md)** - Result aggregation
- **[ADR-0008: Progressive Disclosure](../adr/0008-progressive-disclosure-strategy.md)** - Decision rationale

---

**Summary:** Progressive disclosure keeps context lean by loading content in three tiers (metadata → skill → references), enabling complex multi-workflow systems within Claude Code's context limits.
