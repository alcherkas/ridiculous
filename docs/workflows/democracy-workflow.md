# Distributed Democracy Code Review Workflow

**Type:** Democratic code review with voting, campaigns, debates, and judicial oversight
**Estimated Agents:** 120-150
**Estimated Duration:** 30-60 minutes
**Best For:** Consensus building, controversial decisions, democratic validation

---

## Overview

The Distributed Democracy Review conducts code review through a **democratic process** involving 100+ citizen reviewers with diverse expertise. The workflow includes:

1. **Citizen Generation** - 100 reviewers with varied expertise
2. **Initial Voting** - Citizens vote on code quality dimensions
3. **Campaign Phase** - Pro/con campaigns for controversial issues
4. **Debate** - Structured debates moderated by debate agents
5. **Referendum** - Citizens vote again with full context
6. **Supreme Court** - Judicial review for close votes

---

## Phase 1: Citizen Generation

**Purpose:** Create diverse reviewer population

**Citizen Profile:**
```typescript
interface Citizen {
  id: number;                    // 0-99
  level: 'junior' | 'mid' | 'senior' | 'architect';
  specialties: string[];         // e.g., ['security', 'performance']
  stance: 'conservative' | 'moderate' | 'progressive';
  expertise_weight: number;      // 1-8 based on level + specialties
}
```

**Distribution:**
- Junior (25%): Weight 1-2
- Mid (40%): Weight 2-3
- Senior (25%): Weight 3-5
- Architect (10%): Weight 5-8

**Example Generation:**
```json
{
  "id": 42,
  "level": "senior",
  "specialties": ["security", "async"],
  "stance": "conservative",
  "expertise_weight": 5.5
}
```

---

## Phase 2: Initial Voting

**Purpose:** Gather unbiased initial opinions

**Voting Dimensions:**
Each citizen votes 1-10 on:
- **Security**: How secure is the code?
- **Performance**: How performant?
- **Maintainability**: How maintainable?
- **Testability**: How testable?
- **Style**: How well-styled?

**Vote Format:**
```json
{
  "citizen_id": 42,
  "votes": {
    "security": 3,        // Low score - security concerns
    "performance": 7,     // Good performance
    "maintainability": 6, // Acceptable
    "testability": 4,     // Poor testability
    "style": 8            // Well-styled
  },
  "concerns": ["SQL injection risk", "Missing tests"]
}
```

**Aggregation:**
```typescript
function aggregateVotes(votes: Vote[]): AggregateResult {
  for (const dimension of ['security', 'performance', ...]) {
    const scores = votes.map(v => v.votes[dimension] * v.expertise_weight);
    const mean = sum(scores) / sum(weights);
    const variance = calculateVariance(scores);

    results[dimension] = {
      mean,
      variance,
      controversial: variance > 4.0  // High variance = controversial
    };
  }

  return results;
}
```

**Output:** `initial-votes.json` with aggregated results and controversial issues

---

## Phase 3: Campaign Phase

**Purpose:** Advocate for/against controversial issues

**Trigger:** Issues with variance > 4.0 (significant disagreement)

**Campaign Structure:**

**Pro Campaign:**
```markdown
## Issue: Add Repository Pattern Abstraction

### Argument
Repository pattern provides:
- Better testability through mocking
- Separation of concerns (data access isolated)
- Follows Dependency Inversion Principle
- Industry standard pattern

### Evidence
- Microsoft documentation recommends it
- Easy to mock IRepository<T>
- Existing codebase uses repositories elsewhere

### Call to Action
Vote YES for architectural consistency and testability
```

**Con Campaign:**
```markdown
## Issue: Add Repository Pattern Abstraction

### Argument
Repository pattern is unnecessary:
- Entity Framework Core IS a repository (Unit of Work + Repository)
- Added complexity without clear benefit
- More files to maintain
- YAGNI - we don't need abstraction yet

### Evidence
- Simple CRUD operations don't need extra layer
- No evidence of multiple data sources
- EF Core already mockable with InMemoryDatabase

### Call to Action
Vote NO to avoid over-engineering
```

---

## Phase 4: Debate

**Purpose:** Structured argument and counter-argument

**Debate Format:**

```
Round 1: Opening Statements
├─ Pro Campaign (2 minutes / 500 tokens)
│   Present main arguments
│
├─ Con Campaign (2 minutes / 500 tokens)
│   Present counter-arguments
│
└─ Fact-Checker validates claims

Round 2: Rebuttals
├─ Pro Rebuttal (1 minute / 250 tokens)
│   Address Con arguments
│
└─ Con Rebuttal (1 minute / 250 tokens)
    Address Pro arguments
```

**Moderator Role:**
- Enforce time limits
- Ensure civility
- Call for fact-checking
- Summarize key points

