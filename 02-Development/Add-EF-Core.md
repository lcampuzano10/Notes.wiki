# 🗄️ Entity Framework Core Setup

Covers package installation, connection strings, entities, DbContext, migrations, and CRUD usage.

> **Note:** All instructions target the Package Manager Console in Visual Studio unless stated otherwise.

---

## 1 — Install NuGet Packages

### Latest Version

```powershell
Install-Package Microsoft.EntityFrameworkCore
Install-Package Microsoft.EntityFrameworkCore.SqlServer
Install-Package Microsoft.EntityFrameworkCore.Tools
Install-Package Microsoft.EntityFrameworkCore.Design
```

### .NET 5

```powershell
Install-Package Microsoft.EntityFrameworkCore -Version 5.0.12
Install-Package Microsoft.EntityFrameworkCore.SqlServer -Version 5.0.12
Install-Package Microsoft.EntityFrameworkCore.Tools -Version 5.0.12
Install-Package Microsoft.EntityFrameworkCore.Design -Version 5.0.12
```

### .NET Core 3.1

```powershell
Install-Package Microsoft.EntityFrameworkCore -Version 3.1.11
Install-Package Microsoft.EntityFrameworkCore.SqlServer -Version 3.1.11
Install-Package Microsoft.EntityFrameworkCore.Tools -Version 3.1.11
Install-Package Microsoft.EntityFrameworkCore.Design -Version 3.1.11
```

### Optional Packages

```powershell
# Identity
Install-Package Microsoft.AspNetCore.Identity.EntityFrameworkCore
Install-Package Microsoft.AspNetCore.Identity

# JWT Bearer
Install-Package Microsoft.AspNetCore.Authentication.JwtBearer

# Miscellaneous
Install-Package Microsoft.EntityFrameworkCore.InMemory
Install-Package Newtonsoft.Json
Install-Package Microsoft.Extensions.DependencyInjection
Install-Package Mapster

# JSON Patch support
Install-Package Microsoft.AspNetCore.JsonPatch
Install-Package Microsoft.AspNetCore.Mvc.NewtonsoftJson
```

---

## 2 — Connection Strings

Add to `appsettings.json` under `"ConnectionStrings"`.

<details>
<summary><b>SQL Server (trusted connection)</b></summary>

```json
"ConnectionStrings": {
  "DbConnection": "Server=localhost;Database=Db;Trusted_Connection=True;MultipleActiveResultSets=True;TrustServerCertificate=True"
}
```
</details>

<details>
<summary><b>LocalDB</b></summary>

```json
"ConnectionStrings": {
  "DbConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=Db;Integrated Security=True;Connect Timeout=30;Encrypt=False;TrustServerCertificate=True"
}
```
</details>

<details>
<summary><b>SQL Express</b></summary>

```json
"ConnectionStrings": {
  "DbConnection": "Server=localhost\\SQLEXPRESS;Database=Db;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=True"
}
```
</details>

<details>
<summary><b>Custom MDF file path</b></summary>

```json
"ConnectionStrings": {
  "DbConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=Db;Trusted_Connection=True;MultipleActiveResultSets=True;AttachDBFilename=C:\\SQL\\Data\\Db.mdf"
}
```
</details>

<details>
<summary><b>SQL Login (Docker / no Windows auth)</b></summary>

```json
"ConnectionStrings": {
  "DbConnection": "Server=localhost;Database=Db;User Id=sa;Password=<YourPassword>;MultipleActiveResultSets=true"
}
```
</details>

---

## 3 — Create Entities

1. Create an `Entities/` folder in the root of the project.
2. Add a class per database table, e.g. `Book.cs`:

```csharp
public class Book
{
    public Guid   Id       { get; set; }
    public string Name     { get; set; } = null!;
    public string Supplier { get; set; } = null!;
    public string Isbn     { get; set; } = null!;
    public double Price    { get; set; }
}
```

---

## 4 — Create `AppDbContext`

**Folder structure:** `Data/Context/AppDbContext.cs`

Using a `partial class` lets you split `DbSet<T>` properties across files as the project grows.

```csharp
// Option A — Standard constructor
using Microsoft.EntityFrameworkCore;

public partial class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Book> Books { get; set; }
}
```

