# Tier 1 — Detailed Implementation Plan

## Feature 5: Audit Trail

### 5.1 — Domain/Common/BaseAuditableEntity.cs (NEW)

```csharp
namespace Domain.Common;

public abstract class BaseAuditableEntity
{
    public string CreatedById { get; set; } = string.Empty;
    public AppUser? CreatedBy { get; set; }
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public string? ModifiedById { get; set; }
    public AppUser? ModifiedBy { get; set; }
    public DateTime? ModifiedAt { get; set; }
    public bool IsDeleted { get; set; }
    public DateTime? DeletedAt { get; set; }
}
```

### 5.2 — Domain/AuditLog.cs (NEW)

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace Domain;

[Table("tblauditlog")]
public class AuditLog
{
    [Key]
    public Guid Id { get; set; }
    public string? UserId { get; set; }
    public string Action { get; set; } = string.Empty;  // Create, Update, Delete
    public string EntityName { get; set; } = string.Empty;
    public string EntityId { get; set; } = string.Empty;
    public string? OldValues { get; set; }  // JSON
    public string? NewValues { get; set; }  // JSON
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;
    public string? IpAddress { get; set; }
}
```

### 5.3 — Modify Domain Entities (all inherit BaseAuditableEntity)

**Item.cs:**
- Change `public class Item` to `public class Item : BaseAuditableEntity`
- Remove existing `CreatedById` + `CreatedBy` fields (now inherited)
- Add `public ItemStatus ItemStatus { get; set; } = ItemStatus.Available;` — uses `Domain.Enums.ItemStatus` enum: Available, Issued, UnderRepair, Lost, WrittenOff

**ItemEmployeeAssignment.cs:**
- Change `public class ItemEmployeeAssignment` to inherit `BaseAuditableEntity`
- Add: `public bool IsOverdue { get; set; }`
- Add: `public DateTime? OverdueNotifiedAt { get; set; }`
- Add: `public int OverdueEscalationLevel { get; set; } = 0;` // 0=ok, 1=notice, 2=escalated, 3=written-off

**Department.cs:** Change to inherit `BaseAuditableEntity`

**Supplier.cs:** Change to inherit `BaseAuditableEntity`

**Transferhistory.cs:** Change to inherit `BaseAuditableEntity`. Remove existing `CreatedById`/`CreatedBy` (now inherited).

**ShelveType.cs:** Change to inherit `BaseAuditableEntity`

### 5.4 — Persistence/Interceptors/AuditableInterceptor.cs (NEW)

```csharp
using Domain.Common;
using Microsoft.EntityFrameworkCore.Diagnostics;
using Microsoft.EntityFrameworkCore;
using Application.Contracts.Persistence;

namespace Persistence.Interceptors;

public class AuditableInterceptor : SaveChangesInterceptor
{
    private readonly IUserAccessor _userAccessor;

    public AuditableInterceptor(IUserAccessor userAccessor)
    {
        _userAccessor = userAccessor;
    }

    public override InterceptionResult<int> SavingChanges(
        DbContextEventData eventData, InterceptionResult<int> result)
    {
        UpdateAuditableEntities(eventData.Context);
        return base.SavingChanges(eventData, result);
    }

    public override ValueTask<InterceptionResult<int>> SavingChangesAsync(
        DbContextEventData eventData, InterceptionResult<int> result,
        CancellationToken cancellationToken = default)
    {
        UpdateAuditableEntities(eventData.Context);
        return base.SavingChangesAsync(eventData, result, cancellationToken);
    }

