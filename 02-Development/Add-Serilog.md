# 📋 Serilog — Structured Logging Setup

Covers setup for **ASP.NET Core Web API** and **Blazor WebAssembly**.

---

## Web API Setup

### 1 — Install NuGet Packages

```powershell
Install-Package Serilog.AspNetCore
Install-Package Serilog.Sinks.Console
Install-Package Serilog.Sinks.File
Install-Package Serilog.Sinks.MSSqlServer
```

---

### 2 — (Optional) Enable Serilog Self-Diagnostics

Add this at the top of `Program.cs`, after the `using` directives, to diagnose configuration issues:

```csharp
Serilog.Debugging.SelfLog.Enable(Console.Error);
Serilog.Debugging.SelfLog.Enable(msg => Debug.WriteLine(msg));
```

---

### 3 — Wrap `Program.cs` with Try/Catch/Finally

Using the **two-stage initialisation** pattern — this ensures startup errors are captured:

```csharp
try
{
    var builder = WebApplication.CreateBuilder(args);

    // Two-stage initialisation: reads config after the host is built
    builder.Host.UseSerilog((hostContext, services, loggerConfig) =>
    {
        loggerConfig
            .ReadFrom.Configuration(hostContext.Configuration)
            .ReadFrom.Services(services);

        // ── Uncomment to configure in code instead of appsettings.json ──
        // .WriteTo.Console()
        // .WriteTo.Console(new RenderedCompactJsonFormatter())
        // .WriteTo.File(
        //     $"{hostContext.Configuration.GetSection("LogFileSave").Value}\\log-.txt",
        //     rollingInterval: RollingInterval.Day,
        //     outputTemplate: "[{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} {CorrelationId} {Level:u3}] {Username} {Message:lj}{NewLine}{Exception}")
    });

    builder.Services.AddControllers();
    builder.Services.AddEndpointsApiExplorer();
    builder.Services.AddSwaggerGen();

    var app = builder.Build();

    // Enriches HTTP request logs with duration, status code, etc.
    app.UseSerilogRequestLogging();

    if (app.Environment.IsDevelopment())
    {
        app.UseSwagger();
        app.UseSwaggerUI();
    }

    app.UseHttpsRedirection();
    app.UseAuthorization();
    app.MapControllers();

    app.Run();
}
catch (Exception ex)
{
    Log.Fatal(ex, "Application terminated unexpectedly");
}
finally
{
    Log.CloseAndFlush();
}
```

---

### 4 — `appsettings.json` Configuration

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    },
    "EventLog": {
      "LogLevel": {
        "Default": "Information",
        "Microsoft.Hosting.Lifetime": "Information"
      }
    }
  },
  "LogFileSave": "C:/temp/Log",
  "Serilog": {
    "Using": [
      "Serilog.Sinks.Console",
      "Serilog.Sinks.File",
      "Serilog.Sinks.MSSqlServer"
    ],
    "MinimumLevel": {
      "Default": "Information"
    },
    "Properties": {
      "Application": "MyWebApi"
    },
    "WriteTo": [
      { "Name": "Console" },
      {
        "Name": "File",
        "Args": {
          "path": "C:/temp/Log/log-.txt",
          "outputTemplate": "[{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz}] [{CorrelationId}] [{Level:u3}] {Username} {Message:lj}{NewLine}{Exception}",
          "rollingInterval": "Day",
          "rollOnFileSizeLimit": true,
          "fileSizeLimitBytes": 4194304,
          "retainedFileCountLimit": 10
        }
      },
      {
        "Name": "MSSqlServer",
        "Args": {
          "connectionString": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=SerilogLogDb;Trusted_Connection=True;MultipleActiveResultSets=True",
          "sinkOptionsSection": {
            "tableName": "Logs",
            "schemaName": "EventLogging",
            "autoCreateSqlTable": true,
            "autoCreateSqlDatabase": true,
            "batchPostingLimit": 1000,
            "period": "0.00:00:30"
          },
          "restrictedToMinimumLevel": "Warning"
        }
      }
    ],
    "Enrich": [ "FromLogContext" ]
  },
  "ConnectionStrings": {
    "DbConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=SerilogLogDb;Trusted_Connection=True;MultipleActiveResultSets=True"
  },
  "AllowedHosts": "*"
}
```

---

### 5 — Extension Service Configuration (Advanced)

For production scenarios with custom SQL columns and environment-aware connection strings:

```csharp
public static class SerilogServiceExtension
{
    private const string DefaultDbConnection = "DbConnection";
    private const string DbPassword         = "DbPassword";
    private const string DbUserId           = "StockDataUser";

