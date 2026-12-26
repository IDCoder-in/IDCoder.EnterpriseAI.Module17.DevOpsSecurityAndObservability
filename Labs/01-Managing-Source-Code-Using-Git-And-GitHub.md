# Lab 01 – Managing Source Code Using Git and GitHub

## 1. Context

Northwind order code belongs in Git. A repository records each change. GitHub hosts the remote copy so the team can clone, review, and restore history.

This lab creates a local repository for a small order program and prints the commit that stores `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `OrderSourceLab` and place it in a Git repository.

The application must print `ORD-1001` and `32.08`. `git log` must show one commit.

## 3. Prerequisites

- .NET 10 SDK
- Git
- A GitHub account, if you push the repository
- PowerShell or another terminal

```powershell
dotnet --version
git --version
```

This lab is self-contained. Do not commit secrets.

## 4. Step-by-Step Practice

### Step 1 – Create the project and repository

```powershell
mkdir C:\LearnPath\Module17\Lab01
cd C:\LearnPath\Module17\Lab01
dotnet new console -n OrderSourceLab -f net10.0
cd OrderSourceLab
git init
```

### Step 2 – Replace Program.cs

```csharp
Console.WriteLine("OrderId: ORD-1001");
Console.WriteLine("Customer: Northwind Retail");
Console.WriteLine("Total: 32.08");
```

### Step 3 – Ignore build output

Create `.gitignore`:

```text
bin/
obj/
```

### Step 4 – Commit

```powershell
git add Program.cs OrderSourceLab.csproj .gitignore
git commit -m "Add Northwind order source lab."
```

Optional GitHub remote:

```powershell
gh repo create IDCoder-in/learnpath-order-source --private --source . --remote origin --push
```

Use your own repository name. Do not push secrets.

## 5. Execution

```powershell
dotnet run
git log --oneline
```

## 6. Expected Output

```text
OrderId: ORD-1001
Customer: Northwind Retail
Total: 32.08
```

`git log --oneline` prints one commit.

## 7. Verification

1. Confirm the application prints `32.08`.
2. Confirm `git status` is clean after the commit.
3. Confirm `.gitignore` excludes `bin/` and `obj/`.
