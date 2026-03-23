# ADR-0001: Skill-Based Architecture

**Status:** Accepted

**Date:** 2026-03-23

**Deciders:** Architecture Team

---

## Context

We need to organize a complex multi-agent code review system that includes:
- 5 distinct workflows (4 base + 1 meta-orchestrator)
- 250+ potential agents across all workflows
- .NET-specific analysis patterns
- Progressive disclosure to manage context
- Integration with Claude Code CLI

**Requirements:**
1. Workflows must be discoverable by Claude Code
2. Skills should be portable and shareable
3. Documentation should be co-located with implementation
4. Progressive disclosure must be supported
5. Should follow industry standards where possible

**Alternatives Considered:**

### Alternative 1: Monolithic Script
- Single Python/TypeScript script with all logic
- **Pros:** Simple deployment, single entry point
- **Cons:** Not discoverable by Claude, poor modularity, context management issues

### Alternative 2: Custom Plugin System
- Build proprietary plugin architecture
- **Pros:** Full control over implementation
- **Cons:** Reinventing wheel, non-standard, poor portability

### Alternative 3: Agent Skills Standard with Claude Code Skills
- Use `.claude/skills/` directory structure
- Follow Agent Skills Standard (agentskills.io)
- Leverage Claude Code's native skill discovery
- **Pros:** Standard, discoverable, portable, progressive disclosure built-in
- **Cons:** Must work within Claude Code constraints

---

## Decision

We will use the **Agent Skills Standard** with Claude Code's native `.claude/skills/` structure.

**Rationale:**

1. **Standards Compliance:** Follows Agent Skills Standard (agentskills.io) specification
2. **Inspiration from dotnet/skills:** Microsoft's official .NET skills project uses this pattern successfully
3. **Discovery:** Claude Code automatically discovers skills in `.claude/skills/`
4. **Progressive Disclosure:** Frontmatter → SKILL.md → References pattern is built-in
5. **Portability:** Skills can be shared, version controlled, and distributed as plugins
6. **Tooling Support:** Works with Claude Code CLI slash commands (`/fractal-review`)
7. **Community:** Growing ecosystem of skills following this standard

**Implementation:**

```
.claude/
├── agents/          # Custom subagent definitions
│   ├── fractal-architect.md
│   ├── temporal-prophet.md
│   └── personality-mediator.md
└── skills/          # Main workflows
    ├── fractal-review/
    │   ├── SKILL.md
    │   ├── references/
    │   └── templates/
    ├── time-travel-review/
    ├── personality-review/
    ├── democracy-review/
    ├── one-for-all/
    └── shared/      # Reusable .NET patterns
```

**Skill Structure (Agent Skills Standard):**

```yaml
---
name: fractal-review
description: |
  Hierarchical code review analyzing code at multiple levels.
  Use for architectural validation, security audits.
compatibility: Task, Grep, Read, Bash(git)
metadata:
  estimated-time: 15-30 minutes
---

# Skill Content

[Orchestration logic here]
```

---

## Consequences

### Positive

✅ **Discoverability**
- Skills automatically discovered by Claude Code
- Users can invoke with `/fractal-review` slash commands
- Claude AI can recommend appropriate skills based on context

✅ **Modularity**
- Each workflow is self-contained
- Shared utilities in `shared/` prevent duplication
- Easy to add/remove workflows without affecting others

✅ **Progressive Disclosure**
- Frontmatter loaded at startup (~50-100 tokens per skill)
- SKILL.md body loaded when invoked (~500-5000 tokens)
- References loaded on-demand (~2000+ tokens each)
- Prevents context window exhaustion

✅ **Portability**
- Skills can be packaged as plugins (plugin.json)
- Version controlled in git
- Can be distributed to teams or open-sourced

✅ **Standards-Based**
- Follows Agent Skills Standard specification
- Compatible with other tools adopting the standard
- Benefits from ecosystem improvements

✅ **Precedent**
- Microsoft's dotnet/skills uses this pattern successfully
- Proven architecture for complex agentic workflows

### Negative

⚠️ **Claude Code Dependency**
- Tightly coupled to Claude Code CLI
- Skills may not work in other environments without adaptation

⚠️ **Learning Curve**
- Team must learn Agent Skills Standard
- Frontmatter syntax and progressive disclosure patterns

⚠️ **Constraint Limitations**
- Must work within Claude Code constraints (no nested subagents, max 3 parallel)
- Can't directly control subagent execution

### Neutral

ℹ️ **File Organization**
- More files to manage (SKILL.md + references + templates)
- Clear structure but requires discipline to maintain

ℹ️ **Documentation Co-location**
- Documentation lives with skills (good for context, but files proliferate)

---

## Validation

**Success Criteria:**
- [ ] All 5 workflows discoverable by Claude Code
- [ ] Skills invokable via slash commands (`/fractal-review`)
- [ ] Progressive disclosure keeps token usage <15K per invocation
- [ ] Skills can be packaged and distributed as plugin

**Metrics to Track:**
- Skill discovery success rate (>90% correct skill selected)
- Token usage per invocation (<15K tokens)
- Time to add new workflow (<2 hours)

---

## Related Decisions

- [ADR-0002: Fractal Hierarchy Design](0002-fractal-hierarchy-design.md) - How to implement fractal pattern
- [ADR-0008: Progressive Disclosure Strategy](0008-progressive-disclosure-strategy.md) - Context management details

---

## References

- [Agent Skills Standard Specification](https://agentskills.io/specification)
- [Microsoft dotnet/skills Repository](https://github.com/dotnet/skills)
- [Claude Code Skills Documentation](https://code.claude.com/docs/en/skills)
- [Extend your coding agent with .NET Skills - .NET Blog](https://devblogs.microsoft.com/dotnet/extend-your-coding-agent-with-dotnet-skills/)

---

## Notes

This decision establishes the foundation for the entire project. All subsequent ADRs build upon this architectural choice.

The Agent Skills Standard is actively evolving (as of 2026), but is stable enough for production use. We should track updates to the standard and adapt as needed.
