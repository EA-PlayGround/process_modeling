# BPMN Task Types

Course URL: https://academy.camunda.com/path/bpmn-lp/bpmn-task-types/

- [BPMN Task Types](#bpmn-task-types)
  - [Defining Task Types](#defining-task-types)
    - [When and how to define tasks](#when-and-how-to-define-tasks)
    - [Task type description](#task-type-description)
  - [Undefined Tasks](#undefined-tasks)
  - [Scenario Exercise -- Insurance Claims Process](#scenario-exercise----insurance-claims-process)

## Defining Task Types

### When and how to define tasks

1. Label your BPMN elements: label each task to clearly specify the activities needed to complete the process
   ![process1-1](img/process1-1.png)
   <br/>BPMN file: [process1-1](./process1-1.bpmn)
2. Define how each task will be carried out, e.g. will a user complete the task, or will different web services be involved. Those can be achieved by assigning a specific type to each task.
   <br/>In below diagram, previous process is modeled using `User Task` and `Send Task` respectively.
   ![process1-2](img/process1-2.png)
   <br/>BPMN file: [process1-2](./process1-2.bpmn)
3. Once task types are defined, developers can set the correct details for the implementation.

### Task type description

![task-types](img/task-types.png)

| Task Type Name | Description | Process Behavior |
| --- | --- | --- |
| User Task | A **user task** is used to define an activity that needs to be completed by a human actor. | When the process instance arrives at a user task, a user task instance is created, and the process waits until it is completed. User tasks can be worked through `Tasklist` or a custom task application, depending on your setup.<br/>In BPMN, a user task represents human work. |
| Business Rule Task | A **business rule task** is used to define the evaluation of business rules. These are typically modeled in Decision Model and Notation (DMN) standard. | When the token arrives at a business rul task, a decision is evaluated using internal DMN decision engine. Once the decision is made, the process instance continues. |
| Manual Task | A **manual task** is used to define an activity that is external to the BPM engine. When you set a task as "manual", it means that the engine does not need to know who will do this activity, and there is no known system or User Interface either. | When a token arrives at this task, the process instance will automatically continue. For the engine, a manual task is handled as a pass-through activity. These are often used as placeholders during the implementation of a process. |
| Service Task | A **service task** is used to define the automatic execution of that task. Typically, it represents a service call. This means that the engine does not execute that task on its own but instead delegates it to a different IT system. Systems can be anything from messaging services like Slack to CRM systems like Salesforce, or even self-implemented systems. | When the token arrives at a service task, it waits for the external system to finish before processing. |
| Script Task | A **script task** is used to define the evaluation of a script or expression. | When the process instance arrives at a script task, process engine can evaluate a FEEL (used in Camunda) expression.<br/>If you want to use another implementation approach, you can also implement a script task with a job worker. In that case, it behaves similarly to a service task. |
| Send Task | A **send task** is used for sending messages. | When the token arrives at a send task, the process instance sends a message to an external system. Technically, the implementation is the same as a service task. |
| Receive Task | A **receive task** is used to wait for a message. | The receive task references a message, so the process instance waits here until the expected message is received. |

## Undefined Tasks

When you add a task in the BPMN model, it will be **undefined** by default.

An undefined task (also known as abstract task) defines a task for which the type of work is unspecific:

- Used to model work done by someone the engine does not need to know of.
- There is no known system or UI interface associated with it.
- It is also used when modeling a process that is not automated.
- Undefined tasks can be utilized while the process automation is in development.

Undefined tasks have **no real benefit** for automating processes, and instead provide insights into the tasks that are performed outside of the process engine.

Is defining task types always necessary?

- Defining task types is **not** always necessary.
- In a strategic process model, undefined tasks often appear.
- Undefined tasks can be part of your model but are skipped during execution by the engine.
- They are commonly used as placeholders during process implementation.

## Scenario Exercise -- Insurance Claims Process

The insurance claim process is used to check and handle insurance cases from customers.

With undefined tasks: [insurance-claim-1](./insurance-claim-1.bpmn)

![insurance-claim-1](img/insurance-claim-1.png)

With defined tasks: [insurance-claim-2](./insurance-claim-2.bpmn)

![insurance-claim-2](img/insurance-claim-2.png)

---

Last updated at 2026-11-29