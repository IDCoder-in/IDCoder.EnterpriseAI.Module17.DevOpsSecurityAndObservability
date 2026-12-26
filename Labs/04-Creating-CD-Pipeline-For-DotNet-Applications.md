# Lab 04 – Creating a CD Pipeline for .NET Applications

## 1. Context

Continuous delivery publishes a tested build. The pipeline restores, tests, and publishes the order API as an artifact. Deployment to Azure can follow when a subscription is available.

## 2. Goal

Create a .NET 10 Web API named `OrderApi` and a CD workflow.

`dotnet publish` must produce `OrderApi.dll`. The published API must return `ORD-1001` total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- Git
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
```

This lab is self-contained for local publish and run.

## 4. Step-by-Step Practice

### Step 1 – Create the API

```powershell
mkdir C:\LearnPath\Module17\Lab04
cd C:\LearnPath\Module17\Lab04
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

### Step 2 – Create .github\workflows\cd.yml

From `C:\LearnPath\Module17\Lab04`:

```yaml
name: cd
on:
  push:
    branches: [ main ]
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: "10.0.x"
      - run: dotnet publish OrderApi/OrderApi.csproj -c Release -o publish
      - uses: actions/upload-artifact@v4
        with:
          name: orderapi
          path: publish
```

## 5. Execution

```powershell
dotnet publish .\OrderApi\OrderApi.csproj -c Release -o .\publish
dotnet .\publish\OrderApi.dll --urls http://localhost:5704
```

In a second terminal:

```powershell
curl.exe http://localhost:5704/api/orders/ORD-1001
```

## 6. Expected Output

```json
{"orderId":"ORD-1001","total":32.08}
```

## 7. Verification

1. Confirm publish creates `OrderApi.dll`.
2. Confirm the published API returns `32.08`.
3. Confirm the workflow uploads the publish artifact.
