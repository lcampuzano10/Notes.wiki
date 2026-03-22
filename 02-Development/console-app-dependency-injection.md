# Console App with Dependency Injection

## Overview

This guide walks through creating a .NET Console Application that uses the **Generic Host** (`Microsoft.Extensions.Hosting`) to support Dependency Injection, configuration, and logging — the same infrastructure used in ASP.NET Core apps, brought to console applications.

There are **two approaches** covered for running application logic:

| Approach | Best For |
|---|---|
| [Application Class](#approach-a-application-class) | Simple, run-once tasks (data import, CLI tools, batch jobs) |
| [Background Service (Worker)](#approach-b-background-service-worker) | Long-running, cancellable background processing |

Both approaches share the same project setup — only the service registration and execution pattern differ.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Create the Project](#2-create-the-project)
3. [Install NuGet Packages](#3-install-nuget-packages)
4. [Set Up the Generic Host](#4-set-up-the-generic-host)
5. [Approach A: Application Class](#5-approach-a-application-class)
6. [Approach B: Background Service Worker](#6-approach-b-background-service-worker)
7. [Adding appsettings.json](#7-adding-appsettingsjson)
8. [Project Structure Reference](#8-project-structure-reference)

---

## 1. Prerequisites

- **.NET 6 or later** installed
- **Visual Studio**, **VS Code**, or any .NET-compatible IDE
- Basic familiarity with C# and dependency injection concepts

---

## 2. Create the Project

Create a new console application using either Visual Studio's **New Project** wizard, or via the .NET CLI:

```bash
dotnet new console -n MyConsoleApp
```

---

## 3. Install NuGet Packages

Install the Generic Host packages via the **Package Manager Console** in Visual Studio:

```powershell
Install-Package Microsoft.Extensions.Hosting
Install-Package Microsoft.Extensions.Hosting.Abstractions
```

Or via the .NET CLI:

```bash
dotnet add package Microsoft.Extensions.Hosting
dotnet add package Microsoft.Extensions.Hosting.Abstractions
```

---

## 4. Set Up the Generic Host

Replace all default content in `Program.cs` with the following bare minimum host setup.

> The shape of `Program.cs` differs slightly between Approach A and Approach B — see each section for the complete version. The snippet below is the shared starting point.

```csharp
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);

// Service registrations go here (see Approach A or B below)

IHost host = builder.Build();
```

> **What is `Host.CreateApplicationBuilder`?**
> It sets up the .NET Generic Host, which provides:
> - Dependency Injection (`IServiceCollection`)
> - Configuration (`IConfiguration`) — including `appsettings.json` support out of the box
> - Logging (`ILogger<T>`) via `Microsoft.Extensions.Logging`
> - Application lifetime management (`IHostApplicationLifetime`)

---

## 5. Approach A: Application Class

Use this approach when you need a simple, run-once execution pattern — similar to a traditional `Main()` method, but with full DI support.

### Step 1 — Create the Application Class

Create `Application.cs` in the project root (or a `Core/` folder):

```csharp
public class Application
{
    // ✏️ CHANGE: Inject your services here via constructor injection
    // Example: private readonly IMyService _myService;
    // public Application(IMyService myService) { _myService = myService; }

    public async Task Run()
    {
        // ✏️ CHANGE: Replace this with your actual application logic
        Console.WriteLine("Application started.");
        await Task.CompletedTask;
    }
}
```

### Step 2 — Create the Extensions Folder and ExtensionServices Class

Create an `Extensions/` folder and add `ExtensionServices.cs`:

```csharp
public static class ExtensionServices
{
    /// <summary>
    /// Registers all application services with the DI container.
    /// </summary>
    public static void AddServices(this IServiceCollection services)
    {
        services.AddSingleton<Application>();
        // ✏️ ADD: Register additional services here
        // services.AddScoped<IMyService, MyService>();
    }

    /// <summary>
    /// Creates a DI scope and runs the Application entry point.
    /// </summary>
    // See: https://csandunblogs.com/byte-sized-01-console-app-with-dependency-injection/
    public static async Task RunApplication(this IServiceProvider services)
    {
        using var scope = services.CreateScope();
        var serviceProvider = scope.ServiceProvider;
        await serviceProvider.GetRequiredService<Application>().Run();
    }
}
```

### Step 3 — Complete Program.cs for Approach A

```csharp
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddServices(); // Register DI services

IHost host = builder.Build();

await host.StartAsync();

await host.Services.RunApplication(); // Run the Application class

// ✏️ CHANGE: Move Console.WriteLine("Done") here if you want it after execution completes
Console.WriteLine("Done");

await host.StopAsync();
```

---

## 6. Approach B: Background Service Worker

Use this approach when your console app needs to run **long-lived background work** with proper cancellation support, structured logging, and host lifetime management.

### Step 1 — Create the Worker Class

Create `Worker.cs` in the project root (or a `Workers/` folder):

```csharp
/// <summary>
/// A BackgroundService that runs on host startup and stops the application when complete.
/// For long-running workers, remove the StopApplication() call.
/// </summary>
public class Worker : BackgroundService
{
    // See: https://stackoverflow.com/a/77818373
    private readonly IHostApplicationLifetime _hostApplicationLifetime;
    private readonly ILogger<Worker> _logger;

    public Worker(IHostApplicationLifetime hostApplicationLifetime, ILogger<Worker> logger)
    {
        _hostApplicationLifetime = hostApplicationLifetime;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("Worker starting.");

        // ✏️ CHANGE: Replace this loop with your actual background processing logic
        for (int i = 0; i < 10; i++)
        {
            if (stoppingToken.IsCancellationRequested)
            {
                lLogger.LogWarning("Cancellation requested — stopping worker.");
                break;
            }

            await Task.Delay(250, stoppingToken);
            Console.Write(i);
        }

        Console.WriteLine();
        _logger.LogInformation("Worker completed.");

        // Signals the host to shut down after the worker finishes.
        // ✏️ CHANGE: Remove this line if the worker should run indefinitely.
        _hostApplicationLifetime.StopApplication();
    }
}
```

### Step 2 — Create the Extensions Folder and ExtensionServices Class

Create an `Extensions/` folder and add `ExtensionServices.cs`:

```csharp
public static class ExtensionServices
{
    /// <summary>
    /// Registers the Worker as a hosted background service.
    /// </summary>
    public static void AddBackgroundServicesWorker(this IServiceCollection services)
    {
        services.AddHostedService<Worker>();
        // ✏️ ADD: Register additional services the Worker depends on here
        // services.AddScoped<IMyService, MyService>();
    }
}
```

### Step 3 — Complete Program.cs for Approach B

```csharp
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddBackgroundServicesWorker(); // Register the Worker

IHost host = builder.Build();

// RunAsync starts the host, runs all IHostedServices, and waits for shutdown
await host.RunAsync();
```

> **Why `RunAsync()` instead of `StartAsync()` + `StopAsync()`?**
> `host.RunAsync()` is the idiomatic way to run a hosted service. It starts the host, blocks until a shutdown signal is received (either via cancellation or `IHostApplicationLifetime.StopApplication()`), then cleanly stops. The `StartAsync()` / `StopAsync()` pattern from Approach A gives you manual control but requires you to manage the lifecycle yourself.

---

## 7. Adding appsettings.json

The Generic Host automatically loads `appsettings.json` and `appsettings.{Environment}.json` — no extra configuration is needed to enable it.

### Step 1 — Create appsettings.json

Add an `appsettings.json` file to the project root with content like:

```json
{
  "ProgramName": "MyConsoleApp",
  "MySettings": {
    "RetryCount": 3,
    "TimeoutSeconds": 30
  }
}
```

### Step 2 — Set Copy to Output Directory

In Visual Studio, select `appsettings.json` in Solution Explorer, open the **Properties** panel, and set **Copy to Output Directory** to `Copy Always`.

Or add it to the `.csproj` file directly:

```xml
<ItemGroup>
  <None Update="appsettings.json">
    <CopyToOutputDirectory>Always</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

### Step 3 — Read Configuration Values

#### Simple string value

```csharp
var config = builder.Configuration;
var appName = config.GetSection("ProgramName").Value;
Console.WriteLine(appName);
```

#### Recommended: Bind to a typed options class

For anything beyond a single value, use typed options to get compile-time safety and IntelliSense:

```csharp
// Options class
public class MySettings
{
    public int RetryCount { get; set; }
    public int TimeoutSeconds { get; set; }
}

// Register in ExtensionServices 
// by adding the IConfiguration configuration 
// to the Service method
services.Configure<MySettings>(configuration.GetSection("MySettings"));

// Modify the Service registration in program.cs
builder.Services.AddBackgroundServicesWorker(builder.Configuration); // Register the Worker

// Inject and use
public class Application
{
    private readonly MySettings _settings;
    public Application(IOptions<MySettings> settings)
    {
        _settings = settings.Value;
    }
}
```

> ✏️ Add `Install-Package Microsoft.Extensions.Options` if `IOptions<T>` is not already available in your project.

---

## 8. Project Structure Reference

```
MyConsoleApp/
├── Extensions/
│   └── ExtensionServices.cs     ← DI registration and RunApplication helper
├── Workers/
│   └── Worker.cs                ← Approach B: BackgroundService implementation
├── Application.cs               ← Approach A: run-once application entry point
├── appsettings.json             ← Configuration file (Copy Always)
└── Program.cs                   ← Host setup and startup
```

---

## Quick Reference

| Task | Code |
|---|---|
| Create project | `dotnet new console -n MyConsoleApp` |
| Add hosting packages | `Install-Package Microsoft.Extensions.Hosting` |
| Register a service | `services.AddSingleton<MyService>()` |
| Register a worker | `services.AddHostedService<Worker>()` |
| Run (Approach A) | `await host.StartAsync()` → `RunApplication()` → `await host.StopAsync()` |
| Run (Approach B) | `await host.RunAsync()` |
| Read config value | `builder.Configuration.GetSection("Key").Value` |
| Read typed config | `services.Configure<MyOptions>(config.GetSection("Section"))` |