**Fact-Checker Role:**
- Validate technical claims
- Check documentation references
- Flag exaggerations

**Example Fact-Check:**
```markdown
## Claim Verification

**Pro Claim:** "Microsoft recommends Repository pattern"
- **Status:** PARTIALLY TRUE
- **Evidence:** Older docs recommend it, newer docs show alternatives
- **Nuance:** Context-dependent recommendation

**Con Claim:** "EF Core is already a repository"
- **Status:** TRUE
- **Evidence:** EF Core implements Unit of Work + Repository patterns
```

---

## Phase 5: Referendum

**Purpose:** Vote again with full context

**Citizens now have:**
- Initial votes and results
- Pro campaign materials
- Con campaign materials
- Debate transcript
- Fact-check results

**Vote Changes:**
```json
{
  "citizen_id": 42,
  "initial_vote": "against",
  "referendum_vote": "for",
  "reason": "Pro campaign's testability argument convinced me"
}
```

**Expected Outcomes:**
- Some citizens change votes after campaigns
- Swing voters (~10-15%) influenced by debates
- Most (~85%) stick to initial position

---

## Phase 6: Supreme Court

**Purpose:** Resolve close votes through judicial review

**Trigger:** Votes with <60% consensus

**Supreme Court Panel:** 3 justices

**Process:**
1. Review evidence from both sides
2. Apply constitutional principles:
   - SOLID principles are foundational law
   - Security is non-negotiable
   - Performance must be justified
   - Maintainability over cleverness
3. Issue ruling with rationale
4. Optional dissenting opinion

**Example Ruling:**
```markdown
# Supreme Court Ruling: Repository Pattern Case

**Plaintiff:** Pro-Repository Campaign (48%)
**Defendant:** Anti-Repository Campaign (52%)
**Vote:** 52-48 (too close, escalated to Court)

## Majority Opinion (2 justices)

After reviewing evidence and applying constitutional principles, the Court UPHOLDS
the status quo (no repository pattern).

**Reasoning:**
1. Simplicity Principle: Current EF Core usage is simpler
2. YAGNI Doctrine: No evidence of multiple data sources
3. Testability achieved through InMemoryDatabase
4. Burden of proof on pattern advocates not met

**Precedent:** Repository pattern justified only when:
- 3+ data sources exist
- Complex query logic needs isolation
- Team explicitly requests abstraction

---

## Dissenting Opinion (1 justice)

I respectfully dissent. Testability and Dependency Inversion Principle support
repository pattern even with single data source.

**Reasoning:**
- Mocking DbContext is awkward
- IRepository<T> is cleaner interface
- Future-proofing is prudent

**Conclusion:** Would rule in favor of Pro-Repository Campaign

---

## Final Ruling

UPHELD: Status quo (no repository pattern)
CONDITION: Revisit if conditions change (multiple data sources)
CONFIDENCE: 6/10 (close decision, team should discuss)
```

---

## Vote Weighting & Aggregation

### Expertise Weighting

```typescript
const weights = {
  junior: 1,
  mid: 2,
  senior: 3,
  architect: 5
};

// Specialty boost
if (issue.category === citizen.specialty) {
  weight *= 1.5;  // Expert in relevant domain
}

// Example:
// Senior developer (weight 3) voting on security issue
// Has security specialty → weight becomes 3 * 1.5 = 4.5
```

### Weighted Vote Calculation

```typescript
function calculateWeightedVote(votes: Vote[]): WeightedResult {
  let totalForWeighted = 0;
  let totalAgainstWeighted = 0;
  let totalWeight = 0;

  for (const vote of votes) {
    const weight = calculateWeight(vote.citizen);
    totalWeight += weight;

    if (vote.decision === 'for') {
      totalForWeighted += weight;
    } else {
      totalAgainstWeighted += weight;
    }
  }

  return {
    for_percentage: (totalForWeighted / totalWeight) * 100,
    against_percentage: (totalAgainstWeighted / totalWeight) * 100,
    confidence: calculateConfidence(votes)
  };
}
```

---

## Execution Flow

```
Phase 1: Citizen Generation (Single Task)
  └─ Generate 100 citizens → citizens.json

Phase 2: Initial Voting (33 batches of 3 citizens)
  ├─ Batch 1: Citizens 0-2 (parallel)
  ├─ Batch 2: Citizens 3-5 (parallel, blocked_by: Batch 1)
  ...
  └─ Batch 33: Citizen 99 (blocked_by: Batch 32)

Phase 3: Vote Aggregation
  └─ Aggregate all votes → controversial-issues.json

Phase 4: Campaign Phase (For top 5 issues)
  ├─ Pro Campaign Issue 1
  ├─ Con Campaign Issue 1
  ...
  └─ Con Campaign Issue 5

Phase 5: Debate Phase (For top 3 issues)
  ├─ Moderator: Issue 1
  ├─ Moderator: Issue 2
  └─ Moderator: Issue 3

Phase 6: Referendum (33 batches again)
  └─ Citizens vote with full context

Phase 7: Supreme Court (If needed)
  └─ Review close votes → final rulings

Output: democracy-report.md
```

