This page presents a list of steps for creating a new component module and introducing it to the current Tutor architecture. Here we only discuss how to setup the initial module projects and directories and do not examine how to introduce new classes that satisfy use cases. We discuss use case fulfillment in 
[Optional] tags indicate circumstances that can change the default steps.

Starting from the `src` folder, we observe:
- The `BuildingBlocks` directory, which contains the common classes used by most modules. When introducing a new module, we do not modify this directory.
- The `Modules` directory, which contains one subdirectory for each module. When introducing a new module, we create a new subdirectory here (described in section 1).
- The `Tutor.API` project, which contains Controller classes that invoke module services. When introducing a new module, we create new controllers in this project (described in section 6).

## 1. Creating the module subdirectory
First we create a subdirectory with a descriptive name that defines the module. Inside the subdirectory we define the following C# projects:
1. `Tutor.MODULE_NAME.API` class library. The project has a dependency on `Tutor.BuildingBlocks.Core`.
2. `Tutor.MODULE_NAME.Core` class library. The project has a dependency on `Tutor.MODULE_NAME.API`.
3. `Tutor.MODULE_NAME.Infrastructure` class library. The project has a dependency on `Tutor.MODULE_NAME.Core` and `Tutor.BuildingBlocks.Infrastructure`.
4. `Tutor.MODULE_NAME.Tests` xUnit test project. The project has a dependency on `Tutor.API` and `Tutor.BuildingBlocks.Tests`.

[Optional] We can merge projects 1, 2, and 3 into a single class library for modules with simple domain models and supported functionality.

## 2. Populating `Tutor.MODULE_NAME.API`
This project defines interfaces for services supported by the module and the DTO classes that are accepted or returned by these interfaces. Inside the project we define the following directories:
1. `Dtos` contains the DTO class definitions.
2. `Interfaces` contains subdirectories that group interface definitions. Each subdirectory is named after a group of use cases supported by the module.

[Optional] We can further segregate the `Dtos` directory When a module has a complex domain model and many DTO classes. The subdirectory names will likely match the subdirectories in `Tutor.MODULE_NAME.Core/Domain` directory.

## 3. Populating `Tutor.MODULE_NAME.Core`
This project defines service implementations and the module's domain model. Inside the project we define the following directories:
1. `Domain` contains classes that make up the domain model.
2. `Mappers` contains `AutoMapper` profile definitions used to map domain model objects to DTOs and vice-versa.
2. `Mappers` contains subdirectories that group interface definitions. Each subdirectory is named after a group of use cases supported by the module.