    public static ConfigureHostBuilder AddSerilog(
        this ConfigureHostBuilder host,
        IWebHostEnvironment environment)
    {
        host.UseSerilog((hostContext, services, loggerConfig) =>
        {
            var connString = BuildConnectionString(
                hostContext.Configuration, DefaultDbConnection,
                DbPassword, DbUserId, environment);

            loggerConfig
                .ReadFrom.Configuration(hostContext.Configuration)
                .ReadFrom.Services(services)
                .WriteTo.MSSqlServer(
                    connectionString: connString,
                    sinkOptions: CreateSinkOptions(),
                    columnOptions: CreateColumnOptions(),
                    restrictedToMinimumLevel: LogEventLevel.Warning);
        });

        return host;
    }

    private static MSSqlServerSinkOptions CreateSinkOptions() =>
        new()
        {
            TableName        = "ApplicationLogs",
            AutoCreateSqlTable = true,
            SchemaName       = "log",
            BatchPostingLimit = 1000,
            BatchPeriod      = TimeSpan.FromSeconds(30),
        };

    private static ColumnOptions CreateColumnOptions()
    {
        var opts = new ColumnOptions();
        opts.Store.Remove(StandardColumn.Properties);
        opts.Store.Add(StandardColumn.LogEvent);
        opts.AdditionalColumns = new Collection<SqlColumn>
        {
            new() {
                ColumnName   = "EnvironmentUserName",
                PropertyName = "UserName",
                DataType     = SqlDbType.NVarChar,
                DataLength   = 64,
            }
        };
        return opts;
    }

    private static string BuildConnectionString(
        IConfiguration configuration,
        string connStringKey,
        string passwordKey,
        string userId,
        IHostEnvironment environment,
        string appName = "MyWebApi")
    {
        var builder = new SqlConnectionStringBuilder(
            configuration.GetConnectionString(connStringKey))
        {
            Password        = configuration[passwordKey],
            ApplicationName = appName,
            UserID          = userId,
        };

        if (environment.IsDevelopment())
        {
            builder.TrustServerCertificate    = true;
            builder.MultipleActiveResultSets  = true;
        }
        else if (environment.IsProduction())
        {
            builder.TrustServerCertificate    = false;
            builder.MultipleActiveResultSets  = true;
            builder.ConnectTimeout            = 100;
            builder.PersistSecurityInfo       = false;
            builder.Encrypt                   = true;
        }

        return builder.ConnectionString;
    }
}
```

---

### 6 — Custom Log Enrichers (Optional)

Add context properties such as `UserId` and a correlation ID to every log entry:

```csharp
builder.Host.UseSerilog((context, serviceProvider, logger) =>
{
    logger
        .ReadFrom.Configuration(context.Configuration)
        .Enrich.WithProperty("ServerName", Environment.MachineName)
        .Enrich.With(serviceProvider.GetRequiredService<UserIdEnricher>())
        .Enrich.With(new ApplicationLogIdEnricher())
        .Enrich.FromLogContext();
});

// ── Enrichers ────────────────────────────────────────────────────

public class UserIdEnricher(IHttpContextAccessor httpContextAccessor) : ILogEventEnricher
{
    public void Enrich(LogEvent logEvent, ILogEventPropertyFactory factory)
    {
        if (!(httpContextAccessor.HttpContext?.User.Identity?.IsAuthenticated ?? false))
            return;

        var userId   = httpContextAccessor.HttpContext.User.GetUserId();
        var property = factory.CreateProperty("UserId", userId);
        logEvent.AddPropertyIfAbsent(property);
    }
}

