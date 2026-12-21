# BPMN - Markers

- [BPMN - Markers](#bpmn---markers)
  - [Introduction to markers](#introduction-to-markers)
  - [Marker types](#marker-types)
  - [Multi-instance marker](#multi-instance-marker)
  - [Exercise 1 - training process](#exercise-1---training-process)
  - [Exercise 2 - Choose the marker](#exercise-2---choose-the-marker)
    - [Scenario 1: Jazz Festival Promotion](#scenario-1-jazz-festival-promotion)
    - [Scenario 2: Customer Check In](#scenario-2-customer-check-in)
    - [Scenario 3: New Tool Rollout](#scenario-3-new-tool-rollout)
  - [Key takeaways](#key-takeaways)

> [!Note]
> The term "marker" is not part of the BPMN standard specification itself but is a term used within the context of Camunda, a process automation tool. Camunda utilizes markers to define specific behaviors for activities in BPMN diagrams, such as converting a sub-process to an ad-hoc sub-process. This functionality is part of Camunda's implementation of BPMN and is not a standard feature of BPMN itself.

## Introduction to markers

You can add markers to an activity to define a specific behavior for that activity.

Each BPMN marker type defines a different activity behavior.

![marker-types](img/marker-types.png)

1. Loop markers: Indicates **an activity repeats in a loop**, checking a condition before or after each repetition. Used for tasks that must run multiple times.
2. Ad-hoc markers: **Applied to subprocesses**, allowing contained activities to be performed any number of times, in any order. Useful for unstructured or flexible processes.
3. Compensation markers: Designates an activity as a compensation handler, **used to undo or compensate for previously completed actions** in a process.
4. Multi-instance markers (parallel or sequential): Shows that **an activity runs multiple times, either in parallel or sequentially**. Used when the number of instances is known in advance.

Example: Repeat Pay Invoice Activity.

![repeat-pay-invoice](img/repeat-pay-invoice.png)

BPMN markers are used to add clarity and specificity to process models by visually indicating special behaviors or conditions associated with activities.

By incorporating markers, modelers can represent complex scenarios (such as repeated tasks or compensatory actions) directly within the diagram, making the process logic more transparent.

## Marker types

Selecting the right marker depends on the specific process scenario and the behavior you need to model.

Each BPMN marker type defines a unique behavior and is represented by a distinct visual symbol.

| Marker Type | Behavior | Memo |
| --- | --- | --- |
| Loop Marker | A loop marker appears as a circular arrow symbol. When you add a loop marker to an activity, the activity runs multiple times in a loop and checks a specific condition before or after each repetition. | The loop marker can be modeled in Camunda Modeler, but it is not supported for execution by the Camunda engine. |
| Ad-hoc marker | An ad-hoc marker appears as a tilde symbol. You can only use the ad-hoc marker on the subprocess. | This means that when adding this marker your task becomes an ad-hoc subprocess. All activities inside the ad-hoc subprocess can run any number of times and in any order. In other words, you perform these activities in an ad-hoc manner. |
| Compensation marker | The compensation marker is shown as two backward-facing arrows. It designates an activity as a compensation handler, which is triggered to undo or compensate for previously successfully completed actions. Compensation markers are fully supported by the Camunda engine. | The marker is included by default on a compensation handler, which is an activity that is associated to a compensation boundary event. |
| Multi-instance marker | The multi-instance marker is represented by three vertical lines (parallel) or three horizontal lines (sequential) at the bottom of an activity. It signals that the activity will be executed multiple times, and process instances run either simultaneously (parallel) or one after another (sequential). | Important! The number of instances must be defined before the execution begins. |

## Multi-instance marker

A multi-instance marker will run an activity multiple times and it can be either parallel or sequential.

- Parallel marker: When used on an activity, it will run all instances of that activity simultaneously.
- Sequential marker: When used on an activity, it will run the instances in a sequence, one at a time.

Multi-instance markers will run an activity multiple times, either in parallel or sequentially.

The number of instances is defined with a variable which make it easy to adjust it without changing the entire process.

The number of instances must be defined by the time the token arrives at the multi-instance activity and not after it starts.

## Exercise 1 - training process

![training-process-original](img/training-process-original.png)

BPMN file: [training-process-original](bpmn/training-process.bpmn)

Mission: Improve this process to allow the number of scheduled sessions for each topic to vary. This means the process needs to handle a dynamic amount of process instances for each training session.

> [!Tip]
> Since the steps to prepare the session for each topic are the same, they can be turned into a subprocess. The instances of this subprocess occur at the same time.

Answer: Turn the preparation steps into a subprocess/call activity and add a **multi-instance parallel marker**.

## Exercise 2 - Choose the marker

### Scenario 1: Jazz Festival Promotion

BPMN file: [jazz-festival-promotion.bpmn](bpmn/jazz-festival-promotion.bpmn)

An outdoor jazz festival is scheduled to happen at a neighborhood park. The event company wants to promote the event in the neighborhood.

The event company hires multiple employees to each deliver multiple flyers to local businesses and households.

The deliveries all happen at the same time.

![jazz-festival-promotion](img/jazz-festival-promotion.png)

What kind of multi-instance marker can be used for the Deliver flyers task?

Answer: Parallel (A parallel multi-instance marker should be used, since the deliveries will happen by multiple people at the same time.)

### Scenario 2: Customer Check In

BPMN file: [customer-check-in.bpmn](bpmn/customer-check-in.bpmn)

It’s opening night for a blockbuster movie.

Customers pre-ordered their tickets online. The theater has sold out and there is one lobby attendant.

For each customer that arrives in line, the lobby attendant needs to scan the customer’s ticket QR code, tell them the theater room number, and move the velvet rope so they can enter the theater.  

![customer-check-in](img/customer-check-in.png)

What kind of multi-instance marker can be used for the Check-in the customer call activity.

Answer: Sequential. (A sequential multi-instance marker should be used. Customers are checked in one-at-a-time in line, and the number of instances equals the number of tickets purchased. If there were multiple lobby attendants, then the Check-in the customer subprocess could be done in parallel. )

### Scenario 3: New Tool Rollout

BPMN file: [new-tool-rollout.bpmn](bpmn/new-tool-rollout.bpmn)

A company needs a new payment management tool.

After selecting the new tool, the company purchases it and then needs to roll it out to all employees.

They do so by sending a signup email to all employees on the same day.

![new-tool-rollout](img/new-tool-rollout.png)

What kind of multi-instance marker can be used for the Send tool signup emails task?

Answer: Parallel (A parallel multi-instance marker should be used. The emails are sent to all employees at once. If a sequential multi-instance marker was used, then each of the employees would receive the email one-at-a-time.)

## Key takeaways

You can add markers to an activity to define a specific behavior for that activity.

While some markers are supported only in design mode (Loop marker), others are great for modeling AI agents (ad-hoc marker).

Loop marker:

- Run activity multiple times in a loop
- Checks for conditions before/after each repetition
- Cannot be executed by the Camunda engine

Ad-hoc marker:

- Only used on a subprocess (turns into an ad-hoc subprocess)
- Activities can be run any number of times, in any order
- Great for modeling AI agents

Compensation marker:

- Defines a compensation handler (attached to a compensation boundary event)
- Supported by Camunda engine
- Learn more in the BPMN Compensation course

Multi-instance marker:

- Can run a dynamic number of process instances on the same activity
- Number must be defined before instances take place
- Parallel: run instances at the same time
- Sequential: run instances one-at-a-time

---

Last updated at 2026-12-21