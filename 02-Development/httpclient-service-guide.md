# Creating an HttpClient Service in .NET

## Overview

This guide covers three approaches for consuming HTTP APIs in .NET applications. Each has different use cases and tradeoffs:

| Approach                                                                                | Best For                                                       | DI Style              |
| --------------------------------------------------------------------------------------- | -------------------------------------------------------------- | --------------------- |
| [Typed HttpClient](#approach-a-typed-httpclient)                                        | Server-side apps, APIs, Console apps, Worker services          | `AddHttpClient<T>()`  |
| [Manual HttpClient (Blazor WASM)](#approach-b-manual-httpclient-for-blazor-webassembly) | Blazor WebAssembly where the browser provides the HTTP runtime | `AddScoped<T>()`      |
| [Refit](#approach-c-refit)                                                              | Clean, interface-first REST clients with minimal boilerplate   | `AddRefitClient<T>()` |

All three approaches use the same `Todo` model and the same test API (`jsonplaceholder.typicode.com`) for consistency.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Shared Model](#2-shared-model)
3. [Approach A: Typed HttpClient](#3-approach-a-typed-httpclient)
4. [Approach B: Manual HttpClient for Blazor WebAssembly](#4-approach-b-manual-httpclient-for-blazor-webassembly)
5. [Approach C: Refit](#5-approach-c-refit)
6. [Approach Comparison](#6-approach-comparison)

---

## 1. Prerequisites

- **.NET 6 or later**
- For Approach A: any ASP.NET Core, Console, or Worker project
- For Approach B: a Blazor WebAssembly project (standalone or Auto)
- For Approach C: any .NET project with NuGet access

---

## 2. Shared Model

All three approaches use the same `Todo` model. Create `Todo.cs` in a `Models/` folder:

```csharp
using System.Text.Json.Serialization;

public record Todo
{
    [JsonPropertyName("userId")]
    public int UserId { get; set; }

    [JsonPropertyName("id")]
    public int Id { get; set; }

    // ✏️ ADD: JsonPropertyName attributes for consistency across all properties
    [JsonPropertyName("title")]
    public string Title { get; set; } = string.Empty;

    [JsonPropertyName("completed")]
    public bool Completed { get; set; }
}
```

---

## 3. Approach A: Typed HttpClient

Use this approach in **server-side applications** — ASP.NET Core APIs, Console apps, or Worker services. The `IHttpClientFactory` manages the lifecycle of `HttpClient` instances, preventing socket exhaustion.

### Step 1 — Install the NuGet Package

```powershell
# Latest version
Install-Package Microsoft.Extensions.Http

# .NET 9 specific version
Install-Package Microsoft.Extensions.Http -Version 9.0.12
```

Or via the .NET CLI:

```bash
dotnet add package Microsoft.Extensions.Http
```

### Step 2 — Create the Interface

Create `ITodoService.cs` in a `Services/` folder:

```csharp
public interface ITodoService
{
    Task<IEnumerable<Todo>> GetTodos(CancellationToken cancellationToken = default);
    Task<IEnumerable<Todo>> GetTodosFree(CancellationToken cancellationToken = default);
    Task<Todo> PostTodoSimplify(Todo todo, CancellationToken cancellationToken = default);
    Task<Todo> PostTodoContent(Todo todo, CancellationToken cancellationToken = default);
}
```

### Step 3 — Create the Service Class

Create `TodoService.cs` in a `Services/` folder:

```csharp
using System.Net.Http.Json;
using System.Text.Json;

// ✏️ CHANGE: Add ": ITodoService" — the class must declare it implements the interface
public class TodoServices : ITodoService
{
    private readonly HttpClient _httpClient;
    private readonly JsonSerializerOptions _JsonOptions = new() { PropertyNameCaseInsensitive = true };

    // ✏️ CHANGE: Renamed from PostCreateCheckoutSession — the old name was a copy-paste artifact
    public const string TodosEndpoint = "todos";
    public const string MediaTypeJson = "application/json";

    public TodoServices(HttpClient httpClient)
    {
        // ✏️ CHANGE: Fixed missing semicolon (compile error in original)
        _httpClient = httpClient;

        // ✏️ NOTE: For typed clients, prefer setting BaseAddress in Program.cs via
        // .ConfigureHttpClient(c => c.BaseAddress = new Uri(...)) instead of here.
        // Setting it here is fine for simple cases but mixing both locations causes conflicts.
        _httpClient.BaseAddress = new Uri("https://jsonplaceholder.typicode.com");
    }

    public async Task<IEnumerable<Todo>> GetTodosAsync(CancellationToken cancellationToken = default)
    {
        // ✏️ CHANGE: Fixed bug — was "http.GetFromJson" but field is "_httpClient"
        var todos = await _httpClient.GetFromJsonAsync<IEnumerable<Todo>>(TodosEndpoint, cancellationToken: cancellationToken);

        // ✏️ CHANGE: Handle null explicitly instead of using the null-forgiving operator
        return todos?.Take(50) ?? Enumerable.Empty<Todo>();
    }

    public async Task<IEnumerable<Todo>> GetTodosFreeAsync(CancellationToken cancellationToken = default)
    {
        // ✏️ CHANGE: Fixed bug — was "http.GetFromJson" but field is "_httpClient"
        var todos = await _httpClient.GetFromJsonAsync<IEnumerable<Todo>>(TodosEndpoint, cancellationToken: cancellationToken);

        // ✏️ CHANGE: Added null guard — original code would throw NullReferenceException
        return todos?.Take(30) ?? Enumerable.Empty<Todo>();
    }

    // ✏️ CHANGE: Added CancellationToken parameter — was referenced in body but not declared
    public async Task<Todo> PostTodoSimplify(Todo todo, CancellationToken cancellationToken = default)
    {
        var response = await _httpClient.PostAsJsonAsync<Todo>(TodosEndpoint, todo, cancellationToken);
        response.EnsureSuccessStatusCode();
        var resultContent = await response.Content.ReadAsStringAsync(cancellationToken);
        var resultDto = JsonSerializer.Deserialize<Todo>(resultContent, _JsonOptions);
        return resultDto ?? new Todo();
    }

    // ✏️ CHANGE: Added CancellationToken parameter — was referenced in body but not declared
    public async Task<Todo> PostTodoContent(Todo todo, CancellationToken cancellationToken = default)
    {
        string content = JsonSerializer.Serialize(todo, _JsonOptions);
        StringContent bodyContent = new(content, System.Text.Encoding.UTF8, MediaTypeJson);
        var response = await _httpClient.PostAsync(TodosEndpoint, bodyContent, cancellationToken);
        response.EnsureSuccessStatusCode();
        var resultContent = await response.Content.ReadAsStringAsync(cancellationToken);
        var resultDto = JsonSerializer.Deserialize<Todo>(resultContent, _JsonOptions);
        return resultDto ?? new Todo();
    }
}
```

### Step 4 — Register in Program.cs

```csharp
// Registers TodoServices as a typed HttpClient — IHttpClientFactory manages the connection pool
builder.Services.AddHttpClient<ITodoService, TodoServices>(client =>
{
    // ✏️ Preferred: set BaseAddress here and remove it from the constructor
    client.BaseAddress = new Uri("https://jsonplaceholder.typicode.com");
});
```

### Step 5 — Use it inside a method on a Console Application or a Web Api

```csharp
public class Application(ITodoService todoService)
{
    public async Task Run()
    {
        Console.WriteLine("Application started.");

        // Get List of Todo
        var todoList = await todoService.GetTodos();

        // Post todo
        Todo todo = new()
        {
            Id = 1,
            Title = "Test",
            UserId = 1,
            Completed = true,
        };

        var postTodoReturn = await todoService.PostTodoSimplify(todo);
    }
}
```

### Available POST Patterns

The service provides two ways to POST — choose based on your needs:

| Method             | Uses                                 | When to Use                                                   |
| ------------------ | ------------------------------------ | ------------------------------------------------------------- |
| `PostTodoSimplify` | `PostAsJsonAsync`                    | Simplest approach — serialization is handled automatically    |
| `PostTodoContent`  | Manual `StringContent` + `PostAsync` | When you need control over headers, encoding, or content-type |

---

## 4. Approach B: Manual HttpClient for Blazor WebAssembly

In **Blazor WebAssembly**, the browser provides the underlying HTTP runtime. The `HttpClient` is pre-configured by the framework and registered via `AddScoped` rather than `AddHttpClient`.

> ✏️ If creating a **Blazor Auto** project, place the `ITodoService` interface in the **Client project** so it is accessible on the WASM side.

### Step 1 — Create the Interface

```csharp
public interface ITodoService
{
    Task<IEnumerable<Todo>> GetTodos();
    Task<IEnumerable<Todo>> GetTodosFree();
}
```

### Step 2 — Create the Service Class

```csharp
using System.Net.Http.Json;

public class TodoServices : ITodoService
{
    private readonly HttpClient _httpClient;

    public TodoServices(HttpClient httpClient)
    {
        // ✏️ CHANGE: Fixed missing semicolon (compile error in original)
        _httpClient = httpClient;
        _httpClient.BaseAddress = new Uri("https://jsonplaceholder.typicode.com");
    }

    public async Task<IEnumerable<Todo>> GetTodos()
    {
        // ✏️ CHANGE: Fixed bug — was "http.GetFromJson" but field is "_httpClient"
        var todos = await _httpClient.GetFromJsonAsync<IEnumerable<Todo>>("todos");
        return todos?.Take(50) ?? Enumerable.Empty<Todo>();
    }

    public async Task<IEnumerable<Todo>> GetTodosFree()
    {
        // ✏️ CHANGE: Fixed bug — was "http.GetFromJson" but field is "_httpClient"
        var todos = await _httpClient.GetFromJsonAsync<IEnumerable<Todo>>("todos");
        return todos?.Take(30) ?? Enumerable.Empty<Todo>();
    }
}
```

### Step 3 — Register in Program.cs

```csharp
// ✏️ IMPROVEMENT: Move the base URL to appsettings.json instead of hardcoding here
builder.Services.AddHttpClient<ITodoService, TodoServices>(client =>
{
    // ✏️ Preferred: set BaseAddress here and remove it from the constructor
    client.BaseAddress = new Uri("https://jsonplaceholder.typicode.com");
});
```

### Step 4 — Use it on a Blazor page

```razor
@code {
    [Inject] public ITodoService TodoServices { get; set; } = null!;

    protected override async Task OnInitializedAsync()
    {
        // To Use the Services
        var todoList = await TodoServices.GetTodos();
    }
}

```
---

## 5. Approach C: Refit

**Refit** generates the `HttpClient` implementation automatically from an interface using attributes. There is no service class to write — just define the interface and let Refit handle the rest.

> 📖 Reference: [Refit on GitHub](https://github.com/reactiveui/refit)

### Step 1 — Install NuGet Packages

```powershell
Install-Package Refit
Install-Package Refit.HttpClientFactory
```

Or via .NET CLI:

```bash
dotnet add package Refit
dotnet add package Refit.HttpClientFactory
```

### Step 2 — Create the Interface

Decorate each method with a Refit attribute indicating the HTTP verb and relative path:

```csharp
using Refit;

public interface ITodoService
{
    // ✏️ NOTE: Both methods point to the same endpoint with no query param difference.
    // If they are meant to return different result sizes, consider adding a [Query] parameter
    // or filtering results in a wrapper service rather than using two identically-mapped methods.
    [Get("/todos")]
    Task<IEnumerable<Todo>> GetTodos();

    [Get("/todos")]
    Task<IEnumerable<Todo>> GetTodosFree();

    [Post("/todos")]
    Task<Todo> CreateTodo([Body] Todo todo);
}
```

### Step 3 — Register in Program.cs

```csharp
builder.Services.AddRefitClient<ITodoService>()
    .ConfigureHttpClient(c =>
    {
        // ✏️ IMPROVEMENT: Move base address to appsettings.json
        c.BaseAddress = new Uri("https://jsonplaceholder.typicode.com");
    });
```

### Step 4 — Use it inside a method on a Console Application or a Web Api

```csharp
public class Application(ITodoService todoService)
{
    public async Task Run()
    {
        Console.WriteLine("Application started.");

        // Get List of Todo
        var todoList = await todoService.GetTodos();

        // Post todo
        Todo todo = new()
        {
            Id = 1,
            Title = "Test",
            UserId = 1,
            Completed = true,
        };

        var postTodoReturn = await todoService.CreateTodo(todo);
    }
}

### Available Refit Attributes

| Attribute          | HTTP Verb          | Example                                           |
| ------------------ | ------------------ | ------------------------------------------------- |
| `[Get("path")]`    | GET                | `[Get("/todos")]`                                 |
| `[Post("path")]`   | POST               | `[Post("/todos")]`                                |
| `[Put("path")]`    | PUT                | `[Put("/todos/{id}")]`                            |
| `[Delete("path")]` | DELETE             | `[Delete("/todos/{id}")]`                         |
| `[Body]`           | Request body       | `Task<Todo> Create([Body] Todo todo)`             |
| `[Query]`          | Query string param | `Task<IEnumerable<Todo>> Get([Query] int userId)` |

---

## 6. Approach Comparison

| Feature                        | Typed HttpClient            | Blazor WASM Manual | Refit                              |
| ------------------------------ | --------------------------- | ------------------ | ---------------------------------- |
| Boilerplate                    | Medium                      | Medium             | Minimal                            |
| Control over requests          | Full                        | Full               | Limited to attributes              |
| Works server-side              | ✅ Yes                       | ❌ No               | ✅ Yes                              |
| Works in Blazor WASM           | ⚠️ With care                 | ✅ Yes              | ✅ Yes                              |
| Cancellation token support     | ✅ Yes                       | ✅ Yes              | ✅ Yes                              |
| OpenAPI/Swagger generation     | Manual                      | Manual             | Via `Refit.Newtonsoft.Json`        |
| Connection pooling via factory | ✅ Yes                       | ❌ Manual           | ✅ Yes                              |
| External package required      | `Microsoft.Extensions.Http` | None               | `Refit`, `Refit.HttpClientFactory` |

---

## Project Structure Reference

```
MyProject/
├── Models/
│   └── Todo.cs                  ← Shared model (all approaches)
├── Services/
│   ├── ITodoService.cs          ← Interface
│   └── TodoServices.cs          ← Implementation (Approaches A & B)
└── Program.cs                   ← Service registration
```
