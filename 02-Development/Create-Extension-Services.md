# 🧩 Extension Services Setup

Centralise all service registrations into typed extension classes rather than cluttering `Program.cs`.

---

## Folder Structure

```
Extensions/
└── ServicesExtension/
    ├── ServiceCollectionExtensions.cs     ← main entry point
    ├── ServiceCollectionContexts.cs       ← EF Core DbContext
    ├── ServiceCollectionRepositories.cs   ← repositories
    ├── ServiceCollectionServices.cs       ← business services
    └── ServiceCollectionValidators.cs     ← FluentValidation
```

---

## Step 1 — Create the Entry Point

**`ServiceCollectionExtensions.cs`** — the single call made from `Program.cs`:

```csharp
public static class ServiceCollectionExtensions
{
    /// <summary>
    /// Registers all services that return IServiceCollection (chainable).
    /// </summary>
    public static IServiceCollection AddApplicationServices(
        this IServiceCollection services,
        IConfiguration configuration,
        IWebHostEnvironment environment)
    {
        services
            .RegisterContexts(configuration)
            .RegisterRepositories()
            .RegisterServices()
            .RegisterValidators();

        return services;
    }

    /// <summary>
    /// Registers services that do NOT return IServiceCollection (e.g. Identity, Auth, Health Checks).
    /// </summary>
    public static void AddNotReturningServicesCollection(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        services.ConfigureHealthCheck(configuration);
        services.ConfigureIdentity(configuration);
        services.ConfigureAuthentication(configuration);
        services.ConfigureHttpClient(configuration);
    }
}
```

---

## Step 2 — Split into Typed Files

**`ServiceCollectionContexts.cs`**

```csharp
public static class ServiceCollectionContexts
{
    public static IServiceCollection RegisterContexts(
        this IServiceCollection services,
        IConfiguration configuration) =>
        services.ConfigureAppDbContext(configuration);

    private static IServiceCollection ConfigureAppDbContext(
        this IServiceCollection services,
        IConfiguration configuration) =>
        services.AddDbContext<AppDbContext>(options =>
            options.UseSqlServer(
                configuration.GetConnectionString("DbConnection"),
                b => b.MigrationsAssembly(typeof(AppDbContext).Assembly.FullName)));
}
```

**`ServiceCollectionRepositories.cs`**

```csharp
public static class ServiceCollectionRepositories
{
    public static IServiceCollection RegisterRepositories(
        this IServiceCollection services) =>
        services.AddScoped<IBookRepository, BookRepository>();
}
```

**`ServiceCollectionServices.cs`**

```csharp
public static class ServiceCollectionServices
{
    public static IServiceCollection RegisterServices(
        this IServiceCollection services) =>
        services.AddScoped<IBookService, BookService>();
}
```

**`ServiceCollectionValidators.cs`**

```csharp
public static class ServiceCollectionValidators
{
    public static IServiceCollection RegisterValidators(
        this IServiceCollection services) =>
        // Uncomment when FluentValidation is installed:
        // services.AddValidatorsFromAssemblyContaining<BookRequestValidator>();
        services;
}
```

---

## Step 3 — Wire Up in `Program.cs`

```csharp
builder.Services.AddApplicationServices(builder.Configuration, builder.Environment);
builder.Services.AddNotReturningServicesCollection(builder.Configuration);
```

> **Tip:** As the project grows, add more typed files (e.g. `ServiceCollectionMiddleware.cs`, `ServiceCollectionCaching.cs`) and chain them inside `AddApplicationServices`.

---

**← [Home](Home)** | **[Add Serilog →](StepsToAddSerilog)**


<!-- ## Steps to Create Extension Services and move current one to there
### Note: this are examples of what should go to each one, updated and current services are on each document
1. Add an Extensions Folder to the root project
   2. Then add a ServicesExtension Folder inside of it.
   3. Then add a static class `ServiceCollectionExtensions.cs`
   4. Then add a method to add Applications that return only `IServiceCollection` , will convert it as an arrow method later
   ```csharp
   //AddApplicationServices
   public static IServiceCollection AddApplicationServices(this IServiceCollection services, IConfiguration configuration,
		IWebHostEnvironment environment)
    {
        // This services will be created on a ServiceCollectionGeneral class
       services.RegisterContexts(configuration)
				.RegisterRepositories()
				.RegisterServices()
				.RegisterValidators()
				;

        return services;
    }
   ```
   5. Then split the request on different files based on Contexts, Services, Repositories, Validators, Middleware, etc.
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

    // This will be on ServiceCollectionValidators class
    public static class ServiceCollectionValidators
    {
        //public static IServiceCollection RegisterValidators(this IServiceCollection services) =>
        //	services.AddValidatorsFromAssemblyContaining<ProductDtoValidator>();
    }
   ```
   6. Then add a `void` method to add Applications that returns different types
   ```csharp
   public static void AddNotReturningServicesCollection(this IServiceCollection services, IConfiguration configuration)
   {
        // This services will be created on a ServiceCollectionWithReturns class
        services.ConfigureHealthCheck(configuration);
		services.ConfigureIdentity(configuration);
		services.ConfigureAuthentication(configuration);
		services.ConfigureHttpClient(configuration); 
   }
   ```
   7. Then add the `AddApplicationServices` and `AddNotReturningServicesCollection` to the `Program.cs` 
   ```csharp
    // Use the static method to add services
    builder.Services.AddApplicationServices(builder.Configuration, builder.Environment);
    builder.Services.AddNotReturningServicesCollection(builder.Configuration);
   ```
   8. Move already services from Program.cs to those services -->