// Requires: Install-Package RT.Comb
public class ApplicationLogIdEnricher : ILogEventEnricher
{
    public void Enrich(LogEvent logEvent, ILogEventPropertyFactory factory)
    {
        var property = factory.CreateProperty("ApplicationLogId", Provider.Sql.Create());
        logEvent.AddPropertyIfAbsent(property);
    }
}
```

---

### 7 — Simplest Approach (Quick Start / Reference)

```csharp
//── Basic bootstrapper logger ─────────────────────────────────────
var configuration = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("appsettings.json")
    .AddJsonFile($"appsettings.{Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT") ?? "Production"}.json", true)
    .Build();

Log.Logger = new LoggerConfiguration()
    .ReadFrom.Configuration(configuration)
    // OR configure directly:
    // .WriteTo.Console()
    // .WriteTo.File("C:\\temp\\Log\\log-.txt", rollingInterval: RollingInterval.Day)
    .CreateBootstrapLogger();
```

---

## Blazor WebAssembly Setup

### 1 — Install NuGet Packages

```powershell
Install-Package Serilog.Extensions.Logging
Install-Package Serilog.Sinks.BrowserConsole
Install-Package Serilog.Sinks.BrowserHttp -Version 1.0.0-dev-00032
```

### 2 — Configure in `Program.cs`

```csharp
try
{
    var builder = WebAssemblyHostBuilder.CreateDefault(args);
    builder.RootComponents.Add<App>("#app");
    builder.RootComponents.Add<HeadOutlet>("head::after");

    var levelSwitch = new LoggingLevelSwitch();

    Log.Logger = new LoggerConfiguration()
        .MinimumLevel.ControlledBy(levelSwitch)
        .Enrich.WithProperty("InstanceId", Guid.NewGuid().ToString("n"))
        .WriteTo.BrowserConsole()
        // Use BrowserHttp when hosting as WASM Hosted Core:
        .WriteTo.BrowserHttp(controlLevelSwitch: levelSwitch)
        // .WriteTo.BrowserHttp(
        //     endpointUrl: $"{builder.HostEnvironment.BaseAddress}ingest",
        //     controlLevelSwitch: levelSwitch)
        .CreateLogger();

    builder.Services.AddScoped(sp =>
        new HttpClient { BaseAddress = new Uri(builder.HostEnvironment.BaseAddress) });

    // Use AddLogging instead of UseSerilog for Blazor WASM
    builder.Services.AddLogging(logging => logging.AddSerilog(dispose: true));

    await builder.Build().RunAsync();
}
catch (Exception ex)
{
    Log.Fatal(ex, "Blazor application terminated unexpectedly");
}
finally
{
    Log.CloseAndFlush();
}
```

---

## 📚 Reference Links

| Resource                | URL                                                               |
| ----------------------- | ----------------------------------------------------------------- |
| Serilog Getting Started | https://github.com/serilog/serilog/wiki/Getting-Started           |
| Serilog ASP.NET Core    | https://github.com/serilog/serilog-aspnetcore                     |
| Configuration settings  | https://github.com/serilog/serilog-settings-configuration         |
| All provided sinks      | https://github.com/serilog/serilog/wiki/Provided-Sinks            |
| MSSQL sink options      | https://github.com/serilog-mssql/serilog-sinks-mssqlserver        |
| Debugging & diagnostics | https://github.com/serilog/serilog/wiki/Debugging-and-Diagnostics |
| Serilog + Blazor        | https://nblumhardt.com/2019/11/serilog-blazor/                    |

---

**← [Extension Services](StepsToCreateExtensionServices)** | **[EF Core →](StepsToAddEFCore)**


<!-- ## Adding Serilog on Net Core Web API
1. Install Packages
```powershell
Install-Package Serilog.AspNetCore
Install-Package Serilog.Sinks.Console
Install-Package Serilog.Sinks.File
Install-Package Serilog.Sinks.MSSqlServer
```
2. To Debug and Diagnost Serilog itself add this at the beggining of the file after the usings
```csharp
Serilog.Debugging.SelfLog.Enable(Console.Error);
Serilog.Debugging.SelfLog.Enable(msg => Debug.WriteLine(msg));
```
3. Create a Try-Catch-Finally to log all errors, adding all project so get a better idea what should be inside
```csharp
try 
{
    var builder = WebApplication.CreateBuilder(args);

	//? This is the Two-stage initialization
	builder.Host.UseSerilog((hostContext, services, loggerConfiguration) =>
	{
		loggerConfiguration
			.ReadFrom.Configuration(hostContext.Configuration)
			.ReadFrom.Services(services)
			//? If doesn't want to use the appsettings.json, comment the lines above, uncomment lines below
			//.WriteTo.Console()
			//.WriteTo.Console(new RenderedCompactJsonFormatter())
			//.WriteTo.File($"{hostContext.Configuration.GetSection("LogFileSave").Value}\\log-.txt",
			//		rollingInterval: RollingInterval.Day,
			//		outputTemplate: "[{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} {CorrelationId} {Level:u3}] {Username} {Message:lj}{NewLine}{Exception}")
			;
	}
	//, writeToProviders: true
	);

	// Add services to the container.

	builder.Services.AddControllers();
	// Learn more about configuring Swagger/OpenAPI at https://aka.ms/aspnetcore/swashbuckle
	builder.Services.AddEndpointsApiExplorer();
	builder.Services.AddSwaggerGen();

	var app = builder.Build();

	//? Add this when using Serilog to better Console look when doing Http Request
	app.UseSerilogRequestLogging();

	// Configure the HTTP request pipeline.
	if (app.Environment.IsDevelopment())
	{
		app.UseSwagger();
		app.UseSwaggerUI();
	}

	app.UseHttpsRedirection();

	app.UseAuthorization();

	app.MapControllers();

	app.Run();
}
catch (Exception ex)
{
    Log.Fatal(ex, "Application terminated unexpectedly");
}
finally
{
    Log.CloseAndFlush();
}
//? This will log(work) if I added the simplest way first
	Log.Information("Starting web API application");
