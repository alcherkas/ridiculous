# ADR-0007: .NET-Specific Patterns

**Status:** Accepted

**Date:** 2026-03-23

---

## Context

While the multi-agent architecture is generic, the code review content must be **specific to .NET** to provide value. Generic code review patterns miss:
- **Security**: OWASP Top 10 for .NET (SQL injection, XSS, deserialization)
- **Performance**: Async/await anti-patterns, LINQ efficiency, EF Core N+1 queries
- **Architecture**: SOLID in C#, dependency injection lifetimes, middleware patterns
- **Anti-Patterns**: Async void, blocking async (.Result, .Wait()), god classes

**Alternatives Considered:**

1. **Generic Code Review**: Language-agnostic patterns
   - **Pros**: Reusable across languages
   - **Cons**: Misses .NET-specific issues (async void, EF N+1, etc.)

2. **Hardcoded .NET Logic**: Embed patterns in agent code
   - **Pros**: Fast execution
   - **Cons**: Hard to update, not reusable, poor maintainability

3. **Shared .NET Knowledge Base**: Separate reference files
   - **Pros**: Reusable, updatable, progressive disclosure
   - **Cons**: Requires file management

---

## Decision

Create **shared .NET-specific knowledge base** in `.claude/skills/shared/`:

```
shared/
├── dotnet-security.md        # OWASP Top 10, SQL injection, XSS, auth
├── dotnet-performance.md     # Async, LINQ, EF Core, memory
├── dotnet-patterns.md        # SOLID, DI, design patterns, testing
└── dotnet-antipatterns.md    # Common mistakes, code smells
```

All workflows reference these shared files using progressive disclosure.

**Structure of Each File:**

```markdown
# .NET Security Patterns

## SQL Injection Detection

### Vulnerable Pattern
```csharp
var query = "SELECT * FROM Users WHERE Id = " + userId;  // BAD
```

### Secure Pattern
```csharp
var user = context.Users.FirstOrDefault(u => u.Id == userId);  // GOOD
// OR
var query = "SELECT * FROM Users WHERE Id = @userId";
command.Parameters.AddWithValue("@userId", userId);
```

### Detection Logic
- Flag string concatenation in SQL queries
- Flag FromSqlRaw without parameters
- Flag stored procedure calls without parameters

[Continue for 10+ security patterns...]
```

---

## Consequences

### Positive

✅ **Reusability**: All workflows share same .NET knowledge
✅ **Maintainability**: Update once, applies to all workflows
✅ **Progressive Disclosure**: Loaded only when needed
✅ **Comprehensive**: Covers OWASP Top 10, performance, patterns, anti-patterns
✅ **Code Examples**: Concrete C# examples show vulnerable vs secure patterns
✅ **Framework-Specific**: Addresses Entity Framework, ASP.NET Core, Identity, etc.

### Negative

⚠️ **Maintenance Burden**: .NET evolves, patterns must be updated
⚠️ **File Proliferation**: 4 large reference files to manage
⚠️ **Version Specific**: Patterns differ between .NET Framework, .NET Core, .NET 6+

---

## Content Coverage

### dotnet-security.md (~5,000 tokens)

**OWASP Top 10 for .NET:**
1. **Injection**: SQL injection (EF, Dapper, ADO.NET), Command injection
2. **Broken Authentication**: Identity misconfiguration, JWT validation
3. **Sensitive Data**: Encryption at rest, secure key storage, TLS
4. **XML External Entities**: XXE prevention, safe XML parsers
5. **Broken Access Control**: Authorization policies, claim validation
6. **Security Misconfiguration**: Default secrets, debug in production
7. **XSS**: HTML encoding, Razor escaping, CSP headers
8. **Insecure Deserialization**: JSON.NET TypeNameHandling, safe deserializers
9. **Known Vulnerabilities**: NuGet audit, dependency scanning
10. **Insufficient Logging**: ILogger usage, sensitive data redaction

**Additional**:
- Anti-forgery tokens in forms
- CORS configuration
- Secret management (Azure Key Vault, User Secrets)

