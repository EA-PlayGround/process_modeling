# BPMN - Participants

Course URL: https://academy.camunda.com/path/bpmn-lp/bpmn-participants

- [BPMN - Participants](#bpmn---participants)
  - [1. Introduction to Participants](#1-introduction-to-participants)
    - [1.1 Pool](#11-pool)
    - [1.2 Lanes](#12-lanes)
  - [2. What is a Pool?](#2-what-is-a-pool)
  - [3. What are Lanes?](#3-what-are-lanes)
  - [4. Strategic vs. Operational Process Models](#4-strategic-vs-operational-process-models)
    - [4.1 Strategic Process Models](#41-strategic-process-models)
    - [4.2 Operational Process Models](#42-operational-process-models)
  - [5. Exercises](#5-exercises)
    - [5.1 Exercise 1](#51-exercise-1)
    - [5.2 Exercise 2](#52-exercise-2)
  - [6. Wrap Up](#6-wrap-up)

## 1. Introduction to Participants

A participant is the entity that controls a single process, or the tasks within a process.

A participant can be

- a person
- an organization
- a department
- a role

In a BPMN diagram, participants are represented as **pools** and **lanes** (also knows as **swimlanes**). These provide a visual representation of who owns which tasks in a process, and clarifies how both strategic (high-level) and operational (executable) models are completed.

### 1.1 Pool

A pool shows who or what controls the **overall process**.

This pool is named "Roommates: Prepare a Shared Meal", which indicates who owns it (roommates) and what the process is for (prepare a shared meal).

BPMN file: [pool.bpmn](./pool.bpmn)

![pool](img/pool.png)

> [!note]
> These two inclusive gateways get warning: Element type <bpmn:InclusiveGateway> is discouraged (no-inclusive-gateway)
> It could be changing to exclusive gateways.

### 1.2 Lanes

Lane show who or what is responsible for the **individual tasks** within the process.

Within above pool.bpmn diagram, Avery, Maria, and Emilia are responsible for completing the tasks needed to prepare the shared meal, they're together forming three lanes inside the umbrella pool.

## 2. What is a Pool?

A pool represents the participant who controls a single process. It **controls the process flow** and **assign the tasks** within the process, similar to how a conductor assigns pieces of a musical score to musicians in an orchestra.

For this reason, the assignment of tasks within a process is also referred to as **orchestration**.

## 3. What are Lanes?

While a pool behaves like a conductor for the entire process, lanes are like the various musicians in an orchestra, who are **each responsible for a different part** of the composition.

Each lane defines **who or what is responsible** for completing each of the tasks in the process. Each flow object (event, activity, and gateway) can only belong to a single lane.

BPMN file: [lane.bpmn](./lane.bpmn)

![lane](img/lane.png)

> Warning: Sequence flow connects <Activity_05n5p1y> to <Activity_099dcbk> at a different height; an outgoing flow's target should sit at the same height as its source (@miragon/rules/flow-target-alignment)

Best practice for naming lanes, below are examples:

- Organization roles / positions: Business Analyst, Team Assistant, Approver
- General roles: Employee, Customer, User
- Departments: Sales, Accounting, Technical Support
- Applications: ERP System, CRM System, HR Portal

Drawbacks to using lanes:

1. **Decreased readability**: adding multiple lanes to a pool makes the process harder to read, which conflicts with best practices for easy readability.
2. **Increased maintenance**: lanes make it more difficult to change process models down the line, which increases the maintenance burden for the process.

Alternatives to lanes:

- Include the role in the task name: instead of visually separating responsibilities with lanes, you can explicitly note the responsible role or participant within each task label. This allows readers to identify ownership without additional diagram complexity.
  - BPMN file: [lane-1.bpmn](./lane-1.bpmn)
    ![lane-1](img/lane-1.png)
- Create separate pools for each user to use collaboration diagrams: this alternative is to model each participant as a separate pool and connect them using **collaboration diagrams**. This clarifies boundaries between distinct processes or organizations, especially when communication between processes is important. In these diagrams, message flow indicate interactions between pools.
  - BPMN file: [lane-2.bpmn](./lane-2.bpmn)
    ![lane-2](img/lane-2.png)

> [!Tip]
> Using separate pools with **collaboration diagram** can be referred to [BPMN 06 Messages and Collaboration](../Camunda_BPMN_06_Messages-and-Collaboration/) course.

Recommendation of using lanes only in:

:white_check_mark: **Strategic process models**, which focus on responsibilities and their borders, or

:white_check_mark: **Operational process models**, which focus on human workflow.

## 4. Strategic vs. Operational Process Models

### 4.1 Strategic Process Models

Strategic process models are an **abstract overview of a process** and are **not meant to be executable**. They

- Provide a high-level, "bird's eye view" of a process, focused on process responsibilities and their borders
- Are meant to be quickly and easily understood by everyone
- Avoid complicated events or structures
- Are compact, easy to read, and mostly made up of undefined tasks

Sample BPMN file: [strategic-process-model.bpmn](./strategic-process-model.bpmn)

![strategic-process-model](img/strategic-process-model.png)

> [!tip] Recommendation: only use lanes in strategic process models.

Best practices for strategic models: 

1. Keep it **compact**: It should fit on a single sheet of paper, or a standard screen size. Keeping all the information on one page prevents the need to scroll, which makes comprehension easier.
2. Only use a single pool: This avoids the visual clutter that would be needed to show communication between multiple pools.
3. Use only **undefined tasks**: There's no need to define the tasks, because they aren't meant to be executed. Keeping tasks undefined helps to keep the process less cluttered, and makes it easier for people with less familiarity with BPMN to understand the process.
4. Only show the **happy path**: Don't include any exceptions that could happen during the process execution.
5. **Avoid including detail**: There's no need to include details about how a strategic process works. It's meant to be relatively straightforward, so that anyone can read the process and understand what it entails.

### 4.2 Operational Process Models

Operational process models **coordinate the details** between human workflow and technical workflow, and **are meant to be executable**. They:

- Are a low-level, detailed, "worm's eye view" of a process.
- Are logically concrete.
- Can be detailed and complex.
- Often use collaboration diagrams instead of lanes.

Sample BPMN file: [operational-process-model.bpmn](./operational-process-model.bpmn)

![operational-process-model](img/operational-process-model.png)

> [!Note]
> For label `Invoice clarifi-cation requested`, there's hyphen added in word "clarification", if not, you will get warning message says: "Label is too narrow, so bpmn-js breaks the word 'clarification'; widen it to at least 61px (@miragon/rules/label-placement)."
> 
> ![label-warning](img/label-warning.png)
>
> However, there's no setting can be adjusted inside VS Code, so adding "-" will prevent this message.

## 5. Exercises

### 5.1 Exercise 1

- Input file: [Exercise 1 - Add pool and lanes.bpmn](./Exercise%201%20-%20Add%20pool%20and%20lanes.bpmn)
- Mine practice: [Exercise 1 - Add pool and lanes - mine.bpmn](./Exercise%201%20-%20Add%20pool%20and%20lanes%20-%20mine.bpmn)
- Solution file: [Exercise 1 - Add pool and lanes - solution.bpmn](./Exercise%201%20-%20Add%20pool%20and%20lanes%20-%20Solution.bpmn)

### 5.2 Exercise 2

Requirements:

1. The company receives an invoice in the mail. 
2. The team assistant receives the invoice and scans it.
3. The approver receives the invoice and reviews it, then decides whether it is approved or not.
   - If approved: the manager settles the invoice.
   - If not approved: the team assistant clarifies the case with the invoicing party.
     - If clarification is successful: The approver gets the corrected invoice and rechecks.
     - If clarification is not successful: the team assistant cancels the process of the invoice.

My solution's BPMN file: [Exercise_2-mine](./Exercise_2-mine.bpmn)

![Exercise_2-mine](img/Exercise_2-mine.png)

Solution BPMN file: [Exercise 2 - Strategic process model - Solution](./Exercise%202%20-%20Strategic%20process%20model%20-%20Solution.bpmn)

Reflections: I treat "Approver" = "Manager", so only have two lanes.

## 6. Wrap Up

- A **BPMN participant** is an entity (person, team, organization, or system) that controls or is responsible for a process or part of a process.
- **Pools** and **lanes** are the BPMN elements used to define and visualize participants and their responsibilities in a diagram.
- A **pool** equals one process and acts as the orchestration boundary (sequence flows cannot cross pool boundaries).
- **Lanes** inside a pool clarify responsibility for tasks but can make diagrams more complex; they’re most useful in strategic, high-level overviews or processes focused on human workflow
- A **strategic process model** is high level, logically abstract, and is not meant to be executed.
- An **operational process model** is low level, logically concrete, and focuses on automation.

---

Last updated at 2026-12-06