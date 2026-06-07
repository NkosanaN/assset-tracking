# Feature 4: Overdue Item Tracking & Escalation

## Files to Create

### 4.1 — `src/Application/ItemEmployeeAssignments/Overdue/ListOverdue.cs`

```csharp
using Application.Contracts.Persistence;
using Application.Core;
using Application.ItemEmployeeAssignments.Dto;
using AutoMapper;
using AutoMapper.QueryableExtensions;
using MediatR;
using Microsoft.EntityFrameworkCore;

namespace Application.ItemEmployeeAssignments.Overdue;

public class ListOverdue
{
    public class Query : IRequest<Result<PagedList<ItemEmployeeAssignmentResponse>>>
    {
        public PagingParams? Params { get; set; }
    }

    public class Handler : IRequestHandler<Query, Result<PagedList<ItemEmployeeAssignmentResponse>>>
    {
        private readonly IItemEmployeeAssignmentRepository _context;
        private readonly IMapper _mapper;

        public Handler(IItemEmployeeAssignmentRepository context, IMapper mapper)
        {
            _context = context;
            _mapper = mapper;
        }

        public async Task<Result<PagedList<ItemEmployeeAssignmentResponse>>> Handle(Query request, CancellationToken cancellationToken)
        {
            var query = await _context.GetOverdueAssignmentsQueryable();

            var mappedQuery = query.ProjectTo<ItemEmployeeAssignmentResponse>(_mapper.ConfigurationProvider);

            var pagedList = await PagedList<ItemEmployeeAssignmentResponse>.CreateAsync(
                mappedQuery, request.Params!.PageNumber, request.Params.PageSize);

            return Result<PagedList<ItemEmployeeAssignmentResponse>>.Success(pagedList);
        }
    }
}
```

### 4.2 — `src/Application/ItemEmployeeAssignments/Overdue/EscalateOverdue.cs`

```csharp
using Application.Contracts.Persistence;
using Application.Core;
using Domain;
using MediatR;

namespace Application.ItemEmployeeAssignments.Overdue;

public class EscalateOverdue
{
    public class Command : IRequest<Result<Unit>>
    {
        public Guid AssignmentId { get; set; }
    }

    public class Handler : IRequestHandler<Command, Result<Unit>>
    {
        private readonly IItemEmployeeAssignmentRepository _context;
        private readonly IUserAccessor _userAccessor;

        public Handler(IItemEmployeeAssignmentRepository context, IUserAccessor userAccessor)
        {
            _context = context;
            _userAccessor = userAccessor;
        }

        public async Task<Result<Unit>> Handle(Command request, CancellationToken cancellationToken)
        {
            var assignment = await _context.GetItemEmployeeAssignmentById(request.AssignmentId);

            if (assignment is null)
                return Result<Unit>.Failure("Assignment not found");

            if (!assignment.IsOverdue)
                return Result<Unit>.Failure("Item is not overdue yet");

            if (assignment.OverdueEscalationLevel >= 3)
                return Result<Unit>.Failure("Item already reached max escalation level. Consider marking as lost.");

            assignment.OverdueEscalationLevel++;

            var result = await _context.UpdateAsync(assignment);

            if (!result) return Result<Unit>.Failure("Failed to escalate overdue item");

            return Result<Unit>.Success(Unit.Value);
        }
    }
}
```

### 4.3 — `src/Application/ItemEmployeeAssignments/Overdue/MarkAsLost.cs`

