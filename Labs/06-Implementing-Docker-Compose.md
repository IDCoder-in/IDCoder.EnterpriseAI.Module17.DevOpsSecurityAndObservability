# Lab 06 – Implementing Docker Compose

## 1. Context

The order API and Redis cache can start together with Docker Compose. Compose names the services and the network so the API can reach Redis by service name.

## 2. Goal

Create a .NET 10 Web API named `OrderApi` and a `compose.yaml` file.

When Compose is running, `GET http://localhost:5706/api/orders/ORD-1001` must return total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
docker compose version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the API

```powershell
mkdir C:\LearnPath\Module17\Lab06
cd C:\LearnPath\Module17\Lab06
dotnet new webapi -n OrderApi -f net10.0 --use-controllers
cd OrderApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderApi.http
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis --version 10.0.16
```

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Caching.Distributed;

namespace OrderApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController(IDistributedCache cache) : ControllerBase
{
    [HttpGet("{orderId}")]
    public async Task<IActionResult> GetById(string orderId)
    {
        if (orderId != "ORD-1001") return NotFound();
        await cache.SetStringAsync("order:ORD-1001", "32.08");
        string? total = await cache.GetStringAsync("order:ORD-1001");
        return Ok(new { orderId, total });
    }
}
```

Replace `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration["REDIS"] ?? "localhost:6379";
});
var app = builder.Build();
app.MapControllers();
app.Run();
```

Create `Dockerfile`:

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

### Step 2 – Create compose.yaml in the Lab06 folder

```yaml
services:
  redis:
    image: redis:7
  orderapi:
    build: ./OrderApi
    ports:
      - "5706:8080"
    environment:
      REDIS: redis:6379
    depends_on:
      - redis
```

## 5. Execution

```powershell
cd C:\LearnPath\Module17\Lab06
docker compose up --build
```

In a second terminal:

```powershell
curl.exe http://localhost:5706/api/orders/ORD-1001
```

## 6. Expected Output

```json
{"orderId":"ORD-1001","total":"32.08"}
```

## 7. Verification

1. Confirm Compose starts Redis and the API.
2. Confirm the GET returns `32.08`.
3. Stop Compose with `docker compose down`.
