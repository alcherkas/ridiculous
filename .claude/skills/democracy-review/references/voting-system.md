# Democratic Voting System

Expertise-weighted voting mechanism for 100+ citizen reviewers.

## Citizen Generation

### Distribution
- **Junior (25%)**: 1-3 years experience, weight = 0.5
- **Mid (40%)**: 4-7 years experience, weight = 1.0
- **Senior (25%)**: 8-15 years experience, weight = 1.5
- **Principal (10%)**: 15+ years experience, weight = 2.0

### Specialties
Each citizen has 1-2 specialties:
- Security, Performance, Architecture, Testing, Domain Logic, DevOps, UI/UX, Data, AI/ML, Infrastructure

### Bias Profiles
- **Conservative vs Progressive:** 0.0-1.0 scale
- **Academic vs Pragmatic:** 0.0-1.0 scale
- **Perfectionist vs Pragmatist:** 0.0-1.0 scale

## Voting Mechanics

### Vote Options
- **APPROVE**: Issue is valid and should be addressed
- **REJECT**: Issue is not valid or not important
- **ABSTAIN**: Don't have expertise to judge

### Confidence Levels
Each vote includes confidence: 0.0-1.0

```json
{
  "citizen_id": "C042",
  "finding_id": "SEC-007",
  "vote": "APPROVE",
  "confidence": 0.95,
  "reasoning": "SQL injection is critical security vulnerability"
}
```

## Weighted Aggregation

### Formula

```typescript
function calculateConsensus(finding, votes) {
  let totalWeight = 0;
  let approvalWeight = 0;

  votes.forEach(vote => {
    if (vote.vote === "ABSTAIN") return;

    const citizen = getCitizen(vote.citizen_id);
    const weight = citizen.expertise_weight * vote.confidence;

    // Specialty bonus
    if (citizen.specialty === finding.category) {
      weight *= 1.5; // 50% bonus for domain expertise
    }

    totalWeight += weight;
    if (vote.vote === "APPROVE") {
      approvalWeight += weight;
    }
  });

  return approvalWeight / totalWeight; // 0.0 to 1.0
}
```

### Consensus Tiers
- **>70%**: Auto-approve (strong consensus)
- **40-70%**: Controversial (flag for debate)
- **<40%**: Auto-reject (weak support)

## Controversy Detection

### Variance Calculation

High variance indicates polarized opinions:

```typescript
function detectControversy(votes) {
  const values = votes
    .filter(v => v.vote !== "ABSTAIN")
    .map(v => v.vote === "APPROVE" ? 1 : 0);

  const mean = values.reduce((a, b) => a + b) / values.length;
  const variance = values
    .map(v => Math.pow(v - mean, 2))
    .reduce((a, b) => a + b) / values.length;

  return {
    variance,
    isControversial: variance > 0.2 // High disagreement
  };
}
```

### Controversy Threshold
- **Variance > 0.25**: Highly controversial → Supreme Court
- **Variance 0.15-0.25**: Moderately controversial → Debate
- **Variance < 0.15**: Low controversy → Accept result

## Specialty Weighting

### Security Issues
- Security specialists: 2.0× weight
- Others: 1.0× weight

### Performance Issues
- Performance specialists: 2.0× weight
- Architecture specialists: 1.5× weight
- Others: 1.0× weight

### Architecture Issues
- Architecture specialists: 2.0× weight
- Principal level: 1.5× weight
- Others: 1.0× weight

## Democratic Process Flow

```
1. Initial Vote
   ↓
2. Calculate Consensus
   ↓
3a. >70% → Auto-Approve
3b. <40% → Auto-Reject
3c. 40-70% → Controversial
   ↓
4. Campaign Phase (Pro/Con arguments)
   ↓
5. Debate Phase (Structured discussion)
   ↓
6. Referendum (Vote again with context)
   ↓
7a. >60% → Accept
7b. <40% → Reject
7c. 40-60% → Supreme Court Appeal
   ↓
8. Supreme Court Ruling (Final decision)
```

## Electoral College Bonus

To prevent tyranny of the majority, principal-level citizens get electoral college bonus:

```typescript
if (citizen.level === "principal" && finding.category === citizen.specialty) {
  weight *= 2.0; // Deep expertise counts heavily
}
```

## Example Calculation

**Finding:** SQL Injection in UserController.cs:45

**Votes:**
- 80 citizens vote APPROVE (avg confidence: 0.9)
- 15 citizens vote REJECT (avg confidence: 0.4)
- 5 abstain

**Expertise:**
- 10 security specialists (8 approve, 2 reject)
- 90 general reviewers (72 approve, 13 reject, 5 abstain)

**Calculation:**
```
Security specialists approving: 8 × 1.5 (expertise) × 2.0 (specialty) × 0.95 (confidence) = 22.8
Security specialists rejecting: 2 × 1.5 × 2.0 × 0.4 = 2.4
General approving: 72 × 1.0 × 0.9 = 64.8
General rejecting: 13 × 1.0 × 0.4 = 5.2

Total approval weight: 22.8 + 64.8 = 87.6
Total rejection weight: 2.4 + 5.2 = 7.6
Total weight: 95.2

Consensus: 87.6 / 95.2 = 92% APPROVE
```

**Result:** STRONG CONSENSUS → Auto-approve, immediate action
