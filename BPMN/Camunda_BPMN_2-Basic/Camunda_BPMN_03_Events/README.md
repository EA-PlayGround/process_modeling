# BPMN - Events

- [BPMN - Events](#bpmn---events)
  - [1. Introduction to Events](#1-introduction-to-events)
    - [1.1 What are BPMN Events?](#11-what-are-bpmn-events)
    - [1.2 Event Placement](#12-event-placement)
    - [1.3 Catching Events \& Throwing Events](#13-catching-events--throwing-events)
  - [2. Event Types](#2-event-types)
    - [2.1 Timer Events](#21-timer-events)
    - [2.2 Conditional Events](#22-conditional-events)
    - [2.3 Message Events](#23-message-events)
    - [2.4 Exercise Part 1](#24-exercise-part-1)
  - [3. Boundary Events](#3-boundary-events)
    - [3.1 Interrupting Boundary Event](#31-interrupting-boundary-event)
    - [3.2 Non-interrupting Boundary Event](#32-non-interrupting-boundary-event)
    - [3.3 Exercise part 2](#33-exercise-part-2)
  - [4. Event-Based Gateways](#4-event-based-gateways)
    - [4.1 Exercise part 3](#41-exercise-part-3)
  - [5. Wrap Up](#5-wrap-up)

## 1. Introduction to Events

### 1.1 What are BPMN Events?

**Events** are a type of flow element in BPMN. **They represent something that happens.** You can use events to make a token wait at a certain point, or interrupt a token's progress. Other flow elements include things like tasks and gateways.

Comparing among BPMN Element:

- **Tasks** are things that have to be done during a process.
- **Gateways** are circumstances that lead to a different process path in the flow.
- **Events** are things that are supposed to happen.

### 1.2 Event Placement

An event can be a **start event**, **intermediate event**, or an **end event**, depending where it is placed in the process.

- Start Event (Single Thin Circle): a **start event** is the event that causes the process to start. This is where the process instance or subprocess starts when the process or subprocess is activated. A process can have **only one** start event. *Start events are always **catching** events*.
- Intermediate Event (Double Thin Circles): an **intermediate event** indicates that a state is achieved during the process. These are useful for monitoring how the process is doing, e.g. by tracking milestones or KPIs. *Intermediate events can be **catching or throwing**, depending on their type (except for none intermediate events which have no wait state and are always **throwing** events)*.
- End Event (Single Thick Circle): an **end event** consumes a token. If the process instance or subprocess has no more active tokens, the process ends. A process or subprocess can have multiple end events. *End events are always **throwing** events*.

> An event can also be placed on a task. This is called a **boundary event**.

### 1.3 Catching Events & Throwing Events

| Name | Definition | Characteristics | Type | Result in |
| --- | --- | --- | --- | --- |
| Catching Event | Passive events with a defined trigger. | - Take place when something happened **independent of the process**.<br/>- Influence the course of the process and therefore **must be modeled**. | - Message start event<br/>- Timer start event<br/>- Conditional start event<br/>- Signal start event | - Starting a process<br/>- Continuing a process or process path</br>- Canceling a task or sub-process<br/>- Another process path being used while a task or a sub-process executes |
| Throwing Event | Active events that are triggered or caused by the process. | - Can mark a **status reached**.<br/>- Can be triggered **during** or **at the end** of a process. | - Message end event<br/>- Escalation end event<br/>- Error end event<br/>- Compensation end event<br/>- Signal end event<br/>- Terminate end event | - None intermediate events have no wait state, so they are always throwing events.<br/>- End events are always throwing events.|

## 2. Event Types

### 2.1 Timer Events

Timer events are events triggered by a defined timer. They include **timer start events** and **intermediate timer catch events**.

- Time Start Events:
  - A process can have **one or more** timer start events (in addition to other types of start events).
  - Must have either a **time**, **date**, or **time cycle** definition.
  - When triggered, a new process instance is created and the corresponding timer start event is activated.
  - **Example:** The timer star event is used to trigger the process on a regular (monthly) basis. At the end of each month, the salary is paid. (BPMN file: [timer_start_event.bpmn](./timer_start_event.bpmn))
    ![timer-start-event](img/timer-start-event.png)
- Intermediate Time Catch Events:
  - An intermediate time catch event must have a **time duration** definition that defines when it is triggered.
  - **Example:** The timer reacts to a specific time. In this example, when homework is required, nothing happens until one hour before the due date. Then, the homework is done. (BPMN file: [intermediate_timer_catch_event.bpmn](./intermediate_timer_catch_event.bpmn))
    ![intermediate-timer-catch-event](img/intermediate-timer-catch-event.png)

### 2.2 Conditional Events

- Triggered if a given condition is evaluates to **true**.
- Conditions are independent of processes, and anything can be a condition. This is why a conditional event (like the timer event) can only exist as a **catching event**.

Example: after you put the `veggies` on the `grill`,  you need to wait until they are done cooking before you can eat them. Depending on the `veggies`, the `grill`, and many other factors, this might last a few minutes or more. You can't use a timer event, because you don't know the exact required time, so instead you wait for the **condition** (`veggies` done) to be true.

BPMN file: [intermediate_timer_catch_event.bpmn](./intermediate_timer_catch_event.bpmn)

![conditional-event](img/conditional-event.png)

### 2.3 Message Events

Message events are used to **send or receive messages.**

There are two types of message events:

- Message start events
- Intermediate message throw events and catch events
  - A message **throw** event sends a message
  - A message **catch** event relies on the sender, so it requires waiting until the message is received.

Example: after a pizza type is chosen, the order is sent to the restaurant (throw event), then the process waits for the pizza to be received from the restaurant (catch event).

BPMN file: [message_event.bpmn](./messsage_event.bpmn)

![message-event](img/message-event.png)

### 2.4 Exercise Part 1

Scenario: you have been asked to help a clerk from an insurance company to model the process for a recourse case.

> [!Note] What is recourse?
> Insurance policy holders can be forced to pay back the money they have received from an insurance company for various reasons. This procedure is called **recourse**.

Description of the insurance clerk's recourse process:

1. First, the clerk receives a message regarding a potential recourse case. Then, she investigates it.
   - If she concludes that recourse isn't possible, she closes the case.
   - If she concludes that recourse is possible, she sends a request for repayment, and sets a due date for the payment.
2. She waits for the due date to be reached before verifying if the customer has paid. At that point:
   - If the customer has paid, she processes the payment and closes the case.
   - if the customer hasn't paid, she checks to see if they sent an appeal. If an appeal was sent, she researches the reason for the appeal.
3. Finally, she concludes whether the appeal is valid or not:
   - If the appeal is valid, she closes the case.
   - If the appeal is not valid, she forwards the case to a collection agency. She will also forward to a collection agency if she hasn't received either a payment or an appeal.

My solution: [exercise1_mine.bpmn](./exercise1_mine.bpmn)

![exercise1_mine](img/exercise1_mine.png)

Compare to below answer solution: [exercise1_answer.bpmn](./exercise1_answer.bpmn)

![exercise1_answer](img/exercise1_answer.png)

Some reflections:

- Need to use Exclusive Gateway to join multiple incoming flow.
- `Close case` is better to be modeled as a task, not put it directly in the End Event
- `Set due data` is a task, then separate with `Due date reached` as one timer event

## 3. Boundary Events

Boundary events are intermediate catch events that are **attached to a task** within a process. You can wait for them while you do something else in the process.

They include **timer** events, **conditional** events, and **message** events, and they can be interrupting or non-interrupting.

### 3.1 Interrupting Boundary Event

When triggered, an interrupting event **cancels the execution of the task it is attached to**.

BPMN file: [inttrupting-boundary-event.bpmn](./inttrupting-boundary-event.bpmn)

![interrupting-boundary-event](img/interrupting-boundary-event.png)

> [!Note]
> In the official OMG BPMN 2.0 specification, an Interrupting Timer Boundary Event (<bpmn:boundaryEvent cancelActivity="true"> containing a <bpmn:timerEventDefinition>) is rendered as a double solid-line circle with a clock icon attached directly to the border of an activity (attachedToRef="Activity_...").

```xml
...
<bpmn:task id="Activity_0kr6azw" name="Find solution to the solution">
  <bpmn:incoming>Flow_14es6gb</bpmn:incoming>
  <bpmn:outgoing>Flow_1x17iuo</bpmn:outgoing>
</bpmn:task>
<bpmn:sequenceFlow id="Flow_14es6gb" sourceRef="StartEvent_1" targetRef="Activity_0kr6azw" />
<bpmn:boundaryEvent id="Event_19htri6" name="30 minutes" attachedToRef="Activity_0kr6azw">
  <bpmn:outgoing>Flow_13aobi5</bpmn:outgoing>
  <bpmn:timerEventDefinition id="TimerEventDefinition_0p3atdc">
    <bpmn:timeDuration xsi:type="bpmn:tFormalExpression">30 minutes</bpmn:timeDuration>
  </bpmn:timerEventDefinition>
</bpmn:boundaryEvent>
...
```

1. The process starts when a support ticket is received.
2. Then, a solution to the problem must be found in under 30 minutes
3. Once the solution is found, a response is sent to the customer
4. After the response is sent, the ticket is updated
5. Then the process ends.

> The **interrupting boundary timer event** handles situations in which a solution cannot be reached in under 30 mins. When that happens, the task is cancelled, the ticket is escalated, the ticket is updated and the process ends.

### 3.2 Non-interrupting Boundary Event

While an interrupting boundary event cancels a task execution, a non-interrupting event creates a new token that **runs parallel** to the initial token.

BPMN file: [non-interrupting-boundary-event.bpmn](./non-interrupting-boundary-event.bpmn)

![non-interrupting-boundary-event](img/non-interrupting-boundary-event.png)

1. The process starts when hunger is noticed
2. Then, a pizza is ordered
3. The customer waits for the pizza. If the pizza arrives in under 60 minutes, then the customer eats the pizza and hunger is satisfied.

> The **non-interrupting boundary timer event** handles late deliveries. If more than 60 minutes has passed, the customer calls the restaurant to inquire about the delivery. Calling the restaurant doesn't interrupt waiting for the pizza, and this process can have either one or two possible end events, depending on the pizza delivery time.

### 3.3 Exercise part 2

Scenario: The insurance company has defined some KPIs for the process. In addition to successful repayments, they would also like to close the cases **as fast as possible**. To achieve this, they have adapted the process so that instead of waiting, the clerk will be informed when an incoming payment or appeal arrives.

BPMN file: [event-gateway.bpmn](./event-gateway.bpmn)

![exercise2-answer](img/exercise2_answer.png)

## 4. Event-Based Gateways

Similar to the exclusive data-based (XOR) gateway, the event-based gateway offers a different way to design process paths. This gateway does not rout based on data, but rather by **which event takes place next.**

![event-gateway](img/event-gateway.png)

### 4.1 Exercise part 3

Scenario: The insurance company is really happy with the process you modeled so far and doesn't have any new business requirements, but you decide to take an extra step to optimize the existing process by using an event-based gateway. Using the event-based gateway, it's possible to use a timer event again, which is a better practice than using the "Wait for due date" task.

Now, update the BPMN process you previously create to use an **event-based gateway** in place of the "Waiting for due date" task.

BPMN file: [exercise3_mine](./exercise3_mine.bpmn)

![exercise3_mine](img/exercise3_mine.png)

## 5. Wrap Up

- Events are used to model the things that are supposed to happen during a process.
- Events can be **catching** (you wait for them) or **throwing** (they are triggered).
- Events can be attached to tasks. These are **boundary** events, and can be **interrupting** or **non-interrupting**.
- The **event-based gateway** is a good solution if you want to react to the first event that happens in a process.

---

Last updated at 2026-12-03