The Clean CaDET Tutor hosts the educational aspect of the [Clean CaDET project](https://clean-cadet.github.io/). It consists of several modules, collaborating to support instructors and learners in a series of intelligent tutoring use cases.

The Tutor supports instructors in:

1. Knowledge and skill modeling and digital educational content creation.
2. Registering, grouping, and enrolling learners to access educational content.
3. Analyzing the progress of a learner group.
4. Analyzing the statistics related to a skill or piece of educational content.

The Tutor supports learners in:

1. Optimizing the time spent developing a skill and interacting with a piece of educational content to avoid over-practice and under-practice.

The following diagram illustrates the main building blocks of the Clean CaDET Tutor.
[[/images/architecture/tutor-architecture.png|"Overview of the Clean CaDET Tutor conceptual architecture"]]

From left to right, the diagram showcases the primary actors interacting with the Tutor, the user interfaces, the application services, the core models, and the notable data stores.

# Core Models
We built the Tutoring system around the core models listed in this section. Most of the our research is dedicated to understanding and enhancing these models.
## Domain Model
The Domain Model(TODO: Link) provides a structure for knowledge and educational content based on the [KLI framework](https://github.com/Clean-CaDET/tutor/wiki/Glossary#knowledge-learning-instruction-framework), which couples educational materials to applicable skills that the learner should develop.

The **[following page](https://github.com/Clean-CaDET/tutor/wiki/Core-Domain-Model)** describes our Domain Model, its building blocks and their relationships in more detail.

## Learner Model
The Learner Model(TODO: Link) gathers everything we know about the learner. A significant part of the learner model is the *domain overlay* model that describes the interaction the learner has with the domain model, including interactions with the educational content (e.g., viewing instructional items, answering assessment items) and an estimate of their skill mastery.

The **[following page](https://github.com/Clean-CaDET/tutor/wiki/Core-Learner-Model)** describes our Learner Model, its building blocks and their relationships in more detail.

# Supporting Models
The models listed here represent parts of the problem domain that support our core models, but do not present significant advances or introduce any novelty.

## Enrollment Model
The Enrollment Model (TODO: Link) is a simple, supporting structure tasked with gathering learners into groups. The groups provide a useful mechanisms for instructors to view the learners progress against their peers and to understand which skills the groups has trouble with.

# Application Services
The Tutor's application services coordinate the core and supporting models and technological features (e.g., repositories) to provide complete use cases to the users.

## Learning Services
Most of the complexity related to the learner's interaction with the Tutor is stored in the Learner Model. The Learning Services present a thin layer between the user interface and the core models and are of little interest.

## Analytics Services 
The Analytics Services provide several visualizations for instructors to analyze the interaction between the learners and the educational content. These analytics include:
* Viewing the KCM events across all KCs and learners.
* Viewing statistical information derived from events tied to specific KCs. This includes answering questions like:
  - How many learners started interacting with a KC?
  - How many learners went through (completed) all the educational content tied to a KC?
  - How many learners mastered (passed) a KC?
  - What is the learners' time to completion, visualized through a box plot?
  - What is the learners' time to mastery, visualized through a box plot?
* Viewing the progress of a group of learners for a specific unit, where the questions from the previous (KC-related) bullet are now asked from the individual learner's perspective.

## Authoring Services
TODO: Explain excel parsers.

# User Interfaces
The repository that hosts these wiki pages contains code for the application services and the core models. The user interfaces interacting with this back-end part of the system are part of different repositories. Here we briefly discuss them.

## Learning and Analytics Web UI
Learners access most of the educational content through a browser front-end application, hosted in [a dedicated code repository](https://github.com/Clean-CaDET/platform-tutor-ui-web). This application also offers analytics tools for instructors.

## Visual Studio Code Plugin
Learners complete refactoring challenges by using their IDE (specifically Visual Studio Code) and our plugin for this environment. The plugin's code can be found [https://github.com/Clean-CaDET/platform-plugin-vscode](here).