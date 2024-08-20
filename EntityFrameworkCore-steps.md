# EntityFrameworkCore steps

#### Notes: All this instruction are using Package Manager Console on Visual Studio.

### Add Packages from [Nuget](https://www.nuget.org)
#### This will install the  latest packages
```powershell
Install-Package Microsoft.EntityFrameworkCore
Install-Package Microsoft.EntityFrameworkCore.SqlServer
Install-Package Microsoft.EntityFrameworkCore.Tools Install-Package Microsoft.EntityFrameworkCore.Design

```

#### If using .Net 5
```powershell
Install-Package Microsoft.EntityFrameworkCore -version 5.0.12
Install-Package Microsoft.EntityFrameworkCore.SqlServer -version 5.0.12
Install-Package Microsoft.EntityFrameworkCore.Tools -version 5.0.12
Install-Package Microsoft.EntityFrameworkCore.Design -version 5.0.12

```

#### If using .Net 3.1
```powershell
Install-Package Microsoft.EntityFrameworkCore -version 3.1.11
Install-Package Microsoft.EntityFrameworkCore.SqlServer -version 3.1.11
Install-Package Microsoft.EntityFrameworkCore.Tools -version 3.1.11
Install-Package Microsoft.EntityFrameworkCore.Design -version 3.1.11

```

#### Other Nuget Packages that are optional.
```powershell
# For Identity Tables
Install-Package Microsoft.AspNetCore.Identity.EntityFrameworkCore
Install-Package Microsoft.AspNetCore.Identity

# For JWT Bearer
Install-Package Microsoft.AspNetCore.Authentication.JwtBearer

# Other packages
Install-Package Microsoft.EntityFrameworkCore.InMemory
Install-Package Newtonsoft.Json
Install-Package Microsoft.Extensions.DependencyInjection
Install-Package Mapster

# For JSON patch
Install-Package Microsoft.AspNetCore.JsonPatch
Install-Package Microsoft.AspNetCore.Mvc.NewtonsoftJson
```

### Setup Connection string by:
#### Create Connection string to the database on  appsettings.json
```json
"ConnectionStrings": {
    "DbConnection": "Server=localhost;Database=Db;Trusted_Connection=True;MultipleActiveResultSets=True"
}
```
#### Using localDb
```json
"ConnectionStrings": {
    "DbConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=Db;Integrated Security=True;Connect Timeout=30;Encrypt=False;TrustServerCertificate=True;ApplicationIntent=ReadWrite;MultiSubnetFailover=False"
}
```
#### Adding a Different path location instead the default one: add at the end AttachDBFilename=:
```json
"ConnectionStrings": {
    "DbConnection": "Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=Db;Trusted_Connection=True;MultipleActiveResultSets=True;AttachDBFilename=C:\user\SQL\DB\Data\Db.mdf"
}
```
#### With User and password (Optional if not using windows authentication and you are using docker)
```json
"ConnectionStrings": {
    "DbConnection": "Server=localhost;Database=DBd;User Id=sa;password=;MultipleActiveResultSets=true"
}
```

### Creating a Context Folder and then a new class inside  called ApplicationDbContext.cs
1. Modify it to be a public partial class, this way we can create other partial classes and add the DbSet for better looking project
2. Add DbContext as Inheritance from EntityFrameworkCore
3. Add a constructor, if using C# 12, you can use Primary Constructor (//TODO: Find if this is a primary or another name)
4. Add the DbSets as a property, can be on any partial calss that has the same name as "ApplicationDbContext"
```csharp
using Microsoft.EntityFrameworkCore;
public partial class ApplicationDbContext : DbContext
{
    ApplicationDbContext(DbContextOptions options) : base(options)
    {
    }

    public DbSet <YourModelNameHere> { get; set; }
}
```

### Register the ApplicationDbContext
#### For .Net 6 and above

1. Do eveything on Program.cs or inside of an Extension static class
2. Add this line

```csharp
builder.Services.AddDbContext(option => option.UseSqlServer(
    builder.Configuration.GetConnectionString("DbConnection"), b =>
        b.MigrationAssembly(typeof(ApplicationDbContext).Assembly.FullName)
));
```
#### For .Net 5 and below until Net Core 3.1

1. Go to Startup.cs and Add inside the ConfigureServices(IServiceCollection services)
2. Add this line

```csharp
services.AddDbContext(option => option.UseSqlServer(
    Configuration.GetConnectionString("DbConnection"), b =>
        b.MigrationsAssembly(typeof(ApplicationDbContext).Assembly.FullName)));
```

### If we want to use Code First Option, follow the following Instructions, if not, go to the instructions to do Database First

