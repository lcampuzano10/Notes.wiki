# Adding Minimal API Endpoints via Extension Pattern

## Overview

This guide walks through setting up a **scalable Minimal API endpoint registration pattern** in ASP.NET Core. Instead of registering every endpoint directly in `Program.cs`, this pattern uses an `IEndpoint` interface and reflection-based auto-discovery to keep `Program.cs` clean and make endpoints self-registering.

### Benefits of This Pattern

| Benefit                    | Description                                                                      |
| -------------------------- | -------------------------------------------------------------------------------- |
| **Separation of concerns** | Each feature owns its endpoint definitions in its own class                      |
| **Auto-discovery**         | New endpoint classes are picked up automatically — no manual registration needed |
| **Scalability**            | Works cleanly as the project grows without `Program.cs` becoming unwieldy        |
| **Testability**            | Individual endpoint classes can be tested in isolation                           |

---

## Table of Contents

- [Adding Minimal API Endpoints via Extension Pattern](#adding-minimal-api-endpoints-via-extension-pattern)
  - [Overview](#overview)
    - [Benefits of This Pattern](#benefits-of-this-pattern)
  - [Table of Contents](#table-of-contents)
  - [1. Prerequisites](#1-prerequisites)
  - [2. Create the IEndpoint Interface](#2-create-the-iendpoint-interface)
  - [3. Create the Registration Extension](#3-create-the-registration-extension)
  - [4. Register Endpoints in Program.cs](#4-register-endpoints-in-programcs)
  - [5. Create an Endpoint Class](#5-create-an-endpoint-class)
  - [6. Create Services and DTOs](#6-create-services-and-dtos)
    - [Suggested Structure](#suggested-structure)
    - [Example: IBookService Interface](#example-ibookservice-interface)
    - [Example: BookService Class](#example-bookservice-class)
    - [Register the Service in Program.cs](#register-the-service-in-programcs)
  - [7. Project Structure Reference](#7-project-structure-reference)
  - [Quick Reference](#quick-reference)

---

## 1. Prerequisites

Before starting, ensure the following are in place:

- ASP.NET Core project (`.NET 6` or later — Minimal APIs require .NET 6+)
- **Swashbuckle / OpenAPI** NuGet package installed if you want OpenAPI metadata (`.WithOpenApi()` calls)
- Basic familiarity with dependency injection in ASP.NET Core

---

## 2. Create the IEndpoint Interface

Create an `IEndpoint` interface in an `Abstractions/` or `Interfaces/` folder — either within the main project or in a shared class library.

> ✏️ Agree on a consistent folder location with your team and update this step — see checklist item #1.

```csharp
/// <summary>
/// Implement this interface on any class that defines a group of Minimal API endpoints.
/// The registration extension will discover and register all implementations automatically.
/// </summary>
public interface IEndpoint
{
    void RegisterEndpoints(IEndpointRouteBuilder app);
}
```

> **Note:** All classes implementing `IEndpoint` must have a **parameterless constructor** because `Activator.CreateInstance` is used during auto-discovery. If a class requires constructor injection, see checklist item #4 for alternatives.

---

## 3. Create the Registration Extension

Create an `Endpoints/` folder in your project, then add a static class named `EndpointRegistrationExtension.cs`:

```csharp
public static class EndpointRegistrationExtension
{
    /// <summary>
    /// Scans all loaded assemblies for IEndpoint implementations and registers them automatically.
    /// Call this in Program.cs before app.Run().
    /// </summary>
    public static void RegisterAllEndpoints(this IEndpointRouteBuilder app)
    {
        IEnumerable<IEndpoint> endpointDefinitions = AppDomain.CurrentDomain.GetAssemblies()
            .SelectMany(assembly => assembly.GetTypes())
            .Where(type => typeof(IEndpoint).IsAssignableFrom(type)
                && !type.IsInterface
                && !type.IsAbstract)
            .Select(Activator.CreateInstance)
            .Cast<IEndpoint>();

        foreach (IEndpoint endpoint in endpointDefinitions)
        {
            endpoint.RegisterEndpoints(app);
        }
    }
}
```

> ⚠️ **Assembly Loading Warning:** `AppDomain.CurrentDomain.GetAssemblies()` only returns assemblies that have already been loaded into the app domain at the time of the call. If your `IEndpoint` implementations live in a **separate class library project**, that assembly must be referenced and used somewhere before this call — otherwise it may not be loaded yet and its endpoints will be silently skipped.
>
> A simple way to force-load an external assembly is to reference one of its types explicitly before calling `RegisterAllEndpoints()`:
> ```csharp
> // Force-load the external endpoints assembly
> _ = typeof(SomeTypeFromExternalLibrary).Assembly;
> app.RegisterAllEndpoints();
> ```

---

## 4. Register Endpoints in Program.cs

Add the following line to `Program.cs` **after** building the app but **before** `app.Run()`:

```csharp
var builder = WebApplication.CreateBuilder(args);

// ... service registrations

var app = builder.Build();

// ... middleware registrations

app.RegisterAllEndpoints(); // ← Add this line

app.Run();
```

---

## 5. Create an Endpoint Class

Create a class in the `Endpoints/` folder that implements `IEndpoint`. Each class should represent one **feature area** (e.g., `BookEndpoint`, `UserEndpoint`).

The example below shows a complete CRUD endpoint group for a `Book` resource:

```csharp
public class BookEndpoint : IEndpoint
{
    public void RegisterEndpoints(IEndpointRouteBuilder app)
    {
        // Create a route group — all routes in this class will be prefixed with "api/book"
        RouteGroupBuilder group = app.MapGroup("api/book")
            .WithOpenApi()
            .WithTags("Books");

        // GET api/book — retrieve all books
        group.MapGet("/", async ([FromServices] IBookService bookService) =>
            await bookService.GetBooksList())
                .WithName("GetBooks")
                .WithOpenApi(x => new OpenApiOperation(x)
                {
                    Summary = "Get all books",
                    Description = "Returns the full list of books.",
                })
                .Produces<List<BookResponse>>(StatusCodes.Status200OK);
                // ✏️ ADD: Replace BookResponse with your actual response DTO type

        // GET api/book/{id} — retrieve a single book by ID
        // ✏️ CHANGE: [FromQuery] → [FromRoute] for route parameters
        group.MapGet("/{id}", async ([FromRoute] Guid id, [FromServices] IBookService bookService) =>
            await bookService.GetBookById(id))
                .WithName("GetBookById")
                .WithOpenApi(x => new OpenApiOperation(x)
                {
                    Summary = "Get a book by ID",
                    Description = "Returns a single book matching the provided ID.",
                })
                .Produces<BookResponse>(StatusCodes.Status200OK)
                .Produces(StatusCodes.Status404NotFound);

        // POST api/book — create a new book
        group.MapPost("/", async ([FromBody] BookRequest bookRequest, [FromServices] IBookService bookService) =>
            await bookService.CreateBook(bookRequest))
                .WithName("CreateBook")
                .WithOpenApi(x => new OpenApiOperation(x)
                {
                    Summary = "Create a book",
                    Description = "Creates a new book record.",
                })
                .Produces<BookResponse>(StatusCodes.Status201Created)
                .ProducesValidationProblem();

        // DELETE api/book/{id} — delete a book by ID
        // ✏️ CHANGE: [FromQuery] → [FromRoute] for route parameters
        group.MapDelete("/{id}", async ([FromRoute] Guid id, [FromServices] IBookService bookService) =>
            await bookService.DeleteBook(id))
                .WithName("DeleteBook")
                .WithOpenApi(x => new OpenApiOperation(x)
                {
                    Summary = "Delete a book",
                    Description = "Deletes the book with the specified ID.",
                })
                .Produces(StatusCodes.Status204NoContent)
                .Produces(StatusCodes.Status404NotFound);

        // PUT api/book/{id} — update an existing book
        // ✏️ CHANGE: [FromQuery] → [FromRoute] for route parameters
        group.MapPut("/{id}", async ([FromRoute] Guid id, [FromBody] BookRequest bookRequest, [FromServices] IBookService bookService) =>
            await bookService.UpdateBook(id, bookRequest))
                .WithName("UpdateBook")
                .WithOpenApi(x => new OpenApiOperation(x)
                {
                    Summary = "Update a book",
                    Description = "Updates the book with the specified ID.",
                })
                .Produces<BookResponse>(StatusCodes.Status200OK)
                .Produces(StatusCodes.Status404NotFound)
                .ProducesValidationProblem();
    }
}
```

---

## 6. Create Services and DTOs

Each endpoint group should be backed by a **service interface** and one or more **DTO classes**.

> ✏️ Add a link here to your project's service and DTO conventions — see checklist item #8.

### Suggested Structure

```
Services/
  IBookService.cs        ← Interface consumed by the endpoint
  BookService.cs         ← Implementation registered in DI

DTOs/
  Requests/
    BookRequest.cs       ← Incoming request payload (POST/PUT body)
  Responses/
    BookResponse.cs      ← Outgoing response payload
```

### Example: IBookService Interface

```csharp
public interface IBookService
{
    Task<IResult> GetBooksList();
    Task<IResult> GetBookById(Guid id);
    Task<IResult> CreateBook(BookRequest bookRequest);
    Task<IResult> DeleteBook(Guid id);
    Task<IResult> UpdateBook(Guid id, BookRequest bookRequest);
}
```

### Example: BookService Class

```csharp
public sealed class BookService : IBookService
{
    public Task<BookResponse> CreateBook(BookRequest book)
    {
        throw new NotImplementedException();
    }

    public Task DeleteBook(Guid id)
    {
        throw new NotImplementedException();
    }

    public Task<BookResponse> GetBookById(Guid id)
    {
        throw new NotImplementedException();
    }

    public Task<List<BookResponse>> GetBooksList()
    {
        throw new NotImplementedException();
    }

    public Task<BookResponse> UpdateBook(Guid id, BookRequest book)
    {
        throw new NotImplementedException();
    }
}
```

### Register the Service in Program.cs

```csharp
builder.Services.AddScoped<IBookService, BookService>();
```

---

## 7. Project Structure Reference

After following this guide, your project structure should look similar to this:

```
YourProject/
├── Abstractions/
│   └── IEndpoint.cs                         ← Step 2
├── Endpoints/
│   ├── EndpointRegistrationExtension.cs     ← Step 3
│   └── BookEndpoint.cs                      ← Step 5 (one file per feature)
├── Services/
│   ├── IBookService.cs
│   └── BookService.cs                       ← Step 6
├── DTOs/
│   ├── Requests/
│   │   └── BookRequest.cs
│   └── Responses/
│       └── BookResponse.cs
└── Program.cs                               ← Step 4
```

---

## Quick Reference

| Step | What You're Creating               | File / Location                                                  |
| ---- | ---------------------------------- | ---------------------------------------------------------------- |
| 1    | `IEndpoint` interface              | `Abstractions/IEndpoint.cs`                                      |
| 2    | Registration extension             | `Endpoints/EndpointRegistrationExtension.cs`                     |
| 3    | Wire up in startup                 | `Program.cs` — `app.RegisterAllEndpoints()`                      |
| 4    | Endpoint class (one per feature)   | `Endpoints/BookEndpoint.cs`                                      |
| 5    | Service interface + implementation | `Services/IBookService.cs`, `Services/BookService.cs`            |
| 6    | DTOs                               | `DTOs/Requests/BookRequest.cs`, `DTOs/Responses/BookResponse.cs` |
