# ADR-0008: Progressive Disclosure Strategy

**Status:** Accepted

**Date:** 2026-03-23

---

## Context

The system includes 5 complex workflows with extensive documentation:
- 5 SKILL.md files (~500-5000 tokens each)
- 50+ reference files (~2000+ tokens each)
- Shared .NET knowledge base (~17,000 tokens)
- Custom agent definitions (~500-1000 tokens each)

**Problem**: Loading all content simultaneously would exceed Claude's context window and waste tokens on unused content.

**Constraint**: Claude Code has a context window limit. Loading everything upfront is impossible.

---

## Decision

Implement **Three-Tier Progressive Disclosure**:

### Tier 1: Metadata (Always Loaded)
**Content**: Skill frontmatter (YAML)
**Size**: ~50-100 tokens per skill
**When Loaded**: At Claude Code startup, skill discovery
**Purpose**: Help Claude decide which skill to invoke

```yaml
---
name: fractal-review
description: |
  Hierarchical code review analyzing code at multiple levels.
  Triggers: "fractal", "hierarchical", "multi-level"
  Best for: Architectural validation, security audits
estimated-time: 15-30 minutes
---
```

### Tier 2: Skill Body (Loaded When Invoked)
**Content**: SKILL.md body (Markdown)
**Size**: ~500-5000 tokens per skill
**When Loaded**: When user invokes skill (`/fractal-review`)
**Purpose**: Orchestration logic, workflow steps

```markdown
# Fractal Code Review Swarm

## Workflow
1. Analyze target structure
2. Level 0: Architecture analysis
3. Level 1: Component analysis
...

For consensus algorithm, see references/consensus-algorithm.md
```

### Tier 3: References (Loaded On-Demand)
**Content**: Detailed reference files
**Size**: ~2000+ tokens per file
**When Loaded**: Only when SKILL.md explicitly references them
**Purpose**: Deep-dive algorithms, patterns, examples

**Rationale**:
- **Token Efficiency**: Load only what's needed, when needed
- **Discovery**: Tier 1 enables skill discovery with minimal tokens
- **Execution**: Tier 2 provides orchestration without details
- **Details**: Tier 3 provides depth only when required

---

## Consequences

### Positive

✅ **Context Efficiency**: Even with all 5 workflows, total startup cost is ~500 tokens (Tier 1 only)
✅ **Selective Loading**: Tier 3 files loaded only when referenced, saving >80K tokens
✅ **Fast Discovery**: Claude can see all skills without loading full content
✅ **Scalability**: Can add more workflows without exhausting context
✅ **Standards Compliant**: Follows Agent Skills Standard pattern

### Negative

⚠️ **File Organization**: Requires discipline to keep references focused
⚠️ **Cross-Referencing**: Must carefully link Tier 2 → Tier 3
⚠️ **Latency**: Loading Tier 3 files adds small latency

---

## Token Budgets

| Tier | Per Skill | All 5 Skills | Shared | Total |
|------|-----------|--------------|--------|-------|
| Tier 1 (Metadata) | 50-100 | ~500 | ~50 | ~550 |
| Tier 2 (SKILL.md) | 500-5000 | ~18,000 | 0 | ~18,000 |
| Tier 3 (References) | 2000-15000 | ~60,000 | ~20,000 | ~80,000 |
| **Max Total** | - | - | - | **~98,550** |

**Key Insight**: With progressive disclosure, typical invocation uses <15K tokens (Tier 1 + Tier 2 + selective Tier 3).

---

## Reference Loading Patterns

### Pattern 1: Explicit Reference
```markdown
## Consensus Algorithm

High-level: Combines findings from all levels.

**For implementation details**, see:
[references/consensus-algorithm.md](references/consensus-algorithm.md)
```

### Pattern 2: Conditional Reference
```markdown
## Advanced Features

**If you need custom filtering**, see:
[references/filtering.md](references/filtering.md)

Otherwise, use default behavior.
```

### Pattern 3: Shared Utility Reference
```markdown
## Security Analysis

See [../shared/dotnet-security.md](../shared/dotnet-security.md) for:
- OWASP Top 10 patterns
- SQL injection detection
```

---

## File Organization Best Practices

### ✅ Good: Focused References
```
references/
├── consensus-algorithm.md     (2,500 tokens)
├── fractal-levels.md          (2,000 tokens)
├── dotnet-patterns.md         (2,800 tokens)
```

### ❌ Bad: Monolithic Files
```
references/
└── everything.md              (15,000 tokens)
```

### ✅ Good: Clear Naming
- `consensus-algorithm.md`
- `sql-injection-detection.md`
- `async-antipatterns.md`

### ❌ Bad: Vague Naming
- `algo.md`
- `security.md`
- `misc.md`

---

## Measurement & Optimization

**Metrics to Track:**

1. **Average Tokens Per Invocation**
   - Goal: <10K tokens per skill invocation
   - Measure actual vs target

2. **Reference Load Rate**
   - Goal: <30% of Tier 3 files loaded per invocation
   - Track which references are actually used

3. **Discovery Efficiency**
   - Goal: Claude selects correct skill >90% of time
   - Measure from Tier 1 descriptions

**Optimization Strategies:**

- If reference rarely loaded → good (progressive disclosure working)
- If reference always loaded → consider moving to Tier 2
- If Tier 2 growing too large → split into multiple Tier 3 files
- If discovery failing → improve Tier 1 descriptions

---

## Anti-Patterns to Avoid

### ❌ Duplication Between Tiers
```
SKILL.md (Tier 2):
  ## Consensus Algorithm
  [Full 2000-token explanation]

references/consensus-algorithm.md (Tier 3):
  [Same 2000-token explanation]
```

**Fix**: Summary in Tier 2, details in Tier 3

### ❌ Overly Generic Descriptions
```yaml
description: Does code review
```

**Fix**: Specific triggers and use cases
```yaml
description: |
  Hierarchical code review for .NET.
  Triggers: "fractal", "multi-level", "architectural validation"
```

### ❌ Circular References
```
SKILL.md → See references/details.md
references/details.md → See SKILL.md for overview
```

**Fix**: Linear reference flow (no back-references)

---

## Example Token Usage

**Scenario**: User invokes `/fractal-review src/UserService.cs`

**Tokens Loaded:**
```
Tier 1: fractal-review frontmatter (80 tokens) - already in context
Tier 2: fractal-review SKILL.md body (3,500 tokens)
Tier 3: references/consensus-algorithm.md (2,500 tokens)
Tier 3: ../shared/dotnet-security.md (5,000 tokens)

Total new tokens: 11,000
References NOT loaded: 4 of 6 (67% saved)
```

**Result**: Efficient! Under 15K token budget, plenty of context remaining for code analysis.

---

## Related Decisions

- [ADR-0001: Skill-Based Architecture](0001-skill-based-architecture.md)
- [Architecture: Progressive Disclosure](../architecture/PROGRESSIVE_DISCLOSURE.md)

---

## Validation

- [ ] Tier 1 loads all 5 skills in <1000 tokens
- [ ] Average invocation uses <15K tokens
- [ ] >60% of Tier 3 references NOT loaded per invocation
- [ ] Claude discovers correct skill >90% of time
- [ ] No duplicate content between tiers

---

## Notes

Progressive disclosure is **the key architectural pattern** that makes this ridiculous system possible. Without it, context window exhaustion would prevent running even one workflow, let alone combining all four plus meta-orchestration.

The three-tier strategy (metadata → skill → references) is inspired by:
- Agent Skills Standard specification
- Microsoft's dotnet/skills implementation
- Claude Code's native progressive disclosure support