    private void UpdateAuditableEntities(DbContext? context)
    {
        if (context is null) return;

        var userId = _userAccessor.GetUserId();
        var now = DateTime.UtcNow;

        foreach (var entry in context.ChangeTracker.Entries<BaseAuditableEntity>())
        {
            if (entry.State == EntityState.Added)
            {
                entry.Entity.CreatedById = userId;
                entry.Entity.CreatedAt = now;
            }

            if (entry.State == EntityState.Modified)
            {
                entry.Entity.ModifiedById = userId;
                entry.Entity.ModifiedAt = now;
            }

            if (entry.State == EntityState.Deleted)
            {
                entry.State = EntityState.Modified;
                entry.Entity.IsDeleted = true;
                entry.Entity.DeletedAt = now;
                entry.Entity.ModifiedById = userId;
                entry.Entity.ModifiedAt = now;
            }
        }
    }
}
```

### 5.5 — Modify Application/Contracts/Persistence/IUserAccessor.cs

```csharp
namespace Application.Contracts.Persistence
{
    public interface IUserAccessor
    {
        string GetUsername();
        string GetUserId();
    }
}
```

### 5.6 — Modify Infrastructure/Security/UserAccessor.cs

```csharp
public string GetUserId()
{
    return _httpContextAccessor.HttpContext.User.FindFirstValue(ClaimTypes.NameIdentifier);
}
```

### 5.7 — Modify Persistence/DataContext.cs

Add using: `using Persistence.Interceptors;`
Add: `public DbSet<AuditLog> AuditLogs { get; set; }`

In `OnModelCreating`:
- Add `builder.Entity<Item>().HasQueryFilter(x => !x.IsDeleted);`
- Add `builder.Entity<ItemEmployeeAssignment>().HasQueryFilter(x => !x.IsDeleted);`
- Add `builder.Entity<Department>().HasQueryFilter(x => !x.IsDeleted);`
- Add `builder.Entity<Supplier>().HasQueryFilter(x => !x.IsDeleted);`
- Add `builder.Entity<Transferhistory>().HasQueryFilter(x => !x.IsDeleted);`
- Add `builder.Entity<ShelveType>().HasQueryFilter(x => !x.IsDeleted);`

### 5.8 — Modify Persistence/PersistenceServicesRegistration.cs

Register interceptor:
```csharp
srv.AddSingleton<AuditableInterceptor>();

srv.AddDbContext<DataContext>((sp, opt) =>
    opt.UseSqlServer(config.GetConnectionString("DefaultConnection"))
       .AddInterceptors(sp.GetRequiredService<AuditableInterceptor>())
);
```

### 5.9 — Modify Persistence/Repositories/GenericRepository.cs

Change `DeleteAsync` to soft delete:
```csharp
public async Task<bool> DeleteAsync(T entity)
{
    if (entity is BaseAuditableEntity auditable)
    {
        auditable.IsDeleted = true;
        auditable.DeletedAt = DateTime.UtcNow;
        _dataContext.Entry(entity).State = EntityState.Modified;
    }
    else
    {
        _dataContext.Remove(entity);
    }

    var result = await _dataContext.SaveChangesAsync() > 0;
    return result;
}
```

---

## Feature 1: Role-Based Access Control (RBAC)

### 1.1 — Modify API/Controllers/AccountController.cs Register method

After `var result = await _userManager.CreateAsync(user, registerDto.Password);` and before checking `result.Succeeded`:
```csharp
if (result.Succeeded)
{
    var role = string.IsNullOrWhiteSpace(registerDto.Role)
        ? RoleConstant.Role_User_Employee
        : registerDto.Role;

    await _userManager.AddToRoleAsync(user, role);
    return CreateUserObject(user);
}
```

### 1.2 — Modify API/DTOs/RegisterDto.cs

Add: `public string? Role { get; set; }`

### 1.3 — Modify API/Services/TokenService.cs CreateToken

Add role claims to the JWT token by injecting `UserManager<AppUser>`:
```csharp
public async Task<string> CreateToken(AppUser appUser)
{
    var claims = new List<Claim>
    {
        new(ClaimTypes.Name, appUser.UserName!),
        new(ClaimTypes.NameIdentifier, appUser.Id),
        new(ClaimTypes.Email, appUser.Email!)
    };

    var roles = await _userManager.GetRolesAsync(appUser);
    claims.AddRange(roles.Select(role => new Claim(ClaimTypes.Role, role)));

    var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_config["TokenKey"]!));
    var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256Signature);

    var tokenDescriptor = new SecurityTokenDescriptor
    {
        Subject = new ClaimsIdentity(claims),
        Expires = DateTime.UtcNow.AddDays(7),
        SigningCredentials = creds
    };

    var tokenHandler = new JwtSecurityTokenHandler();
    var token = tokenHandler.CreateToken(tokenDescriptor);
    return tokenHandler.WriteToken(token);
}
```

Note: `CreateUserObject` in `AccountController` must be changed to `await CreateUserObject(user)` (async) since `CreateToken` is now async.

### 1.4 — Modify API/Extensions/IdentityServiceExtensions.cs

Add `.AddRoles<IdentityRole>()` to the `AddIdentityCore` chain:
```csharp
services.AddIdentityCore<AppUser>()
    .AddRoles<IdentityRole>()
    .AddEntityFrameworkStores<DataContext>();
