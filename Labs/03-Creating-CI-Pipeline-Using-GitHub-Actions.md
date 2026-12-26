# Lab 03 – Creating a CI Pipeline Using GitHub Actions

## 1. Context

Continuous integration builds and tests the order application on every push. GitHub Actions reads a workflow file from `.github/workflows`.

This lab creates the order application, a workflow, and runs the same `dotnet test` command locally.

## 2. Goal

Create a .NET 10 solution with `OrderApi` and `OrderApi.Tests`.

The tests must pass. The workflow file must restore, build, and test the solution.

## 3. Prerequisites

- .NET 10 SDK
- Git
- A GitHub repository, if you run the workflow in Actions
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained for the local test run.

## 4. Step-by-Step Practice

### Step 1 – Create the solution

```powershell
mkdir C:\LearnPath\Module17\Lab03
cd C:\LearnPath\Module17\Lab03
dotnet new sln -n OrderCi
dotnet new classlib -n OrderApi -f net10.0
dotnet new xunit -n OrderApi.Tests -f net10.0
dotnet sln add OrderApi OrderApi.Tests
dotnet add OrderApi.Tests reference OrderApi
Remove-Item .\OrderApi\Class1.cs
Remove-Item .\OrderApi.Tests\UnitTest1.cs
```

### Step 2 – Create OrderApi\OrderService.cs

```csharp
namespace OrderApi;

public static class OrderService
{
    public static decimal GetTotal(string orderId) =>
        orderId == "ORD-1001" ? 32.08m : 0m;
}
```

### Step 3 – Create OrderApi.Tests\OrderServiceTests.cs

```csharp
using OrderApi;

namespace OrderApi.Tests;

public class OrderServiceTests
{
    [Fact]
    public void Ord1001_ReturnsTotal()
    {
        Assert.Equal(32.08m, OrderService.GetTotal("ORD-1001"));
    }
}
```

### Step 4 – Create .github\workflows\ci.yml

```yaml
name: ci
on:
  push:
  pull_request:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: "10.0.x"
      - run: dotnet restore
      - run: dotnet build --no-restore
      - run: dotnet test --no-build
```

## 5. Execution

```powershell
dotnet test
```

## 6. Expected Output

The test run reports one passed test. `ORD-1001` total is `32.08`.

## 7. Verification

1. Confirm `dotnet test` passes.
2. Confirm the workflow restores, builds, and tests.
3. If the repository is on GitHub, confirm the Actions run succeeds.
