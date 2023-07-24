This page presents a list of steps for supporting a new use case. We point out which steps are not needed when supporting a new use case using existing classes. The guidelines assume that all modules required to support the use case are set up. If you need to create a new module, follow [Creating a new module](https://github.com/Clean-CaDET/tutor/wiki/Development:-Creating-a-new-module)).

Starting from the `src` folder, we observe:
- The `BuildingBlocks` directory, which contains the common classes used by most modules. When supporting a new use case, we do not modify this directory.
- The `Modules` directory, which contains one subdirectory for each module. When expanding a module's capabilities, we focus on the subdirectory that defines that module.
- The `Tutor.API` project, which contains Controller classes that invoke module services. When supporting a new use case, we define the needed controller classes in this project.

The following steps can be executed in any order. However, we recommend following the listed order, which adheres to TDD practices and has proven useful for creating a better solution design.

## 1. Expanding `Tutor.MODULE_NAME.API`
TODO

## 2. Defining `Tutor.API` controllers
TODO

## 3. Defining `Tutor.MODULE_NAME.Tests` integration tests.
TODO

## 4. Expanding `Tutor.MODULE_NAME.Core`
TODO

## 5. Expanding `Tutor.MODULE_NAME.Infrastructure`
TODO