```

### 1.5 — Decorate Controllers with [Authorize(Roles = "...")]

Since `[Authorize(Roles = "...")]` requires compile-time constants, use `RoleConstant` class constants via string concatenation:

| Controller / Endpoint | Roles (as `RoleConstant` constants) |
|---|---|
| `ItemController` POST, PUT, DELETE | `RoleConstant.Role_User_Admin` |
| `ItemController` GET (list, by id) | `RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Employee + "," + RoleConstant.Role_User_Forman` |
| `ItemEmployeeAssignmentController` POST, PUT, DELETE | `RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Forman` |
| `ItemEmployeeAssignmentController` GET | `RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Employee + "," + RoleConstant.Role_User_Forman` |
| `DepartmentController` POST, PUT, DELETE | `RoleConstant.Role_User_Admin` |
| `DepartmentController` GET | `RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Employee` |
| `SupplierController` POST, PUT, DELETE | `RoleConstant.Role_User_Admin` |
| `SupplierController` GET | `RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Employee` |
| `ShelveTypeController` POST, PUT, DELETE | `RoleConstant.Role_User_Admin` |
| `ShelveTypeController` GET | `RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Employee` |
| `UserController` GET | `RoleConstant.Role_User_Admin` |

Example:
```csharp
[Authorize(Roles = RoleConstant.Role_User_Admin)]
[HttpPost]
public async Task<IActionResult> CreateItem(Item item)
```

Make sure each controller file has `using Application.Core;` (or the namespace where `RoleConstant` lives).

### 1.6 — Modify Persistence/DbInitializer/DbInitializer.cs

Add role seeding:
```csharp
public async Task Initialize()
{
    // Apply migrations
    await _dataContext.Database.MigrateAsync();

    // Seed roles
    var roles = new[] { "Admin", "Employee", "Forman", "Individual" };
    foreach (var role in roles)
    {
        if (!await _roleManager.RoleExistsAsync(role))
            await _roleManager.CreateAsync(new IdentityRole(role));
    }

    // Seed admin user
    if (!_userManager.Users.Any())
    {
        var admin = new AppUser
        {
            DisplayName = "Admin",
            Firstname = "System",
            Lastname = "Admin",
            UserName = "admin",
            Email = "admin@assettracker.com"
        };
        var result = await _userManager.CreateAsync(admin, "Admin@123!");
        if (result.Succeeded)
            await _userManager.AddToRoleAsync(admin, "Admin");
    }
}
```

### 1.7 — Uncomment SeedDatabase() in Program.cs

Uncomment and call `SeedDatabase()` after `app.UseAuthorization()`.

```csharp
void SeedDatabase()
{
    using var scope = app!.Services.CreateScope();
    var services = scope.ServiceProvider.GetRequiredService<IDbInitializer>();
    services.Initialize();
}
```

---

## Feature 2: Fix Email Service

### 2.1 — API/Services/IEmailSender.cs (Rewrite)

```csharp
namespace API.Services;

public interface IEmailSender
{
    Task SendEmailAsync(string to, string subject, string body);
}
```

### 2.2 — API/Services/EmailSender.cs (Rewrite)

```csharp
using Domain;
using MailKit.Net.Smtp;
using MailKit.Security;
using Microsoft.Extensions.Options;
using MimeKit;
using MimeKit.Text;

namespace API.Services;

public class EmailSender : IEmailSender
{
    private readonly EmailConfiguration _emailConfig;

    public EmailSender(IOptions<EmailConfiguration> emailConfig)
    {
        _emailConfig = emailConfig.Value;
    }

