## Working with Mapping and DTOs

### Creating Dtos
1. Create a new folder an name it DTOs
2. Add a class or record, Name it as you want
3. If want to use a class, add properties as normal
4. If want to use a record, create it like this
```csharp
public record NameOfClass (int Id, string FullName, string? NickName);
// Be aware that this will immutable and cannot be modified after initialization
// NickName property can be nullable others not.
```
5. If want to add DataAnnotations need to create the records that looks like a regular class:
```csharp
public record NameOfClass
{
    public int Id {get; init;}
    [MaxLength(6)]
    public string FullName {get; init;}
    public string? NickName {get; init;}
}
```
### Using Mapster for Mapping (personal preference)
1. Install Package
```powershell
Install-package Mapster
```
2. Open The file where you going to use it
3. Add this at the top of the file `using Mapster; `
4. If the class has not been initialized, Mapping to a new object Mapster creates the destination object and maps values to it like this
```csharp
private void to MapMethod(PersonDto personDto)
{
    // var destObject = sourceObject.Adapt();
    Person person;
    person = personDto.Adapt();
}
```
5. If the Class has been initialised, Mapping to an existing object You create the object, Mapster maps to the object. this
```csharp
private void to MapMethod(PersonDto personDto)
{
    // sourceObject.Adapt(destObject);

    Person person = new();
    person = personDto.Adapt(person);
}
```
6. Mapster also does SubModels, automatically.
```csharp
public class NameOfClass
{
    public int Id {get; set;}
    [MaxLength(6)]
    public string FullName {get; set;}
    public string? NickName {get; set;}

    public SubModelClass NickName {get; set;}
}

public record NameOfClassDto
{
    public int Id {get; init;}
    [MaxLength(6)]
    public string FullName {get; init;}
    public string? NickName {get; init;}

    public SubModelClassDto NickName {get; set;}
}
```

### Using Automapper for Mapping
1. Install Packages
```powershell
Install-package AutoMapper.Extensions.Microsoft.DependencyInjection
```
2. Make AutoMapper available to the whole project via DI
   1. If .Net 6 or above use this on Program.cs
   ` builder.Services.AddAutoMapper(AppDomain.CurrentDomain.GetAssemblies()); `
   2. If .Net 5 or below using this on Startup.cs
   ` services.AddAutoMapper(AppDomain.CurrentDomain.GetAssemblies()); `
3. Create a Folder, name it Profiles -- Inside will create profile files for each object mapping that want to create
4. Create a class, use name according the object that want to map like BookMap
5. Inherit from AutoMapper base class Profile by adding colon ` : Profile `
6. Create Constructor, shortcut `ctor` and then press **Tab** key.
7. Create a Map inside the Constructor ` CreateMap<FromOrigin, ToDestination>(); ` E.g: ` CreateMap<Command, CommandReadDto>(); `
8. Use Di to add it to any file that you need it like a Controller or a Repository;
```csharp
private readonly IMapper _mapper;
//constructor
public FileToUse(IMapper mapper)
{
    _mapper = mapper ?? throw new ArgumentNullException(nameof(mapper));
}
```
9. To Map:
```csharp
// To a new Object
var itemDb = _mapper.Map(itemDto)
// Or to a list
var listItemDto = _mapper.Map<IEnumerable>(itemsFromDb)

// To an existing object
var itemDb = _mapper.Map<Source,Destination>(source, destination)
```