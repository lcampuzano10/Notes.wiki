1. Add Packages from https://www.nuget.org/
	//(OPTIONAL) Additionals in case it need it
	- Newtonsoft.Json
	- Microsoft.EntityFrameworkCore.InMemory: PM: Install-Package Microsoft.EntityFrameworkCore.InMemory
	- Microsoft.Extensions.DependencyInjection: PM: Install-Package Microsoft.Extensions.DependencyInjection
	- AutoMapper: Install-Package AutoMapper.Extensions.Microsoft.DependencyInjection
	- If using JSON Patch, you need this package: PM: Install-Package Microsoft.AspNetCore.JsonPatch AND
		Install-Package Microsoft.AspNetCore.Mvc.NewtonsoftJson
		
	/////////////////////////////////////////////////////////////////
  
 Link to Update all Packages: https://docs.microsoft.com/en-us/nuget/consume-packages/reinstalling-and-updating-packages
	Code: Update-Package
	/*Latest*/
	Install-Package Microsoft.EntityFrameworkCore 
	Install-Package Microsoft.EntityFrameworkCore.SqlServer 
	Install-Package Microsoft.EntityFrameworkCore.Tools
	Install-Package Microsoft.EntityFrameworkCore.Design

	
	/*Net5*/
	Install-Package Microsoft.EntityFrameworkCore -version 5.0.12
	Install-Package Microsoft.EntityFrameworkCore.SqlServer -version 5.0.12
	Install-Package Microsoft.EntityFrameworkCore.Tools -version 5.0.12
	Install-Package Microsoft.EntityFrameworkCore.Design -version 5.0.12

	/*Net3.1*/
	Install-Package Microsoft.EntityFrameworkCore -version 3.1.11
	Install-Package Microsoft.EntityFrameworkCore.SqlServer -version 3.1.11
	Install-Package Microsoft.EntityFrameworkCore.Tools -version 3.1.11
	Install-Package Microsoft.EntityFrameworkCore.Design -version 3.1.11

	/*For Identity Tables */
	Install-Package Microsoft.AspNetCore.Identity.EntityFrameworkCore
	Install-Package Microsoft.AspNetCore.Identity

	/*For JWT Bearer*/
	Install-Package Microsoft.AspNetCore.Authentication.JwtBearer

	////////////////////////////////////////////////////////////////

2. Setup connection string by:
	- Create the Connection string to the Database:
		"ConnectionStrings": {
			"DbConnection": "Server=localhost;Database=Db;Trusted_Connection=True;MultipleActiveResultSets=True"
		},
		// Using localDb option
		"ConnectionStrings": {
    			"DbConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=Db;Integrated Security=True;Connect Timeout=30;Encrypt=False;TrustServerCertificate=False;ApplicationIntent=ReadWrite;MultiSubnetFailover=False"    
		},

	- Adding a Different path location instead the default one: add at the end AttachDBFilename=<NewLocationPath>: 	
	"ConnectionStrings": {
        "DbConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=Db;Trusted_Connection=True;MultipleActiveResultSets=True;AttachDBFilename=C:\\user\\SQL\\DB\\Data\\Db.mdf"
    },

	- With User and password (Optional if not using windows authentication and you are using docker)
	"ConnectionStrings": {
    		"DbConnection": "Server=localhost;Database=DBd;User Id=sa;password=<YourStringPassword>;MultipleActiveResultSets=true"
  	},
	
