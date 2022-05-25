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

From left to right, the diagram showcases the primary actors interacting with the Tutor, the user interfaces, the application services, the core models, and the notable data stores. We first describe the core models of the Tutor as the other layers are built around this core.

# Core Models

## Domain Model
The Domain Model(TODO: Link) provides a structure for knowledge and educational content based on the [KLI framework](https://github.com/Clean-CaDET/tutor/wiki/Glossary#knowledge-learning-instruction-framework), which couples educational materials to applicable skills that the learner should develop. The main building blocks of the domain model include:
* The knowledge unit (KU), which represents a cohesive set of knowledge components focused around a learning goal (e.g., as defined by Bloom's Taxonomy).
* The knowledge component (KC), which represents a skill that the learner should master. These skills can be composed into a hierarchy, where the learner should master the child skills before attempting to master the parent skill.
* The instructional item (II), a learning object that presents information, explanations, examples, etc. with the goal of facilitating skill development.
* The assessment item (AI), a learning object whose purpose is to verify that the learning occurred and a skill is mastered.

The following diagram showcases the main building blocks of the domain model and their relationship.

[[/images/architecture/domain-class-model.png|"Overview of the Domain Model"]]

## Knowledge Units and Components
A KU is defined as a set of closely-related skills (i.e., KCs). As an example, a KU for the code quality topic of "Meaningful Names" might consists of multiple KCs that examine the different aspects of meaningful names, including KCs dedicated to:
1. Respecting team conventions when naming code identifiers.
2. Removing noise words that are generic or introduce cognitive load without enhancing meaning.
3. Using terminology from the problem domain in the part of the codebase that models the domain.

For more examples, we provide a set of KCs for two units on a [dedicated page](https://github.com/Clean-CaDET/tutor/wiki/Sample-Knowledge-Components). KCs are defined through the learning engineering practice of knowledge modeling. For more details on KCs and knowledge modeling review the [related section on the KLI page](https://github.com/Clean-CaDET/tutor/wiki/Glossary#knowledge-components-kcs). Notably, our domain model includes the hierarchy relationship between KCs, but does not explicitly model the prerequisite relationship.

## Instructional and Assessment Items
The learner interacts with learning objects (i.e., instructional and assessment items) through **learning instruments** (TODO: Ref to Web UI). Each learning instrument defines the format of the learning object and the interaction pattern (i.e., UI component) expected of the learner. For example, instructional items present content in some format (e.g., *markdown text* or *video*), while assessment items estimate skill development by presenting a problem and evaluating the learner's submission (e.g., *multiple-response questions* or *short answer question*).

Currently supported instructional item types include: Markdown snippet, Image, and Video. The Markdown is the most flexible as it provides a way to present text, code, and inlined images and videos. The separate Image and Video types enable more fine-grained features (e.g., zooming in) than their markdown equivalents.

Currently supported assessment item types include:
* Multiple-response questions, where a learner selects zero, one or more correct statements and receives feedback for each statement.
* Short-answer questions, where a learner writes zero, one or more comma-separated words.
* Arrange tasks, where a learner distributes elements into different categories and receives feedback for each element on why it belongs to a specific category.
* Refactoring challenges, where a learner augments starting code to enhance its quality and receives hints for further improvement.

Each assessment item type defines a related *submission* and *evaluation* type. The submission type defines the structure of the learner's answer to the assessment, while the evaluation defines the structure of the response made by the system, including the correctness level, hints, and feedback. For a more detailed analysis of assessment items review the [related KLI section](https://github.com/Clean-CaDET/tutor/wiki/Glossary#assessment-events-aes).

### Refactoring Challenges
Challenges(TODO: Link) are assessment item types for developing procedural knowledge for code refactoring. We currently support a plugin for Visual Studio and [Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=CleanCaDET.clean-cadet) through which the learner can solve challenges hosted [here](https://github.com/Clean-CaDET/challenge-repository).

The following communication diagram illustrates the basic flow. Notably the major steps are the same for all the AI types, where the difference is in the details of the 2nd step.

[[/images/architecture/challenge-communication-model.png|"Challenge Flow"]]

The very beginning entails loading the challenge code and refactoring it according to the assessment's instructions.
1. Once the Tutor receives a submission, it delegates it to the Knowledge Component Mastery object in the Learner Model. This object tracks all actions the learner makes while interacting with a KC, such as viewing IIs or answering an AI.
2. From here the submission is passed to the related challenge object, which encapsulates the logic for evaluating a submission.
    1. It does this by first processing the submitted source code into our [Code Model](https://github.com/Clean-CaDET/platform/wiki/Module-Code-Model) with the aid of the Roslyn API. Our code model contains information useful for quality analysis, such as identifier names, the connections between code elements, and values for various metrics.
    2. Next, it applies a set of fulfillment strategies that analyze the code’s cleanliness, like rules that check metric thresholds.
    3. Each violated rule introduces a hint to the hint directory, which is sent back learner to assist them in improving the submission.
3. The system updates the mastery and the submission along with the evaluation is saved to an event store.
4. The system delivers the evaluation, which is displayed in the IDE Plugin.

### Defining Custom AI Types
The refactoring challenge subsystem is a useful example of how AIs can be extended to support arbitrary AI types. Essentially, expanding the Tutor with new AI types requires:
1. Creating three classes, where one inherits the AI, one the Submission, and one the Evaluation base class.
2. Creating an endpoint (Controller) which accepts the newly-defined submission from a client-facing learning instrument (e.g., web component, tool plugin) and responds with the newly-defined evaluation.
3. Defining the client-facing learning instrument that targets the newly-defined endpoint.

## Learner Model
The Learner Model(TODO: Link) gathers everything we know about the learner. A significant part of the learner model is the *domain overlay* model that describes the interaction the learner has with the domain model, including interactions with the educational content (e.g., viewing instructional items, answering assessment items) and an estimate of their skill mastery.

### Knowledge Component and Assessment Item Masteries
When a learner is enrolled into a unit, the system builds a set of empty knowledge component (KCM) and assessment item masteries (AIM) for each KC and AI related to the unit.

The AIM tracks the maximum correctness of the learner's submissions, the last submission time, and number of attempts.

The KCM aggregates all the learner's interactions with the related KC and its IIs and AIs. It collects various lifecycle events, including:
* When a learner initiates or abandons a learning session.
* Access to IIs and AIs.
* Submissions and evaluations for a particular AI.
* Help seeking actions, like asking for hints or a solution to a refactoring challenge.

The full list of events is displayed in the diagram below.


* The [Analytics Services](#analytics-services) provide several features for instructors to examine their 
The [Instructor Model](#instructor-model) aggregates effective learning strategies and effectively delivers knowledge to its learner. It accomplishes this by examining who the learner is and determining the most suitable content it can offer. Finally, the [Progress Model](#progress-model) watches the leaner as they interact with the content and gathers data to update the learner model as it learns more about them.