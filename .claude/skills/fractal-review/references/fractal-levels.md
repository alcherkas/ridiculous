# Fractal Analysis Levels

Hierarchical code review from system architecture down to individual lines.

## Level 0: System Architecture

**Agent:** fractal-architect.md

**Scope:** Entire codebase, project structure

**Focus:**
- Module boundaries and dependencies
- Layered architecture (Presentation, Business, Data)
- Cross-cutting concerns (logging, caching, auth)
- Dependency injection configuration
- Middleware pipeline design

**Output:** Architectural findings + drill-down targets for L1

**Example Finding:**
```json
{
  "id": "FRAC-L0-001",
  "severity": "high",
  "issue": "No clear separation between business and data layers",
  "evidence": "Controllers directly instantiate DbContext",
  "drill_down_targets": ["Controllers/UserController.cs"]
}
```

---

## Level 1: Component Design

**Agent:** fractal-component.md

**Scope:** Individual classes and components

**Focus:**
- SOLID principles compliance
- Class responsibilities and cohesion
- Coupling between components
- Interface design
- Design pattern usage

**Output:** Component-level findings + method targets for L2

**Example Finding:**
```json
{
  "id": "FRAC-L1-002",
  "trace_to_parent": "FRAC-L0-001",
  "severity": "high",
  "issue": "God class with 15+ responsibilities",
  "evidence": "UserController handles CRUD, validation, auth, and business logic",
  "drill_down_targets": ["UserController.CreateUser", "UserController.ValidateUser"]
}
```

---

## Level 2: Method Implementation

**Agent:** fractal-molecular.md

**Scope:** Individual methods

**Focus:**
- Cyclomatic complexity
- Async/await patterns
- LINQ efficiency (multiple enumeration)
- EF Core N+1 query detection
- Error handling patterns

**Output:** Method-level findings + critical lines for L3

**Example Finding:**
```json
{
  "id": "FRAC-L2-003",
  "trace_to_parent": "FRAC-L1-002",
  "severity": "critical",
  "issue": "Method constructs SQL with string concatenation",
  "evidence": "CreateUser() builds query string directly",
  "drill_down_targets": ["UserController.cs:45", "UserController.cs:47"]
}
```

---

## Level 3: Line-Level Analysis

**Agent:** fractal-atomic.md

**Scope:** Individual lines of code

**Focus:**
- SQL injection vulnerabilities
- XSS vulnerabilities
- Null reference risks
- Memory leaks (IDisposable not disposed)
- Type conversion issues

**Output:** Line-level security and performance findings

**Example Finding:**
```json
{
  "id": "FRAC-L3-007",
  "trace_to_parent": "FRAC-L2-003",
  "severity": "critical",
  "line": 45,
  "evidence": "var query = \"SELECT * FROM Users WHERE Id = \" + userId;",
  "issue": "SQL injection via string concatenation",
  "recommendation": "Use: var user = context.Users.FirstOrDefault(u => u.Id == userId);"
}
```

---

## Level Interaction

Each level:
1. Reads parent level findings
2. Focuses on drill-down targets
3. Validates parent hypotheses
4. Adds new evidence
5. Flags issues for deeper analysis

This creates evidence chains from architecture → line level.
