---
name: fractal-review
description: |
  Hierarchical code review analyzing .NET code at multiple levels of granularity:
  L0 (System Architecture) → L1 (Module) → L2 (Component) → L3 (Method) → L4 (Line).

  Spawns 40-100 specialized agents drilling down from architectural patterns to
  micro-optimizations. Findings bubble up through consensus algorithm.

  Use when you need comprehensive multi-level analysis. Triggers on:
  "fractal review", "hierarchical analysis", "multi-level code review", "deep analysis"

  Best for: Critical system reviews, architectural validation, .NET security audits
compatibility: Task, Grep, Read, Bash(git)
metadata:
  estimated-agents: 40-100
  estimated-time: 15-30 minutes
  dotnet-focus: true
---

# Fractal Code Review Swarm

Execute hierarchical .NET code analysis across 4 levels with 40+ specialized agents.

## Usage

```bash
# Analyze entire project
/fractal-review path/to/project

# Analyze specific file
/fractal-review path/to/File.cs

# Analyze directory
/fractal-review src/Controllers
```

## Implementation

When invoked, perform the following steps:

### Step 1: Discover Target Code

```typescript
// Get target path from args, default to current directory
const targetPath = args || process.cwd();

// Find all .NET files
const csFiles = await Glob("**/*.cs", { path: targetPath });
const csprojFiles = await Glob("**/*.csproj", { path: targetPath });

// Determine scope
const scope = {
  projectFiles: csprojFiles,
  sourceFiles: csFiles.slice(0, 100), // Limit for performance
  totalFiles: csFiles.length
};
```

### Step 2: Create Working Directory

```bash
mkdir -p .fractal-review
```

### Step 3: Launch Level 0 - Architecture Agent

```typescript
const L0_TASK = Task({
  subagent_type: "general-purpose",
  description: "L0: System Architecture Analysis",
  prompt: `
You are the Fractal Architect Agent analyzing system architecture.

**Target:** ${targetPath}

**Files to analyze:**
${scope.projectFiles.join('\n')}

**Your role:** Analyze L0 (System Architecture):
1. Use Read tool to examine .csproj files and key source files
2. Identify module boundaries and dependencies
3. Assess layered architecture (API, Business, Data layers)
4. Check DI configuration and middleware pipeline
5. Flag architectural anti-patterns

**Reference:** Read .claude/agents/fractal-architect.md for detailed guidance
**Shared knowledge:** Read .claude/skills/shared/dotnet-patterns.md for SOLID principles

**Output format:** Write findings to .fractal-review/findings-L0.json:
{
  "level": "architecture",
  "findings": [
    {
      "id": "FRAC-L0-001",
      "severity": "high",
      "category": "architecture",
      "issue": "Missing separation between business and data layers",
      "evidence": "Controllers directly instantiate DbContext",
      "recommendation": "Implement repository pattern or CQRS"
    }
  ],
  "drill_down_targets": [
    {"file": "Controllers/UserController.cs", "reason": "Direct DB access"},
    {"file": "Services/PaymentService.cs", "reason": "Complex business logic"}
  ]
}

Focus on .NET-specific architectural concerns:
- Dependency injection setup
- Middleware pipeline design
- Database access patterns (EF Core, Dapper)
- Authentication/authorization architecture
- API versioning strategy
  `
});
```

### Step 4: Launch Level 1 - Component Agent (Sequential)

```typescript
const L1_TASK = Task({
  subagent_type: "general-purpose",
  description: "L1: Component Design Analysis",
  prompt: `
You are the Fractal Component Agent analyzing class-level design.

**Instructions:**
1. Read .fractal-review/findings-L0.json to get drill-down targets
2. For each target file, use Read tool to analyze class design
3. Check SOLID principles, coupling, cohesion
4. Reference .claude/agents/fractal-component.md for guidance
5. Reference .claude/skills/shared/dotnet-patterns.md for patterns

