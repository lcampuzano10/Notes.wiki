## Creating the Project
### Creating the Net core Project
1. Open Visual Studio
2. Select what you want, API, Console Application, Blazor or others
3. Add a name and a location to the project


### When creating a WebAPI (Mminimal API)
1. First need to create a Folder to add all the Services in one place, see ***[StepsToCreateExtensionServices](StepsToCreateExtensionServices)***
2. Then need to Install and configure **Serilog**, for logging errors, see ***[StepsToAddSerilog](StepsToAddSerilog).***
3. If need to add data to the database, create Entities, DbContext and ConnectionString, see ***[StepsToAddEFCore](StepsToAddEFCore)***
4. Also create Services and Repositories to use with the DbContext, see ***[StepsToCreateAProject](StepsToCreateAProject)***
5. Create Mapping using explicit Dto conversion if not possible or want to use Mapster and add it to the Services classes, see ***[StepsToCreateMappingBetweenObjAndDto](StepsToCreateMappingBetweenObjAndDto)***
6. Create Endpoints using static RouteGroupBuilder and RouteBuilderExtension static class, see ***[StepsToCreateMinimalEndpoints](StepsToCreateMinimalEndpoints)***
7. Create Error Handling Middleware, see ***[StepsToAddErrorHandlingMiddleware](StepsToAddErrorHandlingMiddleware)***
8. Create Validation using FluentValidation for Create and Update on any service