    public async Task SendEmailAsync(string to, string subject, string body)
    {
        var email = new MimeMessage();
        email.From.Add(MailboxAddress.Parse(_emailConfig.From));
        email.To.Add(MailboxAddress.Parse(to));
        email.Subject = subject;
        email.Body = new TextPart(TextFormat.Html) { Text = body };

        using var smtp = new SmtpClient();
        await smtp.ConnectAsync(_emailConfig.SmtpServer, _emailConfig.Port, SecureSocketOptions.StartTls);
        await smtp.AuthenticateAsync(_emailConfig.UserName, _emailConfig.Password);
        await smtp.SendAsync(email);
        await smtp.DisconnectAsync(true);
    }
}
```

### 2.3 — API/appsettings.Development.json

Fill EmailConfiguration with Ethereal credentials:
```json
"EmailConfiguration": {
  "From": "rowena68@ethereal.email",
  "SmtpServer": "smtp.ethereal.email",
  "Port": 587,
  "UserName": "rowena68@ethereal.email",
  "Password": "RtuWJwwtUt3CWvvbWp"
}
```

### 2.4 — API/appsettings.json

Add placeholder:
```json
"EmailConfiguration": {
  "From": "",
  "SmtpServer": "",
  "Port": 587,
  "UserName": "",
  "Password": ""
}
```

### 2.5 — API/Extensions/ApplicationServiceExtensions.cs

Register:
```csharp
services.AddScoped<IEmailSender, EmailSender>();
```

### 2.6 — API/Program.cs

Add before `builder.Services.AddControllers(...)`:
```csharp
builder.Services.Configure<EmailConfiguration>(builder.Configuration.GetSection("EmailConfiguration"));
```

---

## Feature 4: Overdue Item Tracking & Escalation

### 4.1 — Application/ItemEmployeeAssignments/Overdue/ListOverdue.cs (NEW)

MediatR query + handler. Queries `ItemEmployeeAssignments` where `IsReturned == false && IsOverdue == true`.

### 4.2 — Application/ItemEmployeeAssignments/Overdue/EscalateOverdue.cs (NEW)

Command that increments `OverdueEscalationLevel` by 1 and records in TransferHistory.

### 4.3 — Application/ItemEmployeeAssignments/Overdue/MarkAsLost.cs (NEW)

Command that sets `Item.ItemStatus = ItemStatus.Lost` and `ItemEmployeeAssignment.IsReturned = true` with `ReasonForNotReturn = "Marked as Lost"`.

### 4.4 — Application/ItemEmployeeAssignments/Overdue/ReturnOverdueItem.cs (NEW)

Command similar to existing `ReturnItem` but also clears `IsOverdue` flag.

### 4.5 — API/Controllers/OverdueController.cs (NEW)

```csharp
[Route("api/[controller]")]
[ApiController]
[Authorize(Roles = RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Forman)]
public class OverdueController : BaseApiController
{
    [HttpGet]
    public async Task<IActionResult> GetOverdueItems([FromQuery] PagingParams param)
    {
        return HandlerPagedResult(await Mediator.Send(new ListOverdue.Query { Params = param }));
    }

    [HttpPost("{id}/escalate")]
    public async Task<IActionResult> Escalate(Guid id)
    {
        return HandlerResult(await Mediator.Send(new EscalateOverdue.Command { AssignmentId = id }));
    }

    [HttpPost("{id}/mark-lost")]
    public async Task<IActionResult> MarkAsLost(Guid id)
    {
        return HandlerResult(await Mediator.Send(new MarkAsLost.Command { AssignmentId = id }));
    }
}
```

### 4.6 — Modify Application/ItemEmployeeAssignments/Create.cs

After creating an assignment, set `Item.ItemStatus = ItemStatus.Issued` via `IItemRepository`.

### 4.7 — Modify Application/ItemEmployeeAssignments/ReturnItem.cs

After returning, set `Item.ItemStatus = ItemStatus.Available` via `IItemRepository`.

### 4.8 — Modify Application/ItemEmployeeAssignments/Create.cs

Uncomment the call to `CheckHowManyTimesReceiverHasTakenOutItemWithOutReturn` to enforce the 2-items-out-at-a-time rule.

---

## Feature 3: Background Jobs (IHostedService)

### 3.1 — API/BackgroundJobs/OverdueItemMonitor.cs (NEW)

```csharp
using API.Services;
using Application.Contracts.Persistence;
using Domain;
using Microsoft.EntityFrameworkCore;

