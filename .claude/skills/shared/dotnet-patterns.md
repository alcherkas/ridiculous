# .NET Patterns & Best Practices

Design patterns, SOLID principles, and best practices for .NET development.

---

## SOLID Principles

### Single Responsibility Principle (SRP)

**Violation:**
```csharp
// BAD: Multiple responsibilities
public class UserService {
    public void CreateUser(User user) { }
    public void SendWelcomeEmail(User user) { }
    public void LogActivity(string message) { }
    public void ValidateUser(User user) { }
}
```

**Correct:**
```csharp
// GOOD: Single responsibility each
public class UserService {
    private readonly IEmailService _emailService;
    private readonly ILogger _logger;
    private readonly IUserValidator _validator;

    public void CreateUser(User user) {
        _validator.Validate(user);
        // Create user logic only
        _emailService.SendWelcome(user);
        _logger.LogActivity($"User {user.Id} created");
    }
}
```

### Dependency Inversion Principle (DIP)

**Pattern:**
```csharp
// GOOD: Depend on abstractions
public interface IUserRepository {
    User GetById(int id);
    void Add(User user);
}

public class UserService {
    private readonly IUserRepository _repository;

    public UserService(IUserRepository repository) {  // DI via constructor
        _repository = repository;
    }
}

// Registration
services.AddScoped<IUserRepository, SqlUserRepository>();
```

---

## Dependency Injection

### Lifetime Management

```csharp
// Transient: New instance every time
services.AddTransient<IEmailService, EmailService>();

// Scoped: One instance per request (web apps)
services.AddScoped<IUserService, UserService>();

// Singleton: One instance for application lifetime
services.AddSingleton<IConfigurationService, ConfigurationService>();
```

**Anti-Pattern: Service Locator**
```csharp
// BAD: Service Locator (avoid)
var service = serviceProvider.GetService<IUserService>();

// GOOD: Constructor Injection
public class UserController {
    public UserController(IUserService userService) { }
}
```

---

## Design Patterns

### Repository Pattern

```csharp
public interface IRepository<T> where T : class {
    T GetById(int id);
    IEnumerable<T> GetAll();
    void Add(T entity);
    void Update(T entity);
    void Delete(int id);
}

public class UserRepository : IRepository<User> {
    private readonly DbContext _context;

    public User GetById(int id) => _context.Users.Find(id);
    // ... implement interface
}
```

### Factory Pattern

```csharp
public interface INotificationFactory {
    INotification Create(NotificationType type);
}

public class NotificationFactory : INotificationFactory {
    public INotification Create(NotificationType type) {
        return type switch {
            NotificationType.Email => new EmailNotification(),
            NotificationType.SMS => new SmsNotification(),
            _ => throw new ArgumentException("Unknown type")
        };
    }
}
```

### Strategy Pattern

```csharp
public interface IPaymentStrategy {
    void ProcessPayment(decimal amount);
}

public class CreditCardPayment : IPaymentStrategy {
    public void ProcessPayment(decimal amount) { /* ... */ }
}

public class PayPalPayment : IPaymentStrategy {
    public void ProcessPayment(decimal amount) { /* ... */ }
}

public class PaymentProcessor {
    private readonly IPaymentStrategy _strategy;

    public PaymentProcessor(IPaymentStrategy strategy) {
        _strategy = strategy;
    }

    public void Process(decimal amount) => _strategy.ProcessPayment(amount);
}
```

---

## Testing Patterns

### AAA Pattern (Arrange, Act, Assert)

```csharp
[Fact]
public void CreateUser_WithValidData_ReturnsUser() {
    // Arrange
    var service = new UserService();
    var userData = new CreateUserDto { Name = "Test", Email = "test@example.com" };

    // Act
    var result = service.CreateUser(userData);

    // Assert
    Assert.NotNull(result);
    Assert.Equal("Test", result.Name);
}
```

### Mocking with Moq

```csharp
[Fact]
public void GetUser_CallsRepository() {
    // Arrange
    var mockRepo = new Mock<IUserRepository>();
    mockRepo.Setup(r => r.GetById(It.IsAny<int>()))
            .Returns(new User { Id = 1, Name = "Test" });

    var service = new UserService(mockRepo.Object);

    // Act
    var user = service.GetUser(1);

    // Assert
    mockRepo.Verify(r => r.GetById(1), Times.Once);
    Assert.Equal("Test", user.Name);
}
```

---

## ASP.NET Core Patterns

### Options Pattern

```csharp
// appsettings.json
{
  "EmailSettings": {
    "SmtpServer": "smtp.example.com",
    "Port": 587
  }
}

// Configuration class
public class EmailSettings {
    public string SmtpServer { get; set; }
    public int Port { get; set; }
}

// Registration
services.Configure<EmailSettings>(Configuration.GetSection("EmailSettings"));

// Usage
public class EmailService {
    private readonly EmailSettings _settings;

    public EmailService(IOptions<EmailSettings> options) {
        _settings = options.Value;
    }
}
```

### Middleware Pattern

```csharp
public class RequestLoggingMiddleware {
    private readonly RequestDelegate _next;

    public RequestLoggingMiddleware(RequestDelegate next) {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context) {
        // Before
        var path = context.Request.Path;

        await _next(context);  // Call next middleware

        // After
        var statusCode = context.Response.StatusCode;
    }
}

// Registration
app.UseMiddleware<RequestLoggingMiddleware>();
```

---

## Best Practices

### Nullable Reference Types (C# 8+)

```csharp
#nullable enable

public class User {
    public string Name { get; set; }         // Non-nullable
    public string? MiddleName { get; set; }  // Nullable

    public User(string name) {
        Name = name;  // Must be set
    }
}
```

### Record Types (C# 9+)

```csharp
// Immutable data classes
public record UserDto(int Id, string Name, string Email);

// Usage
var user = new UserDto(1, "Test", "test@example.com");
var updated = user with { Name = "Updated" };  // Non-destructive mutation
```

### Pattern Matching (C# 9+)

```csharp
public string GetDescription(object obj) => obj switch {
    User u => $"User: {u.Name}",
    Order o => $"Order: {o.Id}",
    null => "Null object",
    _ => "Unknown type"
};
```

---

## Detection Checklist

- [ ] Classes have single responsibility
- [ ] Dependencies injected via constructor (not service locator)
- [ ] Interfaces used for abstractions (DIP)
- [ ] Appropriate DI lifetimes (Transient/Scoped/Singleton)
- [ ] AAA pattern in tests
- [ ] Mocking for unit tests
- [ ] Options pattern for configuration
- [ ] Nullable reference types enabled (C# 8+)
