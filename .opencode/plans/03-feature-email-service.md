# Feature 2: Fix Email Service

## Files to Create

### 2.1 — `src/API/Services/IEmailSender.cs` (Full rewrite)

```csharp
namespace API.Services;

public interface IEmailSender
{
    Task SendEmailAsync(string to, string subject, string body);
}
```

### 2.2 — `src/API/Services/EmailSender.cs` (Full rewrite)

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

## Files to Modify

### 2.3 — `src/API/appsettings.Development.json`

Replace empty EmailConfiguration section:
```json
"EmailConfiguration": {
  "From": "rowena68@ethereal.email",
  "SmtpServer": "smtp.ethereal.email",
  "Port": 587,
  "UserName": "rowena68@ethereal.email",
  "Password": "RtuWJwwtUt3CWvvbWp"
}
```

### 2.4 — `src/API/appsettings.json`

Add placeholder section (if not present):
```json
"EmailConfiguration": {
  "From": "",
  "SmtpServer": "",
  "Port": 587,
  "UserName": "",
  "Password": ""
}
```

### 2.5 — `src/API/Extensions/ApplicationServiceExtensions.cs`

Add to `ConfigureApiServices`:
```csharp
services.AddScoped<IEmailSender, EmailSender>();
```

### 2.6 — `src/API/Program.cs`

Add before `builder.Services.AddControllers(...)`:
```csharp
builder.Services.Configure<EmailConfiguration>(builder.Configuration.GetSection("EmailConfiguration"));
```

Add using at top:
```csharp
using Domain;
```
