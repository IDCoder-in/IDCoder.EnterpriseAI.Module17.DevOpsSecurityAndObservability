# Lab 05 – Containerizing an ASP.NET Core Application

## 1. Context

A container packages the order API and its runtime. The same image can run on a laptop, Container Apps, or AKS.

## 2. Goal

Create a .NET 10 Web API named `OrderApi` and a `Dockerfile`.

When the container is running, `GET http://localhost:5705/api/orders/ORD-1001` must return total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
docker version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the API

```powershell
mkdir C:\LearnPath\Module17\Lab05
cd C:\LearnPath\Module17\Lab05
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

### Step 2 – Create Dockerfile

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app .
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
ENTRYPOINT ["dotnet", "OrderApi.dll"]
```

### Step 3 – Build the image

```powershell
docker build -t learnpath-orderapi:lab17 .
```

## 5. Execution

```powershell
docker run --rm -p 5705:8080 learnpath-orderapi:lab17
```

In a second terminal:

```powershell
curl.exe http://localhost:5705/api/orders/ORD-1001
```

## 6. Expected Output

```json
{"orderId":"ORD-1001","total":32.08}
```

## 7. Verification

1. Confirm the image builds.
2. Confirm the container returns `32.08`.
3. Stop the container after the check.
