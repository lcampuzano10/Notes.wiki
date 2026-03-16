## Steps to Create Extension Services and move current one to there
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
   8. Move already services from Program.cs to those services