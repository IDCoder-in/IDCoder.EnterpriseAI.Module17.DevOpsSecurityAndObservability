# Lab 17 – Implementing AI Application Governance

## 1. Context

Governance decides which model calls are allowed, which tenant they belong to, and whether a human must approve a high-risk action. A refund for `ORD-1001` is high risk.

## 2. Goal

Create a .NET 10 console application named `AiGovernanceLab`.

The application must allow a read of `ORD-1001`, deny a cross-tenant read, and require approval for a refund.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module17\Lab17
cd C:\LearnPath\Module17\Lab17
dotnet new console -n AiGovernanceLab -f net10.0
cd AiGovernanceLab
```

### Step 2 – Replace Program.cs

```csharp
Evaluate("northwind", "northwind", "ReadOrder");
Evaluate("contoso", "northwind", "ReadOrder");
Evaluate("northwind", "northwind", "Refund");

static void Evaluate(string callerTenant, string resourceTenant, string action)
{
    if (!string.Equals(callerTenant, resourceTenant, StringComparison.OrdinalIgnoreCase))
    {
        Console.WriteLine($"Denied: {action} cross-tenant");
        return;
    }

    if (action == "Refund")
    {
        Console.WriteLine("PendingApproval: Refund ORD-1001");
        return;
    }

    Console.WriteLine($"Allowed: {action} ORD-1001 32.08");
}
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Allowed: ReadOrder ORD-1001 32.08
Denied: ReadOrder cross-tenant
PendingApproval: Refund ORD-1001
```

## 7. Verification

1. Confirm the Northwind read is allowed.
2. Confirm the Contoso read is denied.
3. Confirm the refund waits for approval.
