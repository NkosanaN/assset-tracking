# Refactor: Convert All DTOs from `class` to Positional `record`

Replace all pure data-carrier DTO classes with C# positional records for immutability, value equality, and conciseness.

## Files to Modify

### 6.1 — `src/API/DTOs/LoginDto.cs`

```csharp
namespace API.DTOs;

public record LoginDto(string Email, string Password);
```

### 6.2 — `src/API/DTOs/RegisterDto.cs`

```csharp
using System.ComponentModel.DataAnnotations;

namespace API.DTOs;

public record RegisterDto(
    [Required][EmailAddress] string Email,
    [Required] string Password,
    string DisplayName,
    [Required] string Username,
    [Required] string Firstname,
    [Required] string Lastname,
    string? Role,
    string AddressLine1
);
```

### 6.3 — `src/API/DTOs/UserDto.cs`

```csharp
namespace API.DTOs;

public record UserDto(
    string DisplayName,
    string Token,
    string Img,
    string Username,
    string Firstname,
    string Lastname
);
```

### 6.4 — `src/Application/Items/ItemDto.cs`

```csharp
using Domain;

namespace Application.Items;

public record ItemDto(
    Guid ItemId,
    DateTime TimeStamp,
    string Name,
    string Description,
    string? Serialno,
    string? ItemTag,
    float Cost,
    float Qty,
    DateTime DatePurchased,
    ShelveType? ShelveBy,
    bool DueforRepair
);
```

### 6.5 — `src/Application/User/AppUserDto.cs`

```csharp
namespace Application.User;

public record AppUserDto(
    string DisplayName,
    string? AddressLine1,
    string? AddressLine2,
    string? UserName,
    string? Email
);
```

### 6.6 — `src/Application/Suppliers/SupplierDto.cs`

```csharp
namespace Application.Suppliers;

public record SupplierDto(string SupplierName, string SupplierDescription);
```

### 6.7 — `src/Application/Departments/DepartmentDto.cs`

```csharp
namespace Application.Departments;

public record DepartmentDto(Guid DepartmentId, string DepartmentName, string Description);
```

### 6.8 — `src/Application/Profiles/Profile.cs`

```csharp
using Domain;

namespace Application.Profiles;

public record Profile(
    string Username,
    string DisplayName,
    string Bio,
    string Image,
    ICollection<UserPhoto> Photos
);
```

### 6.9 — `src/Application/ItemEmployeeAssignments/Dto/ItemEmployeeAssignmentRequest.cs`

```csharp
namespace Application.ItemEmployeeAssignments.Dto;

public record ItemEmployeeAssignmentRequest(
    string IssuerById,
    string ReceiverById,
    Guid ItemId,
    DateTime DateTaken,
    string IssueSignature,
    string ReceiverSignature,
    DateTime? DateReturned,
    string? Condition,
    string? ReasonForNotReturn,
    bool IsReturned
);
```

### 6.10 — `src/Application/ItemEmployeeAssignments/Dto/ItemEmployeeAssignmentResponse.cs`

```csharp
using Domain;

namespace Application.ItemEmployeeAssignments.Dto;

public record ItemEmployeeAssignmentResponse(
    Guid AssigmentId,
    Guid ItemEmployeeCode,
    AppUser? IssuerBy,
    AppUser? ReceiverBy,
    Guid ItemId,
    Item? Item,
    DateTime DateTaken,
    string IssueSignature,
    string ReceiverSignature,
    DateTime? DateReturned,
    string? ReturnedCondition,
    string? ResonForNotReturn,
    bool IsReturned
);
```

## AutoMapper Considerations

AutoMapper 12+ supports mapping to positional records — it resolves constructor parameters by name (case-insensitive). The existing `CreateMap` profiles in `MappingProfiles.cs` continue to work unchanged:

```csharp
CreateMap<Item, ItemDto>();               // works — matches Item.ItemId → ItemDto.ItemId, etc.
CreateMap<ItemEmployeeAssignment, ItemEmployeeAssignmentResponse>();  // works
```

No changes to `MappingProfiles.cs` are needed.

## Usage Impact

**Creating DTOs outside of AutoMapper** changes from:
```csharp
// Before (class):
var dto = new ItemDto { Name = "Laptop", Cost = 1200 };

// After (positional record):
var dto = new ItemDto(default, default, "Laptop", default, ...);
```

For readability in manual creation, use named parameters:
```csharp
var dto = new ItemDto(
    ItemId: Guid.NewGuid(),
    Name: "Laptop",
    Cost: 1200,
    ...
);
```

## Order of Application

Apply this **before** Feature 2 (RBAC) since `RegisterDto` gains a `Role` field in that feature — convert to record first, then add `string? Role` to the record's parameter list in step 6.2 above.