```csharp
// Option B — C# 12 primary constructor (preferred)
using Microsoft.EntityFrameworkCore;

public partial class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
{
    public DbSet<Book> Books { get; set; }
}
```

---

## 5 — Register `AppDbContext`

### .NET 6+ — `Program.cs`

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DbConnection"),
        b => b.MigrationsAssembly(typeof(AppDbContext).Assembly.FullName)));
```

*(Optional)* Move into `ServiceCollectionContexts.cs` — see [Extension Services](StepsToCreateExtensionServices).

### .NET 5 and below — `Startup.cs`

```csharp
services.AddDbContext<AppDbContext>(options =>
{
    options.UseSqlServer(
        Configuration.GetConnectionString("DbConnection"),
        b => b.MigrationsAssembly(typeof(AppDbContext).Assembly.FullName));

    // Debugging helpers (remove in production):
    options.EnableDetailedErrors();
    options.LogTo(Console.WriteLine);
});
```

---

## 6 — (Optional) Entity Configuration and Seed Data

Create `Data/Configuration/BookConfiguration.cs`:

```csharp
public class BookConfiguration : IEntityTypeConfiguration<Book>
{
    public void Configure(EntityTypeBuilder<Book> builder)
    {
        builder.HasKey(x => x.Id);

        builder.HasData(
            new Book { Id = new Guid("0102F709-1DD7-40DE-AF3D-23598C6BBD1F"), Name = "Travel Mug", Supplier = "Code Maze", Price = 11 },
            new Book { Id = new Guid("AC7DE2DC-049C-4328-AB06-6CDE3EBE8AA7"), Name = "Classic Mug", Supplier = "Code Maze", Price = 22 }
        );
    }
}
```

Apply in `AppDbContext.OnModelCreating`:

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    base.OnModelCreating(modelBuilder);

    // Apply a single configuration:
    modelBuilder.ApplyConfiguration(new BookConfiguration());

    // OR apply ALL IEntityTypeConfiguration classes in the assembly automatically:
    modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
}
```

If a table has no primary key or needs a custom table name:

```csharp
modelBuilder.Entity<Book>(b =>
{
    b.HasNoKey();                 // optional
    b.ToTable("BookRented");      // override the default EF Core name
});
```

---

## 7 — Code-First Migrations

