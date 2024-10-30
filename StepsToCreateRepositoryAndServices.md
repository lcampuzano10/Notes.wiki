## Creating simple Repositories and Services using Generic Base Repository
1. To Create Repositories that will only work with the database, by sending entity data and getting entity data only
2. Create a Repository Folder on the root of the project, and add a class inside example `BookRepository.cs`
3. Add `AppDbContext` as a primary constructor to the class
4. Add the methods to do the CRUD
```csharp
 public class BookRepository(AppDbContext context)
 {
     public async Task<List<Book>> GetAllBooks(bool trackChanges)
     {
         var books = !trackChanges ? 
             await context.Books.AsNoTracking().ToListAsync() : 
             await context.Books.ToListAsync();

         return books;
     }

     public async Task<Book> GetBookById(Guid id, bool trackChanges)
     {
         var book = !trackChanges ?
             await context.Books.Where(x => x.Id.Equals(id)).AsNoTracking().FirstOrDefaultAsync() :
             await context.Books.Where(x => x.Id.Equals(id)).FirstOrDefaultAsync();

         return book!;
     }

     public void CreateBook(Book book) =>
         context.Books.Add(book);

     public void UpdateBooks(Book book) =>
         context.Books.Update(book);

     public void DeleteBook(Book book) =>
         context.Books.Remove(book);

     public async Task SaveChangesAsync() => 
         await context.SaveChangesAsync();
 }
```
5. This will work to add a simple book, repository.
6. Create a Generic Repository as a `RepositoryBase.cs` 
```csharp
 public class RepositoryBase<T>(AppDbContext appDbContext) : IRepositoryBase<T> where T : class
 {
     public IQueryable<T> FindAll(bool trackChanges) =>
         !trackChanges ?
         appDbContext.Set<T>().AsNoTracking() :
         appDbContext.Set<T>();

     public IQueryable<T> FindByCondition(Expression<Func<T, bool>> expression,	bool trackChanges) =>
         !trackChanges ?
         appDbContext.Set<T>().Where(expression).AsNoTracking() :
         appDbContext.Set<T>().Where(expression);

     public EntityEntry Create(T entity) => appDbContext.Set<T>().Add(entity);

     public void Update(T entity) => appDbContext.Set<T>().Update(entity);

     public void Delete(T entity) => appDbContext.Set<T>().Remove(entity);
 }
```
7. Add the `IRepositoryBase.cs` Interface Generic Repository inside the Interfaces Folder
```csharp
 public interface IRepositoryBase<T>
 {
     IQueryable<T> FindAll(bool trackChanges);
     IQueryable<T> FindByCondition(Expression<Func<T, bool>> expression,	bool trackChanges);
     EntityEntry Create(T entity);
     void Update(T entity);
     void Delete(T entity);
 }
```
8. Then modified the BookRepository to use the Generic Repository Interface
```csharp
public class BookRepository(AppDbContext context) : RepositoryBase<Book>(context), IBookRepository
{
    // see this for this warning: https://stackoverflow.com/questions/77302452/how-to-properly-idiomatic-avoid-cs9107-when-passing-primary-constructor-para
    // and this: https://www.benday.com/2024/07/18/how-to-fix-c-primary-constructor-warning-cs9107-parameter-is-captured-into-the-state-of-the-enclosing-type/
    // This is the fix
    private readonly AppDbContext _context = context;
    public async Task<List<Book>> GetAllBooks(bool trackChanges) => 
        await FindAll(trackChanges).ToListAsync();

    public async Task<Book?> GetBookById(Guid id, bool trackChanges) =>
        await FindByCondition(c => c.Id.Equals(id), trackChanges).SingleOrDefaultAsync();

    // Trying to see how this works
    public EntityEntry CreateBook(Book book) => 
        Create(book);

    public void UpdateBooks(Book book) =>
        Update(book);

    public void DeleteBook(Book book) =>
        Delete(book);

    public async Task<int> SaveChangesAsync() => 
        await _context.SaveChangesAsync();

    public void ChangeTackerClear() =>
        _context.ChangeTracker.Clear();
}
```
9. Create Dtos as a class or as a record if don't need modification you can add validation attributes on a record to use as Data Trasnfer for returning data
10. To return a List: `GetBookList.cs` or `BookListDto.cs`. 
11. To return a single object `GetBook.cs` or `BookDto.cs`
12. To send request Data to Endpoint by creating a name like `BookRequest.cs` or `BookRequestDto.cs`
```csharp
public record BookRequest 
{
	[Required(ErrorMessage = "Name is required")]
	public string? Name { get; set; }

	[MaxLength(12, ErrorMessage = "Isbn cannot be bigger than 12")]
	public string? Isbn { get; set; }
}

public record GetBook(Guid id, string Name, string Isbn, double price);
``` 
13. Add inside the Interfaces folder an `IBookService.cs` interface
```csharp
public interface IBookService
{
    Task<BookRequest> CreateBook(BookRequest bookRequest);
    Task<bool> DeleteBook(Guid id);
    Task<GetBook> GetBookById(Guid id);
    Task<List<GetBook>> GetBooksList();
    Task<bool> UpdateBook(Guid id, BookRequest bookRequest);
}
```
14. Create a Service Folder on the root of the project, and add a class inside example `BookService.cs`
```csharp
public class BookService(IBookRepository repository, ILogger<BookService> logger) : IBookService
{
    public async Task<List<GetBook>> GetBooksList()
    {
        List<GetBook> booksListDto = new();

        try
        {
            var books = await repository.GetAllBooks(false);
            
            foreach (var book in books)
                booksListDto.Add(new GetBook(book.Id, book.Name, book.Isbn, book.Price));
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Internal error while creating a resource");
            throw;
        }

        return booksListDto;
    }

    public async Task<GetBook> GetBookById(Guid id)
    {
        try
        {
            var book = await GetBookById(id, false);

            var bookDto = new GetBook(book!.Id, book!.Name, book.Isbn, book.Price);

            return bookDto;
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Internal error while creating a resource");
            throw;
        }
    }

    public async Task<BookRequest> CreateBook(BookRequest bookRequest)
    {
        try
        {
            var book = new Book { Name = bookRequest.Name, Isbn = bookRequest.Isbn, Price = 22.99, Supplier = "MyBookDotCom" }; 
            repository.CreateBook(book);

            await repository.SaveChangesAsync();
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Internal error while creating a resource");
            //books.Add(new MultipleBooksErrorModel("500", "Internal error while creating a resource"));	// Find out how to do this
            repository.ChangeTackerClear();
            throw;
        }

        return bookRequest;
    }

    public async Task<bool> UpdateBook(Guid id, BookRequest bookRequest)
    {
        try
        {
            var book = await GetBookById(id, true);

            book!.Name = bookRequest.Name;
            book.Isbn = bookRequest.Isbn;

            repository.UpdateBooks(book);

            await repository.SaveChangesAsync();

            return true;
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Internal error while creating a resource");
            repository.ChangeTackerClear();
            throw;
        }
    }

    public async Task<bool> DeleteBook(Guid id)
    {
        try
        {
            var book = await GetBookById(id, true);

            repository.DeleteBook(book!);

            await repository.SaveChangesAsync();

            return true;
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Internal error while creating a resource");
            repository.ChangeTackerClear();
            throw;
        }
    }

    private async Task<Book?> GetBookById(Guid id, bool trackChanges)
	{
		return await repository.GetBookById(id, trackChanges);
	}
}
```
15.  Add the `IBookRepository.cs` and `BookRepository.cs` to the services on Program.cs
16.  Add the `IBookService.cs` and `BookService.cs` to the services on Program.cs
```csharp
builder.Services.AddScoped<IBookRepository, BookRepository>();
builder.Services.AddScoped<IBookService, BookService>();
```
17. (Optional) Add it to the `ServiceExtension` folder, if has been already created
```csharp
// This will be on ServiceCollectionRepositories class
public static class ServiceCollectionRepositories
{
    public static IServiceCollection RegisterRepositories(this IServiceCollection services) =>
        services.AddScoped<IBookRepository, BookRepository>();
}

// This will be on ServiceCollectionServices class
public static class ServiceCollectionServices
{
    public static IServiceCollection RegisterServices(this IServiceCollection services) =>
        services.AddScoped<IBookService, BookService>();
}
```
18. Then add a method to add Applications that return only `IServiceCollection` , will convert it as an arrow method later
```csharp
//AddApplicationServices
public static IServiceCollection AddApplicationServices(this IServiceCollection services, IConfiguration configuration,
    IWebHostEnvironment environment)
{
    // This services will be created on a ServiceCollectionGeneral class
    services.RegisterRepositories()
            .RegisterServices();

    return services;
}
```
19. Then add the `AddApplicationServices` and `AddNotReturningServicesCollection` to the `Program.cs` 
```csharp
// Use the static method to add services
builder.Services.AddApplicationServices(builder.Configuration, builder.Environment);
builder.Services.AddNotReturningServicesCollection(builder.Configuration);
```