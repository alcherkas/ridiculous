# .NET Security Patterns

Comprehensive security analysis patterns for .NET applications covering OWASP Top 10 and .NET-specific vulnerabilities.

---

## OWASP Top 10 for .NET

### 1. SQL Injection

**Vulnerable Pattern:**
```csharp
// BAD: String concatenation
var query = "SELECT * FROM Users WHERE Id = " + userId;
var sql = $"DELETE FROM Orders WHERE CustomerId = {customerId}";

// BAD: FromSqlRaw without parameters
context.Users.FromSqlRaw($"SELECT * FROM Users WHERE Name = '{name}'");
```

**Secure Pattern:**
```csharp
// GOOD: LINQ (parameterized automatically)
var user = context.Users.FirstOrDefault(u => u.Id == userId);

// GOOD: FromSqlRaw with parameters
context.Users.FromSqlRaw("SELECT * FROM Users WHERE Name = {0}", name);

// GOOD: ADO.NET with parameters
var command = new SqlCommand("SELECT * FROM Users WHERE Id = @userId", connection);
command.Parameters.AddWithValue("@userId", userId);
```

**Detection Logic:**
- Flag string concatenation/interpolation in SQL queries
- Flag FromSqlRaw/FromSqlInterpolated without @ parameters
- Flag ExecuteSqlCommand without parameters

---

### 2. Cross-Site Scripting (XSS)

**Vulnerable Pattern:**
```csharp
// BAD: Raw HTML output
@Html.Raw(userInput)
ViewBag.Message = "<div>" + userInput + "</div>";

// BAD: JavaScript injection
<script>var name = '@Model.UserName';</script>
```

**Secure Pattern:**
```csharp
// GOOD: Razor automatic encoding
@Model.UserName  // Automatically HTML-encoded

// GOOD: Explicit encoding
@Html.Encode(userInput)

// GOOD: JSON encoding for JavaScript
<script>var name = @Html.Raw(Json.Serialize(Model.UserName));</script>

// GOOD: Content Security Policy headers
app.Use(async (context, next) => {
    context.Response.Headers.Add("Content-Security-Policy",
        "default-src 'self'; script-src 'self'");
    await next();
});
```

**Detection Logic:**
- Flag @Html.Raw() usage
- Flag manual HTML string construction
- Flag unencoded data in JavaScript contexts

---

### 3. Insecure Deserialization

**Vulnerable Pattern:**
```csharp
// BAD: TypeNameHandling allows arbitrary types
var settings = new JsonSerializerSettings {
    TypeNameHandling = TypeNameHandling.All  // DANGEROUS!
};
JsonConvert.DeserializeObject<User>(json, settings);

// BAD: BinaryFormatter (deprecated, unsafe)
var formatter = new BinaryFormatter();
var obj = formatter.Deserialize(stream);
```

**Secure Pattern:**
```csharp
// GOOD: System.Text.Json (safe by default)
var user = JsonSerializer.Deserialize<User>(json);

// GOOD: Newtonsoft.Json with TypeNameHandling.None
var settings = new JsonSerializerSettings {
    TypeNameHandling = TypeNameHandling.None  // Safe
};
var user = JsonConvert.DeserializeObject<User>(json, settings);

// GOOD: Explicit type validation
if (type != typeof(User) && type != typeof(Order)) {
    throw new SecurityException("Unexpected type");
}
```

**Detection Logic:**
- Flag TypeNameHandling.All or TypeNameHandling.Auto
- Flag BinaryFormatter usage
- Recommend System.Text.Json over Newtonsoft.Json

---

### 4. Authentication & Authorization

**Vulnerable Pattern:**
```csharp
// BAD: Missing authorization
[HttpGet]
public IActionResult GetSensitiveData() { }  // No [Authorize]

// BAD: Role-based without claims
if (User.IsInRole("Admin")) { }  // Hard-coded roles

// BAD: Weak password requirements
options.Password.RequiredLength = 4;
options.Password.RequireDigit = false;
```