```
4. Extra configuration on an Extension Service, better design
```csharp
public const string DEFAULTDBCONNECTION_VALUE = "DbConnection";
public const string DBPASSWORD_VALUE = "DbPassword";
public const string DBUSERIDSTOCK_VALUE = "StockDataUser";
public static ConfigureHostBuilder AddingSerilog(this ConfigureHostBuilder host, IWebHostEnvironment environment)
{
    host.UseSerilog((hostContext, services, loggerConfiguration) =>
    {
        var connString = CreateStringConnection(hostContext.Configuration,
            ServicesConstants.DEFAULTDBCONNECTION_VALUE,
        ServicesConstants.DBPASSWORD_VALUE, ServicesConstants.DBUSERIDSTOCK_VALUE, environment,
        "Serilog");

        //Link to Add options and columns for Serilog MSSQL: https://github.com/serilog-mssql/serilog-sinks-mssqlserver
        var sinkOpts = CreateSerilogMsSqlServerSinkOption();
        var columnOpts = CreateSerilogMsSqlServerColumnOptions();

        loggerConfiguration
            .ReadFrom.Configuration(hostContext.Configuration)
            .ReadFrom.Services(services)
            //? If doesn't want to use the appsettings.json, comment the lines above, uncomment lines below
            //.WriteTo.Console()
            //.WriteTo.Console(new RenderedCompactJsonFormatter())
            //.WriteTo.File($"{hostContext.Configuration.GetSection("LogFileSave").Value}\\log-.txt",
            //		rollingInterval: RollingInterval.Day,
            //		outputTemplate: "[{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} {CorrelationId} {Level:u3}] {Username} {Message:lj}{NewLine}{Exception}")
            .WriteTo.MSSqlServer(
                connectionString: connString,
                sinkOptions: sinkOpts,
                columnOptions: columnOpts,
                restrictedToMinimumLevel: Serilog.Events.LogEventLevel.Warning)
            ;
    }
    //, writeToProviders: true
    );

    return host;
}
private static MSSqlServerSinkOptions CreateSerilogMsSqlServerSinkOption()
{
    MSSqlServerSinkOptions sinkOpts = new MSSqlServerSinkOptions
    {
        TableName = "ApplicationLogs",
        AutoCreateSqlTable = true,
        SchemaName = "log",
        BatchPostingLimit = 1000,
        BatchPeriod = TimeSpan.FromSeconds(30),
    };

    return sinkOpts;
}

