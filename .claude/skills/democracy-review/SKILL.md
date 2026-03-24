---
name: democracy-review
description: |
  Democratic code review with 100+ citizen reviewers, voting, campaigns, debates,
  and supreme court appeals. Expertise-weighted voting with structured democratic process.

  Use for consensus building, controversial decisions, democratic validation.
  Triggers on: "democracy", "voting", "consensus", "crowdsourced review"
compatibility: Task, Grep, Read, Bash
metadata:
  estimated-agents: 120-150
  estimated-time: 30-60 minutes
  dotnet-focus: true
---

# Distributed Democracy Code Review

100+ citizen reviewers vote democratically on code changes. Full democratic process.

## Usage

```bash
/democracy-review path/to/code
```

## Implementation

### Phase 1: Generate Citizen Profiles

```typescript
// Generate 100 diverse citizens
const citizens = generateCitizens({
  distribution: {
    junior: 25,    // 1-3 years, weight: 0.5
    mid: 40,       // 4-7 years, weight: 1.0
    senior: 25,    // 8-15 years, weight: 1.5
    principal: 10  // 15+ years, weight: 2.0
  },
  specialties: [
    "security", "performance", "architecture", "testing",
    "domain", "devops", "ui", "data", "ai", "infra"
  ]
});

// Write to .democracy-review/citizens.json
// Each citizen has: id, level, specialty, expertise_weight, bias_profile
```

### Phase 2: Initial Voting (Batched)

Due to max 3 parallel constraint, run 34 sequential batches (100 citizens / 3 ≈ 34):

```typescript
// Batch 1 (Citizens 1-3)
const votingBatch1 = [1, 2, 3].map(citizenId => {
  const citizen = citizens[citizenId];

  return Task({
    subagent_type: "general-purpose",
    description: `Citizen ${citizenId} voting`,
    prompt: `
You are Citizen Reviewer #${citizenId}.

**Your Profile:**
- Level: ${citizen.level}
- Specialty: ${citizen.specialty}
- Years: ${citizen.years}
- Expertise Weight: ${citizen.weight}

**Mission:** Review code and vote on findings.

**Instructions:**
1. Read target code files using Read tool
2. Reference .claude/agents/democracy-citizen.md for citizen framework
3. If specialty is security, read .claude/skills/shared/dotnet-security.md
4. If specialty is performance, read .claude/skills/shared/dotnet-performance.md

**Vote on each finding:**
- APPROVE: Issue is valid
- REJECT: Issue is not valid
- ABSTAIN: Don't have expertise to judge

Output to .democracy-review/vote-${citizenId}.json:
{
  "citizen_id": ${citizenId},
  "expertise": {...},
  "votes": [
    {
      "finding_id": "SEC-001",
      "vote": "APPROVE",
      "confidence": 0.95,
      "reasoning": "SQL injection is critical vulnerability"
    }
  ]
}
    `
  });
});

// Repeat for batches 2-34...
// Block each batch on previous batch completion
```

### Phase 3: Aggregate Votes & Detect Controversy

```typescript
const moderator = Task({
  subagent_type: "general-purpose",
  description: "Moderator: Aggregate votes",
  prompt: `
You are the Democracy Moderator Agent.

**Mission:** Aggregate 100 citizen votes and detect controversial issues.

**Instructions:**
1. Read all 100 vote files (.democracy-review/vote-*.json)
2. Read .claude/agents/democracy-moderator.md

**Voting Algorithm:**
For each finding:
  weighted_score = sum(vote.confidence × citizen.expertise_weight)
  consensus = weighted_score / total_weight

  if consensus > 0.7: AUTO_APPROVE
  else if consensus < 0.3: AUTO_REJECT
  else: CONTROVERSIAL (flag for debate)

**Output:** Write to .democracy-review/voting-results.json:
{
  "auto_approved": [list of findings],
  "auto_rejected": [list of findings],
  "controversial": [
    {
      "finding_id": "ARCH-042",
      "vote_percentage": 0.52,
      "for": 54,
      "against": 46,
      "variance": 0.31,
      "reason": "Repository pattern - split opinion"
    }
  ]
}
  `
});

// Block moderator on all citizen votes
TaskUpdate({
  taskId: moderator.id,
  addBlockedBy: allCitizenTasks.map(t => t.id)
});
```

### Phase 4: Campaign Phase (Top 5 Controversial)

```typescript
const campaigns = topControversial.slice(0, 5).map(issue => {
  const proCampaign = Task({
    subagent_type: "general-purpose",
    description: `Pro campaign: ${issue.finding_id}`,
    prompt: `
You are running a PRO campaign for finding ${issue.finding_id}.

**Issue:** ${issue.description}

**Mission:** Build strongest case FOR accepting this finding.

**Instructions:**
1. Compile evidence from code
2. Reference .NET best practices
3. Show examples of similar issues causing bugs
4. Calculate impact if ignored

Output to .democracy-review/campaign-${issue.finding_id}-pro.json
    `
  });

  const conCampaign = Task({
    subagent_type: "general-purpose",
    description: `Con campaign: ${issue.finding_id}`,
    prompt: `
