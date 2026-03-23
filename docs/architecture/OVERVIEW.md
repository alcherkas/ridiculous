# Architecture Overview

## System Architecture

The Ridiculous Code Review System is built on a multi-layered architecture that combines Claude Code's skill system with custom subagent orchestration to provide unprecedented code analysis depth.

### High-Level Components

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER INTERFACE                           │
│            (Claude Code CLI / slash commands)                   │
└────────────────────────────┬────────────────────────────────────┘
                             │
        ┌────────────────────┴────────────────────┐
        │                                         │
┌───────▼────────┐                    ┌──────────▼────────┐
│  SKILL LAYER   │                    │  SHARED UTILITIES │
│  (.claude/     │                    │  (.claude/skills/ │
│   skills/)     │                    │   shared/)        │
│                │                    │                   │
│ • fractal      │◄───────────────────│ • dotnet-security │
│ • temporal     │                    │ • dotnet-perf     │
│ • personality  │                    │ • dotnet-patterns │
│ • democracy    │                    │ • dotnet-anti     │
│ • one-for-all  │                    │   patterns        │
└───────┬────────┘                    └───────────────────┘
        │
        │ (orchestrates)
        │
┌───────▼────────────────────────────────────────────────────────┐
│                      AGENT LAYER                               │
│                  (.claude/agents/)                             │
│                                                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │   Fractal    │  │   Temporal   │  │   Personality    │   │
│  │   Agents     │  │   Agents     │  │   Agents         │   │
│  │              │  │              │  │                  │   │
│  │ • Architect  │  │ • Archaeo-   │  │ • Perfectionist  │   │
│  │ • Component  │  │   logist     │  │ • Security       │   │
│  │ • Molecular  │  │ • Historian  │  │ • Performance    │   │
│  │ • Atomic     │  │ • Prophet    │  │ • [9 more...]    │   │
│  │              │  │ • Synthesizer│  │ • Mediator       │   │
│  └──────────────┘  └──────────────┘  └──────────────────┘   │
│                                                                │
│  ┌──────────────┐  ┌──────────────────────────────────────┐  │
│  │  Democracy   │  │      Meta-Orchestration              │  │
│  │  Agents      │  │                                      │  │
│  │              │  │  • Aggregator (merges results)       │  │
│  │ • Citizen    │  │  • Conflict Resolver                 │  │
│  │ • Moderator  │  │  • Meta-Reviewer                     │  │
│  │ • Supreme    │  │  • Report Generator                  │  │
│  │   Court      │  │                                      │  │
│  └──────────────┘  └──────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
                             │
                             │ (analyzes)
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                      .NET CODEBASE                              │
│            (C#, F#, VB.NET source files)                        │
└─────────────────────────────────────────────────────────────────┘
```

---

## Core Architectural Principles

### 1. Progressive Disclosure

Content is loaded in three tiers to manage context window efficiently:

**Tier 1: Metadata (~50-100 tokens)**
- Always loaded in skill discovery
- Includes name, description, compatibility
- Helps Claude decide when to invoke skill

**Tier 2: SKILL.md Body (~500-5000 tokens)**
- Loaded when skill is activated
- Contains orchestration logic and workflow
- References external resources for details

**Tier 3: References (~2000+ tokens each)**
- Loaded on-demand when needed
- Detailed algorithms, patterns, schemas
- Prevents context bloat

### 2. Agent Orchestration

Skills coordinate subagents using three patterns:

**Sequential Chaining:**
```
Agent A completes → Results saved to file → Agent B reads results → Agent C reads B's results
```

**Parallel Execution (Batched):**
```
Batch 1: [Agent A, Agent B, Agent C] (parallel)
Batch 2: [Agent D, Agent E, Agent F] (parallel, blocked by Batch 1)
```

**Hierarchical Synthesis:**
```
Specialist Agents (parallel) → Aggregator Agent → Final Synthesizer
```

### 3. Result Aggregation

All agents produce structured JSON outputs following defined schemas:

```json
{
  "workflow": "fractal|temporal|personality|democracy",
  "findings": [
    {
      "severity": "critical|high|medium|low",
      "category": "security|performance|architecture|maintainability",
      "issue": "Description",
      "evidence": "Code reference",
      "recommendation": "Fix suggestion"
    }
  ],
  "metadata": {
    "confidence": 0.0-1.0,
    "agent_count": 42,
    "execution_time_seconds": 120
  }
}
```

### 4. Conflict Resolution

When workflows disagree, resolution follows a three-tier strategy:

**Tier 1: Auto-Accept (>70% consensus)**
- Findings agreed upon by 3+ workflows
- High confidence, immediate action

**Tier 2: Weighted Voting (40-70% consensus)**
- Apply category-specific weights (security favors temporal data, architecture favors fractal)
- Calculate weighted consensus score

**Tier 3: Meta-Reviewer Arbitration (<40% consensus)**
- Human-like reasoning about trade-offs
- Contextual decision with explanation

---

## Component Relationships

### Skill-to-Agent Mapping

| Skill | Primary Agents | Coordination Pattern |
|-------|----------------|---------------------|
| `fractal-review` | Architect, Component, Molecular, Atomic | Sequential hierarchy (L0→L1→L2→L3) |
| `time-travel-review` | Archaeologist, Historian, Prophet, Synthesizer | Parallel + Sequential synthesis |
| `personality-review` | 12 Personalities + Mediator | Batched parallel (4+4+4) + Sequential mediation |
| `democracy-review` | 100 Citizens, Moderators, Supreme Court | Multi-phase (vote→campaign→debate→appeal) |
| `one-for-all` | Meta-Reviewer, Aggregator, Conflict Resolver | Hybrid (Phase 1 parallel, Phase 2-3 sequential) |

### Data Flow Patterns

**1. Fractal Review:**
```
User → Fractal Skill → Creates 4 sequential tasks
  Task 1: Architecture Agent → findings-L0.json
  Task 2: Component Agent (reads L0) → findings-L1.json
  Task 3: Molecular Agent (reads L1) → findings-L2.json
  Task 4: Atomic Agent (reads L2) → findings-L3.json
Consensus Aggregator → fractal-report.md
```

**2. Personality Review:**
```
User → Personality Skill → Creates 3 batches + mediator
  Batch 1: [Perfectionist, Security, Performance, Lazy] → reviews-batch1.json
  Batch 2: [Enterprise, Startup, Test, Error] → reviews-batch2.json
  Batch 3: [SOLID, Minimalist, Legacy, Innovation] → reviews-batch3.json
  Mediator: Reads all batches → personality-report.md
```

**3. One For All:**
```
User → One For All Skill → Hybrid orchestration
  Phase 1 (Parallel):
    - fractal-review → fractal-results.json
    - time-travel-review → temporal-results.json
    - personality-review → personality-results.json

  Phase 2 (Sequential, blocked by Phase 1):
    - democracy-review (with Phase 1 context) → democracy-results.json

  Phase 3 (Synthesis):
    - Aggregator: Merges all results → unified-findings.json
    - Conflict Resolver: Resolves disagreements → resolved-findings.json
    - Report Generator: Produces mega-report.md
```

---

## .NET-Specific Analysis Capabilities

### Security Analysis (OWASP Top 10 Focus)

**Analyzers:**
- SQL Injection detection (Entity Framework, Dapper, ADO.NET)
- XSS vulnerability scanning (Razor, HTML encoding)
- Authentication/Authorization patterns (Identity, JWT)
- Input validation (DataAnnotations, FluentValidation)
- Cryptography usage (SecureRandom, key management)
- Deserialization vulnerabilities (JSON.NET, System.Text.Json)

**Agent Integration:**
- Fractal: Architectural security patterns at L0, implementation at L2-L3
- Temporal: Historical CVE patterns, future vulnerability prediction
- Personality: Security Paranoid finds all risks, Lazy Pragmatist balances practicality
- Democracy: Consensus on security fix priority

### Performance Analysis

**Analyzers:**
- Async/await anti-patterns (async void, sync-over-async, ConfigureAwait)
- LINQ efficiency (deferred execution, multiple enumeration, boxing)
- Entity Framework (N+1 queries, AsNoTracking, compiled queries)
- Memory management (IDisposable, using statements, Span<T>)
- Threading (Task vs Thread, thread pool exhaustion)
- Caching strategies (Memory, Distributed, Redis)

**Agent Integration:**
- Fractal: Identifies performance bottlenecks at each level
- Temporal: Tracks performance degradation over time
- Personality: Performance Obsessive finds all optimizations
- Democracy: Votes on optimization priority vs maintainability

### Architecture Patterns

**Analyzers:**
- SOLID principles adherence
- Design patterns (Repository, Factory, Strategy, CQRS, MediatR)
- Dependency injection patterns (lifetime management, service locator anti-pattern)
- Layered architecture validation (API, Business, Data separation)
- Microservices patterns (API gateways, service discovery)

**Agent Integration:**
- Fractal: Architecture Agent specializes in L0 patterns
- Personality: Enterprise Architect vs Minimalist debate abstractions
- Democracy: Democratic vote on architectural trade-offs

---

## Scalability & Performance

### Execution Characteristics

| Workflow | Agents | Duration | Peak Memory | Tokens Used |
|----------|--------|----------|-------------|-------------|
| Fractal | 40-100 | 15-30 min | ~4-6 GB | ~100K-200K |
| Temporal | 6-12 | 10-20 min | ~2-3 GB | ~50K-100K |
| Personality | 13 | 10-15 min | ~2-3 GB | ~40K-80K |
| Democracy | 120-150 | 30-60 min | ~6-8 GB | ~150K-300K |
| One For All | 250-300 | 60-120 min | ~8-12 GB | ~400K-600K |

### Optimization Strategies

**1. Batched Parallel Execution**
- Constraint: Max 3 parallel agents in Claude Code
- Solution: Batch into groups of 3 with task dependencies
- Example: 12 personalities → 4 batches of 3 agents

**2. Result Caching**
- Intermediate results saved to JSON files
- Subsequent agents read cached results
- Enables checkpointing and resume capability

**3. Progressive Analysis**
- Start with high-level, drill down only where needed
- Fractal: L0 identifies hotspots, L1-L3 focus there
- Democracy: Early exit if supermajority (>75%) consensus

**4. Context Management**
- Progressive disclosure keeps active context lean
- References loaded only when explicitly needed
- Structured outputs compress findings efficiently

---

## Extension Points

### Adding New Personalities

1. Create personality prompt in `.claude/skills/personality-review/assets/`
2. Update `personality-definitions.md` reference
3. Modify mediation algorithm to handle N personalities
4. Personality automatically integrated into voting

### Adding New .NET Patterns

1. Add pattern to `.claude/skills/shared/dotnet-patterns.md`
2. Reference from relevant agent definitions
3. Pattern becomes available to all workflows

### Custom Workflows

Create new workflow by:
1. Define SKILL.md with frontmatter
2. Create custom agents in `.claude/agents/`
3. Reference shared .NET utilities
4. Integrate into `one-for-all` meta-orchestration

---

## Technical Constraints

### Claude Code Limitations

**Constraint:** Cannot nest subagents (subagent spawning subagent)
**Solution:** Sequential task chaining with file-based result passing

**Constraint:** Max 3 parallel agent invocations
**Solution:** Batched execution with dependency blocking

**Constraint:** Context window exhaustion
**Solution:** Progressive disclosure (metadata → skill → references)

### Design Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Structured JSON outputs | Parseable, aggregatable | Verbose, requires schema |
| Batched execution | Works within constraints | Slower than true parallel |
| Progressive disclosure | Context efficiency | Requires careful organization |
| Multi-workflow approach | Comprehensive coverage | High computational cost |

---

## Success Metrics

### Quality Metrics

- **True Positive Rate**: >90% of findings are real issues
- **False Positive Rate**: <10% of findings are false alarms
- **Cross-Workflow Agreement**: High confidence when 3+ workflows agree

### Performance Metrics

- **Execution Time**: Fractal <30min, Democracy <60min, One For All <120min
- **Memory Usage**: <12GB peak for One For All
- **Token Efficiency**: <600K tokens for complete One For All review

### Usability Metrics

- **Report Clarity**: Executive summary actionable by managers
- **Developer Satisfaction**: Recommendations perceived as helpful
- **Time-to-Fix**: Reduced by >40% due to clear guidance

---

## Related Documentation

- **[Agent Hierarchy](AGENT_HIERARCHY.md)** - Detailed agent roles and orchestration
- **[Data Flow](DATA_FLOW.md)** - How results move between components
- **[Progressive Disclosure](PROGRESSIVE_DISCLOSURE.md)** - Context management strategy
- **[ADRs](../adr/)** - Architecture decision records with rationale

---

**Next:** Explore [Agent Hierarchy](AGENT_HIERARCHY.md) to understand how skills orchestrate subagents.