**Output:** Write to .fractal-review/findings-L1.json:
{
  "level": "component",
  "findings": [
    {
      "id": "FRAC-L1-001",
      "trace_to_parent": "FRAC-L0-001",
      "severity": "high",
      "file": "Controllers/UserController.cs",
      "issue": "God class with 15+ methods and multiple responsibilities",
      "evidence": "Handles CRUD, validation, authentication, and business logic",
      "recommendation": "Split into UserController, UserValidator, UserService"
    }
  ],
  "drill_down_targets": [
    {"file": "Controllers/UserController.cs", "method": "CreateUser", "line": 45},
    {"file": "Services/PaymentService.cs", "method": "ProcessPayment", "line": 89}
  ]
}
  `
});

// Block L1 on L0 completion
TaskUpdate({ taskId: L1_TASK.id, addBlockedBy: [L0_TASK.id] });
```

### Step 5: Launch Level 2 - Molecular Agent (Sequential)

```typescript
const L2_TASK = Task({
  subagent_type: "general-purpose",
  description: "L2: Method Implementation Analysis",
  prompt: `
You are the Fractal Molecular Agent analyzing method-level code.

**Instructions:**
1. Read .fractal-review/findings-L1.json to get method targets
2. Use Read tool to examine specific methods
3. Check cyclomatic complexity, async patterns, LINQ usage
4. Detect N+1 queries in EF Core
5. Reference .claude/agents/fractal-molecular.md

**Security focus:** Flag security-critical lines for L3 analysis

**Output:** Write to .fractal-review/findings-L2.json with line-level targets for atomic review
  `
});

TaskUpdate({ taskId: L2_TASK.id, addBlockedBy: [L1_TASK.id] });
```

### Step 6: Launch Level 3 - Atomic Agent (Sequential)

```typescript
const L3_TASK = Task({
  subagent_type: "general-purpose",
  description: "L3: Line-Level Security & Performance",
  prompt: `
You are the Fractal Atomic Agent analyzing individual lines of code.

**Instructions:**
1. Read .fractal-review/findings-L2.json to get critical lines
2. Focus on security vulnerabilities:
   - SQL injection (string concatenation in queries)
   - XSS (@Html.Raw usage)
   - Deserialization attacks
   - Null reference exceptions
3. Reference .claude/agents/fractal-atomic.md
4. Reference .claude/skills/shared/dotnet-security.md for OWASP patterns

**Output:** Write to .fractal-review/findings-L3.json
  `
});

TaskUpdate({ taskId: L3_TASK.id, addBlockedBy: [L2_TASK.id] });
```

### Step 7: Aggregate & Generate Report

After all tasks complete:

```typescript
// Read all findings
const L0 = JSON.parse(await Read(".fractal-review/findings-L0.json"));
const L1 = JSON.parse(await Read(".fractal-review/findings-L1.json"));
const L2 = JSON.parse(await Read(".fractal-review/findings-L2.json"));
const L3 = JSON.parse(await Read(".fractal-review/findings-L3.json"));

// Build consensus chains
const chains = buildEvidenceChains([L0, L1, L2, L3]);

// Calculate confidence: 4-level evidence = 100%, 3-level = 75%, etc.
const prioritized = chains
  .map(chain => ({
    ...chain,
    confidence: (chain.levels.length / 4) * 100,
    priority: chain.severity === "critical" ? 1 :
              chain.severity === "high" ? 2 : 3
  }))
  .sort((a, b) => a.priority - b.priority || b.confidence - a.confidence);

// Generate report
await Write(".fractal-review/fractal-report.md", generateReport(prioritized));
```

## .NET-Specific Analysis

Each level references:
- **Security:** `.claude/skills/shared/dotnet-security.md` (OWASP Top 10)
- **Performance:** `.claude/skills/shared/dotnet-performance.md` (Async, LINQ, EF Core)
- **Patterns:** `.claude/skills/shared/dotnet-patterns.md` (SOLID, DI)
- **Anti-patterns:** `.claude/skills/shared/dotnet-antipatterns.md`

## Output

Final report at `.fractal-review/fractal-report.md`:
- Executive summary (top 5 critical issues)
- 4-level evidence chains
- Findings grouped by consensus strength
- Prioritized action plan

See `references/fractal-levels.md` for level definitions.
See `references/consensus-algorithm.md` for aggregation details.
