<!-- ## Issues encounter and how to fix them

### Adding the NameSpace declarations as FileScoped for each solution so we don't see the brackets after the namespace

1. Right Click on the solution and select Add > New EditorConfig
2. It will create a new .editorConfig broken (maybe not)
3. Close it and open it again
4. Go to Code Style Tab
5. Find the Code-Block Preferences
6. Find Namespace declarations:
   * Change value to FileScoped (DropDown)
   * change Severity to Suggestion
7. Save it. It will create the new format on every class file.

### Show Current File in Solution Explorer

1. Go to Tools > Options > Projects and Solutions > General
2. Enable "Track Active Item in Solution Explorer"
3. Click Ok

Note: [Got Stuck use this link](https://www.shanebart.com/vs-show-current-file-solution-explorer/)

### Show ScrollBar for each C# Class

1. Go to Tools > Options > Text Editor > C# > ScrollBars
2. Enable "Show vertical scroll bar"
3. On Behavior section select "Use map mode for vertical scroll bar"
4. Enable "Show Preview Tooltip"
5. Select Narrow on "Source Overview"
6. Click Ok

Note: [Got Stuck use this link](https://docs.microsoft.com/en-us/visualstudio/ide/how-to-track-your-code-by-customizing-the-scrollbar?view=vs-2022)

#### Adding the _fieldName to the Naming styles on Visual Studio 2022, and 2019

1. Go to Tools > Options > Text Editor > C# > Code Style > Naming
2. Click on Manage naming styles button
3. Click on add (plus symbol) button
4. Fill up this fields:
   * Naming Style Title: _fieldName
   * RequiredPrefix: _ (underscore)
   * Capitalization: camel Case Name (from the dropdown)
5. Click on Add (plus symbol) button
6. Fill up this fields:
   * Specification: Private or Internal Field (From the dropdown)
   * Required Style: _fieldName (the one you create from the dropdown)
   * Severity: Suggestion

### AutoSave files when app loses focus on Visual Studio 2022

1. Go to Tools > Options > Environment > Documents
2. Check the checkbox for Automatically save files when Visual Studio in the background

### Accessing to a project from another project via Browser, need to add to the project (the one it's going to be access a Crod (to allow foreign connection) function)

1. On Startup.cs, inside of the class Startup and before constructor startup add this:
```csharp
readonly string MyCors = "MyCors";
```
2. On .Net 5 and below, Inside of ```ConfigureServices(IServiceCollection services)``` Add:
```csharp
//Microsoft Link: https://docs.microsoft.com/en-us/aspnet/core/security/cors?view=aspnetcore-5.0
services.AddCors(options =>
{
    options.AddPolicy(name: MyCors, builder =>
    {
        builder.WithOrigins("*");
         //For Post Requirement: https://code-maze.com/enabling-cors-in-asp-net-core/
        builder.AllowAnyOrigin()
            .AllowAnyHeader()
            .AllowAnyMethod();
    });
});
```
3. Inside of ```Configure(IApplicationBuilder app, IWebHostEnvironment env)```
```csharp
//Add before app.UseAuthorization();
app.UseCors(MyCors );
```
4. On .Net 6 or above add this:
```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy(name: MyCors, builder =>
    {
        builder.WithOrigins("*");
         //For Post Requirement: https://code-maze.com/enabling-cors-in-asp-net-core/
        builder.AllowAnyOrigin()
            .AllowAnyHeader()
            .AllowAnyMethod();
    });
});
```
5. On the second section after ```var app = builder.Build();```
```csharp
//Add before app.UseAuthorization();
app.UseCors(MyCors );
```
6. Add this to IIS on the web.config inside the <system.webServer> -->