## Steps to Create Mapping Between Objects and Dtos and Viceversa
1. Create an Extension Folder on the root of the project and another DtosConversion folder inside of it
2. Create a static class `BookMappingExtension.cs` and Create an Explicit Conversion between Dto object and Entity and viceversa, only for small conversions
```csharp
public static class BookMappingExtension
{
    public static GetBook ToDto(this Book book)
    {
        return new GetBook(book.Id, book.Name, book.Isbn, book.Price);
    }

    public static Book ToObject(this BookRequest bookRequest)
    {
        // There are some default value just for testing, usually will not be there and an Id will be included as well
        return new Book { Name = bookRequest.Name!, Isbn = bookRequest.Isbn!, Price = 22.99, Supplier = "MyBookDotCom" };
    }
}
```
1. Add those changes to the `BookService.cs`
```csharp
 // On the GetBookList method change to this inside the foreach
 foreach (var book in books)
     booksListDto.Add(book.ToDto());
 // On GetBook(Guid id) method remove change to this instead of creating new object
 var bookDto = book.ToDto();

 // On CreateBook(BookRequest bookRequest) method remove change to this instead of creating new object
 var book = bookRequest.ToObject();

 // On UpdateBook(Guid id, BookRequest bookRequest) method remove change to this instead of modifying each property, on a real case, I will not need to add the Id, since I will be passing that as well
 book = bookRequest.ToObject();
 book.Id = id;
```
4. ***(This steps are optional, only if want to use it or have big properties conversions) ***
5. Install Mapster package 
```powershell
Install-Package Mapster
```
6. Add a MappingConfiguration Folder on the root of the project
7. Add a Mapster folder inside of it.
8. Add a static class `MapsterConfiguration.cs` inside it.
9. Then add a static method `RegisterMapsterMappings()` and this code inside
```csharp
public static void RegisterMapsterMappings()
{
    TypeAdapterConfig<Book, GetBook>.NewConfig()
    .Map(dest => dest.Name, src => src.Name);

    TypeAdapterConfig<BookRequest, Book>.NewConfig()
    .Map(dest => dest.Name, src => src.Name);

    // If all the properties names on source and destination are the same, use this instead
    TypeAdapterConfig<Book, GetBook>.NewConfig();
    TypeAdapterConfig<BookRequest, Book>.NewConfig();
}
```
10. Then register the configuration on the Program.cs after the `CreateBuilder(args)` method
```csharp
MapsterConfiguration.RegisterMapsterMappings();
```
11. Then use it as follow inside of the Services, in this case on `BookService.cs`, adding it as demonstration, not to use it
```csharp
 // From Dto to Object
var bookMapster = bookRequest.Adapt<Book>();

 // From Object to Dto
var bookDtoMapster = book.Adapt<GetBook>();
```