### dotnet-performance.md (~4,000 tokens)

**Async/Await Patterns:**
- Async void (never use except event handlers)
- Sync-over-async (deadlock risks)
- ConfigureAwait usage
- ValueTask vs Task
- AsyncLocal and threading

**LINQ Efficiency:**
- Deferred execution
- Multiple enumeration
- Boxing in LINQ
- IEnumerable vs IQueryable
- Query vs Method syntax performance

**Entity Framework Core:**
- N+1 query problem
- AsNoTracking for read-only
- Compiled queries
- Eager vs lazy loading
- Connection pooling

**Memory Management:**
- IDisposable patterns
- using statements
- Span<T> and Memory<T>
- ArrayPool<T>
- String concatenation (StringBuilder)

### dotnet-patterns.md (~4,500 tokens)

**SOLID Principles in C#:**
- Single Responsibility with examples
- Open/Closed using interfaces
- Liskov Substitution
- Interface Segregation
- Dependency Inversion (DI)

**Design Patterns:**
- Repository pattern
- Factory pattern
- Strategy pattern
- Decorator pattern
- CQRS with MediatR
- Options pattern

**Dependency Injection:**
- Lifetime management (Transient, Scoped, Singleton)
- Service locator anti-pattern
- Constructor injection vs property injection

**Testing Patterns:**
- AAA (Arrange, Act, Assert)
- Mocking with Moq
- Fixtures and shared context
- Integration testing (WebApplicationFactory)

### dotnet-antipatterns.md (~3,500 tokens)

**Common Mistakes:**
- God classes (>500 lines)
- Magic numbers and strings
- Hungarian notation
- Async void methods
- Exception swallowing (empty catch)
- Using Task.Result or .Wait()
- Multiple responsibilities
- Tight coupling
- Premature optimization
- Not using nullable reference types (.NET 6+)

**Code Smells:**
- Long parameter lists
- Feature envy
- Shotgun surgery
- Divergent change
- Data clumps

---

## Integration with Workflows

### Fractal Review
```markdown
## Level 2: Method Analysis

For each method, check .NET-specific patterns:

See [../shared/dotnet-performance.md](../shared/dotnet-performance.md) for:
- Async/await anti-patterns
- LINQ efficiency checks

See [../shared/dotnet-security.md](../shared/dotnet-security.md) for:
- SQL injection risks
- Input validation
```

### Personality Review
```markdown
## Security Paranoid Personality

You are paranoid about security. Trust nothing.

Use [../shared/dotnet-security.md](../shared/dotnet-security.md) as your
security checklist. Flag ALL potential vulnerabilities.
```

---

## Version Management

**.NET Version Tracking:**

Each pattern should note which .NET version it applies to:

```markdown
## Nullable Reference Types

**Introduced**: .NET 6 / C# 8
**Applies to**: .NET 6, .NET 7, .NET 8, .NET 9

**Pattern**:
```csharp
string? nullable = null;  // May be null
string notNull = "value"; // Never null (compiler enforced)
```

**Detection**: Flag missing nullable annotations in .NET 6+ projects
```

---

## Maintenance Strategy

**Update Frequency**: Quarterly or when new .NET version releases

**Process**:
1. Monitor .NET release notes
2. Update patterns for new features (e.g., C# 13 primary constructors)
3. Deprecate obsolete patterns (e.g., old async patterns)
4. Add new security vulnerabilities (CVEs)
5. Test against real .NET projects

---

## Related Decisions

- [ADR-0001: Skill-Based Architecture](0001-skill-based-architecture.md)
- [ADR-0008: Progressive Disclosure](0008-progressive-disclosure-strategy.md)

---

## Validation

- [ ] All OWASP Top 10 covered in dotnet-security.md
- [ ] All common async anti-patterns documented
- [ ] SOLID principles have concrete C# examples
- [ ] Anti-patterns have detection logic and fixes
- [ ] All workflows successfully reference shared files
- [ ] Patterns validated against real .NET projects
