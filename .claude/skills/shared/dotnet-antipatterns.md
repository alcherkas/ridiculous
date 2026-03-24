# .NET Anti-Patterns & Code Smells

Common mistakes and code smells to avoid in .NET development.

---

## Critical Anti-Patterns

### 1. God Class

**Anti-Pattern:**
```csharp
// BAD: 500+ lines, does everything
public class UserManager {
    public void CreateUser() { }
    public void ValidateUser() { }
    public void SendEmail() { }
    public void LogActivity() { }
    public void ProcessPayment() { }
    public void GenerateReport() { }
    // ... 50 more methods
}
```

**Fix:** Split into focused classes (SRP)

---

### 2. Magic Numbers/Strings

**Anti-Pattern:**
```csharp
// BAD
if (user.Status == 1) { }
var timeout = 3600;
```

**Correct:**
```csharp
// GOOD: Named constants
public enum UserStatus { Active = 1, Inactive = 2 }
private const int TimeoutSeconds = 3600;

if (user.Status == UserStatus.Active) { }
```

---

### 3. Empty Catch Blocks

**Anti-Pattern:**
```csharp
// BAD: Swallows exceptions
try {
    RiskyOperation();
} catch {
    // Silent failure
}
```

**Correct:**
```csharp
// GOOD: Handle or log
try {
    RiskyOperation();
} catch (Exception ex) {
    _logger.LogError(ex, "Operation failed");
    throw;  // Or handle appropriately
}
```

---

### 4. Catching Too Broad

**Anti-Pattern:**
```csharp
// BAD: Catches everything
try {
    DoWork();
} catch (Exception) {  // Too broad
    // Can't distinguish errors
}
```

**Correct:**
```csharp
// GOOD: Catch specific exceptions
try {
    DoWork();
} catch (FileNotFoundException ex) {
    // Handle file not found
} catch (UnauthorizedAccessException ex) {
    // Handle permissions
}
```

---

### 5. Async Void

**Anti-Pattern:**
```csharp
// BAD: Unhandled exceptions crash process
public async void ProcessData() {
    await SomeOperationAsync();
}
```

**Correct:**
```csharp
// GOOD: Async Task (except event handlers)
public async Task ProcessDataAsync() {
    await SomeOperationAsync();
}
```

---

### 6. Blocking Async Calls

**Anti-Pattern:**
```csharp
// BAD: Deadlock risk
var result = SomeAsyncMethod().Result;
Task.Run(() => DoWorkAsync()).Wait();
```

**Correct:**
```csharp
// GOOD: Await properly
var result = await SomeAsyncMethod();
```

---

### 7. Not Disposing IDisposable

**Anti-Pattern:**
```csharp
// BAD: Resource leak
var connection = new SqlConnection(connString);
connection.Open();
// Connection never disposed
```

**Correct:**
```csharp
// GOOD: Using statement
using var connection = new SqlConnection(connString);
connection.Open();
// Auto-disposed
```

---

### 8. Hungarian Notation

**Anti-Pattern:**
```csharp
// BAD: Outdated convention
string strUserName;
int intUserAge;
List<User> lstUsers;
```

**Correct:**
```csharp
// GOOD: Descriptive names
string userName;
int userAge;
List<User> users;
```

---

### 9. Premature Optimization

**Anti-Pattern:**
```csharp
// BAD: Optimizing without measuring
// Complex caching for rarely-called method
```

**Correct:**
```csharp
// GOOD: Profile first, optimize hot paths only
// Measure → Identify bottleneck → Optimize → Measure again
```

---

### 10. Multiple Responsibilities

**Anti-Pattern:**
```csharp
// BAD: Controller does too much
public class UserController {
    public IActionResult Create(User user) {
        // Validation
        if (string.IsNullOrEmpty(user.Name)) return BadRequest();

        // Business logic
        user.CreatedDate = DateTime.Now;

        // Data access
        _context.Users.Add(user);
        _context.SaveChanges();

        // Email
        SendWelcomeEmail(user.Email);

        return Ok();
    }
}
```

**Correct:**
```csharp
// GOOD: Thin controller, delegated responsibilities
public class UserController {
    public IActionResult Create(CreateUserRequest request) {
        if (!ModelState.IsValid) return BadRequest(ModelState);

        var user = _userService.CreateUser(request);
        return Ok(user);
    }
}
```

---

## Code Smells

### Long Parameter Lists

**Anti-Pattern:**
```csharp
// BAD
public void CreateUser(string name, string email, int age,
    string address, string city, string state, string zip) { }
```

**Correct:**
```csharp
// GOOD: Parameter object
public record CreateUserRequest(string Name, string Email, int Age, Address Address);
public void CreateUser(CreateUserRequest request) { }
```

---

### Feature Envy

**Anti-Pattern:**
```csharp
// BAD: Uses another object's data excessively
public class OrderService {
    public decimal CalculateTotal(Order order) {
        return order.Items.Sum(i => i.Price * i.Quantity) +
               order.ShippingCost +
               order.Tax;
    }
}
```

**Correct:**
```csharp
// GOOD: Move logic to Order class
public class Order {
    public decimal CalculateTotal() {
        return Items.Sum(i => i.Price * i.Quantity) + ShippingCost + Tax;
    }
}
```

---

### Data Clumps

**Anti-Pattern:**
```csharp
// BAD: Same group of data passed together
public void Method1(string street, string city, string state, string zip) { }
public void Method2(string street, string city, string state, string zip) { }
```

**Correct:**
```csharp
// GOOD: Encapsulate in class
public record Address(string Street, string City, string State, string Zip);
public void Method1(Address address) { }
public void Method2(Address address) { }
```

---

## Entity Framework Anti-Patterns

### 1. N+1 Queries

**Anti-Pattern:**
```csharp
// BAD: Lazy loading causes N+1
var users = context.Users.ToList();
foreach (var user in users) {
    Console.WriteLine(user.Orders.Count);  // N queries
}
```

**Correct:**
```csharp
// GOOD: Eager loading
var users = context.Users.Include(u => u.Orders).ToList();
```

---

### 2. Tracking Everything

**Anti-Pattern:**
```csharp
// BAD: Tracking overhead for read-only query
var users = context.Users.Where(u => u.IsActive).ToList();
```

**Correct:**
```csharp
// GOOD: AsNoTracking for read-only
var users = context.Users.AsNoTracking().Where(u => u.IsActive).ToList();
```

---

## Detection Checklist

- [ ] No classes >500 lines (God classes)
- [ ] No magic numbers (use constants/enums)
- [ ] No empty catch blocks
- [ ] No broad exception catches (catch specific)
- [ ] No async void (except event handlers)
- [ ] No .Result or .Wait() (use await)
- [ ] Using statements for IDisposable
- [ ] No Hungarian notation
- [ ] Single Responsibility Principle followed
- [ ] No long parameter lists (>5 parameters)
- [ ] EF Core: Include() for related data (no N+1)
- [ ] EF Core: AsNoTracking() for read-only
