# BPMN - Inclusive Gateway

- [BPMN - Inclusive Gateway](#bpmn---inclusive-gateway)
  - [1. Introduction to the Inclusive Gateway](#1-introduction-to-the-inclusive-gateway)
  - [2. Using Inclusive Gateways in Practice](#2-using-inclusive-gateways-in-practice)
  - [3. Adding a Default Flow](#3-adding-a-default-flow)
  - [4. Merging with a Converging Inclusive Gateway](#4-merging-with-a-converging-inclusive-gateway)
  - [5. Exercise - Flight booking scenario](#5-exercise---flight-booking-scenario)
  - [6. Fix the process: Inclusive gateway challenge](#6-fix-the-process-inclusive-gateway-challenge)
    - [Step 1: Choose the correct gateway](#step-1-choose-the-correct-gateway)
    - [Step 2: Synchronize the process](#step-2-synchronize-the-process)
    - [Step 3: When does the process continue?](#step-3-when-does-the-process-continue)
  - [7. Takeaways](#7-takeaways)

## 1. Introduction to the Inclusive Gateway

In process modeling, not all decisions are either/or. Sometimes multiple outcomes can happen at once. Inclusive gateways make this possible.

An inclusive gateway activates one or more outgoing paths based on the conditions you define. Each condition is evaluated separately.

![inclusive-gateway](img/inclusive-gateway.png)

If multiple conditions are true, multiple paths can execute at the same time. This flexibility allows your process to respond to different combinations of conditions in real-world workflows.

Each gateway type controls process flow differently. Some gateways enforce strict choices while others allow parallel or flexible paths.

- Inclusive gateway (OR gateway): Use an inclusive gateway when more than one condition can be true at the same time. There are two types (Both gateway types work together to manage complex workflows.):
  - Diverging (split): Evaluates each condition and activates one or more paths.
  - Converging (merge/join): Waits for active paths to complete before continuing.
- Exclusive gateway (XOR gateway): Allows only one path to continue. These are ideal for simple either/or logic.
- Parallel gateway (AND): Activates all outgoing paths at once, without evaluating conditions.

> Inclusive gateways let you model flexible, real-world decisions, where multiple outcomes may happen simultaneously.

## 2. Using Inclusive Gateways in Practice

Imagine a process for choosing a meal. There are two options: **pasta** and **salad**.

- With an **exclusive gateway**, you must choose **either** pasta or salad.
- With an **inclusive gateway**, you can choose **both**, and both tasks will run.

> Inclusive gateways model the real-world logic of 'and/or' decisions.

## 3. Adding a Default Flow

In BPMN, the default flow is marked with a small slash ( / ) on the outgoing sequence flow. This path is followed automatically when none of the other conditions evaluate to true.

![inclusive-default-flow](img/inclusive-default-flow.png)

If no condition is met and the gateway has no default flow, an incident is created. In Camunda 8, an incident indicates a problem during process execution. This means a process instance gets stuck at a specific point and requires user interaction to fix the issue.

In the case of an inclusive gateway, an incident would be created if a condition doesn't return a true or false value.

> A default flow ensures that your process always has a valid path to follow.

## 4. Merging with a Converging Inclusive Gateway

When multiple paths are active, your process must merge them safely. You'll now learn how the converging inclusive gateway synchronizes active paths before continuing.

A converging inclusive gateway merges multiple incoming paths before the next step in a process. It ensures that all active branches complete before the workflow continues.

It completes when:

1. All active incoming paths have arrived at least once, or
2. No remaining active path can still reach the gateway.

Inactive paths are ignored. The gateway waits only for paths actually activated at the earlier split.

Example: In the process below, once all selected dishes are complete, the table can be cleared. Each branch (pasta, salad, steak) represents a task activated at the earlier inclusive split. The converging inclusive gateway waits for all active tasks to finish before moving on to "Clean table."

![lunch-handling](img/lunch-handling.png)

BPMN file: [lunch-handling.bpmn](bpmn/lunch-handling.bpmn)

Scenario 1: Both pasta and salad tasks are active.

- → The gateway waits for both tokens to arrive
- → Once they do, the process continues to "Clean table."

Scenario 2: Only "Steak" is active.

- → When that token arrives, and no other paths can reach the gateway,
- → The process continues immediately.

> The converging inclusive gateway ensures that all active paths are complete before your process proceeds, maintaining accuracy and synchronization.

## 5. Exercise - Flight booking scenario

Flight Booking process including optional add-ons: meals, luggage, priority boarding.

The current model uses a mix of exclusive and parallel gateways, which limits flexibility. Your goal is to redesign it using an inclusive gateway to handle multiple or no add-ons efficiently.

The tasks are:

1. Redesign the process using an **inclusive gateway**
2. Add a **default flow** fro when no add-ons are selected

BPMN file: [flight-booking.bpmn](bpmn/flight-booking.bpmn)

![flight-booking](img/flight-booking.png)

Elements explanation:

- Flight booking started: the process begins when a customer initiates a flight booking
- Choose flight: the customer selects their desired flight.
- Choose add-ons: the customer is presented with options to add a meal, extra luggage, and priority boarding.
- Inclusive gateway: an inclusive gateway labeled "Add-ons selected?" is used to manage the selection of add-ons.
- Path one: Meal: If the meal option is selected, the task "Add meal to booking" is executed, followed by an end event "Meal added".
- Path two: Extra Luggage: If extra luggage option is selected, the task "Add extra luggage to booking" is executed, followed by an end event "Luggage added".
- Path three: Meal: If priority boarding option is selected, the task "Add priority boarding to booking" is executed, followed by an end event "Priority boarding added".
- Path four: Default path: If no add-ons are selected, the process follows the default path to an end event labeled "No add-ons selected".
- Pay for flight: after handling the add-ons, the customer proceeds to the payment for the flight and any selected add-ons.
- Flight booked: the process concludes with the flight booking confirmed.

Key points of this process: 

1. The inclusive gateway "Add-ons selected?" allows for multiple or no add-ons to be chosen.
2. A clearly defined default flow ensures that the process handles scenarios where no add-ons are selected.
3. The subprocess encapsulates the add-ons logic, simplifying the main process and making it more modular.

> Inclusive Gateway allows multiple add-ons to run independently and merge safely.

## 6. Fix the process: Inclusive gateway challenge

You're troubleshooting an e-commerce checkout process. Customers can select optional add-ons before placing an order, but something's wrong with how the flow behaves.

Your task: Identify and replace the incorrect gateways to ensure the process runs correctly.

Goal: Choose the right gateway configuration so the process handles multiple, single, or no add-ons without errors.

### Step 1: Choose the correct gateway

Customers can add options like:

- Gift wrapping
- Expedited shipping
- Personalized message

Some pick one, some pick all, some pick none.

Which gateway should you use to model this decision?

Answer: Inclusive gateways evaluate each condition independently and can activate multiple paths when their conditions are true.

### Step 2: Synchronize the process

Each add-on runs as its own task. Before the system can process a payment, it needs to wait until all active add-ons have finished. Which gateway should you use to merge them safely?

Answer: Converging inclusive gateway (Merge/Join). A converging inclusive gateway waits for all active paths to finish, or confirms that no other paths can still reach it before continuing. There's no need for a default flow here; the join automatically continues once conditions are met.

### Step 3: When does the process continue?

In a case where only "Gift wrapping" was selected, when does the converging inclusive gateway allow the process to continue?

Answer: When the gift wrapping task is done, and no other active paths remain. The inclusive join completes when all active tokens have arrived or when no other active branches can reach it

## 7. Takeaways

- Inclusive gateways (OR gateways) are used in BPMN to diverge the flow of multiple paths based on conditions.
- Inclusive gateways can activate multiple paths simultaneously.
- Using a default flow on diverging inclusive gateways ensures that your process continues even if no conditions are met.
- Converging inclusive gateways merge incoming paths before the sequence flow continues.

---

Last updated at 2026-12-21