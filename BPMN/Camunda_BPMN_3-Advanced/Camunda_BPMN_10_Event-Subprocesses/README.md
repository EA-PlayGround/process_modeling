# BPMN - Event Subprocesses

- [BPMN - Event Subprocesses](#bpmn---event-subprocesses)
  - [1. What are event subprocesses?](#1-what-are-event-subprocesses)
  - [2. Different scopes of event subprocesses?](#2-different-scopes-of-event-subprocesses)
  - [3. Use case and modeling example - Modeling cancellation scenario](#3-use-case-and-modeling-example---modeling-cancellation-scenario)
    - [Option 1: Use multiple boundary events](#option-1-use-multiple-boundary-events)
    - [Option 2: Use a subprocess with a boundary event](#option-2-use-a-subprocess-with-a-boundary-event)
    - [Option 3: Use an event subprocess](#option-3-use-an-event-subprocess)
    - [Recap](#recap)
  - [4. Differences and similarities with boundary events](#4-differences-and-similarities-with-boundary-events)
    - [4.1 Triggering and Behavior](#41-triggering-and-behavior)
    - [4.2 Scope and Location](#42-scope-and-location)
    - [4.3 Example: Interrupting \& non-interrupting event subprocesses](#43-example-interrupting--non-interrupting-event-subprocesses)
    - [4.4 Example: Interrupting \& non-interrupting boundary events](#44-example-interrupting--non-interrupting-boundary-events)
    - [4.5 Recap](#45-recap)
  - [5. How to add event subprocesses](#5-how-to-add-event-subprocesses)
  - [6. Exercise: Dog grooming service](#6-exercise-dog-grooming-service)
  - [7. Knowledge Checking](#7-knowledge-checking)
  - [8. Takeaways](#8-takeaways)

## 1. What are event subprocesses?

Event subprocesses are a powerful feature in BPMN modeling, enabling you to handle specific situations within a process — like errors, timeouts, or incoming messages — while also keeping your diagram clear and easy to understand.

Event subprocesses are specialized subprocesses in BPMN that activate when a specific event occurs. They are ideal for handling situations that can arise at any point in a process, and are triggered by a single, typed start event.

Start Event Types for event subprocesses:

- Message start event
- Timer start event
- Error start event
- Signal start event
- Escalation start event

> [!Note] The start event for an event subprocess must have a type - it cannot be blank.

Key concepts:

- Event subprocess: A subprocess triggered by an event, embedded within a process or subprocess, with exactly one, typed start event.
- Boundary event: An event attached to the boundary of an activity, such as a task or subprocess, to handle exceptions or triggers.
- Start event: The initial trigger for a process or subprocess.

> Event subprocesses are a type of subprocess that can be triggered by exactly one, typed event.

## 2. Different scopes of event subprocesses?

In BPMN, **a scope is like a container** that holds a part of the process. Everything inside that container belongs together. Many BPMN symbols, such as terminations and compensation events, are limited to the scope in which they are modeled. This is also the case for event subprocesses.

- Root scope: The main process itself is considered the root scope. Every activity or subprocess of any type within it is nested within the root scope.
- Global scope: If you model an event subprocess at the level of the main (root level) process, it will apply to every element within the process. In other words, it will affect the global process scope.
- Local scope: If you model an event subprocess within a subprocess, its effects will only take place within the local scope of the subprocess in which it is embedded.

> Where an event subprocess is placed will affect whether it impacts the global scope, local scope, or even a scope of its own.

## 3. Use case and modeling example - Modeling cancellation scenario

BPMN file: [bookstore-order.bpmn](bpmn/bookstore-order.bpmn)

![bookstore-order](img/bookstore-order.png)

### Option 1: Use multiple boundary events

You could attach a boundary event to each task where an event, such as a cancellation, could occur.

✅ This approach ensures that the event is caught at every relevant point.

🚫 However, it also leads to repetitive elements and multiple sequence flows. This can make the process diagram cluttered and harder to read or maintain, especially as the process grows in complexity.

>💡Boundary events, like event subprocesses, are optionally triggered within a scope. However, they only apply to the scope of the activity they are attached to. You cannot model them on the global scope. Instead, you would need to attach them to each applicable activity.

BPMN file: [bookstore-order-option1.bpmn](bpmn/bookstore-order-option1.bpmn)

![bookstore-order-option1](img/bookstore-order-option1.png)

### Option 2: Use a subprocess with a boundary event

You could group the main process elements into a subprocess, and attach a single boundary event to that subprocess to handle the event. By attaching the boundary event to the subprocess, you have applied it to the expanded scope of the subprocess, which brings you much closer to the functionality of an event subprocess.

✅ This reduces repetition and can be extended more easily compared to option 1.

🚫 However, it introduces a new subprocess scope that may not have a logical purpose beyond event handling. This can make the model less intuitive and introduce unnecessary complexity, and doesn't meet modeling best practice guidelines.

BPMN file: [bookstore-order-option2.bpmn](bpmn/bookstore-order-option2.bpmn)

![bookstore-order-option2](img/bookstore-order-option2.png)

### Option 3: Use an event subprocess

✅ The best solution for this scenario is to use an event subprocess.

This approach allows the cancellation event to be handled globally within the scope, without cluttering the diagram with multiple boundary events or unnecessary subprocesses. It keeps the process clear, concise, and easy to maintain.

BPMN file: [bookstore-order-option3.bpmn](bpmn/bookstore-order-option3.bpmn)

![bookstore-order-option3](img/bookstore-order-option3.png)

### Recap

> Event subprocesses handle events that occur anywhere in a process, and can provide a concise and efficient modeling solution compared to other approaches.

## 4. Differences and similarities with boundary events

### 4.1 Triggering and Behavior

As you learned in the previous chapter, boundary events can often be used to replace event subprocesses, and vice versa. Just like boundary events, the start events used within event subprocesses come in two forms, and are used for different use cases:

- **Interrupting**, which has a solid line just like a regular start event.
- **Non-interrupting**, which has a dashed line.

> [!Note] Error start events are always interrupting.

Compare the behaviors of interrupting and non-interrupting event subprocesses against the behavior of interrupting and non-interrupting boundary events:

- Interrupting Boundary Event:
  - Only **stops the associated activity** and activates an alternative flow. All within the same scope.
  - Can only trigger **once** because the triggering will interrupt the execution of the associated activity.
- Interrupting Event Subprocess:
  - **Stops all active elements within the containing scope of the process instance**.
  - Can only trigger **once**, because the triggering will interrupt the regular execution of the containing scope.
  - The containing scope will, however, remain active until the event subprocess has been completed, as the event subprocess is considered a nested, but separate, scope.
- Non-Interrupting Boundary Event:
  - **Allows the associated activity to continue** while a new token follows the alternate flow, if the event has been triggered.
  - All within the same scope.
- Non-Interrupting Event Subprocess:
  - **Allows the containing scope** to continue while the event subprocess runs.
  - Can be triggered **multiple times** during the lifecycle of the containing scope.

### 4.2 Scope and Location

Boundary events and event subprocesses differ in the scope level that they impact, and where they can be located.

- Boundary Events:
  - Boundary events are **attached to the boundary** of an activity, such as a task or subprocess.
  - Their effect is limited to the activity they are attached to, and they do not influence the broader process scope.
  - They monitor for a specific event occurring while the activity is active. When the event occurs, they trigger an alternate flow.
- Event Subprocesses:
  - Event subprocesses are located **within the scope** of a process or subprocess, and affect all activities within that scope.
  - This means they can respond to events occurring at any point in the process or subprocess where they are defined.

![scope-and-location](img/scope-and-location.png)

BPMN file: [scope-and-location.bpmn](bpmn/scope-and-location.bpmn)

- "Account Creation Error" event subprocess: When an "Account already exists" error is caught, it will interrupt the whole "Process Data" subprocess and handle it by sending the password reset message to the user. The global process will wait until this has been successfully executed. Then, and only then, will the "Process Data" subprocess be considered successfully completed. Finally, a success message will be sent to the user.
- Question: there's no "Error Start Event" that I can model!!
- "Failed to create a record" boundary event: If the "Failed to create a record" error occurs, the entire scope of the "Process Data" subprocess will be interrupted, including the "Account Creation Error" event subprocess if it has been started, since it is within the scope of the overall subprocess. The process will never send the success message to the user. Instead, it will remove any created records.

### 4.3 Example: Interrupting & non-interrupting event subprocesses

In the process below, both event subprocesses are located within the scope of the "Food preparation" subprocess. They can only be triggered while the subprocess is active and, if triggered, each one will affect the subprocess in a different way. How do you think their behaviors will differ?

![interrupting-and-non-interrupting-event-subprocess](img/interrupting-and-non-interrupting-event-subprocess.png)

BPMN file: [interrupting-and-non-interrupting-event-subprocess.bpmn](bpmn/interrupting-and-non-interrupting-event-subprocess.bpmn)

- Question: cannot model error event as start event

Analysis:

- Another guest arrives (non-interrupting event subprocess): If another guest arrives, the "Food preparation" subprocess continues as the guest is added. The scope of the entire "Food preparation" subprocess needs to be completed before the overall process can continue.
- Cooking fails (interrupting event subprocess): If the cooking fails, both the "Food preparation" subprocess, and the non-interrupting event subprocess will be terminated - so, if another guest arrives, they will not be added. Instead, takeout will be ordered.

### 4.4 Example: Interrupting & non-interrupting boundary events

If you had modeled this process using boundary events it would have proceeded differently, since boundary events are not handled within the scope of the subprocess.

![interrupting-and-non-interrupting-boundary-events](img/interrupting-and-non-interrupting-boundary-events.png)

BPMN file: [interrupting-and-non-interrupting-boundary-events.bpmn](bpmn/interrupting-and-non-interrupting-boundary-events.bpmn)

- Another guest arrives (non-interrupting boundary event): A non-interrupting boundary event doesn't affect the scope of the "Food preparation" subprocess. If another guest arrives, another token is created for the non-interrupting boundary event and follows its defined flow while the original token continues, uninterrupted, through the process. This could lead to a possibly unexpected side effect - for example, another guest might be added after the "Eat the meal" activity has already finished, depending on how quickly the meal is eaten.
- Cooking fails (interrupting boundary event): If the cooking fails, then the "Food preparation" subprocess is terminated, and takeout is ordered.
- Another guest arrives (non-interrupting) and cooking fails (interrupting): If another guest has arrived, and the cooking fails, the flow for adding a new guest will not be interrupted by the error, because it is outside of the scope of the subprocess. This is the main difference compared to the event subprocess examples above - a guest will still be added even if cooking fails shortly after.

### 4.5 Recap

> Event subprocesses and boundary events have some key differences (such as their scope level and location), and some similarities (both can be interrupting and non-interrupting). How you use them in your models will impact how the process proceeds.

## 5. How to add event subprocesses

1. In the elements panel at the left, click the expanded subprocess icon.
2. Place the expanded subprocess inside your existing process.
3. Use the “Change element” button to convert it to an event subprocess. Remember to update the start event to the appropriate type required for your use case.

> [!Note]
> ⚠️ Notice: Avoid using the "Create group" button ⚠️
> In the Modeler, notice the “Create group” button in the tool palette. This button has a dashed outline that looks somewhat similar to an event subprocess outline. However, a group outline has dashes and dots. An event subprocess only has dots. The "Create group" button will only allow you to create groups, which are only a visual grouping of elements. They do not have the semantics of an event subprocesses.

Myself modeling earlier with questions are using Group instead of subprocess

> An event subprocess has a dotted outline. To add it in the Modeler, first add an expanded subprocess, then change it to an event subprocess.

## 6. Exercise: Dog grooming service

Scenario: Extra services requested

A dog grooming company has built a process for their dog grooming service. Sometimes, after the dog grooming appointment has started, a customer will request an extra service, such as a nail trim. They need a way to handle customer requests that are received after the appointment has already started.

Started process: [Exercise%20-%20Dog%20Grooming%20Service.bpmn](bpmn/Exercise%20-%20Dog%20Grooming%20Service.bpmn)

![Exercise-Dog-Grooming-Services](img/Exercise-Dog-Grooming-Service.png)

Task: add an event subprocess to handle the use case scenario.

![Exercise - Dog Grooming Service_mine](img/Exercise%20-%20Dog%20Grooming%20Service_mine.png)

BPMN file: [Exercise - Dog Grooming Service_mine.bpmn](bpmn/Exercise%20-%20Dog%20Grooming%20Service_mine.bpmn)

## 7. Knowledge Checking

What is the main advantage of using an event subprocess over multiple boundary events in a BPMN process diagram?

Answer: It reduces diagram clutter and improves maintainability.

Which statement best describes the difference in scope between an event subprocess and a boundary event?

Answer: An event subprocess affects the entire process or subprocess scope, while a boundary event only affects the activity it is attached to.

True or false: Both event subprocesses and boundary events can be interrupting or non-interrupting.

Answer: True

## 8. Takeaways

- An event subprocess is a type of subprocess that is triggered by an event.
- It can be interrupting, or non-interrupting, and will impact the scope of the process or subprocess that it is embedded within.
- Event subprocesses provide a clean and efficient way to handle events at the process level, while boundary events are more useful for handling events related to specific activities.

---

Last updated at 2026-12-20