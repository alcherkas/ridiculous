# Git Archaeology Techniques

How to excavate historical code patterns and deleted functionality.

## Core Git Commands

### Find Deleted Files

```bash
# List all deleted files
git log --diff-filter=D --summary --format="%H|%an|%ad|%s" --date=short

# Recover deleted file content
git show COMMIT_HASH:path/to/deleted/file.cs
```

### Blame and History

```bash
# Who changed what and when
git blame path/to/file.cs

# Full history for a method
git log -L :MethodName:path/to/file.cs

# Search for when code disappeared
git log -S "specific_method_name" --all --source --full-history
```

### Hot Spot Analysis

```bash
# Files with most commits (change frequency)
git log --format=format: --name-only | egrep -v '^$' | sort | uniq -c | sort -rg | head -20

# Files with most authors (knowledge fragmentation)
git log --format='%an' --name-only | grep -v '^$' | sort | uniq -c | sort -rg
```

### Bug Pattern Detection

```bash
# Find "fix" commits
git log --grep="fix\|bug\|hotfix" --format="%H|%s" --since="1 year ago"

# Get files changed in fix commits
git show --name-only COMMIT_HASH
```

## .NET-Specific Patterns

### Deleted Security Checks

Look for:
- Deleted `[Authorize]` attributes
- Removed input validation methods
- Eliminated sanitization functions
- Deleted null checks

### Removed Error Handling

```bash
git log -S "try.*catch" --all
```

### Framework Migration Archaeology

```bash
# Find .NET Framework → .NET Core migration
git log --grep="migrate\|upgrade\|framework" --format="%H|%ad|%s" --date=short
```

## Analysis Patterns

### Pattern 1: Risky Deletion

If deleted code contained:
- Authentication/authorization logic
- Input validation
- Error handling
- Security checks

**Action:** Verify current code has equivalent protection

### Pattern 2: Recurring Bugs

If same file has multiple "fix" commits:

**Action:** Identify root cause, not just symptoms

### Pattern 3: Knowledge Loss

If original author left and code was deleted:

**Action:** Document why deletion was safe or restore with tests
