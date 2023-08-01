When starting work on the Tutor platform, there are several preparatory steps that need to be performed:
1. Install the required technologies, which include:
   1. .NET 7 and a suitable IDE (Visual Studio 2022 is recommended with the ReSharper plugin).
   2. Angular CLI for the front-end application.
   3. PostgreSQL.
2. Clone the repositories:
   1. The back-end repository found [here](https://github.com/Clean-CaDET/tutor/).
   2. The front-end repository found [here](https://github.com/Clean-CaDET/platform-tutor-ui-web).
3. Setup the database, which includes:
   1. Creating a database whose name matches the connection strings defined in `Tutor.BuildingBlocks.Infrastructure/Database/DbConnectionStringBuilder`.
   2. Creating the initial schemas through PgAdmin using the following commands:
   ```
   CREATE SCHEMA "stakeholders";
   CREATE SCHEMA "courses";
   CREATE SCHEMA "knowledgeComponents";
   CREATE SCHEMA "learningUtils";
   ```
   3. Running the following commands in the package manager console:
   ```
   Add-Migration -Name Init -Context StakeholdersContext -Project Tutor.Stakeholders.Infrastructure -StartupProject Tutor.API
   Update-Database -Context StakeholdersContext -Project Tutor.Stakeholders.Infrastructure -StartupProject Tutor.API

   Add-Migration -Name Init -Context CoursesContext -Project Tutor.Courses.Infrastructure -StartupProject Tutor.API
   Update-Database -Context CoursesContext -Project Tutor.Courses.Infrastructure -StartupProject Tutor.API

   Add-Migration -Name Init -Context KnowledgeComponentsContext -Project Tutor.KnowledgeComponents.Infrastructure -StartupProject Tutor.API
   Update-Database -Context KnowledgeComponentsContext -Project Tutor.KnowledgeComponents.Infrastructure -StartupProject Tutor.API

   Add-Migration -Name Init -Context LearningUtilsContext -Project Tutor.LearningUtils.Infrastructure -StartupProject Tutor.API
   Update-Database -Context LearningUtilsContext -Project Tutor.LearningUtils.Infrastructure -StartupProject Tutor.API
   
   ```