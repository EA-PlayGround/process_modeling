# BPMN - Error Handling

- [BPMN - Error Handling](#bpmn---error-handling)
  - [1. Introduction](#1-introduction)
  - [1.1 Why error handling matters](#11-why-error-handling-matters)
  - [1.2 How to handle errors](#12-how-to-handle-errors)
  - [2. Error Events](#2-error-events)
    - [2.1 Throwing Error Events](#21-throwing-error-events)
      - [2.1.1 Implicit error throwing](#211-implicit-error-throwing)
      - [2.1.2 Explicit error throwing](#212-explicit-error-throwing)
    - [2.2 Catching Error Events](#22-catching-error-events)
  - [3. Escalation Events](#3-escalation-events)
    - [3.1 What are escalation events?](#31-what-are-escalation-events)
    - [3.2 Error vs. Escalation](#32-error-vs-escalation)
  - [4. Exercise: TechGadgets order process](#4-exercise-techgadgets-order-process)
  - [5. Wrap Up](#5-wrap-up)

## 1. Introduction

## 1.1 Why error handling matters

![purchase-handling](img/purchase-handling.png)

BPMN file: [purchase-handling.bpmn](bpmn/purchase-handling.bpmn)

Error handling allows you to control how your process responds when an error occurs. It ensures workflows run smoothly.

## 1.2 How to handle errors

To handle errors in a BPMN process, you can use **error events** or **escalation events**. These are special elements in BPMN diagrams that are designed to detect and react to problems during execution, and they each have different use cases.

- Error events are attached as boundary events to tasks or subprocesses to catch and manage exceptions when they happen.
- Escalation events are used when you want to raise a flag about an exception without interrupting the process.

> [!Tip]
> Every process has the potential to run into errors during execution, and not all errors can be anticipated. Start by handling the errors that you anticipate, and then iterate on your process over time as new errors are discovered. Over time, your process will become better and better at anticipating and handling the right kinds of errors. 

## 2. Error Events

An error event is a BPMN element represented with a flash symbol. It reacts to activity-level errors (task, subprocess, or call activity), when that activity cannot complete successfully due to an error that you have defined for it.

An error event interrupts the activity it is attached to. When this happens, the process instance no longer follows the primary path. Instead, it moves along a different path that leads out of the catching error event.

Types of error events:

- Throwing Error Events: Throwing error events signal that an error has occurred and disrupt the normal process flow. They are represented with a solid/black flash symbol.
- Catching Error Events: Catching error events handle errors by guiding the process down the error handling path. They are represented with an empty/white flash symbol.

> An error event interrupts the activity where you attach it and leads the token to an alternate path. Error events can be throwing and catching.

### 2.1 Throwing Error Events

A thrown error event is a BPMN event that signals an error has occurred so the process can be handled by a matching error catch event.

> Thrown errors can be implicit or explicit.

#### 2.1.1 Implicit error throwing

**Implicit** means understood without being stated directly. For example, someone might say "It's cold in here" if they want you to close the door.

- In BPMN, an error is thrown implicitly whenever an error occurs, even if your process model doesn't include an error event. Though it isn't modeled, the error *still occurs in the background* if a task cannot be completed.
- The error gets thrown when whoever is responsible for the task (a person, program, or machine) realizes completion isn't possible and throws the error.

If an error occurs during either task in this process,  an error will be thrown implicitly, even though no error events are included.

#### 2.1.2 Explicit error throwing

Explicit means **stated clearly and directly, with no need to infer the meaning**. For example, someone might say "Please close the door" if they are cold.

- To model explicitly in BPMN means to model exactly what you want to happen.
- To explicitly model a thrown error event, use an exclusive gateway that leads to an end event for the path that the process should take if the error occurs.

> [!Tip]
> Modeling explicitly ensures the process has a clear path for error handling, and removes ambiguity, so explicit modeling is the recommended approach.

![throwing-error-event](img/throwing-error-event.png)

BPMN file: [throwing-error-event.bpmn](bpmn/throwing-error-event.bpmn)

> Explicitly modeling the throwing error event makes your process clear and helps you to manage the error. To model explicitly, use an exclusive gateway that leads to an end event for the error path.

### 2.2 Catching Error Events

An error catch event captures an error thrown to it, and responds accordingly.

![error-catch-event](img/error-catch-event.png)

BPMN file: [error-catch-event.bpmn](bpmn/error-catch-event.bpmn)

- An example of a process with error catch events on the **Charge credit card** task and the **Order handling** subprocess.

How to model error catch events?

- Always model error catch events **explicitly as intermediate boundary events**, as shown in the example above. (Note that you can attach more than one error event to the boundary of an activity).
- Errors are always caught at the **lowest possible scope** where the error catch event is attached in the process.

> [!Note] About "Scope"
> In BPMN, "scope" refers to the hierarchical boundaries within a process — such as tasks or subprocesses — where elements operate. When an error is thrown, it is always caught by the **nearest error catch event** within the **smallest (lowest) local scope available**, and only moves up to broader scopes if there’s no catch event at the current level.

Always model error catch events explicitly as intermediate boundary events. You can attach more than one boundary error event to an activity.

Any activity in your process can encounter issues during execution. However, not all issues in a process need an error event.

Model error events if...

- The activity **cannot** be completed, ***and***:
- The error happens during **activity execution**
- The error requires a **business reaction** (such as the token proceeding down an alternate path)
- The error occurs **often** and **repeatedly**

Do not model error events if...

- The activity **can** be completed, ***or***:
- The error requires a **technical reaction** such as retrying the job (this is handled using incidents)
- The error is a **technical error** that occurs within the process engine

> As a best practice, **be selective** when modeling error events so that your process remains uncluttered. The goal should be to model only the errors that require a business reaction and occur most often, while still keeping the process easy to read and maintain.

Testing exercise: [food-cart-order.bpmn](bpmn/food-cart-order.bpmn)

![food-cart-order](img/food-cart-order.png)

- "Out of ingredients": This should not be modeled as an error. The task is only to check if the ingredients are in stock, which can still be completed even if the ingredients are out of stock.
  - Solution: Instead, use an XOR gateway to create a branching process path to show the different possible outcomes.
- "Problem during meal preparation": The Problem during meal preparation error event catches activity-level errors that occur in the Prepare the meal subprocess. It is modeled correctly.
- "Gas is empty": This should be modeled as an error, because the activity cannot be completed (the meal cannot be cooked if there is no gas). This error event is modeled correctly.
- "Customer is gone": This shouldn't be modeled as an error event - you can still call for the customer even if they are gone, so the task can be completed.
  - Solution: The error event should be on the Hand meal to customer task instead, because that task cannot be completed if the customer is gone.

## 3. Escalation Events

### 3.1 What are escalation events?

An escalation event is a BPMN element represented with an upward arrow symbol. It is used to communicate between parent processes and subprocesses (scope levels).

> [!Note] Communication between process levels is sometimes called vertical communication.

An escalation event signals something to a higher flow scope without necessarily treating it as a failure.

Unlike error events, you can trigger an escalation event with an intermediate event, and it does not have to interrupt your process.

- Throwing escalation events are represented with a filled/black arrow.
- Catching escalation events are represented with an empty/white arrow.

Use escalation events to communicate between parent and subprocess levels. An escalation event does not have to interrupt your process.

### 3.2 Error vs. Escalation

- When to use an error event: In the example, if an item is not available, it can't be shipped. This is critical for completing the process, so if an item is not available to ship, it will interrupt the process. This is modeled as an error event
- When to use an escalation event: If the issue doesn't prevent the process from completing (it isn't interrupted and can still continue) use an escalation event.

![error-vs-escalation](img/error-vs-escalation.png)

BPMN file: [error-vs-escalation.bpmn](bpmn/error-vs-escalation.bpmn)

## 4. Exercise: TechGadgets order process

Order process:

1. Place order: The process starts when a customer places an order through the company's online platform.

2. Retrieve products: The products are retrieved from the warehouse.

   -💡Note: This includes several steps and should be modelled as a collapsed sub-process for now. You will populate this sub-process after you have finished creating the parent process.

3. Handle substitutions: If the requested items are not available, alternative products are proposed to the customer.

   - If the customer accepts the alternatives: The items are retrieved and the process continues down the primary path.
   - 🚫 If the customer rejects the alternatives: The order is cancelled.

4. Process payment: The payment is then processed using the customer’s default payment method.

   - 🚫 If payment fails: An alternative payment method is used.
   - ✅ If payment is successful: The process is completed.

My answer: [TechGadgets-order-mine.bpmn](bpmn/TechGadgets-order-mine.bpmn)

![TechGadgets-order-mine](img/TechGadgets-order-mine.png)

Solution: [TechGadgets-order-solution.bpmn](bpmn/TechGadgets-order-solution.bpmn)

![TechGadgets-order-solution](img/TechGadgets-order-solution.png)

## 5. Wrap Up

Effective error handling is crucial to ensure workflows run smoothly and reliably.

The goal should be to model only the errors that require a business reaction and occur most often.

To handle errors in a BPMN process, you typically use error events.

---

Last updated at 2026-12-18