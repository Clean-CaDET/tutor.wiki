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
The [Domain Model](#domain-model) provides a structure for knowledge and educational content based on the [KLI framework](https://github.com/Clean-CaDET/tutor/wiki/Glossary#knowledge-learning-instruction-framework), which couples educational materials to applicable skills that the learner should develop. The main building blocks of the domain model include:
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

Each assessment item type defines a related *submission* and *evaluation* type. The submission type defines the structure of the learner's answer to the assessment, while the evaluation defines the structure of the response made by the system, including the correctness level, hints, and feedback. For a more detailed analysis of assessment items review the [related KLI section](https://github.com/Clean-CaDET/tutor/wiki/Glossary#assessment-events-aes).

### Challenges and Custom AI Types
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

Understanding the challenge subsystem's design is useful for designing refactoring challenges. Furthermore, it is an example of how AIs can be extended to support arbitrary AI types. Essentially, expanding the Tutor with new AI types requires:
* Creating three classes, where one inherits the AI, one the Submission, and one the Evaluation base class.
* Creating an endpoint (Controller) which accepts submissions from a client-facing learning instrument (e.g., web component, tool plugin) and responds with an evaluation.
* Defining the client-facing learning instrument.

TODO: Rework below
## Populating Your Own Content Model
Currently, the platform offers [three clean code lectures in Serbian](https://github.com/Clean-CaDET/tutor/blob/master/src/Tutor.Infrastructure/Database/Scripts/all.sql), and a [a single lecture in English](https://github.com/Clean-CaDET/tutor/blob/master/src/Tutor.Infrastructure/Database/Scripts/all%20-%20ENG.sql).

By following the structure of the SQL script, educators can define their lectures and learning objects.

The [Learner Model](#learner-model) gathers everything we know about the learner – their activity, estimated skill proficiencies, cognitive characteristics, and personality traits. A significant part of the learner model is the *domain overlay* model that describes the interaction the learner has with the domain model.

- The [Analytics Services](#analytics-services) provide several features for instructors to examine their 
The [Instructor Model](#instructor-model) aggregates effective learning strategies and effectively delivers knowledge to its learner. It accomplishes this by examining who the learner is and determining the most suitable content it can offer. Finally, the [Progress Model](#progress-model) watches the leaner as they interact with the content and gathers data to update the learner model as it learns more about them.


1. The first communication flow supports the interactive learning use case, where a learner explores the educational content offered by the platform. Once the learner requests educational content, the progress model check if the learner already explored the requested content and if so, retrieves the content from the [Content Model](#content-model). Otherwise, it asks the instructor to create a suitable set of learning objects (1.1). The instructor examines the learner's profile (1.2) and finds the most suitable content from the available data (1.3).
2. By monitoring the learners' progress through the educational content, educators can better understand which lectures or learning objects need to be enhanced or reworked. Furthermore, by consulting with the Instructor Model, educators can identify which learner profiles are less supported, helping them prioritize new educational content development.
3. Finally, by monitoring an individual's progress, the Tutor learns more about the learner and can over time offer a better educational experience.



# Learner Model
The [learner model](https://github.com/Clean-CaDET/tutor/tree/master/src/Tutor.Core/LearnerModel) hosts information related to the user. This includes an estimate of the user's current knowledge (discovered through progress tracking, testing, and event sourcing) and their personality traits (discovered through behavior patterns and grading of learning objects).

### VARK
Currently, the platform supports the [VARK](https://vark-learn.com/) learning preferences, modeling the visual, aural, read/write, and kinesthetic scores of the learner. Upon registration, the learner submits their VARK score, which enables the Instructor model to offer the most suitable objects based on these preferences.

# Instructor Model
The glue that defines the Tutor's output is the [instructor model](https://github.com/Clean-CaDET/platform/tree/master/src/Tutor.Core/InstructorModel/Instructors), where we use recommender systems to build knowledge nodes of learning objects that best suit the user. The knowledge-based RS contains rules for constructing knowledge nodes following effective learning strategies (i.e., _[Make it Stick](https://www.amazon.com/Make-Stick-Science-Successful-Learning/dp/0674729013)_) and adhering to learning preferences (i.e., the VARK model).

To support a flexible design that can be easily expanded, the recommenders are defined behind the IInstructor interface. Multiple instructors are coordinated by the HybridInstructor class that also implements this interface.

# Progress Model
The [progress model](https://github.com/Clean-CaDET/platform/tree/master/src/Tutor.Core/ProgressModel) tracks the learner's progress while interacting with the Smart Tutor. It collects data that helps educators better define the learner's preferences and assess the overall quality of their learning objects. This includes:
* The learner's feedback on particular learning objects. For example, when one student always downgrades images, they probably dislike this medium for delivering knowledge. On the other hand, when a particular image is downgraded by most students, it is probably of low quality and should be reworked.
* The learner's submissions to interactive learning objects (i.e., questions, arrange tasks, challenges). Such data helps educators identify challenging and trivial questions based on the success rate, as well as the particular learner's perseverance (e.g., a learner that tries a challenge many time before viewing a solution).
* The learner's progress through the knowledge nodes, identifying what the learner completed and what they have yet to access.