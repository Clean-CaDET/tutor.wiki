This page presents a list of steps for supporting a new feature. We focus on the most complex scenario - expanding all layers (i.e., the domain model, services, repositories, controllers, and tests) to introduce a completely new feature. At the end we discuss the simpler scenario of expanding an existing feature.

The guidelines assume that all modules required to support the feature are set up. If you need to create a new module, follow [Creating a new module](https://github.com/Clean-CaDET/tutor/wiki/Development-%E2%80%90-Creating-a-new-module).

Starting from the `src` folder, we observe:
- The `BuildingBlocks` directory, which contains the common classes used by most modules. When creating a new feature, we do not modify this directory.
- The `Modules` directory, which contains one subdirectory for each module. When defining a new feature, we focus on the subdirectory that defines the main module that supports the feature.
- The `Tutor.API` project, which contains Controller classes that invoke module services. When creating a new feature, we define the needed controller classes in this project.
- The `Tutor.Architecture.Tests` project, which contains automated tests that ensure the architectural conventions are adhered to. When introducing a new feature, we do not modify this project (but we run its tests).

**Important**: When in doubt on how to complete a specific step, consult existing modules.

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
* The **role** of the user that will invoke the new feature, used for positioning the Controller.
* The primary **module** that will support the new feature, used for positioning most of the files.
* The **use case group** that the new feature expands, used for positioning most of the files.
* The **type of service** (CRUD or basic), used for generating the starting code.
* The primary **entity name**, used for naming all files and code identifiers.

The output is a set of generated classes that are integrated into the project. These include the Controller, Dto, Service interface, Service implementation, Domain class, Repository interface (for basic services), Repository implementation (for basic services), Command tests, and Query tests.

The interactive script activated by running the command `python use-case.py` in the `scripts/codegen` folder. What follows is an image of the script in action.



## 1. Defining `Tutor.API` controllers
We create a controller class that will handle requests from the client application. First we identifying where to place the new controller and then we introduce the starting code. We adhere to the following algorithm:
1. Identify which user role will invoke the controller and open the related subdirectory.
2. Identify which use case group the new functionality best fits in and open the related subdirectory.
   1. If the new feature aims to support completely new use cases, we create a new folder.
   2. If the existing folder has many classes, consider creating a subdirectory that can group a part of the controllers around a logical subset of use cases.
3. With the folder chosen, select a suitable `NAME` and create a `NAMEController.cs` file. Inside, place the following starting code:
   ```csharp
   [Authorize(Policy = "ROLEPolicy")]
   [Route("api/ROUTE")]
   public class NAMEController : BaseApiController
   {
   
   }
   ```
   where we replace the `ROLE`, `ROUTE`, and `NAME` with suitable strings.
4. Add a single endpoint with the following code:
   ```csharp
   [HTTP_METHOD]
   public ActionResult<OUTPUT_DTO> METHOD_NAME(INPUT_DTO)
   {
       Result result = null;
       return CreateResponse(result);
   }
   ```
   and select an HTTP_METHOD and define a METHOD_NAME that make sense.
5. Design the `OUTPUT_DTO` and `INPUT_DTO` data structure. This step is often easier said than done, as it requires understanding the requirement fully. If unsure, ask yourself:
   1. Where is the user located in the front-end application when invoking this endpoint? The answer reveals what the front-end can easily send.
   2. What does the user expect to see when the endpoint responds? The answer reveals the structure of the `OUTPUT_DTO`.
   3. What does the system need to deliver `OUTPUT_DTO`, that the front-end can provide without much trouble (based on question 1)? The answer reveals the structure of the `INPUT_DTO`.
6. Unless `OUTPUT_DTO` or `INPUT_DTO` are primitive types (e.g., `int id`), create the needed classes. At this point the classes can be set next to the `Controller` class and we will move them later in the process.

## 2. Defining initial `Tutor.MODULE_NAME.Tests` integration tests.
Following TDD, the next step is to verify our requirements, `OUTPUT_DTO`, and `INPUT_DTO` understanding by writing integration tests using the following algorithm:

1. Identify which module will primarily satisfy the new endpoint. Open its `Tests\Integration\USE_CASE_GROUP` folder.
2. Define a new test class with the following code:
   ```csharp
   [Collection("Sequential")]
   public class CLASS_NAMETests : BaseMODULE_NAMEIntegrationTest
   {
       public CLASS_NAMETests(MODULE_NAMETestFactory factory) : base(factory) { }


       private CLASS_NAMEController CreateController(IServiceScope scope, string id)
       {
           return new CLASS_NAMEController()
           {
               ControllerContext = BuildContext(id, "USER_ROLE")
           };
       }
   }
   ```
   and replace the `CLASS_NAME`, `MODULE_NAME`, and `USER_ROLE` to match the intent.
The 

## 3. Expanding `Tutor.MODULE_NAME.API`
TODO

## 4. Expanding `Tutor.MODULE_NAME.Core`
TODO

## 5. Expanding `Tutor.MODULE_NAME.Infrastructure`
TODO
