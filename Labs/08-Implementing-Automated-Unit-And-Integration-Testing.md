# Lab 08 – Implementing Automated Unit and Integration Testing

## 1. Context

Unit tests check `OrderService` without HTTP. Integration tests start the API in memory and call `GET /api/orders/ORD-1001`.

## 2. Goal

Create `OrderApi` and `OrderApi.Tests`.

The tests must pass for total `32.08` and for HTTP 404 on `ORD-9999`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the solution

```powershell
mkdir C:\LearnPath\Module17\Lab08
cd C:\LearnPath\Module17\Lab08
dotnet new sln -n OrderTests
dotnet new webapi -n OrderApi -f net10.0 --use-controllers
dotnet new xunit -n OrderApi.Tests -f net10.0
dotnet sln add OrderApi OrderApi.Tests
dotnet add OrderApi.Tests reference OrderApi
dotnet add OrderApi.Tests package Microsoft.AspNetCore.Mvc.Testing --version 10.0.16
Remove-Item .\OrderApi\WeatherForecast.cs
Remove-Item .\OrderApi\Controllers\WeatherForecastController.cs
Remove-Item .\OrderApi\OrderApi.http
Remove-Item .\OrderApi.Tests\UnitTest1.cs
```

### Step 2 – Create OrderApi\OrderService.cs

```csharp
namespace OrderApi;

public static class OrderService
{
    public static decimal? GetTotal(string orderId) =>
        orderId == "ORD-1001" ? 32.08m : null;
}
```

### Step 3 – Create the controller and Program.cs

Create `OrderApi\Controllers\OrdersController.cs`:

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
        decimal? total = OrderService.GetTotal(orderId);
        return total is null ? NotFound() : Ok(new { orderId, total });
    }
}
```

Replace `OrderApi\Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();

public partial class Program;
```

### Step 4 – Create OrderApi.Tests\OrderTests.cs

```csharp
using System.Net;
using Microsoft.AspNetCore.Mvc.Testing;
using OrderApi;

namespace OrderApi.Tests;

public class OrderTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;

    public OrderTests(WebApplicationFactory<Program> factory) => _factory = factory;

    [Fact]
    public void Unit_Ord1001_ReturnsTotal()
    {
        Assert.Equal(32.08m, OrderService.GetTotal("ORD-1001"));
    }

    [Fact]
    public async Task Integration_Ord1001_ReturnsOk()
    {
        HttpClient client = _factory.CreateClient();
        HttpResponseMessage response = await client.GetAsync("/api/orders/ORD-1001");
        string body = await response.Content.ReadAsStringAsync();
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        Assert.Contains("32.08", body);
    }

    [Fact]
    public async Task Integration_MissingOrder_ReturnsNotFound()
    {
        HttpClient client = _factory.CreateClient();
        HttpResponseMessage response = await client.GetAsync("/api/orders/ORD-9999");
        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }
}
```

## 5. Execution

```powershell
dotnet test
```

## 6. Expected Output

Three tests pass.

## 7. Verification

1. Confirm the unit test passes.
2. Confirm the integration test reads `32.08`.
3. Confirm the missing order returns 404.
