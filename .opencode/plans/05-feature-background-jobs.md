# Feature 3: Background Jobs (IHostedService)

## Files to Create

### 3.1 — `src/API/BackgroundJobs/OverdueItemMonitor.cs`

```csharp
using API.Services;
using Application.Contracts.Persistence;
using Microsoft.EntityFrameworkCore;

namespace API.BackgroundJobs;

public class OverdueItemMonitor : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<OverdueItemMonitor> _logger;
    private readonly int _overdueDays = 7;

    public OverdueItemMonitor(IServiceScopeFactory scopeFactory, ILogger<OverdueItemMonitor> logger)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("OverdueItemMonitor background service started");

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
                    // Mark as overdue if not already flagged
                    if (!assignment.IsOverdue)
                    {
                        assignment.IsOverdue = true;
                        assignment.OverdueNotifiedAt = DateTime.UtcNow;
                        await repo.UpdateAsync(assignment);
                    }

                    // Send escalation email based on level
                    var receiverEmail = assignment.ReceiverBy?.Email;
                    if (string.IsNullOrWhiteSpace(receiverEmail)) continue;

                    if (assignment.OverdueEscalationLevel == 0)
                    {
                        await emailSender.SendEmailAsync(
                            receiverEmail,
                            "Overdue Item Reminder",
                            $"Dear {assignment.ReceiverBy?.DisplayName},<br/><br/>" +
                            $"The item <b>{assignment.Item?.Name}</b> (Serial: {assignment.Item?.Serialno}) " +
                            $"was taken on {assignment.DateTaken:dd MMM yyyy} and is now overdue. " +
                            $"Please return it as soon as possible.<br/><br/>Thank you."
                        );
                        assignment.OverdueEscalationLevel = 1;
                        await repo.UpdateAsync(assignment);
                        _logger.LogInformation("Sent first overdue notice for assignment {Id}", assignment.AssigmentId);
                    }
                    else if (assignment.OverdueEscalationLevel == 1 &&
                             assignment.OverdueNotifiedAt.HasValue &&
                             (DateTime.UtcNow - assignment.OverdueNotifiedAt.Value).TotalDays > 7)
                    {
                        // Second escalation after another 7 days
                        await emailSender.SendEmailAsync(
                            receiverEmail,
                            "URGENT: Overdue Item Escalation",
                            $"Dear {assignment.ReceiverBy?.DisplayName},<br/><br/>" +
                            $"This is a second notice regarding the overdue item <b>{assignment.Item?.Name}</b>. " +
                            $"Please return it immediately to avoid further escalation.<br/><br/>Thank you."
                        );
                        assignment.OverdueEscalationLevel = 2;
                        await repo.UpdateAsync(assignment);
                        _logger.LogInformation("Sent second overdue notice for assignment {Id}", assignment.AssigmentId);
                    }
                }
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error occurred while checking overdue items");
            }

            // Run every 6 hours
            await Task.Delay(TimeSpan.FromHours(6), stoppingToken);
        }

        _logger.LogInformation("OverdueItemMonitor background service stopped");
    }
}
```

### 3.2 — `src/API/BackgroundJobs/RepairFollowUpMonitor.cs`

```csharp
using Application.Contracts.Persistence;
using Microsoft.EntityFrameworkCore;

namespace API.BackgroundJobs;

public class RepairFollowUpMonitor : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<RepairFollowUpMonitor> _logger;
    private readonly int _repairFollowUpDays = 30;

    public RepairFollowUpMonitor(IServiceScopeFactory scopeFactory, ILogger<RepairFollowUpMonitor> logger)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("RepairFollowUpMonitor background service started");

        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                using var scope = _scopeFactory.CreateScope();
                var itemRepo = scope.ServiceProvider.GetRequiredService<IItemRepository>();

                var itemsPendingRepair = await itemRepo.GetItemsPendingRepairOlderThan(_repairFollowUpDays);

                foreach (var item in itemsPendingRepair)
                {
                    _logger.LogWarning(
                        "Item {ItemId} ({Name}) has been marked for repair for over {Days} days",
                        item.ItemId, item.Name, _repairFollowUpDays);
                }

                if (itemsPendingRepair.Any())
                {
                    _logger.LogInformation(
                        "Found {Count} item(s) pending repair for more than {Days} days",
                        itemsPendingRepair.Count, _repairFollowUpDays);
                }
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error occurred while checking repair follow-ups");
            }

            // Run daily
            await Task.Delay(TimeSpan.FromDays(1), stoppingToken);
        }

        _logger.LogInformation("RepairFollowUpMonitor background service stopped");
    }
}
```

## Files to Modify

### 3.3 — `src/API/Extensions/ApplicationServiceExtensions.cs`

Add to `ConfigureApiServices`:
```csharp
services.AddHostedService<OverdueItemMonitor>();
services.AddHostedService<RepairFollowUpMonitor>();
```

Add using at top:
```csharp
using API.BackgroundJobs;
```

### 3.4 — `src/Application/Contracts/Persistence/IItemRepository.cs`

Add:
```csharp
Task<List<Item>> GetItemsPendingRepairOlderThan(int days);
```

### 3.5 — `src/Persistence/Repositories/ItemRepository.cs`

Add implementation:
```csharp
public async Task<List<Item>> GetItemsPendingRepairOlderThan(int days)
{
    var cutoffDate = DateTime.UtcNow.AddDays(-days);
    return await _dataContext.Items
        .Where(x => x.DueforRepair && x.TimeStamp <= cutoffDate && !x.IsDeleted)
        .ToListAsync();
}
```