private static ColumnOptions CreateSerilogMsSqlServerColumnOptions()
{
    ColumnOptions columnOpts = new ColumnOptions();
    columnOpts.Store.Remove(StandardColumn.Properties);
    columnOpts.Store.Add(StandardColumn.LogEvent);
    columnOpts.AdditionalColumns = new Collection<SqlColumn>
        {
            new SqlColumn
            {
                ColumnName = "EnvironmentUserName",
                PropertyName = "UserName",
                DataType = System.Data.SqlDbType.NVarChar,
                DataLength = 64,
            }
        };

    return columnOpts;
}
private static string CreateStringConnection(IConfiguration configuration, string connString, string dbPassword,
        string userId, IHostEnvironment environment, string appName = "MyLCApp")
{
    var conStrBuilder = new SqlConnectionStringBuilder(
        configuration.GetConnectionString(connString));
    //var conStrBuilder = new SqlConnectionStringBuilder();
    //conStrBuilder.DataSource = "tcp:stocktrackerserver.database.windows.net,1433";
    //conStrBuilder.InitialCatalog = "StocksData";
    conStrBuilder.Password = configuration[dbPassword];
    conStrBuilder.ApplicationName = appName;
    conStrBuilder.UserID = userId;

    if (environment.IsDevelopment())
    {
        conStrBuilder.TrustServerCertificate = true;
        conStrBuilder.MultipleActiveResultSets = true;
    }
    else if (environment.IsProduction())
    {
        conStrBuilder.TrustServerCertificate = false;
        conStrBuilder.MultipleActiveResultSets = true;
        conStrBuilder.ConnectTimeout = 100;
        conStrBuilder.PersistSecurityInfo = false;
        conStrBuilder.Encrypt = true;
    }
    else if (environment.IsEnvironment("Console"))
    {
        conStrBuilder.TrustServerCertificate = false;
        conStrBuilder.MultipleActiveResultSets = true;
        conStrBuilder.ConnectTimeout = 30;
        conStrBuilder.PersistSecurityInfo = false;
        conStrBuilder.Encrypt = true;
    }

    return conStrBuilder.ConnectionString;
}
``` 
5. Add this settings to appsettings.json
```json
{
    // This is the default from Microsoft, can keep it or modify it.
	"Logging": {
		"LogLevel": {
			"Default": "Information",
			"Microsoft.AspNetCore": "Warning"
		},
		"EventLog": {
			"LogLevel": {
				"Default": "Information",
				"Microsoft.Hosting.Lifetime": "Information"
			}
		}
	},
	"LogFileSave": "C:\/temp\/Log",
    // Here starts Serilog configuration
	"Serilog": {
		"Using": [
			"Serilog.Sinks.Console",
			"Serilog.Sinks.File",
			"Serilog.Sinks.MSSqlServer"
		],
		"MinimumLevel": {
			"Default": "Information"
			//"Override": {
			//	"Microsoft": "Debug",
			//	"System": "Debug"
			//}
		},
		"Properties": {
			"Application": "Sample"
		},
		"WriteTo": [
			{ "Name": "Console" },
			{
				"Name": "File",
				"Args": {
					"path": "C:\/temp\/Log\/log-.txt",
					"outputTemplate": "[{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz}] [{CorrelationId}] [{Level:u3}] {Username} {Message:lj}{NewLine}{Exception}",
					"rollingInterval": "Day",
					"rollOnFileSizeLimit": true,
					"fileSizeLimitBytes": 4194304,
					"retainedFileCountLimit": 10
				}
			},
			{
				"Name": "MSSqlServer",
				"Args": {
					"connectionString": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=SerilogLogDb;Trusted_Connection=True;MultipleActiveResultSets=True",
					"sinkOptionsSection": {
						"tableName": "Logs",
						"schemaName": "EventLogging",
						"autoCreateSqlTable": true,
						"autoCreateSqlDatabase": true,
						"batchPostingLimit": 1000,
						"period": "0.00:00:30"
					},
					"restrictedToMinimumLevel": "Warning"
				}
			},
            {
                "Name": "API"
            }
		],
        "Enrich": [ "FromLogContext" ],        
		////"Enrich": [ "FromLogContext", "WithMachineName", "WithThreadId" ],
        "Properties": {
            "Application": "StockProject"
        }

	},
	"ConnectionStrings": {
		"DbConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=SerilogLogDb;Trusted_Connection=True;MultipleActiveResultSets=True"
	},
	"AllowedHosts": "*"
}
```
1. Also I'm adding the simplest way to do it for begginer
```csharp
//? This is the Simplest way to do it
//var configuration = new ConfigurationBuilder()
//		.SetBasePath(Directory.GetCurrentDirectory())
//		.AddJsonFile("appsettings.json")
//		.AddJsonFile($"appsettings.{Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT") ?? "Production"}.json", true)
//		.Build();

