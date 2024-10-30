## Creating Using My Own Endpoint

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
```