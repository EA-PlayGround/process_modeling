# BPMN - Compensation

- [BPMN - Compensation](#bpmn---compensation)
  - [1. BPMN Compensation Overview](#1-bpmn-compensation-overview)
    - [1.1 Why processes need an undo](#11-why-processes-need-an-undo)
    - [1.2 How rollbacks actually execute](#12-how-rollbacks-actually-execute)
    - [1.3 When and why to use compensation](#13-when-and-why-to-use-compensation)
    - [1.4 Example - Travel Booking Process](#14-example---travel-booking-process)
      - [1.4.1 Basic Process](#141-basic-process)
      - [1.4.2 Handling cancellation with event-based gateways](#142-handling-cancellation-with-event-based-gateways)
      - [1.4.3 Using compensation events](#143-using-compensation-events)
  - [2. Triggering Compensation Events](#2-triggering-compensation-events)
    - [2.1 How to trigger compensation](#21-how-to-trigger-compensation)
    - [2.2 Triggering compensation from subprocesses](#22-triggering-compensation-from-subprocesses)
      - [2.2.1 Triggering compensation from an event subprocess](#221-triggering-compensation-from-an-event-subprocess)
      - [2.2.2 Triggering compensation from an embedded subprocess](#222-triggering-compensation-from-an-embedded-subprocess)
  - [3 Knowledge Check](#3-knowledge-check)
  - [4 Exercise - Handling a high-volume order cancellation](#4-exercise---handling-a-high-volume-order-cancellation)
  - [5. Takeaways](#5-takeaways)

## 1. BPMN Compensation Overview

### 1.1 Why processes need an undo

Every process you design changes the real world: charging a credit card, booking a flight, or shipping an order. But what happens when plans change? **You need a reliable way to reverse actions without leaving gaps or errors.**

Compensation: BPMN compensation provides that safety net. It's about defining the "undo" steps for actions that have already been completed.  This ensures your process remains consistent and compliant, even when changes occur.

Imagine booking a trip. If it gets canceled, each reservation must be reversed in the right order. Without compensation, businesses risk unhappy customers, broken contracts, and regulatory issues.

![compensation-sample](img/compensation-sample.png)

In this process, Activity A with a compensation boundary event and handler "Undo A."

BPMN file: [compensation-sample.bpmn](bpmn/compensation-sample.bpmn)

Compensation ensures:

- Consistency across the process
- Compliance with business rules
- Reliability for automation at scale

Key components:

- Attached compensation events
  - Compensation boundary event: This is attached to an activity that might need to be compensated. This activity is called a compensation activity and is associated with the compensation handler.
  - Compensation handler: Responsible for reversing the effects of an activity when the compensation boundary event occurs. It is always marked with a compensation indicator. It connects the compensation activity with an association rather than a sequence flow, because the compensation event is not a typical boundary event triggered during activity execution, but only when the activity has been completed.
  - "1. Boundary event, 2. Handler, 3. Throw event, 4. Association", see below flow:
    ![attached-compensation-events](img/attached-compensation-events.png)

- Throwing compensations: can be intermediate or end events
  - Compensation intermediate throw event: This event is used to explicitly trigger compensation for completed activities. It triggers the compensation for a process or a specific activity in the process.
  - Compensation end event: This event triggers compensation, and the current path of execution is ended. It has the same behavior and limitations as a compensation intermediate throwing event.
  - "1. Throw event, 2. End event", see below flow:
    ![throwing-compensation](img/throwing-compensation.png)

> Compensation gives you a structured way to undo completed tasks.

### 1.2 How rollbacks actually execute

**Compensation doesn't fix failures; it undoes successful work.** That distinction is key when you design BPMN models that can roll back completed actions.

When a process needs to roll back, compensation doesn't just undo everything automatically. In Camunda 8, when a compensation throw event is triggered, the engine identifies all completed activities that have compensation handlers and triggers all of them at the same time.

The order of execution is not guaranteed. Since the handlers are executed in parallel, if your process requires a specific sequence, you can explicitly model those throws in the correct order. This will be explained further in the ["How to trigger compensation"](#21-how-to-trigger-compensation) lesson.

- Step 1: A trigger signals that rollback is needed. This could come from a throw event or a subprocess designed to compensate.
- Step 2: The process engine looks at which activities finished and checks for compensation handlers that apply to those activities. In Camunda 8, all eligible handlers are prepared to execute in parallel when compensation is thrown.
- Step 3: When compensation is thrown, all applicable compensation handlers are triggered at the same time. The engine doesn't guarantee any specific order. This parallel "broadcast" approach ensures that all completed actions that need to be rolled back are addressed together.

Example: When compensation is thrown, all applicable compensation handlers are triggered at the same time. The engine doesn't guarantee any specific order. This parallel "broadcast" approach ensures that all completed actions that need to be rolled back are addressed together.

![flight-booking](img/flight-booking.png)

BPMN file: [flight-booking.bpmn](bpmn/flight-booking.bpmn) - All three cancellations are triggered in parallel when the compensation event is thrown.

> [!Note]
> Traditional BPMN defines that compensation is performed in the reverse order of execution (last completed is compensated first). Camunda 8, by default, uses a broadcast compensation throw event that activates all eligible handlers in the current scope at once, with no guaranteed order; they complete concurrently as resources allow.

Think of it like sending out a group message: when compensation is triggered, all the tasks that can respond will at the same time. If you need a particular order, you can "message" them one at a time by modeling separate compensation throws.

> Rollback triggers all compensation handlers at once, ensuring every completed task that needs to be undone is addressed. Camunda 8 doesn't guarantee order, so design explicit sequences when one rollback must precede another.

### 1.3 When and why to use compensation

There are no fixed rules for using compensation activities in BPMN. You decide when to model it based on your project logic and business needs.

**Compensation is a design choice, not a default**. You use it when your process must undo completed actions or handle alternate outcomes cleanly. Explore the common scenarios where compensation adds real value.

- When you need to undo an activity: Use compensation when a completed activity needs to be reversed. For example, refunding a payment after cancellation.
- When you need to perform alternative actions: Sometimes, undoing isn't enough, and you need to take an alternate step. For instance, if a shipment can't be delivered, trigger an alternate route or notification.
- When you need to handle complex scenarios: In long-running or multi-participant processes, compensation ensures all parties stay in sync when plans change.

**Think about a payment**. Once money is charged, a clear "undo" step, like issuing a refund, is required. Or **consider a shipment**: if it is canceled, the shipment must be stopped. These scenarios show where compensation ensures consistency and customer satisfaction.

> You use compensation when your process must **reliably reverse completed work or adapt to change**.

### 1.4 Example - Travel Booking Process

#### 1.4.1 Basic Process

Imagine you're modeling a travel booking process. The steps are simple:

- Book the hotel
- Book the flight
- Confirm travel

Everything works fine until you need to cancel. How will your process undo those bookings? Take a look at a few ways you could model it.

This process completes smoothly under normal conditions. However, if the trip is canceled, you need a way to undo completed actions, such as canceling the hotel and flight.

Here is the basic process: [travel-booking-basic.bpmn](bpmn/travel-booking-basic.bpmn) - A basic BPMN model for booking travel with parallel paths for hotel and flight.

![travel-booking-basic](img/travel-booking-basic.png)

#### 1.4.2 Handling cancellation with event-based gateways

One option is to use event-based gateways to handle cancellations. When the process reaches the gateway, it pauses and waits for an event. When one of these events occurs, the process follows that path. Once triggered, no other events at the gateway can occur.

![travel-booking-event-based-gateway](img/travel-booking-event-based-gateway.png)

BPMN file: [travel-booking-event-based-gateway.bpmn](bpmn/travel-booking-event-based-gateway.bpmn)

This approach works, but it adds complexity. Every new scenario means more paths, more conditions, and a harder-to-read diagram.

#### 1.4.3 Using compensation events

You can simplify your design with compensation events. Attach compensation boundary events to tasks that might need to be undone, like "Book hotel" and "Book flight."

![travel-booking-compensation-event](img/travel-booking-compensation-event.png)

BPMN file: [travel-booking-compensation-event](bpmn/travel-booking-basic-compensation-event.bpmn) - BPMN model with compensation boundary events to automatically handle cancellations.

When a cancellation trigger occurs, the compensation handlers run automatically, undoing each booking. No extra sequence flow required.

This makes your process:

- Easier to read
- Easier to maintain
- Less prone to modeling errors

> Using compensation events makes your BPMN model cleaner, more robust, and easier to modify.

## 2. Triggering Compensation Events

### 2.1 How to trigger compensation

Compensation only activates when something signals it's time to roll back. You control when and how it happens.

In BPMN, compensation doesn't run automatically; it gets triggered. It is like pressing an "undo" button for your process. You decide what triggers it, and which completed tasks should roll back.

When your process reaches a compensation throw event, either intermediate or end, it triggers compensation within its scope.

The engine looks for completed tasks with compensation handlers and invokes them. Invocation is concurrent. This happens once per compensation scope.

> [!Note] If multiple activities need compensation, the process will trigger all of them together, not in a specific order, unless you design it that way.

Compensate specific activities: Sometimes, you may not want to compensate for everything, just a few steps. You can activate specific compensation handlers when only certain actions need to be undone. On a compensation intermediate throw or end event, you can specify the activity to be compensated by using the property activityRef. The activity referenced must have a compensation boundary event and must be within the same scope as the compensation throw event.

For example:

- If a delivery is delayed, issue a refund but keep the order active.
- If an order is canceled, unpack and return items to the warehouse.

This gives you precise control over rollback behavior.

Example: Order Cancellation - [order-cancellation.bpmn](bpmn/order-cancellation.bpmn)

![order-cancellation](img/order-cancellation.png)

When an order is canceled, compensation happens in two ways:

1. Specific compensation: The "Unpack item" task has its own throw event that triggers its rollback immediately when reached.
2. Broadcasted compensation: Later, the "Order canceled" throw event triggers all other compensation across the process at the same time.

The engine ensures compensation only once per activity. Since "Unpack item" was already compensated earlier, it won't trigger again when "Order canceled" fires.

The process finishes when the token reaches the terminate end event "order canceled".

> You now know how to control compensation triggers for completed activities or specific ones.

### 2.2 Triggering compensation from subprocesses

Sometimes, you need compensation to trigger based on a specific event, like an error or cancellation. BPMN lets you do this using **event subprocesses** or **embedded subprocesses**, giving you fine-grained control over where and when rollback occurs.

#### 2.2.1 Triggering compensation from an event subprocess

An event subprocess can trigger compensation either by targeting a specific activity or broadcasting compensation across its scope.

You can use either interrupting or non-interrupting event subprocesses. When triggered, they roll back completed work within their scope.

![compensation-by-event-subprocess](img/compensation-by-event-subprocess.png)

BPMN file: [compensation-by-event-subprocess.bpmn](bpmn/compensation-by-event-subprocess.bpmn) - In this diagram, the event subprocess triggers a compensation that undoes activity A when a failure occurs.

A best practice is to pair an **error event subprocess** with compensation to undo changes when a critical failure happens that can't be recovered from.

> [!Tip] Think about a process that must undo steps after a major failure. How might an event subprocess help you cleanly roll back completed work?

#### 2.2.2 Triggering compensation from an embedded subprocess

When a compensation throw event is placed inside an embedded subprocess, it only affects the activities within that subprocess.

Compensation handlers outside the subprocess won't be invoked. This allows you to control rollback behavior in nested or modular processes.

![compensation-by-embedded-subprocess](img/compensation-by-embedded-subprocess.png)

BPMN file: [compensation-by-embedded-subprocess.bpmn](bpmn/compensation-by-embedded-subprocess.bpmn) - Compensation inside Sub b only undoes Task B, not Task A or Task C.

## 3 Knowledge Check

- Compensation catch events and their corresponding compensation handlers are connected with an association.
- You don't need to use compensation events for every process.
- A compensation handler can be a multi-instance activity.
- Using a compensation handler reduces the need to manually define the process flow for each undo operation.

## 4 Exercise - Handling a high-volume order cancellation

Scenario: In this exercise, a company processes orders for electronic gadgets. A major order from a high-profile client for 5,000 units was processed, produced, and ready to be shipped. However, the client suddenly canceled the order due to a change in their product strategy.

As the business analyst, you need to model a process that can automatically reverse key activities (production, shipment scheduling) when cancellations occur.

- Step 1: identify the compensation requirements (Which activities need to be reversed?)
- Step 2: Add the components
  - Compensation boundary events for each identified requirement
  - Reversal tasks for each identified task
  - Compensation end event
- Step 3: Review: Examine the model for any potential issus or inefficiencies
- Step 4: Complete the exercise: When you have completed the exercise, you can check the solution to see how you did.

Solution BPMN file: [exercise-order-cancellation.bpmn](bpmn/exercise-order-cancellation.bpmn)

![exercise-order-cancellation](img/exercise-order-cancellation.png)

## 5. Takeaways

- BPMN compensation events are a means of representing the reversal or undoing of a process activity that has already been completed.
- A compensation catch event can only be triggered by a compensation throw event.
- Catch events are always attached to an activity. Throw events can be intermediate or end events.
- Compensation catch events and their corresponding compensation handlers are connected with an association.
- You can compensate specific activities.
- If a compensation throw event is inside an embedded subprocess, only the subprocess's compensation handlers are invoked.

---

Last updated as 2026-12-20