> Skip to [Database First](#9--database-first-scaffolding) if you are working against an existing database.

```powershell
# 1. Create migration script
Add-Migration "InitialCreate"

# First migration only — write to a custom directory:
Add-Migration "InitialCreate" -OutputDir "Data/Migrations"

# 2. Review the generated file, then apply:
Update-Database

# 3. Roll back before applying:
Remove-Migration

# 4. Force-remove after applying (destructive):
Remove-Migration -Force

# 5. Rollback ALL migrations and drop all tables:
Update-Database 0
```

---

## 8 — Auto-Migration Manager

Applies outstanding migrations automatically on startup — useful for container deployments.

```csharp
// Data/Context/MigrationManager.cs
public static class MigrationManager
{
    public static async Task<IHost> MigrateDatabase(this IHost host)
    {
        using var scope      = host.Services.CreateScope();
        using var appContext  = scope.ServiceProvider.GetRequiredService<AppDbContext>();

        try
        {
            await appContext.Database.MigrateAsync();
        }
        catch (Exception)
        {
            // Log the error before re-throwing
            throw;
        }

        return host;
    }
}
```

**`Program.cs`** (.NET 6+):

```csharp
await app.MigrateDatabase();
app.Run();
```

**.NET 5 and below** (`Program.Main`):

```csharp
CreateHostBuilder(args).Build().MigrateDatabase().Run();
```

---

## 9 — Database-First Scaffolding

```powershell
# Basic scaffold
Scaffold-DbContext "Server=.;Database=Db;Trusted_Connection=True;MultipleActiveResultSets=True" \
    Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models

# Using a named connection from appsettings.json (EF Core 5+ recommended)
# Requires -NoOnConfiguring to avoid hard-coding the connection string in code
Scaffold-DbContext -Connection "Name=ConnectionStrings:DbConnection" \
    Microsoft.EntityFrameworkCore.SqlServer \
    -OutputDir Models -ContextDir Data -Context AppDbContext \
    -NoOnConfiguring

# Scaffold only selected tables
Scaffold-DbContext -Connection "Name=ConnectionStrings:DbConnection" \
    Microsoft.EntityFrameworkCore.SqlServer \
    -OutputDir Models -ContextDir Data -Context AppDbContext \
    -Tables OrderMasterCM,OrderDetailsCM -NoOnConfiguring
```

---

## 10 — Using `AppDbContext` for CRUD (Dependency Injection)

Inject `AppDbContext` via the constructor in any controller, Razor Page, or repository:

```csharp
public class BookRepository
{
    private readonly AppDbContext _context;

    public BookRepository(AppDbContext context)
    {
        _context = context ?? throw new ArgumentNullException(nameof(context));
    }

    // CRUD methods go here
}
```

---

**← [Add Serilog](StepsToAddSerilog)** | **[Services & Repositories →](StepsToCreateAProject)**


<!-- # EntityFrameworkCore steps

#### Notes: All this instruction are using Package Manager Console on Visual Studio.

### Add Packages from [Nuget](https://www.nuget.org)
#### This will install the  latest packages
```powershell
Install-Package Microsoft.EntityFrameworkCore
Install-Package Microsoft.EntityFrameworkCore.SqlServer
Install-Package Microsoft.EntityFrameworkCore.Tools 
Install-Package Microsoft.EntityFrameworkCore.Design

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
    "DbConnection": "Server=localhost;Database=Db;Trusted_Connection=True;MultipleActiveResultSets=True;TrustServerCertificate=True" 
}
```
#### Using localDb
```json
"ConnectionStrings": { 
    "DbConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=Db;Integrated Security=True;Connect Timeout=30;Encrypt=False;TrustServerCertificate=True;ApplicationIntent=ReadWrite;MultiSubnetFailover=False"
}
```
#### Using SQLExpress
```json
"ConnectionStrings": { 
    "DbConnection": "Server=localhost\\SQLEXPRESS;Database=Db;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=True;"
}
```
#### Adding a Different path location instead the default one: add at the end AttachDBFilename=:
```json
"ConnectionStrings": { 
    "DbConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=Db;Trusted_Connection=True;MultipleActiveResultSets=True;AttachDBFilename=C:\\user\\SQL\\DB\\Data\\Db.mdf" 
}
```
#### With User and password (Optional if not using windows authentication and you are using docker)
```json
"ConnectionStrings": { 
    "DbConnection": "Server=localhost;Database=DBd;User Id=sa;password=;MultipleActiveResultSets=true"
}
```

### Creating EF Core Entities
1. Create a *Entity* Folder inside the main Project
2. Create a class, name it based on the tables you want to create, for example *Book.cs*
3. Add the Properties, meaning the columns on the database
```csharp
public class Book
{
    public Guid Id { get; set; }
    public string Name { get; set; } = null!;
    public string Supplier { get; set; } = null!;
    public double Price { get; set; }
}
```

### Creating a Data Folder, Context Folder and AppDbContext file
1. Create a *Data* Folder inside the main Project
2. Create a *Context* Folder inside 
3. And then a new class inside called *AppDbContext.cs*
4. Modify it to be a public partial class, this way we can create other partial classes and add the DbSet for better looking project
5. Add DbContext as Inheritance from EntityFrameworkCore
6. Add a constructor, if using C# 12, you can use Primary Constructor
7. Add the DbSets as a property, can be on any partial calss that has the same name as "AppDbContext"
```csharp
// Using regular constructor
// Using Book as an example
using Microsoft.EntityFrameworkCore;
public partial class AppDbContext : DbContext
{
    AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
    {
    }

    public DbSet<Book> Books { get; set; }
}
```

```csharp
// Using C#12 Primary Constructor
// Using Book as an example
using Microsoft.EntityFrameworkCore;
public partial class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
{
    public DbSet<Book> Books { get; set; }
}
```

### Register the AppDbContext
#### For .Net 6 and above

1. Do eveything on Program.cs or inside of an Extension static class
2. Add this line

```csharp
builder.Services.AddDbContext<AppDbContext>(option => option.UseSqlServer(
	builder.Configuration.GetConnectionString("DbConnection"), b =>
		b.MigrationsAssembly(typeof(AppDbContext).Assembly.FullName)
));
```
3. (Optional) Add it to the `ServiceExtension` folder, if has been already created
```csharp
```csharp
// This will be on ServiceCollectionContexts class
public static class ServiceCollectionContexts
{
	public static IServiceCollection RegisterContexts(this IServiceCollection services, IConfiguration configuration) =>
		services.ConfigureAppDbContext(configuration);

	public static IServiceCollection ConfigureAppDbContext(this IServiceCollection services, IConfiguration configuration) =>
		services.AddDbContext<AppDbContext>(option => option.UseSqlServer(
			configuration.GetConnectionString("DbConnection"), b => b.MigrationsAssembly(typeof(AppDbContext).Assembly.FullName)
	));
}
```
#### For .Net 5 and below until Net Core 3.1

1. Go to Startup.cs and Add inside the ConfigureServices(IServiceCollection services)
2. Add this line

```csharp
services.AddDbContext(option => option.UseSqlServer(
    Configuration.GetConnectionString("DbConnection"), b => 
        b.MigrationsAssembly(typeof(AppDbContext).Assembly.FullName)));

//Check this inside the AddDbContext
options.EnableDetailedErrors();
options.LogTo(message => Debug.WriteLine(message));
options.LogTo(Console.WriteLine);
```
3. (Optional) Add it to the `ServiceExtension` folder, if has been already created
```csharp
// This will be on ServiceCollectionContexts class
public static class ServiceCollectionContexts
{
	public static IServiceCollection RegisterContexts(this IServiceCollection services, IConfiguration configuration) =>
		services.ConfigureAppDbContext(configuration);

	public static IServiceCollection ConfigureAppDbContext(this IServiceCollection services, IConfiguration configuration) =>
		services.AddDbContext<AppDbContext>(option => option.UseSqlServer(
			configuration.GetConnectionString("DbConnection"), b => b.MigrationsAssembly(typeof(AppDbContext).Assembly.FullName)
	));
}
```
4. Then add a method to add Applications that return only `IServiceCollection` , will convert it as an arrow method later
```csharp
//AddApplicationServices
public static IServiceCollection AddApplicationServices(this IServiceCollection services, IConfiguration configuration,
    IWebHostEnvironment environment)
{
    // This services will be created on a ServiceCollectionGeneral class
    services.RegisterContexts(configuration);

    return services;
}
```
5. Then add the `AddApplicationServices` and `AddNotReturningServicesCollection` to the `Program.cs` 
```csharp
// Use the static method to add services
builder.Services.AddApplicationServices(builder.Configuration, builder.Environment);
builder.Services.AddNotReturningServicesCollection(builder.Configuration);
```

### If we want to use Code First Option, follow the following Instructions, if not, go to the instructions to do Database First

### (Optional) Creating Configuration
#### This helps to configure tables and seed data to the database before and after migration
1. Create a Folder inside the Data Folder and name it Configuration
2. Create a class inside and name it (ModelName)Configuration, for example `BookConfiguration`
3. Inherit the IEntityTypeConfiguration, for Example `: IEntityTypeConfiguration<Book>`
4. Implement the interface
5. Inside the *Configure* method implement the Seed the data, use your own data, also can create a static method and add it to the *HasData()* 
```csharp
public class BookConfiguration : IEntityTypeConfiguration<Book>
{
	public void Configure(EntityTypeBuilder<Book> builder)
	{
		builder.HasKey(x => x.Id);	// This add the Id as Primary Key on the Database
		builder.HasData(
			new Book
			{
				Id = new Guid("0102F709-1DD7-40DE-AF3D-23598C6BBD1F"),
				Name = "Travel Mug",
				Supplier = "Code Maze",
				Price = 11
			},
			new Book
			{
				Id = new Guid("AC7DE2DC-049C-4328-AB06-6CDE3EBE8AA7"),
				Name = "Classic Mug",
				Supplier = "Code Maze",
				Price = 22
			}
		);
		builder.HasData(SeedDataBook());
	}

	public IEnumerable<Book> SeedDataBook()
	{
		return new List<Book>
		{
			new Book
			{
				Id = Guid.NewGuid(),
				Name = "Travel Mug",
				Supplier = "Code Maze",
				Price = 11
			},
			new Book
			{
				Id = Guid.NewGuid(),
				Name = "Classic Mug",
				Supplier = "Code Maze",
				Price = 22
			}
		};
	}
}
```
6. Then on the AppDbContext class type override OnModelCreating and choose the option, it will create a method
7. Then add inside it: `modelBuilder.ApplyConfiguration(new (ModelObject)Configuration());`
8. Or copy this:
```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder) 
{    
	base.OnModelCreating(modelBuilder);
    modelBuilder.ApplyConfiguration(new BookConfiguration()); 
    
    //! This will add all those Configurations automatically, 
    //! as long as the: IEntityTypeConfiguration is in the Configuration file
    // Don't add at the same time, one or another
    modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly); 
}
```
8. If the table has not Primary Key and/or want to add properties to the table add inside the OnModelCreating method:
```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder) 
{ 
    modelBuilder.Entity<Book>(b =>
		{
			b.HasNoKey();

			//Optional
			b.ToTable("BookRented");	// This will add the name of the table instead of the default one from EF Core
		});
}
```


### Start doing the Migration to the database
1. Open Package Manager Console
2. Type `Add-Migration "NameOfMigration"` To create the file with the scripts
   1. (Optional) If want specific Directory, type this after the *Name Of the Migration* `-OutputDir "Data/Migrations"` , only the first time
3. Check that everything on that file is as intended
4. If need to change or remove the migration before to add it to the database type `Remove-Migration`
5. Type `Update-Database` to create table and seed the data if is the first time
6. To add any other changes to the database, follow the steps from 1 to 5 above.
7. If for any reason need to remove the migration after was sent to the database type this `Remove-Migration -Force` OR `Update-Database 0` , the 0 is an special case to go back to the first migration and rollback everything including deleting tables already created, will not delete the migration files
8. (Optional) If want to create everything again just type `Update-Database` , it will go to every migration and will add it to the Database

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

Scaffold-DbContext -Connection Name=ConnectionStrings:<DbConnection> Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models -ContextDir Data -Context AppDbContext -Tables OrderMasterCM ,OrderDetailsCM -NoOnConfiguring
```

