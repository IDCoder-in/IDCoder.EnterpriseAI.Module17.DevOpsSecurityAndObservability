# Lab 11 – Implementing OpenTelemetry

## 1. Context

OpenTelemetry records traces and metrics for the order API. The console exporter prints the activity for `GET /api/orders/ORD-1001`.

## 2. Goal

Create a .NET 10 Web API named `OrderApi` with OpenTelemetry.

When the API handles `ORD-1001`, the console must show a trace or activity for that request, and the response must contain `32.08`.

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
mkdir C:\LearnPath\Module17\Lab11
cd C:\LearnPath\Module17\Lab11
dotnet new webapi -n OrderApi -f net10.0 --use-controllers
cd OrderApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderApi.http
dotnet add package OpenTelemetry.Extensions.Hosting --version 1.17.0
dotnet add package OpenTelemetry.Instrumentation.AspNetCore --version 1.17.0
dotnet add package OpenTelemetry.Exporter.Console --version 1.17.0
```

If those package versions are unavailable, use the latest 1.x versions.

### Step 2 – Create Controllers\OrdersController.cs

```csharp
using System.Diagnostics;
using Microsoft.AspNetCore.Mvc;

namespace OrderApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private static readonly ActivitySource Source = new("Northwind.Orders");

    [HttpGet("{orderId}")]
    public IActionResult GetById(string orderId)
    {
        using Activity? activity = Source.StartActivity("GetOrder");
        activity?.SetTag("order.id", orderId);
        return orderId == "ORD-1001"
            ? Ok(new { orderId, total = 32.08m })
            : NotFound();
    }
}
```

### Step 3 – Replace Program.cs

```csharp
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddOpenTelemetry()
    .ConfigureResource(resource => resource.AddService("OrderApi"))
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddSource("Northwind.Orders")
        .AddConsoleExporter())
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()
        .AddConsoleExporter());

var app = builder.Build();
app.MapControllers();
app.Run();
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5711
```

In a second terminal:

```powershell
curl.exe http://localhost:5711/api/orders/ORD-1001
```

## 6. Expected Output

The HTTP response contains `32.08`. The API console prints an OpenTelemetry activity that includes `GetOrder` or the request path.

## 7. Verification

1. Confirm the GET returns `32.08`.
2. Confirm the console exporter writes telemetry.
3. Confirm the activity tags the order ID.
