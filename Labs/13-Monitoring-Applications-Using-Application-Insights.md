# Lab 13 – Monitoring Applications Using Application Insights

## 1. Context

Application Insights collects request telemetry from the order API. The connection string comes from the environment. Locally, the API still returns `ORD-1001` when the connection string is absent, and it prints whether telemetry is configured.

## 2. Goal

Create a .NET 10 Web API named `OrderApi`.

When the API is running, `GET http://localhost:5714/api/orders/ORD-1001` must return `32.08`. If `APPLICATIONINSIGHTS_CONNECTION_STRING` is set, the API must enable Application Insights.

## 3. Prerequisites

- .NET 10 SDK
- Optional: an Application Insights resource
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
$env:APPLICATIONINSIGHTS_CONNECTION_STRING = "<your-connection-string>"
```

Never commit the connection string.

## 4. Step-by-Step Practice

### Step 1 – Create the API

```powershell
mkdir C:\LearnPath\Module17\Lab13
cd C:\LearnPath\Module17\Lab13
dotnet new webapi -n OrderApi -f net10.0 --use-controllers
cd OrderApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderApi.http
dotnet add package Microsoft.ApplicationInsights.AspNetCore --version 2.23.0
```

### Step 2 – Create Controllers\OrdersController.cs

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

### Step 3 – Replace Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

string? insights = Environment.GetEnvironmentVariable("APPLICATIONINSIGHTS_CONNECTION_STRING");
if (!string.IsNullOrWhiteSpace(insights))
{
    builder.Services.AddApplicationInsightsTelemetry();
    Console.WriteLine("Telemetry: ApplicationInsights");
}
else
{
    Console.WriteLine("Telemetry: LocalOnly");
}

var app = builder.Build();
app.MapControllers();
app.Run();
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5714
```

In a second terminal:

```powershell
curl.exe http://localhost:5714/api/orders/ORD-1001
```

## 6. Expected Output

```json
{"orderId":"ORD-1001","total":32.08}
```

The API prints `Telemetry: ApplicationInsights` or `Telemetry: LocalOnly`.

## 7. Verification

1. Confirm the GET returns `32.08`.
2. Confirm the telemetry mode is printed.
3. If Application Insights is configured, confirm a request appears in Azure after a short delay.
