This page presents a list of steps for supporting a new feature. We focus on the most complex scenario - expanding all layers (i.e., the domain model, services, repositories, controllers, and tests) to introduce a completely new feature. At the end we discuss the simpler scenario of expanding an existing feature.

The guidelines assume that all modules required to support the feature are set up. If you need to create a new module, follow [Creating a new module](https://github.com/Clean-CaDET/tutor/wiki/Development-%E2%80%90-Creating-a-new-module).

Starting from the `src` folder, we observe:
- The `BuildingBlocks` directory, which contains the common classes used by most modules. When creating a new feature, we do not modify this directory.
- The `Modules` directory, which contains one subdirectory for each module. When defining a new feature, we focus on the subdirectory that defines the main module that supports the feature.
- The `Tutor.API` project, which contains Controller classes that invoke module services. When creating a new feature, we define the needed controller classes in this project.
- The `Tutor.Architecture.Tests` project, which contains automated tests that ensure the architectural conventions are adhered to. When introducing a new feature, we do not modify this project (but we run its tests).

**Important**: When in doubt on how to complete a specific step, consult existing code.

# Supporting completely new features

Before starting to work on the code, we must complete step 0 defined below. The steps that follow can be executed in any order when you gain experience with the solution's structure. However, we recommend following the listed order at first, as it adheres to TDD best practices and helps create a better feature design.

## 0. Decompose the envisioned feature into small user stories.

Depending on the starting requirement, the planned development might require creating a single endpoint that offers simple functionality, supporting CRUD operations for an entity or two, or building a sophisticated feature that serves multiple users and performs complex logic.

Before doing any coding, it is vital to decompose the work into small, end-to-end, chunks of functionality that a single user role can invoke. There are two considerations at this point:

1. If the work presumes complex domain logic, it is helpful to create an initial design of the domain model (which will eventually be placed in the `Module.Core.Domain` namespace) using a class diagram. The diagram should communicate how the envisioned model will support the planned feature.
2. If the work presumes novel technical concerns (e.g., security, communication with external systems), it is helpful to create a sequence diagram that starts at the coordinating service class (which will eventually be placed in the `Module.Core.UseCases` namespace) and explains the coordination between the domain objects and infrastructure services.

Regardless, we start development using the smallest and simplest user story to set up the end-to-end class interaction.

## 1. Generating a new feature
We created a simple code generator to support developing a new feature. Through an interactive console UI, it collects the following input information:
* The **ROLE** of the user that will invoke the new feature, used for positioning the Controller.
* The primary **MODULE** that will support the new feature, used for positioning most of the files.
* The **USE_CASE_GROUP** that the new feature expands, used for positioning most of the files.
* The **SERVICE_TYPE** (CRUD or basic), used for generating the starting code.
* The primary entity **NAME**, used for naming all files and code identifiers.

The output is a set of generated classes that are integrated into the project. These include the Controller, Dto, Service interface, Service implementation, Domain class, Repository interface (for basic services), Repository implementation (for basic services), Command tests, and Query tests.

The interactive script activated by running the command `python ./use-case.py` in the `scripts/codegen` folder. What follows is an image of the script in action.

[[/images/development/code-gen.png|"New feature code generator."]]

**Important**: The code generator should be used when all or most of the files are required by the new development. When you only need a few files from the list above (e.g., a new controller that will invoke an existing service or a few additional domain and DTO classes to expand an existing service) create the files manually.

After generating the code, there are a few manual steps that need to be performed to finalize the setup:

1. Open the `Tutor.MODULE.Core/Mappers` directory, find the most suitable mapper based on your domain class, and add the following lines of code:
   1. If the system serves the new entity (e.g., through HTTP GET requests), add `CreateMap<NAME, NAMEDto>();`
   2. If the system receives the new entity (e.g., through HTTP POST or PUT requests) add `CreateMap<NAMEDto, NAME>();`
2. Open the `Tutor.MODULE.Infrastructure` directory. Open the `MODULEStartup.cs` file to add dependency injection and:
   1. Expand the `SetupCore` method with `services.AddScoped<IInstructorService, InstructorService>();`
   2. Expand the `SetupInfrastructure` method with:
      1. `services.AddScoped(typeof(ICrudRepository<NAME>), typeof(CrudDatabaseRepository<NAME, MODULEContext>));` if the generated service is CRUD.
      2. `services.AddScoped<INAMERepository, NAMERepository>();` if the generated service is basic (not CRUD).
3. Open the `Tutor.MODULE.Infrastructure/Database` directory. Open the `MODULEContexts.cs` file to add a new DbSet using the code `public DbSet<NAME> NAMEs { get; set; }`.
4. Ensure the solution builds and fix any naming issues that might arise.

## 2. Write a new test case
Following TDD, we start with writing a test that will inevitably fail at first. The goal is to **ensure we understand what the requirement is** and specifically how the system should react to the user's action, what output and side effects it should produce based on the user's input.

Find the `Tutor.MODULE.Tests/Integration/USE_CASE_GROUP` directory and open either the newly generated Command or Query tests (based on the requirement).

### 2a. Writing a query test
Query tests are related to read operations, where we are not transforming the system, but asking it to answer a question. For example, a read operation includes getting a list of entities to display to the user. When writing query tests, perform the following steps:

1. Define the following starting code:
   ```csharp
   [Fact]
   public void TODO1()
   {
     // Arrange
     using var scope = Factory.Services.CreateScope();
     var controller = CreateController(scope);

     // Act
     var result = ((OkObjectResult)controller.TODO2.Result)?.Value as TODO3;

     // Assert
     result.ShouldNotBeNull();
     TODO4
   }
   ```
2. Replace TODO1 with a `snake_case` name for the test, which describes the expected system's capability that's being tested (e.g., `Gets_enrolled_learners`, `Counts_inactive_learners`, `Validates_enrollment_conclusion_request`).
3. Replace TODO2 with a method call. The Controller does not have the new method, and you can use the IDE to generate the method once you have a good name and a general idea regarding its parameters. The name should reflect the action that the user invokes. If the method requires input parameters, define them at the end of the arrange section.
4. Replace TODO3 with the return type. For simple services this will likely be the `NAMEDto`, `List<NAMEDto>`, or `PagedResult<NAMEDto>`.
5. Replace TODO4 with assertions that will validate the correctness of the `result` properties. As you think about what is expected from the system you can add new properties to NAMEDto directly in the test code and use the IDE to generate the properties in the class.

**Important**: We should take our time completing steps 2 through 5. The goal is to understand the requirement and, in the case of queries, the information the user is expecting from the system.

### 2b. Writing a command test
Command tests are related to operations that change the system's state (e.g., create, update, delete data, send notifications or emails). When writing command tests, perform the following steps:

1. Define the following starting code:
   ```csharp
   [Fact]
   public void TODO1()
   {
     // Arrange
     using var scope = Factory.Services.CreateScope();
     var controller = CreateController(scope);
     var dbContext = scope.ServiceProvider.GetRequiredService<StakeholdersContext>();

     // Act
     dbContext.Database.BeginTransaction();
     var result = ((OkObjectResult)controller.TODO2.Result).Value as TODO3;
     dbContext.ChangeTracker.Clear();

     // Assert - Response
     result.ShouldNotBeNull();
     TODO4
     // Assert - Database
     var storedEntity = dbContext.TODO5;
     storedEntity.ShouldNotBeNull();
     TODO6
   }
   ```
2. to 5. replace TODO1, TODO2, TODO3, and TODO4 following the guidelines from section 2a.
6. Replace TODO5 with a query that will retrieve any changed data from the database. If multiple entities are changed define additional variables as needed.
7. Replace TODO6 with assertions that will validate the correctness of the persisted information. Since you will be working with domain classes, add new properties as needed and use the IDE to define them in the class.

**Important**: We should take our time completing steps 2 through 7. The goal is to understand the requirement and, in the case of commands, the information the user is expecting the system to store.

## 3. Expanding `Tutor.MODULE_NAME.API`
TODO

## 4. Expanding `Tutor.MODULE_NAME.Core`
TODO

## 5. Expanding `Tutor.MODULE_NAME.Infrastructure`
TODO

## 6. Resolve any remaining TODO comments
Search and resolve.