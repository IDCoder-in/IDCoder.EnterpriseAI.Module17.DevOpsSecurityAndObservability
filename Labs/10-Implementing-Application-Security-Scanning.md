# Lab 10 – Implementing Application Security Scanning

## 1. Context

Security scanning looks for vulnerable packages and unsafe patterns before release. `dotnet list package --vulnerable` reports known package advisories. The order API must not embed secrets.

## 2. Goal

Create a .NET 10 Web API named `OrderApi`.

The scan command must run. The application source must not contain a password or API key. The API must return `ORD-1001` total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the API

```powershell
mkdir C:\LearnPath\Module17\Lab10
cd C:\LearnPath\Module17\Lab10
dotnet new webapi -n OrderApi -f net10.0 --use-controllers
cd OrderApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderApi.http
```

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace OrderApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet("{orderId}")]
    public IActionResult GetById(string orderId) =>
        orderId == "ORD-1001"
            ? Ok(new { orderId, total = 32.08m })
            : NotFound();
}
```

Replace `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

### Step 2 – Scan packages

```powershell
dotnet list package --vulnerable --include-transitive
```

### Step 3 – Search for secrets

```powershell
Select-String -Path .\*.cs,.\*.json -Pattern "Password=|ApiKey|GROQ_API_KEY"
```

The search must return no matches.

## 5. Execution

```powershell
dotnet run --urls http://localhost:5710
```

In a second terminal:

```powershell
curl.exe http://localhost:5710/api/orders/ORD-1001
```

## 6. Expected Output

```json
{"orderId":"ORD-1001","total":32.08}
```

The package scan completes. The secret search returns no source matches.

## 7. Verification

1. Confirm the vulnerability scan runs.
2. Confirm no secret pattern is found in source.
3. Confirm the API returns `32.08`.
