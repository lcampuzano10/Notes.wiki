# 🔨 Issues & Fixes

Common Visual Studio configuration tweaks, CORS setup, and recurring gotchas.

---

## Visual Studio Settings

### Use File-Scoped Namespace Declarations

Removes the outer `{}` braces from every class file.

1. Right-click the **Solution** → **Add** → **New EditorConfig**
2. Close and reopen the generated `.editorconfig` file
3. Open the **Code Style** tab
4. Find **Code-Block Preferences** → **Namespace declarations**
5. Set value to `File Scoped` and severity to `Suggestion`
6. Save — the new format applies to every new and reformatted class file.

---

### Track Active File in Solution Explorer

Automatically reveals and highlights the currently open file in Solution Explorer.

1. **Tools** → **Options** → **Projects and Solutions** → **General**
2. Enable **Track Active Item in Solution Explorer**
3. Click **OK**

📖 https://www.shanebart.com/vs-show-current-file-solution-explorer/

---

### Enhanced Scroll Bar (Map Mode)

1. **Tools** → **Options** → **Text Editor** → **C#** → **Scroll Bars**
2. Enable **Show vertical scroll bar**
3. Under **Behavior**, select **Use map mode for vertical scroll bar**
4. Enable **Show Preview Tooltip**
5. Set **Source Overview** to **Narrow**
6. Click **OK**

📖 https://docs.microsoft.com/en-us/visualstudio/ide/how-to-track-your-code-by-customizing-the-scrollbar

---

### Add `_fieldName` Naming Convention

Enforces `_camelCase` for private fields with an underscore prefix.

1. **Tools** → **Options** → **Text Editor** → **C#** → **Code Style** → **Naming**
2. Click **Manage naming styles**
3. Click **+** (add) and fill in:
   - **Naming Style Title:** `_fieldName`
   - **Required Prefix:** `_`
   - **Capitalisation:** `camelCase`
4. Click **+** (add a rule) and fill in:
   - **Specification:** `Private or Internal Field`
   - **Required Style:** `_fieldName`
   - **Severity:** `Suggestion`

---

### Auto-Save Files When Visual Studio Loses Focus

1. **Tools** → **Options** → **Environment** → **Documents**
2. Enable **Automatically save files when Visual Studio loses focus**

---

## CORS Setup

Allows browser clients from different origins to call your API.

### .NET 6+ — `Program.cs`

```csharp
var builder = WebApplication.CreateBuilder(args);

const string MyCors = "MyCors";

builder.Services.AddCors(options =>
{
    options.AddPolicy(name: MyCors, policy =>
    {
        policy
            .AllowAnyOrigin()
            .AllowAnyHeader()
            .AllowAnyMethod();
    });
});

var app = builder.Build();

// Add before app.UseAuthorization()
app.UseCors(MyCors);
```

### .NET 5 and Below — `Startup.cs`

```csharp
// In the class body (before constructor)
private const string MyCors = "MyCors";

// ConfigureServices
services.AddCors(options =>
{
    options.AddPolicy(name: MyCors, builder =>
    {
        builder
            .AllowAnyOrigin()
            .AllowAnyHeader()
            .AllowAnyMethod();
    });
});

// Configure — add before app.UseAuthorization()
app.UseCors(MyCors);
```

> 📖 https://docs.microsoft.com/en-us/aspnet/core/security/cors
> 📖 https://code-maze.com/enabling-cors-in-asp-net-core/

---

### IIS — `web.config` CORS Header

If hosting behind IIS, add the CORS header directly in `web.config`:

```xml
<system.webServer>
  <httpProtocol>
    <customHeaders>
      <add name="Access-Control-Allow-Origin" value="*" />
    </customHeaders>
  </httpProtocol>
</system.webServer>
```

---

**← [[Git-Commands]]** | **[Home →](Home)**
<!-- **← [Git Commands](Git-Commands)** | **[Home →](Home)** -->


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