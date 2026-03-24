# .NET Performance Patterns

Performance analysis patterns for .NET applications covering async/await, LINQ, Entity Framework, and memory management.

---

## Async/Await Anti-Patterns

### 1. Async Void

**Anti-Pattern:**
```csharp
// BAD: Can't be awaited, exceptions lost
public async void ProcessDataAsync() {
    await SomeOperationAsync();
}
```

**Correct Pattern:**
```csharp
// GOOD: Async Task
public async Task ProcessDataAsync() {
    await SomeOperationAsync();
}

// EXCEPTION: Event handlers only
button.Click += async (sender, e) => {  // async void OK here
    await HandleClickAsync();
};
```

### 2. Sync-Over-Async (Deadlock Risk)

**Anti-Pattern:**
```csharp
// BAD: Blocks thread, can deadlock
var result = SomeAsyncMethod().Result;
var data = GetDataAsync().GetAwaiter().GetResult();
Task.Run(async () => await DoWorkAsync()).Wait();
```

**Correct Pattern:**
```csharp
// GOOD: Await properly
var result = await SomeAsyncMethod();

// GOOD: If you MUST block (rare), use safer pattern
var result = Task.Run(async () => await SomeAsyncMethod()).Result;
```

### 3. Blocking in Async

**Anti-Pattern:**
```csharp
public async Task DoWorkAsync() {
    Thread.Sleep(1000);  // BAD: Blocks thread pool thread
    Task.Delay(1000).Wait();  // BAD: Also blocks
}
```

**Correct Pattern:**
```csharp
public async Task DoWorkAsync() {
    await Task.Delay(1000);  // GOOD: Non-blocking delay
}
```

### 4. ConfigureAwait

**Pattern:**
```csharp
// Library code: Use ConfigureAwait(false)
public async Task<Data> GetDataAsync() {
    var response = await httpClient.GetAsync(url).ConfigureAwait(false);
    return await response.Content.ReadAsAsync<Data>().ConfigureAwait(false);
}

// ASP.NET Core: ConfigureAwait not needed (no SynchronizationContext)
public async Task<IActionResult> GetUser(int id) {
    var user = await _service.GetUserAsync(id);  // No ConfigureAwait needed
    return Ok(user);
}
```

---

## LINQ Performance

### 1. Multiple Enumeration

**Anti-Pattern:**
```csharp
// BAD: IEnumerable enumerated 3 times
var users = GetUsers().Where(u => u.IsActive);
var count = users.Count();           // Enumerates
var names = users.Select(u => u.Name).ToList();  // Enumerates again
var first = users.First();           // Enumerates again
```

**Correct Pattern:**
```csharp
// GOOD: Enumerate once
var users = GetUsers().Where(u => u.IsActive).ToList();  // Single enumeration
var count = users.Count;             // O(1)
var names = users.Select(u => u.Name).ToList();
var first = users.First();
```

### 2. Deferred Execution

**Pattern:**
```csharp
// Understanding when queries execute
var query = users.Where(u => u.Age > 18);  // Not executed yet

foreach (var user in query) {  // Executes HERE
    Console.WriteLine(user.Name);
}

// Force immediate execution
var list = users.Where(u => u.Age > 18).ToList();  // Executes immediately
```

### 3. LINQ vs ForEach Performance

**Pattern:**
```csharp
// LINQ: Readable but allocations
var active = users.Where(u => u.IsActive).ToList();

// ForEach: Faster for simple operations, no allocations
var active = new List<User>();
foreach (var user in users) {
    if (user.IsActive) active.Add(user);
}

// Use LINQ for readability, foreach for hot paths
```

---

## Entity Framework Core Performance

### 1. N+1 Query Problem

**Anti-Pattern:**
```csharp
// BAD: N+1 queries (1 for users + N for orders)
var users = context.Users.ToList();
foreach (var user in users) {
    var orders = context.Orders.Where(o => o.UserId == user.Id).ToList();  // N queries
}
```

