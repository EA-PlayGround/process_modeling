# BPMN - Inclusive Gateway

- [BPMN - Inclusive Gateway](#bpmn---inclusive-gateway)
  - [1. Introduction to the Inclusive Gateway](#1-introduction-to-the-inclusive-gateway)
  - [2. Using Inclusive Gateways in Practice](#2-using-inclusive-gateways-in-practice)
  - [3. Adding a Default Flow](#3-adding-a-default-flow)
  - [4. Merging with a Converging Inclusive Gateway](#4-merging-with-a-converging-inclusive-gateway)
  - [5. Exercise - Flight booking scenario](#5-exercise---flight-booking-scenario)
  - [6. Fixe the process: Inclusive gateway challenge](#6-fixe-the-process-inclusive-gateway-challenge)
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

## 6. Fixe the process: Inclusive gateway challenge

## 7. Takeaways

---

Last updated at 2026-12-20