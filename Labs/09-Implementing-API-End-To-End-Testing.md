# Lab 09 – Implementing API End-to-End Testing

## 1. Context

An end-to-end test calls the running API over HTTP, the same way a client does. The test starts the API, requests `ORD-1001`, and checks the total.

## 2. Goal

Create a .NET 10 Web API named `OrderApi` and a test project named `OrderApi.E2E`.

The end-to-end test must pass and observe total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained. The test host starts the API.

## 4. Step-by-Step Practice

### Step 1 – Create the projects

```powershell
mkdir C:\LearnPath\Module17\Lab09
cd C:\LearnPath\Module17\Lab09
dotnet new sln -n OrderE2E
dotnet new webapi -n OrderApi -f net10.0 --use-controllers
dotnet new xunit -n OrderApi.E2E -f net10.0
dotnet sln add OrderApi OrderApi.E2E
dotnet add OrderApi.E2E reference OrderApi
dotnet add OrderApi.E2E package Microsoft.AspNetCore.Mvc.Testing --version 10.0.16
Remove-Item .\OrderApi\WeatherForecast.cs
Remove-Item .\OrderApi\Controllers\WeatherForecastController.cs
Remove-Item .\OrderApi\OrderApi.http
Remove-Item .\OrderApi.E2E\UnitTest1.cs
```

### Step 2 – Create the API

Create `OrderApi\Controllers\OrdersController.cs`:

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
            ? Ok(new { orderId, customer = "Northwind Retail", total = 32.08m })
            : NotFound();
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

### Step 3 – Create OrderApi.E2E\OrderE2ETests.cs

```csharp
using System.Net;
using Microsoft.AspNetCore.Mvc.Testing;

namespace OrderApi.E2E;

public class OrderE2ETests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public OrderE2ETests(WebApplicationFactory<Program> factory) => _client = factory.CreateClient();

    [Fact]
    public async Task GetOrder_ReturnsNorthwindTotal()
    {
        HttpResponseMessage response = await _client.GetAsync("/api/orders/ORD-1001");
        string body = await response.Content.ReadAsStringAsync();
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        Assert.Contains("Northwind Retail", body);
        Assert.Contains("32.08", body);
    }
}
```

## 5. Execution

```powershell
dotnet test
```

## 6. Expected Output

The end-to-end test passes.

## 7. Verification

1. Confirm the test calls `/api/orders/ORD-1001`.
2. Confirm the body contains `32.08`.
3. Confirm the test project references the API.
