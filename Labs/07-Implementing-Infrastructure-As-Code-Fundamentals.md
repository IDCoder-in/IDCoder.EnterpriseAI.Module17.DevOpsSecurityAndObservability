# Lab 07 – Implementing Infrastructure as Code Fundamentals

## 1. Context

Infrastructure as code stores the resource group and App Service plan in a file. The same file can recreate the environment. Bicep is the Azure IaC language used here.

## 2. Goal

Create a Bicep file named `main.bicep` and a .NET 10 console application named `IacLab`.

The application must print the resource group and plan names from the design. If Bicep is available, `az bicep build` must succeed.

## 3. Prerequisites

- .NET 10 SDK
- Azure CLI with Bicep, for the compile check
- PowerShell or another terminal

```powershell
dotnet --version
az bicep version
```

This lab is self-contained. Deploying the Bicep file creates billable resources.

## 4. Step-by-Step Practice

### Step 1 – Create main.bicep

```powershell
mkdir C:\LearnPath\Module17\Lab07
cd C:\LearnPath\Module17\Lab07
```

```bicep
param location string = 'eastus'
param planName string = 'plan-learnpath-northwind'

resource plan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: planName
  location: location
  sku: {
    name: 'F1'
  }
  kind: 'linux'
  properties: {
    reserved: true
  }
}

output planId string = plan.id
```

### Step 2 – Create the project

```powershell
dotnet new console -n IacLab -f net10.0
cd IacLab
```

Replace `Program.cs`:

```csharp
Console.WriteLine("Iac: Bicep");
Console.WriteLine("ResourceGroup: rg-learnpath-northwind");
Console.WriteLine("Plan: plan-learnpath-northwind");
Console.WriteLine("Sku: F1");
Console.WriteLine("Sample: ORD-1001 32.08");
```

### Step 3 – Build the Bicep file

```powershell
az bicep build --file ..\main.bicep
```

Optional deploy:

```powershell
az group create --name rg-learnpath-northwind --location eastus
az deployment group create --resource-group rg-learnpath-northwind --template-file ..\main.bicep
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Iac: Bicep
ResourceGroup: rg-learnpath-northwind
Plan: plan-learnpath-northwind
Sku: F1
Sample: ORD-1001 32.08
```

## 7. Verification

1. Confirm the application prints the plan name.
2. Confirm `main.bicep` defines an F1 Linux plan.
3. If you deployed resources, delete the resource group.