### (Optional) Creating Configuration
#### This helps to configure tables and seed data to the database before and after migration
1. Create a Folder and name it Configuration
2. Create a class inside and name it (ModelName)Configuration, for example `BookConfiguration`
3. Inherit the IEntityTypeConfiguration, for Example `: IEntityTypeConfiguration<BookModel>`
4. Implement the class
5. Inside that implement the Seed the data, use your own data
```csharp
builder.HasData(
    new Book
    {
        Id = new Guid("0102F709-1DD7-40DE-AF3D-23598C6BBD1F"),
        Name = "Travel Mug",
        Supplier = "Code Maze",
        ImageUrl = "https://ih1.redbubble.net/image.1062161969.4889/mug,travel,x1000,center-pad,1000x1000,f8f8f8.u2.jpg",
        Price = 11
    },
    new Book
    {
        Id = new Guid("AC7DE2DC-049C-4328-AB06-6CDE3EBE8AA7"),
        Name = "Classic Mug",
        Supplier = "Code Maze",
        ImageUrl = "https://ih1.redbubble.net/image.1063377597.4889/ur,mug_lifestyle,square,1000x1000.u2.jpg",
        Price = 22
    }
);
```
6. If If the table has not Primary Key and/or want to add properties to the table add an override OnModelCreating method:
```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    builder.Entity(eb =>
    {
        eb.HasNoKey();
        //eb.ToTable("vwESD_Current_Worker_Records_Superv_Checked");
    });
}
```
7. Then on the ApplicationDbContext type override OnModelCreating and choose the option, it will create a method
8. Then add inside it: `modelBuilder.ApplyConfiguration(new (ModelObject)Configuration());`
9. Or copy this:
```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.ApplyConfiguration(new BookConfiguration());

    //! This will add all those Configurations automatically,
    //! as long as the: IEntityTypeConfiguration is in the Configuration file
    // Don't add at the same time, one or another
    modelBuilder.ApplyConfigurationsFromAssembly(typeof(ApplicationDbContext).Assembly);
}
```

### Start doing the Migration to the database
1. Open Package Manager Console
2. Type `Add-Migration "NameOfMigration"` To create the file with the scripts
   1. (Optional) If want specific Directory, type this after the *Name Of the Migration* ` -OutputDir "DirectoryPath" ` , only the first time
3. Check that everything on that file is as intended
4. If need to change or remove the migration before to add it to the database type ` Remove-Migration `
5. Type ` Update-Database ` to create table and seed the data if is the first time
6. To add any other changes to the database, follow the steps below.
7. If for any reason need to remove the migration after was sent to the database type this ` Remove-Migration -Force ` OR ` Update-Database 0 ` , the 0 is an special case to go back to the first migration and rollback everything including deleting tables already created

### If we want to use Database First Option.
1. With the connection already created on appsettings.json, create the connection to the database using EntityFrameworkCore
```powershell
Scaffold-DBContext "Server=;Database=Db;Trusted_Connection=True;MultipleActiveResultSets=True" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models

 #To avoid the server connection on the code, you can add the connection name instead, and the DbContext name
 #https://docs.microsoft.com/en-us/ef/core/managing-schemas/scaffolding?tabs=dotnet-core-cli
#*** EFCore 5.0 add this at the end -NoOnConfiguring
#https://github.com/dotnet/efcore/issues/10432#issuecomment-701445391

 Scaffold-DbContext -Connection Name=ConnectionStrings:<DbConnection> Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models

#To chose only a certain tables to add
#https://docs.microsoft.com/en-us/ef/core/cli/powershell

Scaffold-DbContext -Connection Name=ConnectionStrings:<DbConnection> Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models -ContextDir Data -Context ApplicationDbContext -Tables OrderMasterCM ,OrderDetailsCM -NoOnConfiguring
```

### Creating migration Manager to Migrate automatically when the Project starts
1. Create a static MigrationManager Class, can be on another folder inside the Context Folder
2. Open Package Manager Console and Install these packages.
```powershell
Install Package Microsoft.Extensions.Hosting.Abstractions
Install Package Microsoft.EntityFrameworkCore.Relational
```
3. Add this code
```csharp
using Microsoft.Extensions.Hosting.Abstractions;    //To use IHost
using Microsoft.EntityFrameworkCore.Relational;     //to be able to user Migrate()
public static IHost MigrateDatabase(this IHost host)
{
    using (var scope = host.Services.CreateScope())
    {
        using (var appContext = scope.ServiceProvider.GetRequiredService())
        {
            try
            {
                appContext.Database.Migrate();
            }
            catch (Exception ex)
            {
                //Log errors or do anything you think it's needed
                throw;
            }
        }
    }
  return host;
}
```
4. Then go to `Program.cs` and before the `app.Run()` add this `app.MigrateDatabase();`
5. On .Net5 and older, add the `MigrateDatabase()` before the `.Run()` on the `Main(string[] args)`: `CreateHostBuilder(args).Build().MigrateDatabase().Run();`

### Using the DbContext to do CRUD operations.
#### Note: This instructions is to be able to use Dependency Injection (DI), it can be use on a API Controller, or an MVC Razor Page or a Repository Class.

1. On any .cs file create a readonly file and add it to the constructor like this:
```csharp
internal class TestFile
{
    private readonly ApplicationDbContext _context;

    public TestFile(ApplicationDbContext context)
    {
        _context = context ?? throw new ArgumentNullException(nameof(context));
    }
}
```