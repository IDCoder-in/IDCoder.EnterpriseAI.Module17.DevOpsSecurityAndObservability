# Lab 02 – Implementing Branching and Pull Request Workflows

## 1. Context

A feature branch keeps `ORD-1001` changes off `main` until review. A pull request is the review record. After approval, the branch merges.

## 2. Goal

Create a .NET 10 console application named `OrderBranchLab`.

The application must print the warehouse `WH-NORTH` after the feature branch is merged into `main`.

## 3. Prerequisites

- .NET 10 SDK
- Git
- PowerShell or another terminal

```powershell
dotnet --version
git --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project and first commit

```powershell
mkdir C:\LearnPath\Module17\Lab02
cd C:\LearnPath\Module17\Lab02
dotnet new console -n OrderBranchLab -f net10.0
cd OrderBranchLab
git init
```

Replace `Program.cs`:

```csharp
Console.WriteLine("OrderId: ORD-1001");
Console.WriteLine("Total: 32.08");
```

```powershell
git add Program.cs OrderBranchLab.csproj
git commit -m "Add order total."
git branch -M main
```

### Step 2 – Create a feature branch

```powershell
git checkout -b feature/warehouse
```

Replace `Program.cs`:

```csharp
Console.WriteLine("OrderId: ORD-1001");
Console.WriteLine("Total: 32.08");
Console.WriteLine("Warehouse: WH-NORTH");
```

```powershell
git add Program.cs
git commit -m "Add warehouse for ORD-1001."
```

### Step 3 – Merge through a local pull-request workflow

```powershell
git checkout main
git merge --no-ff feature/warehouse -m "Merge warehouse feature."
git log --oneline --graph
```

If the repository is on GitHub, push `feature/warehouse` and open a pull request into `main` instead of merging locally.

## 5. Execution

```powershell
dotnet run
git branch
```

## 6. Expected Output

```text
OrderId: ORD-1001
Total: 32.08
Warehouse: WH-NORTH
```

## 7. Verification

1. Confirm `main` contains the warehouse line.
2. Confirm the application prints `WH-NORTH`.
3. Confirm Git history shows the feature commit.