**Secure Pattern:**
```csharp
// GOOD: Require authorization
[Authorize]
[HttpGet]
public IActionResult GetSensitiveData() { }

// GOOD: Policy-based authorization
[Authorize(Policy = "RequireAdminRole")]
public IActionResult AdminPanel() { }

// GOOD: Strong password requirements (.NET Identity)
services.Configure<IdentityOptions>(options => {
    options.Password.RequiredLength = 12;
    options.Password.RequireDigit = true;
    options.Password.RequireNonAlphanumeric = true;
    options.Password.RequireUppercase = true;
    options.Password.RequireLowercase = true;
});

// GOOD: JWT validation
services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options => {
        options.TokenValidationParameters = new TokenValidationParameters {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = Configuration["Jwt:Issuer"],
            ValidAudience = Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(Configuration["Jwt:Key"]))
        };
    });
```

**Detection Logic:**
- Flag controller actions without [Authorize]
- Flag role checks without policy-based auth
- Flag weak password configurations

---

### 5. Sensitive Data Exposure

**Vulnerable Pattern:**
```csharp
// BAD: Secrets in code
var connectionString = "Server=prod;Password=admin123;";
var apiKey = "sk_live_abc123def456";

// BAD: Logging sensitive data
_logger.LogInformation($"User password: {password}");

// BAD: Returning sensitive data
return Ok(new { User = user, Password = user.Password });
```

**Secure Pattern:**
```csharp
// GOOD: Configuration from secure sources
var connectionString = Configuration.GetConnectionString("Default");
var apiKey = Configuration["ApiKeys:Stripe"];  // From Azure Key Vault

// GOOD: User Secrets (development)
// dotnet user-secrets set "ApiKeys:Stripe" "sk_test_..."

// GOOD: Azure Key Vault (production)
builder.Configuration.AddAzureKeyVault(
    new Uri($"https://{keyVaultName}.vault.azure.net/"),
    new DefaultAzureCredential());

// GOOD: Sensitive data redaction in logs
_logger.LogInformation("User {UserId} authenticated", user.Id);
// NOT logging password

// GOOD: DTOs without sensitive fields
public class UserDto {
    public int Id { get; set; }
    public string Name { get; set; }
    // Password NOT included
}
```

**Detection Logic:**
- Flag hardcoded connection strings
- Flag API keys in code
- Flag sensitive fields (password, ssn, creditCard) in responses
- Flag logging of sensitive data

---

### 6. Input Validation

**Vulnerable Pattern:**
```csharp
// BAD: No validation
public IActionResult CreateUser(string email, string name) {
    var user = new User { Email = email, Name = name };
    _context.Users.Add(user);
}

// BAD: Client-side only validation
// [Required] attribute without server-side check
```

**Secure Pattern:**
```csharp
// GOOD: DataAnnotations validation
public class CreateUserRequest {
    [Required]
    [EmailAddress]
    [StringLength(256)]
    public string Email { get; set; }

    [Required]
    [StringLength(100, MinimumLength = 2)]
    [RegularExpression(@"^[a-zA-Z\s]+$")]
    public string Name { get; set; }
}

[HttpPost]
public IActionResult CreateUser([FromBody] CreateUserRequest request) {
    if (!ModelState.IsValid) {
        return BadRequest(ModelState);
    }
    // Process valid input
}

// GOOD: FluentValidation (more complex scenarios)
public class CreateUserValidator : AbstractValidator<CreateUserRequest> {
    public CreateUserValidator() {
        RuleFor(x => x.Email)
            .NotEmpty()
            .EmailAddress()
            .MaximumLength(256);

        RuleFor(x => x.Name)
            .NotEmpty()
            .Length(2, 100)
            .Matches(@"^[a-zA-Z\s]+$");
    }
}
```

**Detection Logic:**
- Flag controller parameters without validation attributes
- Flag missing ModelState.IsValid checks
- Recommend validation attributes or FluentValidation

---

### 7. Cryptography

**Vulnerable Pattern:**
```csharp
// BAD: Weak hashing
var hash = MD5.Create().ComputeHash(Encoding.UTF8.GetBytes(password));

// BAD: Hardcoded keys/IVs
var key = Encoding.UTF8.GetBytes("1234567890123456");

// BAD: Insecure random
var random = new Random();
var token = random.Next(1000000);
```

**Secure Pattern:**
```csharp
// GOOD: Strong password hashing (ASP.NET Identity uses this)
var hasher = new PasswordHasher<User>();
var hashedPassword = hasher.HashPassword(user, password);
var result = hasher.VerifyHashedPassword(user, hashedPassword, providedPassword);

// GOOD: Cryptographically secure random
using var rng = RandomNumberGenerator.Create();
var bytes = new byte[32];
rng.GetBytes(bytes);
var token = Convert.ToBase64String(bytes);

// GOOD: AES encryption with secure key management
using var aes = Aes.Create();
aes.Key = GetKeyFromSecureStorage();  // Not hardcoded
aes.GenerateIV();  // Random IV each time

var encryptor = aes.CreateEncryptor(aes.Key, aes.IV);
// Encrypt data
```

