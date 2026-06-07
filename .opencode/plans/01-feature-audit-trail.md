# Feature 5: Audit Trail + Soft Delete

## Files to Create

### 5.1 — `src/Domain/Common/BaseAuditableEntity.cs`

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

### 5.2 — `src/Domain/AuditLog.cs`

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

### 5.3 — `src/Persistence/Interceptors/AuditableInterceptor.cs`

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

---

## Files to Modify

## Files to Create

### 5.4 — `src/Domain/Enums/ItemStatus.cs`

```csharp
namespace Domain.Enums;

public enum ItemStatus
{
    Available = 0,
    Issued = 1,
    UnderRepair = 2,
    Lost = 3,
    WrittenOff = 4
}
```

### 5.5 — `src/Domain/Item.cs`

- Change `public class Item` → `public class Item : BaseAuditableEntity`
- Add `using Domain.Common;` and `using Domain.Enums;`
- Remove existing `CreatedById` / `CreatedBy` properties (now inherited)
- Change `public string ItemStatus` to `public ItemStatus ItemStatus { get; set; } = ItemStatus.Available;`

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using Domain.Common;
using Domain.Enums;

namespace Domain;

[Table("tblitem")]
public class Item : BaseAuditableEntity
{
    [Key]
    public Guid ItemId { get; set; }
    public string Serialno { get; set; } = string.Empty;
    public DateTime TimeStamp { get; set; } = DateTime.Now;
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public string? ItemTag { get; set; }
    public float Cost { get; set; } = 0.00f;
    public float Qty { get; set; } = 0.00f;
    public DateTime DatePurchased { get; set; }
    public bool DueforRepair { get; set; }
    public ItemStatus ItemStatus { get; set; } = ItemStatus.Available;
    [ForeignKey("ShelveBy")]
    public Guid ShelfId { get; set; }
    public ShelveType? ShelveBy { get; set; }
}
```

### 5.5 — `src/Domain/ItemEmployeeAssignment.cs`

- Change to inherit `BaseAuditableEntity`
- Add `using Domain.Common;`
- Add overdue fields

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using Domain.Common;

namespace Domain;

[Table("tblitememployeeassignment")]
public class ItemEmployeeAssignment : BaseAuditableEntity
{
    [Key]
    public Guid AssigmentId { get; set; }

    [ForeignKey("IssuerBy")]
    public string IssuerById { get; set; }
    public AppUser? IssuerBy { get; set; }

    [ForeignKey("ReceiverBy")]
    public string ReceiverById { get; set; }
    public AppUser? ReceiverBy { get; set; }

    public Guid ItemId { get; set; }
    public Item? Item { get; set; }
    public DateTime DateTaken { get; set; }
    public string IssueSignature { get; set; } = string.Empty;
    public string ReceiverSignature { get; set; } = string.Empty;
    public DateTime? DateReturned { get; set; } = null;
    public string? Condition { get; set; } = null;
    public string? ReasonForNotReturn { get; set; } = null;
    public bool IsReturned { get; set; } = false;
    public bool IsOverdue { get; set; }
    public DateTime? OverdueNotifiedAt { get; set; }
    public int OverdueEscalationLevel { get; set; } = 0; // 0=ok, 1=notice, 2=escalated, 3=written-off
}
```

### 5.6 — `src/Domain/Department.cs`

```csharp
using System.ComponentModel.DataAnnotations.Schema;
using Domain.Common;

namespace Domain;

[Table("tbldepartment")]
public class Department : BaseAuditableEntity
{
    public Guid DepartmentId { get; set; }
    public string DepartmentName { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
}
```

### 5.7 — `src/Domain/Supplier.cs`

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using Domain.Common;

namespace Domain;

[Table("tbSupplier")]
public class Supplier : BaseAuditableEntity
{
    [Key]
    public Guid SupplierId { get; set; }
    public string SupplierName { get; set; } = string.Empty;
    public string SupplierDescription { get; set;} = string.Empty;
    public DateTime  BookingDate { get; set; } = DateTime.Now;
}
```

### 5.8 — `src/Domain/Transferhistory.cs`

- Remove existing `CreatedById` / `CreatedBy` fields (now inherited)
- Add `using Domain.Common;`
- Inherit `BaseAuditableEntity`

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using Domain.Common;

namespace Domain;

[Table("tbltransferhistory")]
public class Transferhistory : BaseAuditableEntity
{
    [Key]
    public Guid HistoryId { get; set; }
    public string TransferredFrom { get; set; } = string.Empty;
    public string TransferredTo { get; set; } = string.Empty;

    [ForeignKey("Item")]
    public Guid ItemById { get; set; }
    public Item? Item { get; set; }
    public DateTime DateTransfer { get; set; } = DateTime.Now;
    public string Remarks { get; set; } = string.Empty;
}
```

