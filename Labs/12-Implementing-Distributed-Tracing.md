# Lab 12 – Implementing Distributed Tracing

## 1. Context

A gateway call becomes one trace with two spans: the gateway span and the order API span. A correlation ID travels with the request.

## 2. Goal

Create `OrderApi` and `OrderGateway`.

When both are running, `GET http://localhost:5712/api/orders/ORD-1001` must return `32.08` and echo `X-Correlation-Id`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
```

This lab is self-contained. Use two terminals for the two processes.

## 4. Step-by-Step Practice

### Step 1 – Create the order API

```powershell
mkdir C:\LearnPath\Module17\Lab12
cd C:\LearnPath\Module17\Lab12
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
    public IActionResult GetById(string orderId)
    {
        string correlationId = Request.Headers["X-Correlation-Id"].ToString();
        Response.Headers["X-Correlation-Id"] = correlationId;
        return orderId == "ORD-1001"
            ? Ok(new { orderId, total = 32.08m, correlationId })
            : NotFound();
    }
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

### Step 2 – Create the gateway

```powershell
cd C:\LearnPath\Module17\Lab12
dotnet new web -n OrderGateway -f net10.0
```

Replace `OrderGateway\Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
app.MapGet("/api/orders/{orderId}", async (HttpContext context, string orderId) =>
{
    string correlationId = context.Request.Headers["X-Correlation-Id"].FirstOrDefault() ?? Guid.NewGuid().ToString("N");
    using var client = new HttpClient();
    client.DefaultRequestHeaders.Add("X-Correlation-Id", correlationId);
    using HttpResponseMessage apiResponse = await client.GetAsync($"http://localhost:5713/api/orders/{orderId}");
    string body = await apiResponse.Content.ReadAsStringAsync();
    context.Response.Headers["X-Correlation-Id"] = correlationId;
    return Results.Content(body, "application/json");
});
app.Run();
```

## 5. Execution

```powershell
cd C:\LearnPath\Module17\Lab12\OrderApi
dotnet run --urls http://localhost:5713
```

```powershell
cd C:\LearnPath\Module17\Lab12\OrderGateway
dotnet run --urls http://localhost:5712
```

```powershell
curl.exe -i -H "X-Correlation-Id: corr-1001" http://localhost:5712/api/orders/ORD-1001
```

## 6. Expected Output

The body contains `32.08` and `corr-1001`.

## 7. Verification

1. Confirm the gateway returns `32.08`.
2. Confirm the correlation ID is `corr-1001`.
3. Confirm the order API received the same correlation ID.
