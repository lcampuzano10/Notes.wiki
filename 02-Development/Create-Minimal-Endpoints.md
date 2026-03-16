# 🌐 Minimal API Endpoints

Using `RouteGroupBuilder` and static extension classes to organise endpoints cleanly.

---

## Folder Structure

```
Endpoints/
├── RouteBuilderExtension.cs     ← registers all groups on the WebApplication
└── Books/
    └── BookEndpoints.cs         ← all /books routes
```

---

## 1 — Create the Route Builder Entry Point

**`Endpoints/RouteBuilderExtension.cs`**

```csharp
public static class RouteBuilderExtension
{
    public static WebApplication MapGroupsEndpoint(this WebApplication app)
    {
        // Register each route group here
        var booksGroup = app.MapGroup("/books").WithTags("Books");
        booksGroup.MapBooksEndpoint();

        return app;
    }
}
```

Register in `Program.cs`, before `app.Run()`:

```csharp
app.MapGroupsEndpoint();
```

---

## 2 — Create a Group Endpoint Class

**`Endpoints/Books/BookEndpoints.cs`**

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.OpenApi.Models;

public static class BookEndpoints
{
    public static RouteGroupBuilder MapBooksEndpoint(this RouteGroupBuilder group)
    {
        group.MapGet("/", GetAllBooks)
            .WithName("GetBooks")
            .WithOpenApi(x => new OpenApiOperation(x)
            {
                Summary     = "Get all books",
                Description = "Returns the full list of books.",
            });

        group.MapGet("/{id:guid}", GetBookById)
            .WithName("GetBookById")
            .WithOpenApi(x => new OpenApiOperation(x)
            {
                Summary = "Get a book by ID",
            });

        group.MapPost("/", CreateBook)
            .WithName("CreateBook")
            .WithOpenApi(x => new OpenApiOperation(x)
            {
                Summary = "Create a new book",
            });

        group.MapPut("/{id:guid}", UpdateBook)
            .WithName("UpdateBook")
            .WithOpenApi(x => new OpenApiOperation(x)
            {
                Summary = "Update an existing book",
            });

        group.MapDelete("/{id:guid}", DeleteBook)
            .WithName("DeleteBook")
            .WithOpenApi(x => new OpenApiOperation(x)
            {
                Summary = "Delete a book by ID",
            });

        return group;
    }

    // ── Handlers ────────────────────────────────────────────────────

    private static async Task<IResult> GetAllBooks(
        [FromServices] IBookService bookService) =>
        Results.Ok(await bookService.GetBooksList());

    private static async Task<IResult> GetBookById(
        Guid id,
        [FromServices] IBookService bookService) =>
        Results.Ok(await bookService.GetBook(id));

    private static async Task<IResult> CreateBook(
        [FromBody]    BookRequest  bookRequest,
        [FromServices] IBookService bookService) =>
        Results.Created($"/books", await bookService.CreateBook(bookRequest));

    private static async Task<IResult> UpdateBook(
        Guid id,
        [FromBody]    BookRequest  bookRequest,
        [FromServices] IBookService bookService) =>
        Results.Ok(await bookService.UpdateBook(id, bookRequest));

    private static async Task<IResult> DeleteBook(
        Guid id,
        [FromServices] IBookService bookService) =>
        Results.Ok(await bookService.DeleteBook(id));
}
```

---

## Tips

- **Return `IResult`** from handlers for proper HTTP status code support (`Results.Ok`, `Results.Created`, `Results.NotFound`, etc.)
- **Separate handlers into private static methods** rather than inline lambdas — improves readability and testability.
- **Constrain route parameters** (e.g. `{id:guid}`) to get automatic 400 responses on invalid input.
- **Use `.RequireAuthorization()`** on a group to protect all routes in it:
  ```csharp
  app.MapGroup("/admin").RequireAuthorization("AdminPolicy");
  ```
- **Apply middleware** at the group level with `.AddEndpointFilter<T>()` for validation or logging.

---

**← [DTO Mapping](StepsToCreateMappingBetweenObjAndDto)** | **[Error Handling →](StepsToAddErrorHandlingMiddleware)**


<!-- ## Creating Using My Own Endpoint

1. Create a Endpoints Folder on the root of the project
2. Create a static class `RouteBuilderExtension.cs` with the defaul values, will be adding the enpoints groups in there
```csharp
public static class RouteBuilderExtension
{
    public static WebApplication MapGroupsEndpoint(this WebApplication app)
    {
        return app;
    }
}
```
1. Add it to the `Program.cs` class before the `app.Run();`, add the namespace if has not been added
2. Add Folders for the Diferent groups of endpoints for each action, for example actions related to the Books
3. Create an action Folder like Books
4. Inside add the `BookEndpoints.cs` static class add this code
```csharp
using Microsoft.AspNetCore.Mvc; // For use on [FromServices] or [FromBody] or [FromQuery].
using Microsoft.OpenApi.Models; // For use on the .WithOpenApi() method.
public static class BookEndpoints
{
    public static RouteGroupBuilder MapBooksEndpoint(this RouteGroupBuilder group)
    {

        return group;
    }
}
```
 1. Add all the endpoints using group.MapGet(); and group.MapPost(); and group.MapDelete(); inside of the method
```csharp
group.MapGet("/", async ([FromServices] IBookService bookService) =>
    await bookService.GetBooksList())
        .WithName("GetBooks")
        .WithOpenApi(x => new OpenApiOperation(x)
        {
            Summary = "Get Books",
            Description = "Returns all books",
        });

group.MapGet("/{id}", async ([FromQuery] Guid id, [FromServices] IBookService bookService) =>
    await bookService.GetBook(id));

group.MapPost("/", async ([FromBody] BookRequest bookRequest, [FromServices] IBookService bookService) =>
    await bookService.CreateBook(bookRequest));

group.MapDelete("/{id}", async ([FromQuery] Guid id, [FromServices] IBookService bookService) =>
    await bookService.DeleteBook(id));

group.MapPut("/{id}", async ([FromQuery] Guid id, [FromBody] BookRequest bookRequest, [FromServices] IBookService bookService) =>
    await bookService.UpdateBook(id, bookRequest));

return group;
``` -->