### 5.9 — `src/Domain/ShelveType.cs`

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using Domain.Common;

namespace Domain;

public class ShelveType : BaseAuditableEntity
{
    [Key]
    public Guid ShelfId { get; set; }
    public string ShelfTag { get; set;} = string.Empty;
}
```

### 5.10 — `src/Application/Contracts/Persistence/IUserAccessor.cs`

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

### 5.11 — `src/Infrastructure/Security/UserAccessor.cs`

Add method to existing class:
```csharp
public string GetUserId()
{
    return _httpContextAccessor.HttpContext.User.FindFirstValue(ClaimTypes.NameIdentifier);
}
```

### 5.12 — `src/Persistence/DataContext.cs`

```csharp
using Domain;
using Domain.Common;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;

namespace Persistence;

public class DataContext : IdentityDbContext<AppUser>
{
    public DataContext(DbContextOptions options) : base(options)
    {
    }
    public DbSet<Item> Items { get; set; }
    public DbSet<ItemImage> ItemImages { get; set; }
    public DbSet<UserPhoto> UserPhotos { get; set; }
    public DbSet<ItemEmployeeAssignment> ItemEmployeeAssignments { get; set; }
    public DbSet<ShelveType> ShelveTypes { get; set; }
    public DbSet<Transferhistory> TransferHistory { get; set; }
    public DbSet<Department> Departments { get; set; }
    public DbSet<Supplier> Suppliers { get; set; }
    public DbSet<AuditLog> AuditLogs { get; set; }

    protected override void OnModelCreating(ModelBuilder builder)
    {
        base.OnModelCreating(builder);

        builder.Entity<Item>().HasQueryFilter(x => !x.IsDeleted);
        builder.Entity<ItemEmployeeAssignment>().HasQueryFilter(x => !x.IsDeleted);
        builder.Entity<Department>().HasQueryFilter(x => !x.IsDeleted);
        builder.Entity<Supplier>().HasQueryFilter(x => !x.IsDeleted);
        builder.Entity<Transferhistory>().HasQueryFilter(x => !x.IsDeleted);
        builder.Entity<ShelveType>().HasQueryFilter(x => !x.IsDeleted);
    }
}
```

### 5.13 — `src/Persistence/PersistenceServicesRegistration.cs`

```csharp
using Application.Contracts.Persistence;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Persistence.DbInitializer;
using Persistence.Interceptors;
using Persistence.Repositories;

namespace Persistence;

public static class PersistenceServicesRegistration
{
    public static IServiceCollection ConfigurePersistenceService(this IServiceCollection srv, IConfiguration config)
    {
        srv.AddSingleton<AuditableInterceptor>();

        srv.AddDbContext<DataContext>((sp, opt) =>
            opt.UseSqlServer(config.GetConnectionString("DefaultConnection"))
               .AddInterceptors(sp.GetRequiredService<AuditableInterceptor>())
        );

        srv.AddScoped(typeof(IGenericRepository<>), typeof(GenericRepository<>));

        srv.AddScoped<IItemEmployeeAssignmentRepository, ItemEmployeeAssignmentRepository>();
        srv.AddScoped<IDepartmentRepository, DepartmentRepository>();
        srv.AddScoped<IItemRepository, ItemRepository>();
        srv.AddScoped<IShelveRepository, ShelveRepository>();
        srv.AddScoped<ISupplierRepository, SupplierRepository>();
        srv.AddScoped<IUserRepository, UserRepository>();
        srv.AddScoped<IDbInitializer, DbInitializer.DbInitializer>();

        return srv;
    }
}
```

### 5.14 — `src/Persistence/Repositories/GenericRepository.cs`

Change `DeleteAsync` to soft-delete:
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

### Migration Command

```powershell
# From repo root, run:
dotnet ef migrations add AddAuditAndOverdueFields --project src/Persistence/Persistence.csproj --startup-project src/API/API.csproj
dotnet ef database update --project src/Persistence/Persistence.csproj --startup-project src/API/API.csproj
```
