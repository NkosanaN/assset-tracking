# Feature 1: Role-Based Access Control (RBAC)

## Files to Modify

### 1.1 — `src/API/DTOs/RegisterDto.cs`

Add role field:
```csharp
namespace API.DTOs;

public class RegisterDto
{
    // ... existing fields ...
    public string? Role { get; set; }
}
```

### 1.2 — `src/API/Controllers/AccountController.cs`

**Inject `RoleManager<IdentityRole>` and `UserManager<AppUser>`:**

In constructor, add:
```csharp
private readonly RoleManager<IdentityRole> _roleManager;
```

**Modify Register method:**

After `var result = await _userManager.CreateAsync(user, registerDto.Password);`, change to:
```csharp
if (result.Succeeded)
{
    var role = string.IsNullOrWhiteSpace(registerDto.Role)
        ? RoleConstant.Role_User_Employee
        : registerDto.Role;

    await _userManager.AddToRoleAsync(user, role);
    return await CreateUserObject(user);
}
```

**Modify Login to be async:**

Change `CreateUserObject(user)` calls to `await CreateUserObject(user)`.

**Make CreateUserObject async:**

```csharp
private async Task<UserDto> CreateUserObject(AppUser user)
{
    return new UserDto
    {
        Firstname = user.Firstname,
        Lastname = user.Lastname,
        DisplayName = user.DisplayName,
        Img = "",
        Token = await _tokenService.CreateToken(user),
        Username = user.UserName!
    };
}
```

### 1.3 — `src/API/Services/TokenService.cs`

**Inject `UserManager<AppUser>`:**

```csharp
private readonly IConfiguration _config;
private readonly UserManager<AppUser> _userManager;

public TokenService(IConfiguration config, UserManager<AppUser> userManager)
{
    _config = config;
    _userManager = userManager;
}
```

**Change `CreateToken` to be async and include roles:**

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

### 1.4 — `src/API/Extensions/IdentityServiceExtensions.cs`

Add `.AddRoles<IdentityRole>()`:
```csharp
public static IServiceCollection ConfigureIdentityService(this IServiceCollection services,
    IConfiguration config)
{
    services.AddIdentityCore<AppUser>()
        .AddRoles<IdentityRole>()
        .AddEntityFrameworkStores<DataContext>();
    // ... rest unchanged ...
}
```

### 1.5 — Decorate Controllers with `[Authorize(Roles = "...")]`

Apply to these controller files. Since `[Authorize(Roles = "...")]` requires compile-time constants, use `RoleConstant` class constants via string interpolation or concatenation:

| File | Endpoint | Attribute |
|---|---|---|
| `ItemController.cs` | Create (POST) | `[Authorize(Roles = RoleConstant.Role_User_Admin)]` |
| `ItemController.cs` | Edit (PUT) | `[Authorize(Roles = RoleConstant.Role_User_Admin)]` |
| `ItemController.cs` | Delete (DELETE) | `[Authorize(Roles = RoleConstant.Role_User_Admin)]` |
| `ItemController.cs` | BookRepair (PUT) | `[Authorize(Roles = RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Forman)]` |
| `ItemController.cs` | Get (GET) | `[Authorize(Roles = RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Employee + "," + RoleConstant.Role_User_Forman)]` |
| `ItemEmployeeAssignmentController.cs` | Create (POST) | `[Authorize(Roles = RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Forman)]` |
| `ItemEmployeeAssignmentController.cs` | Edit (PUT) | `[Authorize(Roles = RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Forman)]` |
| `ItemEmployeeAssignmentController.cs` | Delete (DELETE) | `[Authorize(Roles = RoleConstant.Role_User_Admin)]` |
| `ItemEmployeeAssignmentController.cs` | ReturnItem (PUT) | `[Authorize(Roles = RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Forman)]` |
| `ItemEmployeeAssignmentController.cs` | Get (GET) | `[Authorize(Roles = RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Employee + "," + RoleConstant.Role_User_Forman)]` |
| `DepartmentController.cs` | Create/Edit/Delete | `[Authorize(Roles = RoleConstant.Role_User_Admin)]` |
| `DepartmentController.cs` | Get | `[Authorize(Roles = RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Employee)]` |
| `SupplierController.cs` | Create/Edit/Delete | `[Authorize(Roles = RoleConstant.Role_User_Admin)]` |
| `SupplierController.cs` | Get | `[Authorize(Roles = RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Employee)]` |
| `ShelveTypeController.cs` | Create/Edit/Delete | `[Authorize(Roles = RoleConstant.Role_User_Admin)]` |
| `ShelveTypeController.cs` | Get | `[Authorize(Roles = RoleConstant.Role_User_Admin + "," + RoleConstant.Role_User_Employee)]` |
| `UserController.cs` | Get | `[Authorize(Roles = RoleConstant.Role_User_Admin)]` |

Place the attribute directly on the action method, e.g.:
```csharp
[Authorize(Roles = RoleConstant.Role_User_Admin)]
[HttpPost]
public async Task<IActionResult> CreateItem(Item item)
```

Make sure each controller file has `using Application.Core;` (or the correct namespace for `RoleConstant`) at the top.

### 1.6 — `src/Persistence/DbInitializer/DbInitializer.cs`

Add role seeding. Inject `RoleManager<IdentityRole>`:

```csharp
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
using Domain;

namespace Persistence.DbInitializer;

public class DbInitializer : IDbInitializer
{
    private readonly DataContext _dataContext;
    private readonly UserManager<AppUser> _userManager;
    private readonly RoleManager<IdentityRole> _roleManager;

    public DbInitializer(DataContext dataContext, UserManager<AppUser> userManager, RoleManager<IdentityRole> roleManager)
    {
        _dataContext = dataContext;
        _userManager = userManager;
        _roleManager = roleManager;
    }

    public async Task Initialize()
    {
        if ((await _dataContext.Database.GetPendingMigrationsAsync()).Any())
        {
            await _dataContext.Database.MigrateAsync();
        }

        // Seed roles
        var roles = new[] { "Admin", "Employee", "Forman", "Individual" };
        foreach (var role in roles)
        {
            if (!await _roleManager.RoleExistsAsync(role))
            {
                await _roleManager.CreateAsync(new IdentityRole(role));
            }
        }

        // Seed admin user if none exist
        if (!_userManager.Users.Any())
        {
            var admin = new AppUser
            {
                DisplayName = "Admin",
                Firstname = "System",
                Lastname = "Admin",
                UserName = "admin",
                Email = "admin@assettracker.com",
                EmailConfirmed = true
            };
            var result = await _userManager.CreateAsync(admin, "Admin@123!");
            if (result.Succeeded)
            {
                await _userManager.AddToRoleAsync(admin, "Admin");
            }
        }
    }
}
```

Also update `IDbInitializer` interface (likely in `Persistence/DbInitializer/IDbInitializer.cs`) if `Initialize` is not already async.

### 1.7 — `src/API/Program.cs`

Uncomment and call `SeedDatabase()`:

```csharp
app.UseAuthentication();
app.UseAuthorization();

SeedDatabase();

app.MapControllers();
// ...

void SeedDatabase()
{
    using var scope = app!.Services.CreateScope();
    var initializer = scope.ServiceProvider.GetRequiredService<IDbInitializer>();
    initializer.Initialize().Wait();
}
```
