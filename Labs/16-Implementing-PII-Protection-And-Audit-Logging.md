# Lab 16 – Implementing PII Protection and Audit Logging

## 1. Context

Support text can contain an email address or phone number. The application must mask PII before logging, and it must write an audit record for the `ORD-1001` lookup.

## 2. Goal

Create a .NET 10 console application named `PiiAuditLab`.

The application must print a masked email and an audit line for `ORD-1001`.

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
mkdir C:\LearnPath\Module17\Lab16
cd C:\LearnPath\Module17\Lab16
dotnet new console -n PiiAuditLab -f net10.0
cd PiiAuditLab
```

### Step 2 – Replace Program.cs

```csharp
using System.Text.RegularExpressions;

string raw = "Contact buyer@northwind.example about ORD-1001.";
string masked = Regex.Replace(raw, @"[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}", "***@***", RegexOptions.IgnoreCase);

Console.WriteLine($"Masked: {masked}");
Console.WriteLine("Audit: user=clerk action=ReadOrder order=ORD-1001 total=32.08");
Console.WriteLine($"ContainsRawEmail: {masked.Contains("buyer@northwind.example")}");
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Masked: Contact ***@*** about ORD-1001.
Audit: user=clerk action=ReadOrder order=ORD-1001 total=32.08
ContainsRawEmail: False
```

## 7. Verification

1. Confirm the email is masked.
2. Confirm the audit line contains `ORD-1001` and `32.08`.
3. Confirm the raw email is not present after masking.