**Detection Logic:**
- Flag MD5, SHA1 usage for passwords
- Flag hardcoded encryption keys
- Flag System.Random for security purposes
- Recommend PasswordHasher, RandomNumberGenerator

---

### 8. CORS Configuration

**Vulnerable Pattern:**
```csharp
// BAD: Allow all origins
services.AddCors(options => {
    options.AddPolicy("AllowAll", builder =>
        builder.AllowAnyOrigin()
               .AllowAnyMethod()
               .AllowAnyHeader());
});
```

**Secure Pattern:**
```csharp
// GOOD: Specific origins
services.AddCors(options => {
    options.AddPolicy("AllowSpecific", builder =>
        builder.WithOrigins("https://example.com", "https://app.example.com")
               .WithMethods("GET", "POST")
               .WithHeaders("Content-Type", "Authorization"));
});

// GOOD: Configuration-based origins
services.AddCors(options => {
    options.AddPolicy("Production", builder =>
        builder.WithOrigins(Configuration.GetSection("AllowedOrigins").Get<string[]>())
               .AllowCredentials()
               .WithMethods("GET", "POST", "PUT", "DELETE"));
});
```

**Detection Logic:**
- Flag AllowAnyOrigin() in production
- Flag AllowAnyMethod() and AllowAnyHeader() together
- Recommend specific origins from configuration

---

### 9. Dependency Vulnerabilities

**Detection:**
```bash
# Check for known vulnerabilities
dotnet list package --vulnerable

# Audit NuGet packages
dotnet restore --audit
```

**Remediation:**
```bash
# Update vulnerable packages
dotnet add package PackageName --version LatestSecureVersion
```

**Best Practices:**
- Enable automatic security updates
- Regular dependency audits
- Use Dependabot or similar tools

---

### 10. Secure Headers

**Pattern:**
```csharp
// Add security headers middleware
app.Use(async (context, next) => {
    context.Response.Headers.Add("X-Content-Type-Options", "nosniff");
    context.Response.Headers.Add("X-Frame-Options", "DENY");
    context.Response.Headers.Add("X-XSS-Protection", "1; mode=block");
    context.Response.Headers.Add("Strict-Transport-Security",
        "max-age=31536000; includeSubDomains");
    context.Response.Headers.Add("Content-Security-Policy",
        "default-src 'self'; script-src 'self' 'unsafe-inline'");

    await next();
});
```

---

## .NET-Specific Security Patterns

### Anti-Forgery Tokens

```csharp
// Add to services
services.AddAntiforgery(options => {
    options.HeaderName = "X-CSRF-TOKEN";
});

// Validate in controllers
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult SubmitForm(FormModel model) { }
```

### Secure Session Management

```csharp
services.AddSession(options => {
    options.Cookie.HttpOnly = true;
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
    options.Cookie.SameSite = SameSiteMode.Strict;
    options.IdleTimeout = TimeSpan.FromMinutes(30);
});
```

### HTTPS Enforcement

```csharp
// Redirect to HTTPS
app.UseHttpsRedirection();

// HSTS
app.UseHsts();

// Require HTTPS for all controllers
[RequireHttps]
public class SecureController : Controller { }
```

---

## Detection Checklist

Use this checklist when reviewing .NET code for security:

- [ ] No SQL injection (parameterized queries only)
- [ ] No XSS vulnerabilities (proper encoding)
- [ ] Secure deserialization (TypeNameHandling.None)
- [ ] Authorization on all sensitive endpoints
- [ ] No secrets in code (use configuration)
- [ ] Input validation on all user input
- [ ] Strong password policies
- [ ] Secure cryptography (no MD5/SHA1 for passwords)
- [ ] Proper CORS configuration
- [ ] Security headers configured
- [ ] HTTPS enforced
- [ ] Anti-forgery tokens on POST/PUT/DELETE
- [ ] No vulnerable dependencies

---

## References

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [DotNet Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DotNet_Security_Cheat_Sheet.html)
- [ASP.NET Core Security](https://learn.microsoft.com/en-us/aspnet/core/security/)