**Correct Pattern:**
```csharp
// GOOD: Eager loading (1-2 queries total)
var users = context.Users
    .Include(u => u.Orders)
    .ToList();

// GOOD: Explicit loading
var users = context.Users.ToList();
context.Entry(users).Collection(u => u.Orders).Load();

// GOOD: Select new (projection)
var usersWithOrders = context.Users
    .Select(u => new {
        u.Id,
        u.Name,
        OrderCount = u.Orders.Count()
    }).ToList();
```

### 2. AsNoTracking for Read-Only

**Pattern:**
```csharp
// Use AsNoTracking for read-only queries
var users = context.Users
    .AsNoTracking()  // Faster, no change tracking
    .Where(u => u.IsActive)
    .ToList();

// Use tracking when updates needed
var user = context.Users.Find(id);  // Tracked
user.Name = "Updated";
context.SaveChanges();
```

### 3. Compiled Queries

**Pattern:**
```csharp
// Pre-compile frequently used queries
private static readonly Func<MyDbContext, int, User> GetUserById =
    EF.CompileQuery((MyDbContext context, int id) =>
        context.Users.FirstOrDefault(u => u.Id == id));

// Use compiled query
var user = GetUserById(context, 42);  // Faster on repeated calls
```

---

## Memory Management

### 1. IDisposable Pattern

**Pattern:**
```csharp
// GOOD: Using statement
using (var connection = new SqlConnection(connectionString)) {
    connection.Open();
    // Use connection
}  // Automatically disposed

// GOOD: Using declaration (C# 8+)
using var connection = new SqlConnection(connectionString);
connection.Open();
// Use connection
// Disposed at end of scope
```

### 2. String Operations

**Anti-Pattern:**
```csharp
// BAD: String concatenation in loop
string result = "";
for (int i = 0; i < 1000; i++) {
    result += i.ToString();  // Creates 1000 string objects
}
```

**Correct Pattern:**
```csharp
// GOOD: StringBuilder
var sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.Append(i);
}
string result = sb.ToString();

// GOOD: String.Join
var numbers = Enumerable.Range(0, 1000);
string result = string.Join("", numbers);
```

### 3. Span<T> and Memory<T>

**Pattern:**
```csharp
// Modern high-performance string operations
public int CountSpaces(ReadOnlySpan<char> text) {
    int count = 0;
    foreach (char c in text) {
        if (c == ' ') count++;
    }
    return count;
}

// Use with strings (no allocation)
string text = "hello world";
int spaces = CountSpaces(text.AsSpan());
```

---

## Collections

### 1. Collection Initialization

**Pattern:**
```csharp
// Specify capacity when size known
var list = new List<int>(1000);  // Pre-allocate

// Use appropriate collection type
var set = new HashSet<int>();  // O(1) lookups
var dict = new Dictionary<int, string>();  // O(1) lookups
```

### 2. ArrayPool

**Pattern:**
```csharp
// Reuse arrays instead of allocating
var pool = ArrayPool<byte>.Shared;
var buffer = pool.Rent(1024);
try {
    // Use buffer
} finally {
    pool.Return(buffer);
}
```

---

## Benchmarking

**Always measure before optimizing:**
```csharp
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

public class MyBenchmarks {
    [Benchmark]
    public void Method1() { }

    [Benchmark]
    public void Method2() { }
}

// Run with: dotnet run -c Release
BenchmarkRunner.Run<MyBenchmarks>();
```

---

## Detection Checklist

- [ ] No async void (except event handlers)
- [ ] No blocking on async (.Result, .Wait())
- [ ] No multiple IEnumerable enumerations
- [ ] EF Core uses Include() not N+1 queries
- [ ] AsNoTracking for read-only queries
- [ ] Using statements for IDisposable
- [ ] StringBuilder for string concatenation in loops
- [ ] Appropriate collection types (HashSet, Dictionary)
- [ ] ConfigureAwait(false) in library code