### Creating migration Manager to Migrate the data automatically when the Project starts
1. First, make sure that you have the migrations files, very important, if not, would not add any table to the database
2. Create a static MigrationManager Class, can be on another folder inside the Context Folder
3. Only if Net 8 doesn't install it for you. Open Package Manager Console and Install these packages. 
```powershell
Install-Package Microsoft.Extensions.Hosting.Abstractions
Install-Package Microsoft.EntityFrameworkCore.Relational

```
3. Add this code
```csharp
// Uncomment below and install Package if they are not installed, Net 8 will install it for you
//using Microsoft.Extensions.Hosting.Abstractions;    //To use IHost
//using Microsoft.EntityFrameworkCore.Relational;     //to be able to user Migrate() 

public static async Task<IHost> MigrateDatabase(this IHost host)
{
    using var scope = host.Services.CreateScope();
    using var appContext = scope.ServiceProvider.GetRequiredService<AppDbContext>() as DbContext;

    try
    {
        await appContext.Database.MigrateAsync();
    }
    catch (Exception)
    {
        //Log errors or do anything you think it's needed
        throw;
    }

    return host;
}
```
4. Then go to `Program.cs` and before the `app.Run()` add this `await app.MigrateDatabase();`
5. On .Net5 and older, add the `MigrateDatabase()` before the `.Run()` on the `Main(string[] args)`: `CreateHostBuilder(args).Build().MigrateDatabase().Run();`

### Using the DbContext to do CRUD operations.
#### Note: This instructions is to be able to use Dependency Injection (DI), it can be use on a API Controller, or an MVC Razor Page or a Repository Class.

1. On any .cs file create a readonly file and add it to the constructor like this:
```csharp
public class TestFile 
{
    private readonly AppDbContext _context;

    public TestFile(AppDbContext context)
    {
        _context = context ?? throw new ArgumentNullException(nameof(context));
    }
}
``` -->