//Log.Logger = new LoggerConfiguration()
//	//.ReadFrom.Configuration(configuration)
//	.WriteTo.Console()
//	//.WriteTo.File()
//	//.WriteTo.File($"C:\\temp\\Log\\log-.txt",
//	//		rollingInterval: RollingInterval.Day,
//	//		outputTemplate: "[{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} {CorrelationId} {Level:u3}] {Username} {Message:lj}{NewLine}{Exception}")
//	//.CreateLogger();
//	.CreateBootstrapLogger();
```

***Notes:***
- Use these links to get more info about how to install
```csharp
/*
 * Serilog Pages:
 * https://github.com/serilog/serilog/wiki/Getting-Started
 * https://github.com/serilog/serilog-aspnetcore#serilogaspnetcore---
 * https://github.com/serilog/serilog-settings-configuration
 *
 * https://github.com/serilog/serilog/wiki/Provided-Sinks
 * https://github.com/serilog-mssql/serilog-sinks-mssqlserver
 * https://github.com/serilog-mssql/serilog-sinks-mssqlserver#code-only-any-net-target
 *
 * https://github.com/serilog/serilog-sinks-email -- Net Framework 4.5 Only
 * https://github.com/serilog/serilog/wiki/Debugging-and-Diagnostics
 */
 ```

 ### Other Settings
 ```csharp
 builder.Host.UseSerilog((context, serviceProvider, logger) =>
{
    logger.ReadFrom.Configuration(context.Configuration);
    logger.Enrich.WithProperty("ServerName", Environment.MachineName);
    logger.Enrich.With(serviceProvider.GetService<UserIdEnricher>()!);
    logger.Enrich.With(new ApplicationLogIdEnricher());
    logger.Enrich.FromLogContext();
});

public class UserIdEnricher : ILogEventEnricher
{
    readonly IHttpContextAccessor _httpContextAccessor;

    public UserIdEnricher(IHttpContextAccessor httpContextAccessor)
    {
        _httpContextAccessor = httpContextAccessor;
    }

    public void Enrich(LogEvent logEvent, ILogEventPropertyFactory factory)
    {
        if (!(_httpContextAccessor.HttpContext?.User.Identity?.IsAuthenticated ?? false))
            return;

        var userId = _httpContextAccessor.HttpContext.User.GetUserId();

        var userIdProperty = factory.CreateProperty("UserId", userId);
        logEvent.AddPropertyIfAbsent(userIdProperty);

    }
}

//Install-Package RT.Comb
//Install-Package RT.Comb.AspNetCore
using RT.Comb;
public class ApplicationLogIdEnricher : ILogEventEnricher
{

