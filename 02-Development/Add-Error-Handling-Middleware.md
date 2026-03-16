# 🛡️ Global Error Handling Middleware

Uses .NET 8's built-in `IExceptionHandler` interface to map domain exceptions to HTTP responses without try/catch in every endpoint.

---

## Folder Structure

```
Exceptions/
├── NotFoundException.cs
├── BadRequestException.cs
└── BookNotFoundException.cs
ErrorModel/
└── ErrorDetails.cs
ExceptionHandlers/
└── GlobalExceptionHandler.cs
```

---

## 1 — Define Abstract Base Exceptions

**`Exceptions/NotFoundException.cs`**

```csharp
public abstract class NotFoundException : Exception
{
    protected NotFoundException(string message) : base(message) { }
}
```

**`Exceptions/BadRequestException.cs`**

```csharp
public abstract class BadRequestException : Exception
{
    protected BadRequestException(string message) : base(message) { }
}
```

---

## 2 — Create Domain-Specific Exceptions

**`Exceptions/BookNotFoundException.cs`**

```csharp
public sealed class BookNotFoundException(Guid id)
    : NotFoundException($"The book with id '{id}' was not found.");
```

Add a new file per entity type following the same pattern.

---

## 3 — Create the Error Response Model

**`ErrorModel/ErrorDetails.cs`**

```csharp
public sealed class ErrorDetails
{
    public int     StatusCode { get; set; }
    public string? Message    { get; set; }

    public override string ToString() => JsonSerializer.Serialize(this);
}
```

---

## 4 — Implement the Global Exception Handler

**`ExceptionHandlers/GlobalExceptionHandler.cs`**

```csharp
public sealed class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger)
    : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext          httpContext,
        Exception            exception,
        CancellationToken    cancellationToken)
    {
        var contextFeature = httpContext.Features.Get<IExceptionHandlerFeature>();
        if (contextFeature is null)
            return false;

        httpContext.Response.StatusCode = contextFeature.Error switch
        {
            NotFoundException   => StatusCodes.Status404NotFound,
            BadRequestException => StatusCodes.Status400BadRequest,
            _                   => StatusCodes.Status500InternalServerError,
        };

        httpContext.Response.ContentType = "application/json";

        logger.LogError(exception, "Unhandled exception: {Message}", exception.Message);

        await httpContext.Response.WriteAsync(
            new ErrorDetails
            {
                StatusCode = httpContext.Response.StatusCode,
                Message    = contextFeature.Error.Message,
            }.ToString(),
            cancellationToken);

        return true;
    }
}
```

---

## 5 — Register in `Program.cs`

```csharp
// Before builder.Build():
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();

// After builder.Build():
app.UseExceptionHandler(opt => { });
```

---

## 6 — Throw in Service Methods

With global handling in place, services no longer need try/catch for domain errors:

```csharp
public async Task<GetBook> GetBook(Guid id)
{
    var book = await repository.GetBookById(id, trackChanges: false);

    if (book is null)
        throw new BookNotFoundException(id);  // → 404 automatically

    return book.ToDto();
}
```

---

## Mapping Reference

| Exception class       | HTTP status               |
| --------------------- | ------------------------- |
| `NotFoundException`   | 404 Not Found             |
| `BadRequestException` | 400 Bad Request           |
| *(anything else)*     | 500 Internal Server Error |

Add new branches to the `switch` expression as you introduce more exception types.

---

**← [Minimal Endpoints](StepsToCreateMinimalEndpoints)** | **[Home →](Home)**


<!-- ## Adding Simple Error Handling Middleware

1. Create a Exceptions Folder and create some abstract classes to be able to create more custom excemptions
```csharp
public abstract class NotFoundException : Exception
{
    protected NotFoundException(string message)	: base(message)
    { }
}

public abstract class BadRequestException : Exception
{
    protected BadRequestException(string message) : base(message)
    { }
}
```
2. Create as many Custom Exception based on those abstract class, for example `BookNotFoundException.cs`
```csharp
public class BookNotFoundException(Guid id) : NotFoundException($"The book with id: {id} doesn't exist in the database.") 
{ }
```
3. Create an ErrorModel folder and create an ErrorDetail.cs file
```csharp
public class ErrorDetails
{
    public int StatusCode { get; set; }
    public string? Message { get; set; }

    public override string ToString() => JsonSerializer.Serialize(this);
}
```
4. Create a ExceptionHandlers Folder
5. Create a `GlobalExceptionHandler.cs` file inside it
6. Inherit : `IExceptionHandler` interface and impletement it
```csharp
public class GlobalExceptionHandler(ILogger<Program> logger) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext httpContext, Exception exception, CancellationToken cancellationToken)
    {
        httpContext.Response.ContentType = "application/json";

        var contextFeature = httpContext.Features.Get<IExceptionHandlerFeature>();
        if (contextFeature != null)
        {
            httpContext.Response.StatusCode = contextFeature.Error switch
            {
                NotFoundException => StatusCodes.Status404NotFound,
                BadRequestException => StatusCodes.Status400BadRequest,
                _ => StatusCodes.Status500InternalServerError
            };

            logger.LogError(exception, $"Something went wrong: {exception.Message}");

            await httpContext.Response.WriteAsync(new ErrorDetails()
            {
                StatusCode = httpContext.Response.StatusCode,
                Message = contextFeature.Error.Message,
            }.ToString());
        }

        return true;
    }
}
```
7. Add the AddExceptionHandler service to the Program.cs
```csharp
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
```
8. Add UseExceptionHandler middleware after `builder.Build()`
```csharp
app.UseExceptionHandler(opt => { });
```
9. Then add those Exception when you need to, for example when an id is null or an object is null, At this point, we might no need the try-catch on the endpoints, for example
```csharp
public async Task<GetBook> GetBook(Guid id)
{
    var book = await repository.GetBookById(id, false);

    if (book is null)
        throw new BookNotFoundException(id);

    var bookDto = new GetBook(book!.Id, book!.Name, book.Isbn, book.Price);

    return bookDto;
}
``` -->