You are running a CON campaign for finding ${issue.finding_id}.

**Mission:** Build strongest case AGAINST accepting this finding.

**Instructions:**
1. Show why concern is overblown
2. Demonstrate performance/complexity costs
3. Reference YAGNI principle
4. Calculate cost of implementation

Output to .democracy-review/campaign-${issue.finding_id}-con.json
    `
  });

  return [proCampaign, conCampaign];
});
```

### Phase 5: Debate Phase (Top 3)

```typescript
const debates = topControversial.slice(0, 3).map(issue => {
  return Task({
    subagent_type: "general-purpose",
    description: `Debate: ${issue.finding_id}`,
    prompt: `
You are moderating a structured debate on ${issue.finding_id}.

**Debate Protocol:**
1. Read pro campaign: .democracy-review/campaign-${issue.finding_id}-pro.json
2. Read con campaign: .democracy-review/campaign-${issue.finding_id}-con.json

**Round 1: Opening Statements**
- Pro side: Present strongest 3 arguments
- Con side: Present strongest 3 arguments

**Round 2: Rebuttals**
- Fact-check opposing claims
- Challenge weak arguments
- Provide counter-evidence

**Output:** Write to .democracy-review/debate-${issue.finding_id}.md:

# Debate Transcript: ${issue.finding_id}

## Pro Opening
1. [Argument 1]
2. [Argument 2]
3. [Argument 3]

## Con Opening
1. [Argument 1]
2. [Argument 2]
3. [Argument 3]

## Pro Rebuttal
[Responses to Con arguments]

## Con Rebuttal
[Responses to Pro arguments]

## Moderator Summary
[Balanced assessment]
    `
  });
});
```

### Phase 6: Referendum (Re-vote with Context)

```typescript
// Run another 34 batches of 3 citizens
// This time they have access to campaigns and debates
const referendumBatch = citizens.map(citizen => {
  return Task({
    subagent_type: "general-purpose",
    description: `Citizen ${citizen.id} referendum`,
    prompt: `
You are Citizen #${citizen.id} voting in the REFERENDUM.

**Context Available:**
- Read .democracy-review/voting-results.json (initial votes)
- Read .democracy-review/campaign-*-pro.json (pro arguments)
- Read .democracy-review/campaign-*-con.json (con arguments)
- Read .democracy-review/debate-*.md (full debates)

**Instructions:**
1. Review all evidence
2. Vote again with full context
3. You may change your vote based on new information

Output to .democracy-review/referendum-${citizen.id}.json
    `
  });
});
```

### Phase 7: Supreme Court Appeals (<55% Consensus)

```typescript
const supremeCourt = Task({
  subagent_type: "general-purpose",
  description: "Supreme Court: Final ruling",
  prompt: `
You are the Supreme Court of Code Review (3-justice panel).

**Cases for Review:**
[Issues with <55% consensus after referendum]

**Instructions:**
1. Read all referendum votes
2. Read all debate transcripts
3. Read .claude/agents/democracy-supreme-court.md

**Constitutional Principles to Apply:**
1. Security Amendment: Security issues must be fixed (strict scrutiny)
2. Performance Clause: Optimizations need measurement (rational basis)
3. Maintainability Doctrine: Readability > cleverness
4. SOLID Charter: Principles applied contextually
5. Testability Right: Code must be testable

**For each case, issue judicial opinion:**

## SUPREME COURT OPINION

**Case:** Democracy v. Finding ARCH-042 (Repository Pattern)

**Question:** Whether adding Repository pattern is justified.

**Vote:** 5-4 REJECTED

**Majority Opinion:**
[Detailed reasoning applying constitutional principles]

**Dissent:**
[Alternative viewpoint]

**Final Ruling:** APPROVED / REJECTED / CONDITIONAL

Output to .democracy-review/democracy-report.md
  `
});

// Block supreme court on all referendum votes
TaskUpdate({
  taskId: supremeCourt.id,
  addBlockedBy: referendumBatch.map(t => t.id)
});
```

### Phase 8: Generate Final Report

Final report includes:
- Executive summary
- Auto-approved findings (>70% consensus)
- Auto-rejected findings (<30% consensus)
- Debated issues with campaign summaries
- Supreme Court rulings
- Voting analytics and demographics
- Minority opinions

## .NET Constitutional Principles

The Supreme Court applies these principles:

1. **Security First** - Security vulnerabilities always fixed (OWASP Top 10)
2. **Data Over Opinion** - Performance claims require profiling data
3. **SOLID Principles** - Foundation of good .NET architecture
4. **Maintainability** - Team readability > individual cleverness
5. **Testability** - Code must be unit testable

References:
- `.claude/skills/shared/dotnet-security.md`
- `.claude/skills/shared/dotnet-performance.md`
- `.claude/skills/shared/dotnet-patterns.md`

See `references/voting-system.md` for weighted voting algorithm.
See `references/debate-protocol.md` for debate structure.
See `references/dispute-resolution.md` for Supreme Court process.