namespace API.BackgroundJobs;

public class OverdueItemMonitor : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<OverdueItemMonitor> _logger;
    private readonly int _overdueDays = 7; // configurable

    public OverdueItemMonitor(IServiceScopeFactory scopeFactory, ILogger<OverdueItemMonitor> logger)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("OverdueItemMonitor started");

        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                using var scope = _scopeFactory.CreateScope();
                var repo = scope.ServiceProvider.GetRequiredService<IItemEmployeeAssignmentRepository>();
                var emailSender = scope.ServiceProvider.GetRequiredService<IEmailSender>();

                var overdueAssignments = await repo.GetOverdueAssignments(_overdueDays);

                foreach (var assignment in overdueAssignments)
                {
                    if (!assignment.IsOverdue)
                    {
                        assignment.IsOverdue = true;
                        assignment.OverdueNotifiedAt = DateTime.UtcNow;
                        await repo.UpdateAsync(assignment);
                    }

                    // Send email notification if not yet notified
                    if (assignment.OverdueEscalationLevel == 0)
                    {
                        await emailSender.SendEmailAsync(
                            assignment.ReceiverBy?.Email ?? "",
                            "Overdue Item Reminder",
                            $"Item <b>{assignment.Item?.Name}</b> was due on {assignment.DateTaken.AddDays(_overdueDays):dd MMM yyyy}. Please return it immediately."
                        );
                        assignment.OverdueEscalationLevel = 1;
                        await repo.UpdateAsync(assignment);
                    }
                }
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error checking overdue items");
            }

            await Task.Delay(TimeSpan.FromHours(6), stoppingToken);
        }
    }
}
```

### 3.2 — API/BackgroundJobs/RepairFollowUpMonitor.cs (NEW)

Similar pattern. Queries items where `DueforRepair == true` and sends notification to admin users about items still pending repair after 30 days.

### 3.3 — API/Extensions/ApplicationServiceExtensions.cs

Register:
```csharp
services.AddHostedService<OverdueItemMonitor>();
services.AddHostedService<RepairFollowUpMonitor>();
```

### 3.4 — Application/Contracts/Persistence/IItemEmployeeAssignmentRepository.cs

Add:
```csharp
Task<List<ItemEmployeeAssignment>> GetOverdueAssignments(int overdueDays);
```

### 3.5 — Persistence/Repositories/ItemEmployeeAssignmentRepository.cs

Add implementation:
```csharp
public async Task<List<ItemEmployeeAssignment>> GetOverdueAssignments(int overdueDays)
{
    var cutoffDate = DateTime.UtcNow.AddDays(-overdueDays);
    return await _dataContext.ItemEmployeeAssignments
        .Include(x => x.Item)
        .Include(x => x.ReceiverBy)
        .Where(x => !x.IsReturned && x.DateTaken <= cutoffDate)
        .ToListAsync();
}
```

### 3.6 — Modify Persistence/PersistenceServicesRegistration.cs

Register `IScopedProcessingService` if needed — no change needed as `OverdueItemMonitor` resolves repo via `IServiceScopeFactory`.

---

## Implementation Order

```
Step 1: Feature 5 — Audit Trail (foundation)
  → 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7, 5.8, 5.9

Step 2: Feature 1 — RBAC
  → 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7

Step 3: Feature 2 — Email Service
  → 2.1, 2.2, 2.3, 2.4, 2.5, 2.6

Step 4: Feature 4 — Overdue Tracking
  → 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8

Step 5: Feature 3 — Background Jobs
  → 3.1, 3.2, 3.3, 3.4, 3.5

Step 6: Run migration and test
  → dotnet ef migrations add AddAuditAndOverdueFields
  → dotnet test
```

## Migration Commands

```powershell
# From src/Persistence directory (or with --project flag):
dotnet ef migrations add AddAuditAndOverdueFields --startup-project ../API/API.csproj
dotnet ef database update --startup-project ../API/API.csproj
```
