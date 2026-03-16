<!-- ## Creating the Project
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
8. Create Validation using FluentValidation for Create and Update on any service -->


# Creating a .NET Project

This guide describes how to create a new .NET project and the recommended steps for configuring a Web API project using a structured architecture.

---

## Overview

This document walks through the process of:

- Creating a new .NET project
- Configuring a Web API using the Minimal API approach
- Setting up core infrastructure components such as logging, database access, services, and validation

---

## Creating a .NET Project

### Using Visual Studio

1. Open **Visual Studio**.
2. Select **Create a New Project**.
3. Choose the project type you want to create:
   - ASP.NET Core Web API
   - Console Application
   - Blazor Application
   - Class Library
4. Click **Next**.
5. Enter the following information:
   - **Project Name**
   - **Location**
   - **Solution Name**
6. Click **Create**.

---

## Configuring a Web API (Minimal API)

After creating a Web API project, follow the steps below to configure the application using the recommended architecture.

---

### 1. Create Service Registration Extensions

Create a folder to contain extension methods responsible for registering services used by the application.

See:

[[StepsToCreateExtensionServices]]

---

### 2. Configure Logging with Serilog

Install and configure **Serilog** to enable structured logging and centralized error tracking.

See:

[[StepsToAddSerilog]]

---

### 3. Add Database Support (EF Core)

Add database support by implementing the following:

- Entity models
- Application `DbContext`
- Database connection string configuration

See:

[[Add-EF-Core]]

---

### 4. Implement Repositories and Services

Create repository and service layers to manage data access and business logic.

Typical responsibilities:

- **Repositories** → Data access operations
- **Services** → Business logic and orchestration

See:

[[Create-Repositories-And-Services]]

---

### 5. Configure Object Mapping

Create mappings between domain objects and DTOs. This can be done using:

- Manual mapping
- A mapping library such as **Mapster**

See:

[[StepsToCreateMappingBetweenObjAndDto]]

---

### 6. Create Minimal API Endpoints

Endpoints should be implemented using:

- `RouteGroupBuilder`
- Extension methods for route registration

This approach keeps `Program.cs` clean and modular.

See:

[[StepsToCreateMinimalEndpoints]]

---

### 7. Add Error Handling Middleware

Implement centralized error handling middleware to capture and format exceptions consistently across the API.

See:

[[Add-Error-Handling-Middleware]]

---

### 8. Add Validation

Use **FluentValidation** to validate request models for:

- Create operations
- Update operations

Validation should be applied before executing service logic to ensure data integrity.

---

## Related Documentation

- [[Add-EF-Core]]
- [[Create-Repositories-And-Services]]
- [[Add-Error-Handling-Middleware]]
- [[Git-Commands]]
- [[Markdown-Guide]]

---

_Last updated manually when major documentation changes occur._
