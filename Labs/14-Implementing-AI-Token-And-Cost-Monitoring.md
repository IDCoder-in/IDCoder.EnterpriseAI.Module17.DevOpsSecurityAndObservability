# Lab 14 – Implementing AI Token and Cost Monitoring

## 1. Context

Every model call uses tokens. The application should record prompt tokens, completion tokens, and an estimated cost for the `ORD-1001` question.

## 2. Goal

Create a .NET 10 console application named `TokenCostLab`.

The application must print token counts and an estimated cost after one chat call about `ORD-1001`.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

Never commit the key.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module17\Lab14
cd C:\LearnPath\Module17\Lab14
dotnet new console -n TokenCostLab -f net10.0
cd TokenCostLab
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

IChatClient chat = CreateChatClient();
ChatResponse response = await chat.GetResponseAsync("Reply with one sentence: ORD-1001 total is 32.08.");
UsageDetails? usage = response.Usage;
long input = usage?.InputTokenCount ?? 0;
long output = usage?.OutputTokenCount ?? 0;
decimal cost = ((input + output) / 1_000_000m) * 0.15m;

Console.WriteLine($"Reply: {response.Text}");
Console.WriteLine($"InputTokens: {input}");
Console.WriteLine($"OutputTokens: {output}");
Console.WriteLine($"EstimatedCost: {cost:0.000000}");

static IChatClient CreateChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        return new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
            .AsIChatClient();
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
    }

    return new ChatClient(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIChatClient();
}
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The reply varies. The application must print `InputTokens`, `OutputTokens`, and `EstimatedCost`.

## 7. Verification

1. Confirm the reply is not empty.
2. Confirm token counts are printed.
3. Confirm chat uses Groq, OpenAI, or Ollama.
