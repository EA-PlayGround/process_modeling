# BPMN Overview (Camunda Academy)

Course link: https://academy.camunda.com/bpmn-overview/

- [BPMN Overview (Camunda Academy)](#bpmn-overview-camunda-academy)
  - [1. Introduction](#1-introduction)
    - [Introduction to BPMN](#introduction-to-bpmn)
    - [Main BPMN Elements](#main-bpmn-elements)
      - [BPMN Diagram Example: Linear Process](#bpmn-diagram-example-linear-process)
      - [BPMN Process with Exclusive Gateway](#bpmn-process-with-exclusive-gateway)
      - [Simulating a process: token flow](#simulating-a-process-token-flow)
  - [2. Gateways](#2-gateways)
  - [3. Challenge Practice](#3-challenge-practice)

## 1. Introduction

### Introduction to BPMN

BPMN maps out your business processes in a **standardized**, **clear**, and **visual** format.

- BPMN is an open standard notation (https://www.omg.org/spec/BPMN) helping you to model your business processes in a clear, visual format.
- BPMN includes a set of symbols (https://camunda.com/bpmn/reference/) for modeling both complex and simple process workflows.

Below are the basic BPMN Symbols representations:
- Start Event: This shows what causes the process to start. This happens regardless of th process.
- Task: This is a step in the process. Task describe what needs to be done.
- Sequence Flow: This connects flow elements in a process. It makes the direction for the process flow.
- Gateway: This is a decision point that can adjust the path of a flow based on certain conditions.
- End Event: This represents the end of the process. You can have one or more end events in a process.

BPMN helps bridge the gap in communication between business, IT teams, and anyone else involved in process modeling in the organization.

BPMN diagrams are represented in XML which allows process engines to execute them, so that developers can easily implement and deploy processes. See source from the [samplebpmn.bpmn](./samplebpmn.bpmn) which illustrating as below:

![sample bpmn diagram](img/samplebpmn.png)

BPMN is maintained by The Object Management Group (https://www.omg.org/), it is a core tool in **Business Process Management -- or BPM --** which is all about optimizing how work gets done and helping a business run smoother.

BPMN is **vendor-neutral**, **widely adopted**, and built for long-term success.

### Main BPMN Elements

BPMN classifies the graphical elements by categories so users can easily recognize them.

One category is represented by the **flow elements**: there are building blocks of any diagram and include events, tasks and gateways.

- Events: describes things that happen before, during, or at the end of a process. They can happen regardless of the process, or as a result of the process. You can react to events or trigger events.
- Tasks: steps in a process; these are activities that have to be done.
- Gateways: elements that represent multiple possible paths in a process. Later in this course, you will learn more about two of the most commonly used gateway types: exclusive gateways and parallel gateways.

Another category is represented by **connecting elements**. They define how the flow elements relate to each other and include the sequence flows:

- Sequence flows (arrows) show the order of the elements in a process and how they connect to each other

#### BPMN Diagram Example: Linear Process

![linear-process-sample](img/linear-process-sample.png)

BPMN file: [linear_process.bpmn](./linear_process.bpmn)

Modeling tool: BPMN Modeler for VS Code

| Key Element | Best Practice |
| --- | --- |
| Start Event | The **start event** shows which event causes the process to start. This one is labeled "Order received".<br/>As a best practice, when you label an event, **use the past tense**, because the action already happened when the event triggers. |
| Sequence Flow | The **sequence flow** marks the direction for the process flow.<br/>In this example, the flow indicates that after receiving the order, the next step is the task "Send order confirmation." |
| Task | The **task** is a step in a process. In this example, after receiving the order, you must send a confirmation. The task is labeled "Send order confirmation".<br/>As a best practice, when you label a task in the diagram, always use the format: **verb + object**. |
| Intermediate Event | The **intermediate event** represents a status reached in the process that you want to model explicitly.<br/>As an example use case: perhaps you consider reaching a certain status to be a milestone, in which case, you may want to measure the time until the milestone is reached. |
| End Event | The **end event** represents the end of a process. You can have one or more end events in a process.<br/>An example use case for multiple end events would be a conditional process that takes different routes based on business rules (for example, an order being either accepted or rejected). |

#### BPMN Process with Exclusive Gateway

The exclusive gateway helps representing multiple possible paths.

![exclusive-gateway-sample](img/exclusive-gateway-sample.png)

BPMN file: [exclusive_gateway.bpmn](./exclusive_gateway.bpmn)

| Key Element | Best Practice |
| --- | --- |
| Exclusive Gateway | In this example, the gateway shows that there are two possible outcome: to send the items with, or without insurance (since out of stock).<br/>As best practice you should **label gateways using a question mark**. |

#### Simulating a process: token flow

In BPMN, a **token** is a conceptual marker that shows the flow of a process.

Log in to Camunda web: https://hub.camunda.io/

## 2. Gateways

## 3. Challenge Practice

---

Last updated at 2026-11-29