**Duration:**
- Phase 1-2: ~15 minutes (citizen voting)
- Phase 3-5: ~10 minutes (campaigns/debates)
- Phase 6: ~10 minutes (referendum)
- Phase 7: ~5 minutes (court)
- Total: ~40 minutes

---

## Report Format

**Output:** `democracy-report.md`

```markdown
# Distributed Democracy Code Review Report

**Date:** 2026-03-23
**Citizens:** 100
**Participation:** 97%
**Controversial Issues:** 5
**Debates:** 3
**Supreme Court Cases:** 2

---

## Democratic Summary

| Dimension         | Score | Variance | Status        |
|-------------------|-------|----------|---------------|
| Security          | 3.2   | 5.8      | CONTROVERSIAL |
| Performance       | 7.4   | 1.2      | CONSENSUS     |
| Maintainability   | 5.8   | 4.5      | CONTROVERSIAL |
| Testability       | 4.1   | 6.2      | CONTROVERSIAL |
| Style             | 8.2   | 0.8      | CONSENSUS     |

---

## Supermajority Decisions (>75% Consensus)

### 1. Fix SQL Injection Vulnerability

**Vote:** 97 for, 3 against (97% consensus)
**Weighted:** 98.2% for

**Unanimous concerns:** All expertise levels agree this is critical

**Decision:** IMMEDIATE ACTION REQUIRED

---

## Contested Issues

### Issue: Add Repository Pattern Abstraction

**Initial Vote:** 52% for, 48% against (CONTROVERSIAL)

**Campaign Results:**
- Pro: Strong testability argument
- Con: YAGNI, EF Core sufficient
- Swing voters: 12 citizens changed position

**Referendum Vote:** 48% for, 52% against

**Supreme Court:** UPHELD status quo (no repository pattern)
**Condition:** Revisit if 3+ data sources emerge

---

## Citizen Participation Analysis

- Most Active: Citizens #12, #45, #78 (changed votes after debates)
- Swing Voters: 12 citizens (12%)
- Consistent: 85 citizens (85%)
- Abstentions: 3 citizens (3%)

---

## Recommendations (By Democratic Mandate)

### Priority 1: Supermajority (>75%)
1. Fix SQL injection (97% mandate)
2. Add input validation (82% mandate)

### Priority 2: Majority (60-75%)
3. Improve error handling (68%)
4. Add integration tests (63%)

### Priority 3: Contested (<60%)
5. Repository pattern - REJECTED (48%)

---

## Lessons from Democracy

**What Democracy Validated:**
- Security issues have universal agreement
- Simple fixes get supermajority support

**What Democracy Contested:**
- Architectural patterns (legitimate trade-offs)
- Balance between simplicity and future-proofing

**Democratic Process Value:**
- Forced explicit discussion of trade-offs
- Multiple expertise levels provided balanced view
- Campaigns surfaced arguments not obvious initially
```

---

## .NET-Specific Democratic Considerations

**Constitutional Principles (.NET Context):**
- SOLID principles
- Security-first (OWASP Top 10)
- Performance justified by data
- Framework idioms preferred

**Voting Biases:**
- Junior devs: Favor simplicity, established patterns
- Senior devs: Favor flexibility, future-proofing
- Architects: Favor consistency, architecture
- Security specialists: Always favor defense-in-depth

---

## Usage Examples

### Example 1: Major Architectural Decision

```bash
/democracy-review src/
```

**Use Case:** Deciding between EF Core vs Dapper for data access
**Output:** Democratic vote with campaigns, debates, and judicial review

### Example 2: Controversial Refactor

```bash
/democracy-review src/PaymentService.cs
```

**Use Case:** Should we refactor to microservices?
**Output:** 100 citizens debate pros/cons, vote on recommendation

---

## Integration with Other Workflows

**With Fractal:** Democracy votes on fractal findings

**With Temporal:** Historical data informs democratic debates

**With Personality:** 12 personalities act as campaign leaders

---

## Validation Criteria

- [ ] Citizen generation creates diverse profiles
- [ ] Expertise weighting affects outcomes measurably
- [ ] Controversial issues trigger campaigns/debates
- [ ] Supreme Court resolves <10% of votes
- [ ] Democratic process completes in <60 minutes

---

## Related Documentation

- **[ADR-0005: Democratic Voting Mechanism](../adr/0005-democratic-voting-mechanism.md)**
- **[Agent Hierarchy](../architecture/AGENT_HIERARCHY.md)**
