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
  - [4. Wrap Up](#4-wrap-up)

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

### 2.2 Catching Error Events

## 3. Escalation Events

## 4. Wrap Up

---

Last updated at 2026-12-17