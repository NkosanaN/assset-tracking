# Feature 7: Integrate .NET Aspire Orchestration — Final Plan

## Current State (Already Done)

| Item | Status |
|---|---|
| AppHost project (`ItemManagementSysterm.AppHost`) | ✅ Created, targets `net10.0`, references API |
| ServiceDefaults project (`ItemManagementSysterm.ServiceDefaults`) | ✅ Created, targets `net10.0` |
| Both projects in solution | ✅ Added to `.sln` |
| `aspire.config.json` | ✅ Present |
| API upgraded to `net10.0` | ✅ Done |
| ServiceDefaults ref in API `.csproj` | ✅ Added |
| All projects target `net10.0` | ✅ Application, Domain, Persistence, Infrastructure all done |

## Remaining Implementation

### 1. Add `Aspire.Hosting.SqlServer` package to AppHost

**File:** `src/ItemManagementSysterm.AppHost/ItemManagementSysterm.AppHost.csproj`

Add inside `<ItemGroup>`:
```xml
<PackageReference Include="Aspire.Hosting.SqlServer" Version="13.2.0" />
```

### 2. Update `AppHost.cs` — wire SQL Server + API

**File:** `src/ItemManagementSysterm.AppHost/AppHost.cs`

Replace current content with:
```csharp
var builder = DistributedApplication.CreateBuilder(args);

var sqlPassword = builder.AddParameter("sql-password", secret: true);

var sql = builder.AddSqlServer("sql", password: sqlPassword)
    .WithLifetime(ContainerLifetime.Persistent)
    .WithDataVolume("asset-tracking-sql-data");

var db = sql.AddDatabase("DefaultConnection");

var api = builder.AddProject<Projects.API>("api")
    .WithReference(db)
    .WaitFor(sql);

builder.Build().Run();
```

Key detail: `AddDatabase("DefaultConnection")` — this matches the existing config key `ConnectionStrings:DefaultConnection` the API already reads, so **no EF Core code change is needed**.

### 3. Set SQL password in user secrets

```powershell
cd src\ItemManagementSysterm.AppHost
dotnet user-secrets set "Parameters:sql-password" "S3cur3P@ssW0rd!"
```

If you skip this, Aspire auto-generates a random password and logs it in the dashboard.

### 4. Add ServiceDefaults to API `Program.cs`

**File:** `src/API/Program.cs`

Add right after `var builder = WebApplication.CreateBuilder(args);`:
```csharp
builder.AddServiceDefaults();
```

Add right after `app.MapControllers();`:
```csharp
app.MapDefaultEndpoints();
```

### 5. Update NuGet packages from `7.0.x` to `10.0.x`

**Critical packages that will break on net10.0 if not updated:**

| Project | Package | Old | New |
|---|---|---|---|
| `API.csproj` | `Microsoft.AspNetCore.Authentication.JwtBearer` | 7.0.5 | 10.0.x |
| `API.csproj` | `Microsoft.AspNetCore.Identity.UI` | 7.0.5 | 10.0.x |
| `API.csproj` | `Microsoft.AspNetCore.OpenApi` | 7.0.5 | 10.0.x |
| `API.csproj` | `Microsoft.EntityFrameworkCore.Design` | 7.0.5 | 10.0.x |
| `API.csproj` | `Microsoft.EntityFrameworkCore.SqlServer` | 7.0.5 | 10.0.x |
| `API.csproj` | `Microsoft.EntityFrameworkCore.Tools` | 7.0.5 | 10.0.x |
| `Application.csproj` | `Microsoft.EntityFrameworkCore` | 7.0.5 | 10.0.x |
| `Domain.csproj` | `Microsoft.Extensions.Identity.Stores` | 7.0.3 | 10.0.x |
| `Persistence.csproj` | `Microsoft.AspNetCore.Identity.EntityFrameworkCore` | 7.0.3 | 10.0.x |
| `Persistence.csproj` | `Microsoft.EntityFrameworkCore.SqlServer` | 7.0.3 | 10.0.x |
| `Persistence.csproj` | `Microsoft.EntityFrameworkCore.Sqlite` | 7.0.2 | 10.0.x |
| `Persistence.csproj` | `Microsoft.EntityFrameworkCore.Tools` | 7.0.3 | 10.0.x |
| `Persistence.csproj` | `Npgsql.EntityFrameworkCore.PostgreSQL` | 7.0.3/4 | 10.0.x |

**Non-essential but recommended updates:**

| Project | Package | Old | New |
|---|---|---|---|
| `API.csproj` | `Serilog.AspNetCore` | 6.1.0 | 10.0.x |
| `API.csproj` | `Swashbuckle.AspNetCore` | 6.5.0 | 7.x |
| `API.csproj` | `System.IdentityModel.Tokens.Jwt` | 6.30.0 | 8.x |
| `API.csproj` | `System.Data.SqlClient` | 4.8.5 | 6.x |
| `API.csproj` | `MailKit` | 4.0.0 | 4.11.0 |
| `API.csproj` | `MimeKit` | 4.0.0 | 4.11.0 |
| `API.csproj` | `ExcelDataReader.DataSet` | 3.6.0 | 3.7.0 |
| `API.csproj` | `Microsoft.VisualStudio.Azure.Containers.Tools.Targets` | 1.18.1 | Remove (no Dockerfile needed) |
| `API.csproj` | `sqlite-net` | 1.6.292 | Remove (not needed with SQL Server) |

### 6. Build and Run

```powershell
cd src\ItemManagementSysterm.AppHost
dotnet restore
dotnet build
dotnet run
```

The Aspire Dashboard opens with:
- **api** resource — status, logs, traces, metrics, Swagger link
- **sql** resource — SQL Server container status
- Real-time OpenTelemetry data from ServiceDefaults

### 7. (After validation) Clean up legacy files

Once Aspire is working:
```
docker-compose.yml  → delete
Dockerfile          → delete
.dockerignore       → delete
```

Also update `Program.cs` — since ServiceDefaults provides health checks via `MapDefaultEndpoints()`, the existing `ExceptionMiddleware` can remain (it's complementary, not conflicting).

## Example: Final AppHost.cs

```csharp
var builder = DistributedApplication.CreateBuilder(args);

var sqlPassword = builder.AddParameter("sql-password", secret: true);

var sql = builder.AddSqlServer("sql", password: sqlPassword)
    .WithLifetime(ContainerLifetime.Persistent)
    .WithDataVolume("asset-tracking-sql-data");

var db = sql.AddDatabase("DefaultConnection");

var api = builder.AddProject<Projects.API>("api")
    .WithReference(db)
    .WaitFor(sql);

builder.Build().Run();
```

The SQL connection string from Aspire is injected as `ConnectionStrings:DefaultConnection`, which matches the existing key in `appsettings.json` — EF Core picks it up automatically.

## Migration: EF Core + Aspire

Since Aspire manages the SQL Server container, just run the migration normally:

```powershell
dotnet ef database update --project src\Persistence\Persistence.csproj --startup-project src\API\API.csproj
```

Or let `DbInitializer` handle it (once uncommented in `Program.cs`).