3. Creating a new class inside a Context Folder called 
	ApplicationDbContext
	* Modify it to be a public partial class , this way I can create other partial classes and add the Dbset for better looking project
		public partial class ApplicationDbContext
	* Add an Inheritance 
		" :DbContext" - using Microsoft.EntityFrameworkCore;
	* Add a Constructor: 
		public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options) { }
	* Add a Property: can be in another class named <Anyname>.cs on the explorer but add the public partial class ApplicationDbContext , then add the DbSets
		public DbSet<Book> Book { get; set; }
	
	* Net 6 and above:
	- Go to Programs.cs and add on the services part this:
		* This line (latest): 
		- builder.Services.AddDbContext<ApplicationDbContext>(option => option.UseSqlServer(
		builder.Configuration.GetConnectionString("DbConnection"),
					b => b.MigrationsAssembly(typeof(ApplicationDbContext).Assembly.FullName)));
	- Go to Startup.cs and Add inside ConfigureServices(IServiceCollection services):		
		* This line (Net5 or below): 
		- services.AddDbContext<ApplicationDbContext>(option => option.UseSqlServer(Configuration.GetConnectionString("DbConnection"),
                    b => b.MigrationsAssembly(typeof(ApplicationDbContext).Assembly.FullName)));

	3.1 -(OPTIONAL) Creating Configuration to create Table Configurations and Seed Data to the Database before or After Migration
		- Create a Folder Name it Configuration
		- Create a Class, name it <the class you want to seed>Configuration, for example BookConfiguration
		- Inherit the IEntityTypeConfiguration<Class your want to seed>, for example : IEntityTypeConfiguration<Book>
		- Implement the class
		- type builder.HasData();
		- inside the HasData add the Data:
			builder.HasData
				(
					//This is an example, use your own data
					//Books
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
	- * If the table has not Primary Key and/or whant to add properties to the table add an override OnModelCreating method:		
		protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            builder.Entity<Book>(eb =>
                {
                    eb.HasNoKey();
                    //eb.ToTable("vwESD_Current_Worker_Records_Superv_Checked");
                });            
        }
	- then on the ApplicationDbContext type override OnModelCreating and choose the option, it will create a method 	
	- then add inside it:
		modelBuilder.ApplyConfiguration(new BookConfiguration());
		
	- Or copy this:
		protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            modelBuilder.ApplyConfiguration(new BookConfiguration());
		//! This will add all those Configurations automatically,
		//! as long as the: IEntityTypeConfiguration<T>
		//modelBuilder.ApplyConfigurationsFromAssembly(typeof(ApplicationDbContext)
		//	.Assembly);
        }
	
	3.2 -(OPTIONAL) Using Scaffold-DbContext -- Database First, will create the
			//To create a Connection to the .NetCore EntityFrameworkCore from my local database		
			- Scaffold-DBContext "Server=<SeverName>;Database=Db;Trusted_Connection=True;MultipleActiveResultSets=True" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models
			
			//To chose only a certain tables to add
			//https://docs.microsoft.com/en-us/ef/core/cli/powershell
			- Scaffold-DbContext "Server=localhost;Initial Catalog=Db;Trusted_Connection=True;MultipleActiveResultSets=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models -ContextDir Data -Context ApplicationDbContext -Tables OrderMasterCM ,OrderDetailsCM -NoOnConfiguring
			*** EFCore 5.0 add this at the end -NoOnConfiguring
			//https://github.com/dotnet/efcore/issues/10432#issuecomment-701445391
			
			//To avoid the server connection on the code, you can add the connection name instead, and the DbContext name
			//https://docs.microsoft.com/en-us/ef/core/managing-schemas/scaffolding?tabs=dotnet-core-cli
			 - Scaffold-DbContext -Connection Name=ConnectionStrings:<DbConnection> Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models -ContextDir Data -Context ApplicationDbContext -Tables OrderMasterCM ,OrderDetailsCM -NoOnConfiguring
	
	3.3 -(OPTIONAL) Creating migration Manager to Migrate automatically when the Project starts
	- Create a static MigrationManager Class, can be on another folder inside the Context Folder
	- Add this code :
		//To use IHost, Install Package Microsoft.Extensions.Hosting.Abstractions
		public static IHost MigrateDatabase(this IHost host) 
		{
			using (var scope = host.Services.CreateScope())
			{
				using (var appContext = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>())
				{
					try
					{
						//Add Microsoft.EntityFrameworkCore.Relational to be able to user Migrate()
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
	- Then go to Program.cs and before the app.Run() add this
		app.MigrateDatabase();
	- On .Net5 and older, add the MigrateDatabase() before the .Run() on the Main(string[] args):
		CreateHostBuilder(args).Build().MigrateDatabase().Run();

4. Make the Connection to the Database -- Using Code first:
	-Open Package Manager Console
	1. Type add-Migration "Name" - To Create the script (migration) to add to the database
	1.1 (Optional) If want specific output Directory type this after the Name of the Migration -OutputDir "DirectoryPath"
	2. update-database - Create the database on the sql server and push

4.1 Remove Migration before applied to database
	- Remove-Migration
4.2 Remove Migration After being applied to the Database - ( Revert it )
	- Remove-Migration -Force	OR
	- Update-Database 0 (0 - Special case to go back to the first migration and rollback everything)

5. Create a new Folder for new pages

6. Create a new Razor pages name "Index"

7. Create a depency injection of "ApplicationDbContext" :
	- create a Property (prop): private readonly ApplicationDbContext _context;
	- create a Constructor (ctor): 
		public IndexModel(ApplicationDbContext context)
        {
            _context = context;
        }
	- Add a list IEnumerable<Books> called Books - Assigne all the books from the database
		public IEnumerable<Book> Books { get; set; }
===================================================================================
Creating a DTO (Data Transfer Objects)
1. Find Package to use as a mapping: 
	- AutoMapper.Extensions.Microsoft.DependencyInjection: PM: Install-Package AutoMapper.Extensions.Microsoft.DependencyInjection
2. Make AutoMapper available to the whole project via DI
	- Go to Startup.cs and Add inside ConfigureServices(IServiceCollection services):
		* services.AddAutoMapper(AppDomain.CurrentDomain.GetAssemblies());
3. Create a new folder "DTOs" and Add a class inside "CommandReadDto"
4. Copy all property from an already created Models class, for example "Employee.cs", delete the data anotations from the new class, can leave it if you want to know what it is required
5. Delete the properties that you are not want to show
6. Create a Folder "Profiles" --- Create inside profiles files for each profile that you want to create
7. Create a class profile, use the controller name, and inherite from the AutoMapper base class "Profile"
8. Create a constructor (ctor)
9. Create a Map: 
	- CreateMap<FromOrigin, ToDestination>(); E.g.: CreateMap<Command, CommandReadDto>();
10. Use DI to add to the controller the IMapper Interface and also in the cunstructor
11. Change the ActionResult to receive the AutoMapper Object: E.g.: public ActionResult<CommandReadDto> GetCommandById(int id){}
12. On the return use DI to return the Mapper Object: E.g.: return Ok(_mapper.Map<CommandReadDto>(commandItem));
13. Same procedure if want to return the list, only change to IEnumerable instead the class: E.g.: 
	- public ActionResult<IEnumerable<CommandReadDto>> GetAllCommands()
        {
            var commandItems = _repository.GetAllCommands();
            return Ok(_mapper.Map<IEnumerable<CommandReadDto>>(commandItems));
        }
======================================================================================
Adding Mapster to a Project (I think this is better than AutoMapper on Simple Dtos
1. Add this Package
	- Mapster
2. On the File that you are going to use it add
	- using Mapster;
3.1. If the Class has not been initialised do the 
Person person;
person = personForCreationDto.Person.Adapt<Person>();

3.1. If the Class has been initialised do the 
PersonInfo personInfo = new();
personInfo = personForCreationDto.PersonInfo.Adapt(personInfo);

//? TO Add to a new Object
/*
* MAPSTER
* Mapping to a new object
Mapster creates the destination object and maps values to it.

var destObject = sourceObject.Adapt<Destination>();

Example:

Person? person;
person = personForCreationDto.Adapt<Person>();
*/
//? To Find how Mapster does SubModels
//! Mapster Sub Model Creation
personTestUpdate = PersonInfoTestDto.Adapt<PersonTest>();

//? To Update existing using Mapster Here.
/*
 * MAPSTER
 * Mapping to an existing object
	You create the object, Mapster maps to the object.

	sourceObject.Adapt(destObject);

	public void Async UpdatePersonAsync(PersonForUpdateDto personForUpdateDto)
	{
		personForUpdateDto.Adapt(person);
	}

 */
//? To Find how Mapster does SubModels
//! Mapster Sub Model Update
//var personResult = PersonInfoTestDto.Adapt(personTestUpdate);

=========================================================================================
Adding the NameSpace declarations as FileScoped for each solution so we don't see the brackets after the namespace
1. Right Click on the solution and select Add > New EditorConfig
2. It will create a new .editorConfig broken
3. Close it and open it again
4. Go to Code Style Tab
5. Find the Code-Block Preferences
6. Find Namespace declarations:
	- change value to FileScoped (DropDown)
	- change Severity to Suggestion
7. Save it. It will create the new format on every class file.
=========================================================================================
Show Current File in Solution Explorer
1. Go to Tools > Options > Projects and Solutions > General
2. Enable "Track Active Item in Solution Explorer"
3. Click Ok

Note: Got Stuck use this link: https://www.shanebart.com/vs-show-current-file-solution-explorer/
=========================================================================================
Show ScrollBar for each C# Class
1. Go to Tools > Options > Text Editor > C# > ScrollBars
2. Enable "Show vertical scroll bar"
3. On Behavior section select "Use map mode for vertical scroll bar"
4. Enable "Show Preview Tooltip"
5. Select Narrow on "Source Overview"
6. Click Ok

Note: Got Stuck use this link: https://docs.microsoft.com/en-us/visualstudio/ide/how-to-track-your-code-by-customizing-the-scrollbar?view=vs-2022
=========================================================================================
Adding the _fieldName to the Naming styles on Visual Studio 2022, and 2019
1. Go to Tools > Options > Text Editor > C# > Code Style > Naming
2. Click on Manage naming styles button
3. Click on add (plus symbol) button
4. Fill up this fields:
	- Naming Style Title: _fieldName
	- RequiredPrefix: _ (underscore)
	- Capitalization: camel Case Name (from the dropdown)
5. Click on Add (plus symbol) button
6. Fill up this fields:
	- Specification: Private or Internal Field (From the dropdown)
	- Required Style: _fieldName (the one you create from the dropdown)
	- Severity: Suggestion
=========================================================================================
AutoSave files when app loses focus on Visual Studio 2022
1. Go to Tools > Options > Environment > Documents
2. Check the checkbox for Automatically save files when Visual Studio in the background
=========================================================================================
Accessing to a project from another project via Browser, need to add to the project (the one it's going to be access a Crod (to allow foreign connection) function)
1. On Startup.cs, inside of the class Startup and before constructor startup add this:
	- readonly string MyCors = "MyCors";
2. Inside of ConfigureServices(IServiceCollection services){} Add:
//Microsoft Link: https://docs.microsoft.com/en-us/aspnet/core/security/cors?view=aspnetcore-5.0 
	- services.AddCors(options =>
            {
                options.AddPolicy(name: MyCors,
                                   builder =>
                                   {
                                       builder.WithOrigins("*");
									   //For Post Requirement: https://code-maze.com/enabling-cors-in-asp-net-core/
                                       builder.AllowAnyOrigin()
                                        .AllowAnyHeader()
                                        .AllowAnyMethod();
                                   });
            });
3. Inside of Configure(IApplicationBuilder app, IWebHostEnvironment env) {} 
	* Add before app.UseAuthorization();
	- app.UseCors(MyCors );
	
4. Add this to IIS on the web.config inside the <system.webServer>
 <httpProtocol>
	<customHeaders>
	<add name="Access-Control-Allow-Origin" value="*" />
	</customHeaders>
</httpProtocol>
	

Authentication with Bearer Authentication
1. Create the API and test it
2. Create an Azure Active Directory => App Registration
3. Add a name and choose for now, my Microsoft Account.