    public void Enrich(LogEvent logEvent, ILogEventPropertyFactory factory)
    {


        var applicationIdProperty = factory.CreateProperty("ApplicationLogId", Provider.Sql.Create());
        logEvent.AddPropertyIfAbsent(applicationIdProperty);

    }
}

 ```

 ```json
 "Serilog": {
    "Using": [ "Serilog.Sinks.Console", "Serilog.Sinks.MSSqlServer" ],
    "MinimumLevel": "Warning",
    "WriteTo": [
      {
        "Name": "Console"
      },
      {
        "Name": "MSSqlServer",
        "Args": {
          "ConnectionString": "CoplogicDatabase",
          "SinkOptionsSection": {
            "TableName": "ApplicationLog",
            "SchemaName": "dbo",
            "AutoCreateSqlTable": "false",
            "BatchPostingLimit": 500,
            "Period": "0.00:00:05"
          },
          "columnOptionsSection": {
            "primaryKeyColumnName": "ApplicationLogId",
            "TimeStamp": {
              "ColumnName": "CreateDate",
              "DataType": "datetimeoffset"
            },
            "removeStandardColumns": [ "Id", "MessageTemplate", "Properties" ],
            "additionalColumns": [
              {
                "ColumnName": "ApplicationLogId",
                "DataType": "uniqueidentifier",
                "PropertyName": "ApplicationLogId",
                "AllowNull": false
              },
              {
                "ColumnName": "MachineName",
                "DataType": "varchar",
                "PropertyName": "ServerName",
                "AllowNull": false
              },
              {
                "ColumnName": "UserId",
                "DataType": "uniqueidentifier",
                "PropertyName": "UserId"
              }
            ]
          }
        }
      }
    ]
  }
 ```

 ## Adding Serilog on Net Core Blazor
 1. Install Packages
```powershell
Install-Package Serilog.Extensions.Logging
Install-Package Serilog.Sinks.BrowserConsole
Install-Package Serilog.Sinks.BrowserHttp -v 1.0.0-dev-00032
```
2. To Debug and Diagnost Serilog itself add this at the beggining of the file after the usings
```csharp
Serilog.Debugging.SelfLog.Enable(Console.Error);
Serilog.Debugging.SelfLog.Enable(msg => Debug.WriteLine(msg));
```
3. Create a Try-Catch-Finally to log all errors, adding all project so get a better idea what should be inside
```csharp
//Log.Logger = new LoggerConfiguration()
//	.MinimumLevel.Debug()
//	.WriteTo.BrowserConsole()
//	.CreateLogger();

try 
{
    //Log.Debug("Hello, browser!");
    //Log.Warning("Received strange response from server");

    var builder = WebAssemblyHostBuilder.CreateDefault(args);
    builder.RootComponents.Add<App>("#app");
    builder.RootComponents.Add<HeadOutlet>("head::after");

    /* Serilog configuration
     * here I use BrowserHttp sink to send log entries to my Server app
     */
    var levelSwitch = new LoggingLevelSwitch();
    Log.Logger = new LoggerConfiguration()
        .MinimumLevel.ControlledBy(levelSwitch)
        .Enrich.WithProperty("InstanceId", Guid.NewGuid().ToString("n"))
        .WriteTo.BrowserConsole()
        //? Use this when using Wasm Hosted Core
        .WriteTo.BrowserHttp(controlLevelSwitch: levelSwitch)
        //.WriteTo.BrowserHttp(endpointUrl: $"{builder.HostEnvironment.BaseAddress}ingest", controlLevelSwitch: levelSwitch)
        .CreateLogger();

    builder.Services.AddScoped(sp => new HttpClient { BaseAddress = new Uri(builder.HostEnvironment.BaseAddress) });

    /* this is used instead of .UseSerilog to add Serilog to providers */
    builder.Services.AddLogging(loggingBuilder => loggingBuilder.AddSerilog(dispose: true));

    await builder.Build().RunAsync();
}
catch (Exception ex)
{
    Log.Fatal(ex, "Application terminated unexpectedly");
}
finally
{
    Log.CloseAndFlush();
}
//? This will log(work) if I added the simplest way first
	Log.Information("Starting web API application");
```
4. Add this settings to appsettings.json
```json
```

***Notes:***
- Use this links to get more info about how to install
```csharp
/* Serilog Pages Blazor
 * Relay Serilog Blazor: https://nblumhardt.com/2019/11/serilog-blazor/
 * Inside Page: https://github.com/serilog/serilog-sinks-browserconsole/blob/dev/example/ExampleClient/Pages/Counter.razor
 * Adding it to Program.cs: https://github.com/serilog/serilog-sinks-browserconsole/blob/dev/example/ExampleClient/Program.cs
 *
 * Using Serilog.Extensions.Logging: https://github.com/serilog/serilog-extensions-logging
 * Using this links to add it using Wasm Hosted Core
 * https://stackoverflow.com/a/71299669
 * https://stackoverflow.com/a/71231056
 */
 ``` -->