```csharp
using Application.Contracts.Persistence;
using Application.Core;
using Domain;
using MediatR;

namespace Application.ItemEmployeeAssignments.Overdue;

public class MarkAsLost
{
    public class Command : IRequest<Result<Unit>>
    {
        public Guid AssignmentId { get; set; }
    }

    public class Handler : IRequestHandler<Command, Result<Unit>>
    {
        private readonly IItemEmployeeAssignmentRepository _assignmentRepo;
        private readonly IItemRepository _itemRepo;

        public Handler(IItemEmployeeAssignmentRepository assignmentRepo, IItemRepository itemRepo)
        {
            _assignmentRepo = assignmentRepo;
            _itemRepo = itemRepo;
        }

        public async Task<Result<Unit>> Handle(Command request, CancellationToken cancellationToken)
        {
            var assignment = await _assignmentRepo.GetItemEmployeeAssignmentById(request.AssignmentId);

            if (assignment is null)
                return Result<Unit>.Failure("Assignment not found");

            // Mark the item as lost
            var item = await _itemRepo.GetItemWithShelveById(assignment.ItemId);
            if (item is null)
                return Result<Unit>.Failure("Associated item not found");

            item.ItemStatus = Domain.Enums.ItemStatus.Lost;

            // Close the assignment
            assignment.IsReturned = true;
            assignment.DateReturned = DateTime.UtcNow;
            assignment.ReasonForNotReturn = "Marked as Lost";
            assignment.Condition = "Lost";

            await _itemRepo.UpdateAsync(item);
            await _assignmentRepo.UpdateAsync(assignment);

            return Result<Unit>.Success(Unit.Value);
        }
    }
}
```

### 4.4 — `src/API/Controllers/OverdueController.cs`

```csharp
using Application.Core;
using Application.ItemEmployeeAssignments.Overdue;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

namespace API.Controllers;

[Route("api/[controller]")]
[ApiController]
[Authorize(Roles = "Admin,Forman")]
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

## Files to Modify

### 4.5 — `src/Application/Contracts/Persistence/IItemEmployeeAssignmentRepository.cs`

Add:
```csharp
Task<IQueryable<ItemEmployeeAssignment>> GetOverdueAssignmentsQueryable();
Task<List<ItemEmployeeAssignment>> GetOverdueAssignments(int overdueDays);
```

### 4.6 — `src/Persistence/Repositories/ItemEmployeeAssignmentRepository.cs`

Add implementations:
```csharp
public async Task<List<ItemEmployeeAssignment>> GetOverdueAssignments(int overdueDays)
{
    var cutoffDate = DateTime.UtcNow.AddDays(-overdueDays);
    return await _dataContext.ItemEmployeeAssignments
        .Include(x => x.Item)
        .Include(x => x.ReceiverBy)
        .Where(x => !x.IsReturned && x.DateTaken <= cutoffDate && !x.IsDeleted)
        .ToListAsync();
}

public Task<IQueryable<ItemEmployeeAssignment>> GetOverdueAssignmentsQueryable()
{
    var query = _dataContext.ItemEmployeeAssignments
        .AsNoTracking()
        .Include(c => c.Item)
        .Include(x => x.IssuerBy)
        .Include(x => x.ReceiverBy)
        .Where(x => x.IsOverdue && !x.IsDeleted)
        .AsQueryable();

    return Task.FromResult(query);
}
```

### 4.7 — `src/Application/ItemEmployeeAssignments/Create.cs`

After creating assignment, set Item.Status to "Issued":

In `Handler.Handle`, after `var result = await _context.CreateAsync(employeeAssignment);`:
```csharp
// Update item status to Issued
var item = await _itemRepository.GetItemWithShelveById(request.ItemEmployeeAssignment.ItemId);
if (item is not null)
{
    item.ItemStatus = Domain.Enums.ItemStatus.Issued;
    await _itemRepository.UpdateAsync(item);
}
```

Inject `IItemRepository _itemRepository` into the Handler constructor.

### 4.8 — `src/Application/ItemEmployeeAssignments/ReturnItem.cs`

After returning item, set Item.Status back to "Available":

In `Handler.Handle`, after successful return:
```csharp
// Update item status back to Available
var assignment = await _context.GetItemEmployeeAssignmentById(request.iItem.AssigmentId);
if (assignment is not null)
{
    var item = await _itemRepo.GetItemWithShelveById(assignment.ItemId);
    if (item is not null)
    {
        item.ItemStatus = Domain.Enums.ItemStatus.Available;
        await _itemRepo.UpdateAsync(item);
    }
}
```

Inject `IItemRepository _itemRepo` into the Handler constructor.

### 4.9 — `src/Application/ItemEmployeeAssignments/Create.cs`

Uncomment the `CheckHowManyTimesReceiverHasTakenOutItemWithOutReturn` call:

```csharp
var r2 = await _context
    .CheckHowManyTimesReceiverHasTakenOutItemWithOutReturn(request.ItemEmployeeAssignment.ReceiverById);

if (!r2.Item1) return Result<Unit>.Failure(r2.Item2);
```
