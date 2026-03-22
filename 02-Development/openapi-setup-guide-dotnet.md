# OpenAPI UI Setup Guide for .NET 9 / .NET 10

## Overview

This guide covers how to configure OpenAPI documentation in a .NET 9 / .NET 10 Minimal API project. It includes UI options, document customization, authentication integration, and endpoint annotation best practices.

> **⚠️ .NET 10 Breaking Change — `WithOpenApi()` deprecated:** Starting in .NET 10 Preview 7, calling `.WithOpenApi()` on an endpoint produces compiler warning `ASPDEPR002`. The method still works but will be removed in a future release. See [Section 5](#5-endpoint-annotations-example) for the correct replacement per version.

| Section | Description |
|---|---|
| [UI Options](#ui-options) | Swagger UI vs. Scalar — setup and configuration |
| [Basic OpenAPI Setup](#basic-openapi-setup) | Inline document transformer with metadata |
| [Advanced OpenAPI Setup](#advanced-openapi-setup) | Transformer classes, schema formatting |
| [Authentication](#authentication) | Bearer / JWT security scheme with per-endpoint authorization |
| [Endpoint Annotations](#endpoint-annotations) | Full Minimal API example with OpenAPI metadata |

---

## Reference Documentation

| Resource | Link |
|---|---|
| Mukesh — Swagger Alternatives Overview | [codewithmukesh.com](https://codewithmukesh.com/blog/dotnet-swagger-alternatives-openapi/) |
| Microsoft — OpenAPI in ASP.NET Core | [aka.ms/aspnet/openapi](https://aka.ms/aspnet/openapi) |
| Microsoft — `WithOpenApi` Deprecation (.NET 10) | [aka.ms/aspnet/deprecate/002](https://learn.microsoft.com/en-us/aspnet/core/breaking-changes/10/withopenapi-deprecated?view=aspnetcore-10.0) |
| Scalar — Main Repository | [github.com/scalar/scalar](https://github.com/scalar/scalar/tree/main) |
| Scalar — Themes | [Scalar Themes Documentation](https://github.com/scalar/scalar/blob/main/documentation/themes.md) |
| Scalar — .NET Integration | [Scalar .NET Integration](https://github.com/scalar/scalar/blob/main/documentation/integrations/dotnet.md) |

---

## Table of Contents

1. [UI Options](#1-ui-options)
   - [Swagger UI](#swagger-ui)
   - [Scalar — Basic Setup](#scalar--basic-setup)
   - [Scalar — With Versioning](#scalar--with-versioning)
   - [Scalar — With Authentication](#scalar--with-authentication)
2. [Basic OpenAPI Setup](#2-basic-openapi-setup)
3. [Advanced OpenAPI Setup](#3-advanced-openapi-setup)
4. [Authentication](#4-authentication)
5. [Endpoint Annotations Example](#5-endpoint-annotations-example)

---

## 1. UI Options

.NET 9 ships with built-in OpenAPI document generation (`builder.Services.AddOpenApi()`). The UI layer is separate and pluggable — choose either **Swagger UI** or **Scalar** based on your preference.

### Swagger UI

**Package:**
```powershell
Install-Package Swashbuckle.AspNetCore
```

**`Program.cs` — inside `if (app.Environment.IsDevelopment())`:**
```csharp
if (app.Environment.IsDevelopment())
{
    app.UseSwaggerUI(options =>
        options.SwaggerEndpoint("/openapi/v1.json", "Swagger"));
}
```

**`launchSettings.json` — update the profile:**
```json
"launchBrowser": true,
"launchUrl": "swagger"
```

> ✏️ Confirm `"launchUrl": "swagger"` matches your Swagger route — see checklist item #8.

---

### Scalar — Basic Setup

**Package:**
```powershell
Install-Package Scalar.AspNetCore
```

**`Program.cs` — minimal setup inside `if (app.Environment.IsDevelopment())`:**
```csharp
if (app.Environment.IsDevelopment())
{
    app.MapScalarApiReference();
}
```

**`Program.cs` — customized setup (optional):**
```csharp
if (app.Environment.IsDevelopment())
{
    app.MapScalarApiReference(options =>
    {
        options
            .WithTheme(ScalarTheme.Kepler)
            .WithTitle("Scalar API Title")                          // ✏️ CHANGE: Update title
            .WithDarkModeToggle(true)
            .WithClientButton(true)
            .WithDefaultHttpClient(ScalarTarget.CSharp, ScalarClient.HttpClient);
    });
}
```

**`launchSettings.json` — update the profile:**
```json
"launchBrowser": true,
"launchUrl": "scalar/v1"
```

---

### Scalar — With Versioning

Use this configuration when your API exposes multiple OpenAPI documents (e.g., v1 and v2).

**`Program.cs` — inside `if (app.Environment.IsDevelopment())`:**
```csharp
if (app.Environment.IsDevelopment())
{
    app.MapScalarApiReference(options =>
    {
        // ✏️ CHANGE: Update document keys and display names to match your API versions
        options.AddDocument("v1", "Aspire V1 API");
        options.AddDocument("v2", "Aspire V2 API");
    });
}
```

**`launchSettings.json` — update the profile:**
```json
"launchBrowser": true,
"launchUrl": "scalar"
```

---

### Scalar — With Authentication

Use this configuration when your API requires Bearer token authentication.

**`Program.cs` — inside `if (app.Environment.IsDevelopment())`:**
```csharp
if (app.Environment.IsDevelopment())
{
    app.MapScalarApiReference(options =>
    {
        options
            .WithTheme(ScalarTheme.BluePlanet)
            .WithTitle("Scalar API Title")                          // ✏️ CHANGE: Update title
            .WithDarkModeToggle(true)
            .WithClientButton(true)
            .WithDefaultHttpClient(ScalarTarget.CSharp, ScalarClient.HttpClient);

        // ✏️ CHANGE: Replace ApplicationConstants.BearerAuth with your constant or the literal "Bearer"
        options.AddPreferredSecuritySchemes(ApplicationConstants.BearerAuth);

        // ⚠️ SECURITY WARNING: Pre-filled token values are visible in the browser.
        // This block is for local development and testing ONLY.
        // Never enable this in a production or shared environment.
        //.AddHttpAuthentication(ApplicationConstants.BearerAuth, auth =>
        //{
        //    auth.Token = builder.Configuration["Auth0:Token"];  // ✏️ Dev/test only
        //})
    });
}
```

---

## 2. Basic OpenAPI Setup

Use this approach for quick inline customization of the OpenAPI document metadata directly in `Program.cs`.

> 📖 Reference: [aka.ms/aspnet/openapi](https://aka.ms/aspnet/openapi)

```csharp
// Learn more about configuring OpenAPI at https://aka.ms/aspnet/openapi
builder.Services.AddOpenApi(options =>
{
    options.AddDocumentTransformer((document, context, cancellationToken) =>
    {
        document.Info.Version = "9.9";                                          // ✏️ CHANGE: Use your actual version
        document.Info.Title = "Demo .Net 9 API";                                // ✏️ CHANGE: Use your API title
        document.Info.Description = "This API demonstrates OpenAPI customization in a .NET 9 project.";
        document.Info.TermsOfService = new Uri("https://mypage.com/termsofservice"); // ✏️ CHANGE
        document.Info.Contact = new OpenApiContact
        {
            Name = "Luis C",                                                    // ✏️ CHANGE
            Email = "luisc@test.com",                                           // ✏️ CHANGE
            Url = new Uri("https://mypage.com")                                 // ✏️ CHANGE
        };
        document.Info.License = new OpenApiLicense
        {
            Name = "MIT License",
            Url = new Uri("https://opensource.org/licenses/MIT")
        };
        document.Servers.Add(new OpenApiServer
        {
            Url = "https://mypage.com/v1",                                      // ✏️ CHANGE: Your production URL
            Description = "Production Server"
        });
        return Task.CompletedTask;
    });
});
```

> **When to use this approach:** Suitable for small projects or quick prototypes. For anything larger, prefer the [Advanced Setup](#3-advanced-openapi-setup) with dedicated transformer classes — it keeps `Program.cs` clean and makes the transformers independently testable.

---

## 3. Advanced OpenAPI Setup

This approach moves OpenAPI customization into dedicated **transformer classes**, keeping `Program.cs` minimal and following the Single Responsibility Principle.

### Step 1 — Register Transformers in Program.cs

```csharp
// Learn more about configuring OpenAPI at https://aka.ms/aspnet/openapi
builder.Services.AddOpenApi(options =>
{
    // Document-level metadata transformer
    options.AddDocumentTransformer<DocumentInformationTransformer>();

    // Optional: schema format transformer (e.g., decimal formatting)
    options.AddSchemaTransformer<SchemaFormatTransformer>();
});
```

### Step 2 — Create the Document Transformer

Create `Transformers/DocumentInformationTransformer.cs`:

```csharp
internal sealed class DocumentInformationTransformer : IOpenApiDocumentTransformer
{
    public Task TransformAsync(
        OpenApiDocument document,
        OpenApiDocumentTransformerContext context,
        CancellationToken cancellationToken)
    {
        document.Info = new()
        {
            Version = "1.0",                                                    // ✏️ CHANGE: Your API version
            Title = "Demo .Net 9 API",                                          // ✏️ CHANGE: Your API title
            Description = "This API demonstrates OpenAPI customization in a .NET 9 project.",
            TermsOfService = new Uri("https://mypage.com/termsofservice"),      // ✏️ CHANGE
            Contact = new OpenApiContact
            {
                Name = "Luis C",                                                // ✏️ CHANGE
                Email = "luisc@test.com",                                       // ✏️ CHANGE
                Url = new Uri("https://mypage.com")                             // ✏️ CHANGE
            },
            License = new OpenApiLicense
            {
                Name = "MIT License",
                Url = new Uri("https://opensource.org/licenses/MIT")
            }
        };
        document.Servers.Add(new OpenApiServer
        {
            Url = "https://mypage.com/v1",                                      // ✏️ CHANGE: Your production URL
            Description = "Production Server"
        });
        return Task.CompletedTask;
    }
}
```

### Step 3 — (Optional) Create the Schema Format Transformer

Use this transformer to remap .NET types to custom OpenAPI schema formats. Create `Transformers/SchemaFormatTransformer.cs`:

```csharp
/// <summary>
/// Remaps .NET types to custom OpenAPI schema formats.
/// Example: ensures decimal values are described as "decimal" rather than "number" in the spec.
/// </summary>
internal sealed class SchemaFormatTransformer : IOpenApiSchemaTransformer
{
    public Task TransformAsync(
        OpenApiSchema schema,
        OpenApiSchemaTransformerContext context,
        CancellationToken cancellationToken)
    {
        if (context.JsonTypeInfo.Type == typeof(decimal))
        {
            schema.Format = "decimal";
        }
        return Task.CompletedTask;
    }
}
```

---

## 4. Authentication

This section shows how to add **JWT Bearer** authentication to your API and surface the security scheme in the OpenAPI document so the UI can present an Authorize button.

### Step 1 — Add Authentication Services

Add the following to `Program.cs` **before** `builder.Build()`:

```csharp
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    // ✏️ CHANGE: Ensure Auth0:Domain and Auth0:Audience are set in appsettings.json or Secret Manager
    options.Authority = $"https://{builder.Configuration["Auth0:Domain"]}/";
    options.Audience = builder.Configuration["Auth0:Audience"];
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidAudience = builder.Configuration["Auth0:Audience"],
        ValidIssuer = builder.Configuration["Auth0:Domain"],
        ValidateLifetime = true
    };
});

builder.Services.AddAuthorizationBuilder();
```

Add the following to `Program.cs` **after** `app.Build()` and **before** endpoint mapping:

```csharp
app.UseAuthentication();
app.UseAuthorization();
```

### Step 2 — Register Security Transformers in Program.cs

```csharp
builder.Services.AddOpenApi(options =>
{
    // Adds the Bearer security scheme definition to the OpenAPI document
    options.AddDocumentTransformer<BearerSecuritySchemeTransformer>();

    // Applies the security requirement to each protected endpoint
    // Always register the operation transformer AFTER the document transformer
    options.AddOperationTransformer<SecureOperationTransformer>();
});
```

### Step 3 — Create the Bearer Security Scheme Transformer

Create `Transformers/BearerSecuritySchemeTransformer.cs`:

```csharp
internal sealed class BearerSecuritySchemeTransformer(
    IAuthenticationSchemeProvider authenticationSchemeProvider) : IOpenApiDocumentTransformer
{
    public async Task TransformAsync(
        OpenApiDocument document,
        OpenApiDocumentTransformerContext context,
        CancellationToken cancellationToken)
    {
        var authenticationSchemes = await authenticationSchemeProvider.GetAllSchemesAsync();

        if (authenticationSchemes.Any(s => s.Name == JwtBearerDefaults.AuthenticationScheme))
        {
            // ✏️ CHANGE: Replace ApplicationConstants.BearerAuth with your constant or literal "Bearer"
            // ✅ Dictionary must use IOpenApiSecurityScheme (interface) — required by Microsoft.OpenApi v2.x (.NET 9+)
            var requirements = new Dictionary<string, IOpenApiSecurityScheme>
            {
                [ApplicationConstants.BearerAuth] = new OpenApiSecurityScheme
                {
                    Type         = SecuritySchemeType.Http,
                    Scheme       = "bearer",   // lowercase — refers to the Authorization header value prefix
                    In           = ParameterLocation.Header,
                    BearerFormat = "JWT"
                }
            };

            document.Components ??= new OpenApiComponents();
            document.Components.SecuritySchemes = requirements;
        }
    }
}
```

### Step 4 — Create the Secure Operation Transformer

This transformer automatically applies the security requirement to every endpoint **unless** it is marked `[AllowAnonymous]` or `.AllowAnonymous()`.

Create `Transformers/SecureOperationTransformer.cs`:

```csharp
internal sealed class SecureOperationTransformer : IOpenApiOperationTransformer
{
    public Task TransformAsync(
        OpenApiOperation operation,
        OpenApiOperationTransformerContext context,
        CancellationToken cancellationToken)
    {
        // ✅ Use OfType<T>() — cleaner and more precise than Any(m => m is IAllowAnonymous)
        bool isAnonymous = context.Description.ActionDescriptor.EndpointMetadata
            .OfType<AllowAnonymousAttribute>()
            .Any();

        if (isAnonymous)
            return Task.CompletedTask;

        operation.Security ??= [];

        // ✅ OpenApiSecuritySchemeReference is the correct .NET 9+ (Microsoft.OpenApi v2.x) way
        // to reference a scheme registered in document.Components.SecuritySchemes.
        // The old pattern using OpenApiReference + ReferenceType (Swashbuckle / v1.x) no longer compiles.
        operation.Security.Add(new OpenApiSecurityRequirement
        {
            [new OpenApiSecuritySchemeReference(ApplicationConstants.BearerAuth)] = []
        });

        return Task.CompletedTask;
    }
}
```

---

## 5. Endpoint Annotations Example

The following shows fully annotated Minimal API endpoints using the `weatherforecast` example. It demonstrates both an **anonymous** and an **authenticated** endpoint.

### .NET Version Differences for Endpoint Metadata

| Feature | .NET 9 | .NET 10 |
|---|---|---|
| Per-endpoint OpenAPI metadata | `.WithOpenApi(op => { ... })` | `.AddOpenApiOperationTransformer(...)` |
| `.WithOpenApi()` (no args) | ✅ Supported | ⚠️ Deprecated — warning `ASPDEPR002` |
| `.WithName()`, `.WithSummary()`, `.WithDescription()`, `.WithTags()`, `.Produces<T>()` | ✅ Same in both versions | ✅ Same in both versions |

> **Rule:** `.WithName()`, `.WithSummary()`, `.WithDescription()`, `.WithTags()`, and `.Produces<T>()` work identically in both .NET 9 and .NET 10 — no change needed for those. Only the `.WithOpenApi(...)` call needs to be replaced in .NET 10.

---

### Endpoint Method Reference

| Method | .NET 9 | .NET 10 | Purpose |
|---|---|---|---|
| `.WithName("id")` | ✅ | ✅ | Assigns a unique operation ID |
| `.WithSummary("text")` | ✅ | ✅ | Short one-line description shown in the UI header |
| `.WithDescription("text")` | ✅ | ✅ | Longer description shown in the expanded view |
| `.WithTags("group")` | ✅ | ✅ | Groups endpoints in the UI sidebar |
| `.Produces<T>(statusCode)` | ✅ | ✅ | Declares a typed successful response |
| `.Produces(statusCode)` | ✅ | ✅ | Declares a response with no body (e.g., 400, 404) |
| `.ProducesProblem(statusCode)` | ✅ | ✅ | Declares a `ProblemDetails` error response |
| `.AllowAnonymous()` | ✅ | ✅ | Bypasses auth — `SecureOperationTransformer` skips this endpoint |
| `.RequireAuthorization()` | ✅ | ✅ | Enforces auth — adds `401 Unauthorized` response |
| `.WithOpenApi()` | ✅ | ⚠️ Deprecated | Enabled OpenAPI metadata — **remove in .NET 10** |
| `.WithOpenApi(op => { ... })` | ✅ | ⚠️ Deprecated | Per-endpoint operation customization — **replace in .NET 10** |
| `.AddOpenApiOperationTransformer(...)` | ❌ N/A | ✅ Replacement | Per-endpoint transformer replacing `.WithOpenApi(op => { ... })` |

---

### Public Endpoint (AllowAnonymous)

#### .NET 9

```csharp
app.MapGet("/weatherforecast", (
    [Description("City name to retrieve forecast for")]   // ✏️ CHANGE: Update description
    [DefaultValue("Tampa")]                               // ✏️ CHANGE: Update default value
    string name) =>
{
    var forecast = Enumerable.Range(1, 5).Select(index =>
        new WeatherForecast(
            DateOnly.FromDateTime(DateTime.Now.AddDays(index)),
            Random.Shared.Next(-20, 55),
            summaries[Random.Shared.Next(summaries.Length)]
        ))
        .ToArray();
    return forecast;
})
.WithName("GetWeatherForecast")
.WithSummary("Get weather forecast — short description")              // ✏️ CHANGE
.WithDescription("Returns a 5-day weather forecast — long description")   // ✏️ CHANGE
.WithTags("WeatherForecast")
.Produces<WeatherForecast[]>(StatusCodes.Status200OK)
.Produces(StatusCodes.Status400BadRequest)
.ProducesProblem(StatusCodes.Status500InternalServerError)
.AllowAnonymous()
.WithOpenApi(); // ✅ Valid in .NET 9 — produces warning ASPDEPR002 in .NET 10
```

#### .NET 10 — Replace `.WithOpenApi()` with `.AddOpenApiOperationTransformer(...)`

In .NET 10, remove `.WithOpenApi()` entirely. If you were using `.WithOpenApi(op => { ... })` to customize
the operation inline, move that logic into `.AddOpenApiOperationTransformer(...)` instead:

```csharp
app.MapGet("/weatherforecast", (
    [Description("City name to retrieve forecast for")]   // ✏️ CHANGE: Update description
    [DefaultValue("Tampa")]                               // ✏️ CHANGE: Update default value
    string name) =>
{
    var forecast = Enumerable.Range(1, 5).Select(index =>
        new WeatherForecast(
            DateOnly.FromDateTime(DateTime.Now.AddDays(index)),
            Random.Shared.Next(-20, 55),
            summaries[Random.Shared.Next(summaries.Length)]
        ))
        .ToArray();
    return forecast;
})
.WithName("GetWeatherForecast")
.WithTags("WeatherForecast")
.Produces<WeatherForecast[]>(StatusCodes.Status200OK)
.Produces(StatusCodes.Status400BadRequest)
.ProducesProblem(StatusCodes.Status500InternalServerError)
.AllowAnonymous()
// ✅ .NET 10: replaces .WithOpenApi(op => { op.Summary = "..."; return op; })
// If you have no per-endpoint operation customizations, simply omit this call entirely.
.AddOpenApiOperationTransformer((operation, context, ct) =>
{
    // Per-endpoint operation tweaks go here if needed
    // For example, adding a custom extension or overriding a field
    // that cannot be set via .WithSummary() / .WithDescription()
    operation.Summary = "Get weather forecast — short description";
    operation.Description = "Returns a 5-day weather forecast — long description";
    return Task.CompletedTask;
});
```

> **No per-endpoint customizations?** If you only ever called `.WithOpenApi()` with no arguments (just to opt the endpoint into OpenAPI), simply **delete the `.WithOpenApi()` call** in .NET 10. All other metadata methods (`.WithName()`, `.WithSummary()`, etc.) are picked up by the OpenAPI pipeline automatically.

---

### Protected Endpoint (RequireAuthorization)

#### .NET 9

```csharp
app.MapGet("/weatherforecastsecure", (
    [Description("City name to retrieve forecast for")]   // ✏️ CHANGE: Update description
    [DefaultValue("Tampa")]                               // ✏️ CHANGE: Update default value
    string name) =>
{
    var forecast = Enumerable.Range(1, 5).Select(index =>
        new WeatherForecast(
            DateOnly.FromDateTime(DateTime.Now.AddDays(index)),
            Random.Shared.Next(-20, 55),
            summaries[Random.Shared.Next(summaries.Length)]
        ))
        .ToArray();
    return forecast;
})
.WithName("GetWeatherForecastSecure")
.WithSummary("Get weather forecast (authenticated) — short description")        // ✏️ CHANGE
.WithDescription("Returns a 5-day weather forecast — requires a valid Bearer token")  // ✏️ CHANGE
.WithTags("WeatherForecast")
.Produces<WeatherForecast[]>(StatusCodes.Status200OK)
.Produces(StatusCodes.Status400BadRequest)
.ProducesProblem(StatusCodes.Status500InternalServerError)
.RequireAuthorization()
.Produces(StatusCodes.Status401Unauthorized)
.WithOpenApi(); // ✅ Valid in .NET 9 — produces warning ASPDEPR002 in .NET 10
```

#### .NET 10

```csharp
app.MapGet("/weatherforecastsecure", (
    [Description("City name to retrieve forecast for")]   // ✏️ CHANGE: Update description
    [DefaultValue("Tampa")]                               // ✏️ CHANGE: Update default value
    string name) =>
{
    var forecast = Enumerable.Range(1, 5).Select(index =>
        new WeatherForecast(
            DateOnly.FromDateTime(DateTime.Now.AddDays(index)),
            Random.Shared.Next(-20, 55),
            summaries[Random.Shared.Next(summaries.Length)]
        ))
        .ToArray();
    return forecast;
})
.WithName("GetWeatherForecastSecure")
.WithSummary("Get weather forecast (authenticated) — short description")        // ✏️ CHANGE
.WithDescription("Returns a 5-day weather forecast — requires a valid Bearer token")  // ✏️ CHANGE
.WithTags("WeatherForecast")
.Produces<WeatherForecast[]>(StatusCodes.Status200OK)
.Produces(StatusCodes.Status400BadRequest)
.ProducesProblem(StatusCodes.Status500InternalServerError)
.RequireAuthorization()
.Produces(StatusCodes.Status401Unauthorized);
// ✅ .NET 10: .WithOpenApi() removed — no replacement needed when there are no per-endpoint tweaks
```

---

## Project Structure Reference

```
MyProject/
├── Transformers/
│   ├── DocumentInformationTransformer.cs    ← Advanced setup: document metadata
│   ├── SchemaFormatTransformer.cs           ← Advanced setup: schema formatting (optional)
│   ├── BearerSecuritySchemeTransformer.cs   ← Authentication: security scheme definition
│   └── SecureOperationTransformer.cs        ← Authentication: per-endpoint security requirement
└── Program.cs                               ← Host setup, OpenAPI registration, endpoint mapping
```

---

## Quick Reference

| Task | Code / Location |
|---|---|
| Install Swagger UI | `Install-Package Swashbuckle.AspNetCore` |
| Install Scalar | `Install-Package Scalar.AspNetCore` |
| Enable Swagger UI | `app.UseSwaggerUI(...)` inside `IsDevelopment()` |
| Enable Scalar | `app.MapScalarApiReference(...)` inside `IsDevelopment()` |
| Basic OpenAPI metadata | `builder.Services.AddOpenApi(options => { options.AddDocumentTransformer(...) })` |
| Advanced document transformer | `options.AddDocumentTransformer<DocumentInformationTransformer>()` |
| Schema transformer | `options.AddSchemaTransformer<SchemaFormatTransformer>()` |
| Bearer security scheme | `options.AddDocumentTransformer<BearerSecuritySchemeTransformer>()` |
| Secure operation transformer | `options.AddOperationTransformer<SecureOperationTransformer>()` |
| Security scheme reference (.NET 9+) | `new OpenApiSecuritySchemeReference("schemeName")` |
| Security scheme dictionary (.NET 9+) | `Dictionary<string, IOpenApiSecurityScheme>` |
| Allow anonymous endpoint | `.AllowAnonymous()` |
| Require authorization | `.RequireAuthorization()` |
| Per-endpoint metadata (.NET 9) | `.WithOpenApi(op => { ... })` |
| Per-endpoint metadata (.NET 10) | `.AddOpenApiOperationTransformer((op, ctx, ct) => { ... })` |
| No per-endpoint tweaks (.NET 10) | Remove `.WithOpenApi()` entirely — other `.With*()` methods are sufficient |
