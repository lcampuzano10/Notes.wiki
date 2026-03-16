# Add Global Error Handling Middleware

This guide explains how to implement centralized exception handling in a .NET Web API.

Centralized error handling ensures:

- consistent API responses
- simplified debugging
- cleaner endpoint logic

---

# Create Base Exception Types

Create a folder:

```
Exceptions
```

Create base exception classes.

```csharp
public abstract class NotFoundException : Exception
{
    protected NotFoundException(string message) : base(message)
    {
    }
}

public abstract class BadRequestException : Exception
{
    protected BadRequestException(string message) : base(message)
    {
    }
}
```

---

# Create Custom Exceptions

Example:

```
BookNotFoundException.cs
```

```csharp
public class BookNotFoundException(Guid id)
    : NotFoundException($"The book with id {id} was not found.")
{
}
```

---

# Create Error Response Model

Create folder:

```
ErrorModels
```

Example:

```csharp
public class ErrorDetails
{
    public int StatusCode { get; set; }

    public string? Message { get; set; }

    public override string ToString()
        => JsonSerializer.Serialize(this);
}
```

---

# Create Global Exception Handler

Create folder:

```
ExceptionHandlers
```

Example:

```csharp
public class GlobalExceptionHandler(ILogger<Program> logger) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext context,
        Exception exception,
        CancellationToken cancellationToken)
    {
        context.Response.ContentType = "application/json";

        context.Response.StatusCode = exception switch
        {
            NotFoundException => StatusCodes.Status404NotFound,
            BadRequestException => StatusCodes.Status400BadRequest,
            _ => StatusCodes.Status500InternalServerError
        };

        logger.LogError(exception, "Unhandled exception occurred.");

        var error = new ErrorDetails
        {
            StatusCode = context.Response.StatusCode,
            Message = exception.Message
        };

        await context.Response.WriteAsync(error.ToString());

        return true;
    }
}
```

---

# Register the Exception Handler

Inside `Program.cs`.

```csharp
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
```

---

# Enable the Middleware

After building the application:

```csharp
app.UseExceptionHandler();
```

---

# Usage Example

```csharp
public async Task<GetBook> GetBook(Guid id)
{
    var book = await repository.GetBookById(id, false);

    if (book is null)
        throw new BookNotFoundException(id);

    return book.ToDto();
}
```

---

# Benefits

✔ Removes repetitive try/catch blocks  
✔ Provides consistent error responses  
✔ Improves API maintainability

---

## Related Documentation

- [[Create-Repositories-And-Services]]
- [[Configure-Object-Dto-Mapping]]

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