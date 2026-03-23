# ADR-0005: Democratic Voting Mechanism

**Status:** Accepted

**Date:** 2026-03-23

---

## Context

The Distributed Democracy Review needs to conduct code review with 100+ citizen agents in a fair, transparent way that:
- Represents diverse expertise levels (junior to architect)
- Weights votes by expertise (not all votes equal)
- Handles controversial decisions through structured debate
- Provides judicial oversight for close votes

**Alternatives Considered:**

1. **Simple Majority Vote**: All citizens vote equally → Ignores expertise
2. **Dictator Model**: Single expert decides → No democracy, no consensus
3. **Expertise-Weighted Democracy**: Votes weighted by expertise + debate + appeals

---

## Decision

Implement **Expertise-Weighted Democratic Process** with 6 phases:

### Phase 1: Citizen Generation
Generate 100 synthetic citizens with diverse profiles:
```typescript
{
  id: 42,
  level: "junior" | "mid" | "senior" | "architect",
  specialties: ["security", "performance", ...],
  expertise_weight: 1-8 (based on level + specialties)
}
```

### Phase 2: Initial Voting
Each citizen votes on 5 dimensions (security, performance, maintainability, testability, style)

**Weighted Aggregation:**
```typescript
weighted_score = sum(vote.score * citizen.expertise_weight) / total_weight
```

### Phase 3: Campaign Phase
For top 5 controversial issues (high variance):
- **Pro Campaign**: Argues for change
- **Con Campaign**: Argues against change
- Generate evidence, talking points

### Phase 4: Debate
For top 3 issues:
- **Moderator** orchestrates structured debate
- **Fact-Checker** validates claims
- 2 rounds: Opening statements + rebuttals

### Phase 5: Referendum
Citizens vote again with full context (campaign materials + debate transcripts)

### Phase 6: Supreme Court
For close votes (<60% consensus):
- **3-Justice Panel** reviews evidence
- Applies constitutional principles (SOLID, security-first, etc.)
- Issues binding ruling

---

## Consequences

### Positive

✅ **Democratic Legitimacy**: 100+ reviewers provide consensus
✅ **Expertise Weighting**: Senior opinions carry more weight (but juniors still heard)
✅ **Transparency**: All votes, debates, rulings are documented
✅ **Controversy Handling**: Structured process for contentious decisions
✅ **Prevents Filibusters**: Time limits on debates, supermajority for closure

### Negative

⚠️ **Execution Time**: 6 phases with 100+ agents = 30-60 minutes
⚠️ **Complexity**: Most complex workflow (voting + campaigns + debates + appeals)
⚠️ **Synthetic Diversity**: 100 "citizens" are AI-generated, not real humans

---

## Voting Mechanism Details

**Expertise Weights:**
```typescript
const weights = {
  junior: 1,
  mid: 2,
  senior: 3,
  architect: 5
};

// Specialty boost (e.g., security expert voting on security issue)
if (issue.category === citizen.specialty) {
  weight *= 1.5;
}
```

**Controversy Detection:**
```typescript
const variance = calculateVariance(votes);
if (variance > 4.0) {
  triggerCampaignPhase(issue);
}
```

**Filibuster Prevention:**
```typescript
const MAX_DEBATE_ROUNDS = 2;
const MAX_STATEMENT_TOKENS = 500;

if (consensus > 0.75) {  // 75% supermajority
  closeDebate();  // No need for further discussion
}
```

---

## Example Democratic Process

**Issue**: Add Repository Pattern Abstraction

**Phase 1**: 100 citizens generated (25 junior, 40 mid, 25 senior, 10 architect)

**Phase 2**: Initial votes
- For: 52 (weighted: 48.5%)
- Against: 48 (weighted: 51.5%)
- Variance: 6.2 (HIGH - controversial!)

**Phase 3**: Campaigns launched
- Pro: "Better testability, follows DIP"
- Con: "Over-engineering, EF Core already abstracts"

**Phase 4**: Debate moderated
- Pro opening, Con opening
- Fact-check: Both claims validated
- Rebuttals

**Phase 5**: Referendum votes
- For: 47 (weighted: 46%)
- Against: 53 (weighted: 54%)
- Close vote → Supreme Court

**Phase 6**: Supreme Court ruling
- Reviewed evidence from both sides
- **Ruling**: Uphold status quo (no repository pattern)
- **Rationale**: Current scale doesn't justify abstraction
- **Note**: Revisit if 3+ data sources emerge

---

## Related Decisions

- [ADR-0001: Skill-Based Architecture](0001-skill-based-architecture.md)
- [ADR-0006: Conflict Resolution](0006-conflict-resolution-algorithm.md)

---

## Validation

- [ ] Citizen generation creates diverse profiles
- [ ] Expertise weighting affects outcomes measurably
- [ ] Controversial issues trigger campaigns/debates
- [ ] Supreme Court resolves <10% of total votes
- [ ] Democratic process completes in <60 minutes
