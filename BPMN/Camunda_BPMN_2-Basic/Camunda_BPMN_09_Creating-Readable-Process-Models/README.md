# BPMN - Creating Readable Process Models

- [BPMN - Creating Readable Process Models](#bpmn---creating-readable-process-models)
  - [1. Introduction](#1-introduction)
    - [1.1 Why use modeling guidelines?](#11-why-use-modeling-guidelines)
    - [1.2 Naming elements](#12-naming-elements)
    - [1.3 Modeling symmetrically](#13-modeling-symmetrically)
  - [2. Exercise 1 - Rebuild an asymmetrical model](#2-exercise-1---rebuild-an-asymmetrical-model)
  - [3. BPMN Modeling Best Practices](#3-bpmn-modeling-best-practices)
    - [3.1 Modeling from Left to right](#31-modeling-from-left-to-right)
    - [3.2 Creating readable sequence flows](#32-creating-readable-sequence-flows)
  - [4. Exercise 2 - Help the team](#4-exercise-2---help-the-team)
  - [5. Key Takeaways](#5-key-takeaways)

## 1. Introduction

### 1.1 Why use modeling guidelines?

BPMN offers flexibility in how you model processes, but that freedom can lead to **confusing or inconsistent models**, especially when many stakeholders are involved.

BPMN modeling guidelines:

- They create a shared set of rules and conventions for creating and interpreting models.
- They streamline modeling and reduce errors, saving time and effort.
- They help teams collaborate and communicate more effectively.

### 1.2 Naming elements

The clarity and meaning of a process is often only as good as its labels.  For this reason, it's important to follow best practice guidelines to ensure element names are clear and easy to understand for all process users.

> [!Note]
> "Names" and "labels" are used interchangeably in this course, but they both describe the text that is used to refer to a specific element within a BPMN process.

Best practices for naming elements:

| Best Practice | Detail |
| --- | --- |
| ✅ Use naming conventions | Naming conventions are important because they ensure consistency, clarity, and effective communication across all stakeholders in a project. By using [BPMN element naming conventions](https://docs.camunda.io/docs/components/best-practices/modeling/naming-bpmn-elements/), process users are consistently informed of the business semantics. |
| ✅ Use sentence case | This is standard capitalization of an English sentence (first letter is uppercase and subsequent letters are lowercase), with exceptions for proper nouns and acronyms. |
| 🚫 Avoid technical jargon | Write clearly. Avoid using purely technical terms when naming activities or other BPMN symbols, or names of coding artifacts like classes, methods, technical services, or purely technical systems. These are not always clear to every reader. |
| 🚫 Avoid abbreviations | Abbreviations (especially company-specific abbreviations) are not always clear to every reader, so it's best to avoid them completely. If you absolutely must use them, explain them within brackets in the model, by text annotation, or in a glossary. |
| 🔍 Focus on the business perspective | Naming elements from a specific business perspective ensures that all stakeholders, including non-technical audience members, can understand the process being modeled. For example, naming an event "Invoice paid" provides clear context about the state of the invoice, whereas a broader term like "Invoice processed" lacks specificity and can lead to misunderstandings. |

- Tasks: Name a task using an **object** and a **verb in the infinitive**. By doing this, you consistently describe what to do with an object. Try to be specific about what happens in the activity from a business perspective; avoid broad and general verbs like "handle", "process", etc.
- Events: Name an event using an **object** and a **verb reflecting a state**. Always try to describe the state an object is in when the process is about to leave the event ("Draft reviewed", "Job announced"). If this naming approach doesn't work for a given use case, then precisely describe the business semantics for when the process is about to leave the event ("15 minutes", "Draft to be reviewed").
- Data-based Gateways: Label a data-based exclusive gateway with a question ("Invoice correct?"). Label the outgoing sequence flows with the conditions they are executed under. Formulate the conditions as answers to the question posed at the gateway ("Yes", "No").

Below is one example: [elements-naming.bpmn](bpmn/elements-naming.bpmn)

![elements-naming](img/elements-naming.png)

- Start event named "New Facebook post written":
  - How to name a start event: Describe the business state the process or domain object is currently in. This informs the reader of how the process is triggered
  - In this process: the start event is triggered when a new Facebook post is written.
- Activity (task) named "Review post" (including tasks and subprocesses (both collapsed and expanded)):
  - How to name an activity: Use a verb to describe the action that will take place. This informs the reader of the work to be carried out.
  - In this process: A user task (activity) informs the reader that the Facebook post needs to be reviewed before it is published.
- Data-based gateway named "Post approved?":
  - How to name a data-based gateway: Pose a question and describe the conditions under which the process continues along the outgoing flows.
  - In this process: The process flow will change depending on whether the post is approved or not.
- Boundary event named "Facebook post duplicated":
  - How to name a boundary event: Clearly express the case(s) in which a process execution might follow an exceptional path.
  - In this process: The boundary event contains an exceptional path for duplicate Facebook posts. If the post is determined to be a duplicate, it will be sent back to the “Review post” task.
- End event named "Facebook post rejected":
  - How to name an end event: Characterize the end result of the process from a business perspective.
  - In this process: There are two end events: one for if the post is published, and another for if the post is rejected.

### 1.3 Modeling symmetrically

Modeling symmetrically makes comprehension easier because it improves readability: [symmetrically.bpmn](bpmn/symmetrically.bpmn).

![symmetrically](img/symmetrically.png)

Compare between Asymmetrical Model and Symmetrical Model:

**Symmetrical Model:** is a better option as

- The left-to-right flow mirrors the natural reading pattern (Western audiences)
- The process is visually clear and balanced, which makes comprehension easier
- Process users can quickly grasp the sequence of actions and decisions

BPMN file: [compare-symmetrical.bpmn](bpmn/compare-symmetrical.bpmn)

![compare-symmetrical](img/compare-symmetrical.png)

**Asymmetrical Model:** problems are

- This diagram flow is confusing and difficult to follow.
- The intended logic and relationship between process steps is unclear.
- It's hard to visually track and understand the sequence of tasks and decisions.

BPMN file: [compare-asymmetrical.bpmn](bpmn/compare-asymmetrical.bpmn)

![compare-asymmetrical](img/compare-asymmetrical.png)

> Remember, symmetry is about clarity. Keep your models balanced and aligned so users can follow the process at a glance.

## 2. Exercise 1 - Rebuild an asymmetrical model

Starting BPMN: [exercise-1-rebuild-diagram.bpmn](bpmn/exercise-1-rebuild-diagram.bpmn)

Mine practice: [exercise-1-rebuild-diagram_mine.bpmn](bpmn/exercise-1-rebuild-diagram_mine.bpmn)

Solution: [exercise-1-rebuild-diagram-solution.bpmn](bpmn/exercise-1-rebuild-diagram-solution.bpmn)

## 3. BPMN Modeling Best Practices

### 3.1 Modeling from Left to right

Modeling from left to right aligns with the natural way most people (Western audiences) read and interpret information, making BPMN diagrams more intuitive and easier to understand.

The left to right modeling orientation helps with:

- **Logically organizing** the sequence of events and decisions.
- **Facilitating** a smoother flow of information that mirrors common reading patterns.
- **Improving** the comprehension and effectiveness of process models.

It's intuitive, easy to understand and organizes elements logically.

### 3.2 Creating readable sequence flows

Clear sequence flows allow anyone viewing the process—whether they're a business stakeholder, developer, or process analyst—to easily follow the logic and progression of activities.

To ensure that your sequence flows are easy to read and understand, make sure that they:

- ✅ Go along with the reading direction: Flows should go along with the direction of the process model - left to right (or top to bottom).
  - 🚫Avoid flows that go against the reading direction. There shouldn't be any outgoing flows on the left, or incoming flows on the right, of any symbol.
- ✅ Are visible on a single page: Sequence flows should all be visible on a single page so that the reader doesn't have to scroll.
  - 🚫 Don't extend sequence flows beyond the page, as this makes it harder to understand what the lines mean. Instead, use link events to connect points which are not on the same page or screen anymore.

## 4. Exercise 2 - Help the team

Scenario:

- You are a process analyst at a bustling tech company. The company is renowned for its innovative software solutions. Amidst the fast-paced environment, the team has been struggling with inefficiencies and miscommunications, largely due to the unclear documentation of business processes.
- The latest project, a critical software update, faces delays and the root cause traces back to a poorly designed BPMN diagram that is hard to read and inconsistently modeled. Your task is to rescue the project from further delays.

Task: optimize [exercise-2-help-team.bpmn](bpmn/exercise-2-help-team.bpmn)

Mine practice: [exercise-2-help-team_mine.bpmn](bpmn/.)

![exercise-2-help-team_mine](img/exercise-2-help-team_mine.png)

Solution file: [exercise-2-help-team-solution.bpmn](bpmn/exercise-2-help-team-solution.bpmn)

## 5. Key Takeaways

- Guidelines provide a framework and orientation to create clear, effective models.
- Labeling elements will consistently inform the reader of the business semantics.
- Naming conventions provide consistency, clarity, and effective communication.
- Modeling symmetrically from left to right makes BPMN diagrams more intuitive and easier to understand.

---

Last updated at 2026-12-20