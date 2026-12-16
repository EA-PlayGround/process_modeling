# BPMN - Messages and Collaboration

- [BPMN - Messages and Collaboration](#bpmn---messages-and-collaboration)
  - [1. Introduction](#1-introduction)
    - [1.1 Introduction to BPMN Messages](#11-introduction-to-bpmn-messages)
      - [1.1.1 What are Messages?](#111-what-are-messages)
      - [1.1.2 Types of Messages](#112-types-of-messages)
      - [1.1.3 Examples of BPMN Message Use cases](#113-examples-of-bpmn-message-use-cases)
      - [1.1.4 Example Process: Order Pizza](#114-example-process-order-pizza)
  - [1.2 Message Tasks vs. Message Events](#12-message-tasks-vs-message-events)
    - [1.2.1 Modeling a Status Reached](#121-modeling-a-status-reached)
      - [1.2.1.1 Using Message Tasks](#1211-using-message-tasks)
      - [1.2.1.2 Using Message Events](#1212-using-message-events)
      - [1.2.1.3 Best Practice](#1213-best-practice)
  - [2. Orchestration and Collaboration](#2-orchestration-and-collaboration)
    - [2.1 Orchestration and Collaboration Diagrams](#21-orchestration-and-collaboration-diagrams)
      - [2.1.1 Pizza Order Process -- Collaboration Example](#211-pizza-order-process----collaboration-example)
      - [2.1.2 Collaboration Diagram with Collapsed Pool](#212-collaboration-diagram-with-collapsed-pool)
    - [2.2 Exercise - Self Service Restaurant](#22-exercise---self-service-restaurant)
  - [3. Communication Patterns in Collaboration](#3-communication-patterns-in-collaboration)
    - [3.1 Synchronous Communication](#31-synchronous-communication)
    - [3.2 Asynchronous Communication](#32-asynchronous-communication)
  - [4. Wrap Up - Key Takeaways](#4-wrap-up---key-takeaways)

## 1. Introduction

### 1.1 Introduction to BPMN Messages

#### 1.1.1 What are Messages?

Messages enable communication between processes and other systems.

In BPMN, messages represent communication like orders, notifications, requests, or acknowledgments.

Participants exchange these messages in a business process.

> Messages are typically associated with events and flows. However, you can also use them in tasks.

BPMN Symbols:

- Message events
- Send and receive tasks
- Message flow

#### 1.1.2 Types of Messages

Messages can be throwing and catching, in both events and tasks.

- Catching (Receive) Messages are **passive** and represent the acceptance or receipt of messages by a participant or process. (Using openwork notation)
- Throwing (Send) Messages are **active** and represent the initiation or sending of messages to another process or system. (Using filled notation)

#### 1.1.3 Examples of BPMN Message Use cases

| Use Case | Description |
| --- | --- |
| Orders | In an order processing scenario, messages are used to communicate between the customer and the supplier. E.g., when a customer places an order, a message is sent to the supplier to initiate the fulfillment process.|
| Notifications and Acknowledgments | Messages can be used to send status updates between systems or participants. E.g., a system might send a notification message to a user when a task is completed or when approval is required. |
| Requests | Many business processes involve a request and response pattern. E.g., a department might send a request message for information or resources, and the recipient responds with the necessary data or approval. |

#### 1.1.4 Example Process: Order Pizza

BPMN file: [order_pizza.bpmn](./bpmn/order_pizza.bpmn)

![order_pizza](img/order_pizza.png)

In the example, the process starts when the customer is feeling hungry. They choose the pizza, then they order the pizza. At this point they **wait** fro the pizza to arrive.

The process uses messages to communicate with the restaurant.

When the customer orders a pizza, a message is sent to the restaurant. Then the restaurant starts to bake the pizza.

When the restaurant is done with the pizza, they send a message back. The passive part of the communication is marked with the pizza received catching message event.

This basically means that the process will wait there until the pizza is received.

## 1.2 Message Tasks vs. Message Events

![message_tasks_vs_message_events](img/message_tasks_vs_message_events.png)

The **execution semantics** of send and receive message tasks are identified to those of send and receive message events, so you can represent the same process using either tasks or events.

However, you should be aware of the differences that go beyond visual representation.

BPMN file: [message_tasks_vs_message_events.bpmn](bpmn/message_task_vs_message_event.bpmn)

> [!tip]
> In both cases, a **send message is active**, while a **receive message is passive**.
>
> Always keep this distinction in mind when choosing one element over the other.

| | Message Tasks | Message Events |
| --- | --- | --- |
| Naming | Named to indicate an **action to be taken** (e.g., "Order Pizza") | Named to indicate a **status reached** (e.g., "Pizza received") |
| Usage | Used when **one or more boundary events** needs to be attached | Used when a message **starts the process** or **triggers or interrupts the flow** |

### 1.2.1 Modeling a Status Reached

You can model a status reached using either a message task or a message events, as below. However, the recommended approach is to **use message events to indicate a change in status, since receive messages are passive**.

#### 1.2.1.1 Using Message Tasks

BPMN file: [message_task.bpmn](bpmn/message_task.bpmn)

![message_task](img/message_tasks.png)

- A receive **message task** is used to model receiving the pizza
- A **timer boundary event** is attached to the message task, which allows the customer to cancel the order if delivery takes longer than two hours
- A task is used to model the receiving of the pizza. (Remember that *receive messages are passive*. In this case the task does not represent an activity, but rather a status reached.)

#### 1.2.1.2 Using Message Events

BPMN file: [message_events.bpmn](bpmn/message_event.bpmn)

![message_events](img/message_events.png)

- A message event is used to send events to the internal reporting system, alongside the main business logic.
- In this case, the **Pizza received** message event indicates that the pizza has been received (a status has been reached).

#### 1.2.1.3 Best Practice

Use a **task for sending (active)** messages and an **event for receiving (passive)** messages.

This helps to clarify which parts of the process require an action to be taken, and which parts don't.

Refer to the "Order Pizza" process in the beginning.

![Order Pizza](img/order_pizza.png)

Furthermore:

- Name tasks and events clearly
  - For **receive** message tasks / events: Use an *object + past-tense verb* format ("Packaged received", not "Receive package")
  - For **send** message tasks / events: Use a *verb + object* formate ("Send package")
- Use tasks for actions and events for status changes

## 2. Orchestration and Collaboration

### 2.1 Orchestration and Collaboration Diagrams

Orchestration diagram: in orchestration, all tasks are included in a single pool. The orchestrator makes sure you assign tasks correctly in each participant lane, as below:

![orchestration_diagram](img/orchestration_diagram.png)

BPMN file: [orchestration_diagram.bpmn](bpmn/orchestration_diagram.bpmn)

Collaboration diagram: in collaboration, each participant manage their own tasks. Participant are represented in separate pools, as below sample. Interactions between participants are modeled using **message flows**.

> **Message flows** are arrows that connect message events an tasks. These arrows indicate how messages move between participants in a process and show the direction in which messages are exchanged.

![collaboration_diagram](img/collaboration_diagram.png)

BPMN file: [collaboration_diagram.bpmn](bpmn/collaboration_diagram.bpmn)

#### 2.1.1 Pizza Order Process -- Collaboration Example

![pizza_order_collaboration](img/pizza_order_collaboration.png)

BPMN file: [pizza_order_collaboration.bpmn](bpmn/pizza_order_collaboration.bpmn)

1. When the customer orders a pizza, the restaurant receives the request (message start event).
2. When the customer is inquiring about the pizza, the message flows end at the side of the pool. This means that the customer interacts with the restaurant at this point. The diagram does not show how the restaurant responds, either because there is no standard process or the interaction is outside the diagram's scope.
3. When the restaurant delivers the pizza, the customer receives a message. In the diagram, you recognize this as the "Pizza arrived" message event.
4. You can connect two tasks with two message flows, such as "Collect money" and "Pay for pizza." This shows the customer and the delivery person interact directly: the customer provides payment and the delivery person gives them the bill.

#### 2.1.2 Collaboration Diagram with Collapsed Pool

BPMN file: [pizza_order_collaboration_collapsed_pool.bpmn](bpmn/pizza_order_collaboration_collapsed_pool.bpmn)

![pizza_order_collaboration_collapsed_pool](img/pizza_order_collaboration_collapsed_pool.png)

This gives a clear, **one-perspective view** of the collaboration diagram.

> [!note]
> Collapsed Pools are commonly used to show the different services or processes that connect to the expanded process.

### 2.2 Exercise - Self Service Restaurant

In this exercise you will create a new, improved process for a self service restaurant for handling orders.

Currently, guests place their order at the cashier and receive their meals on call from the kitchen. This needs to be adapted to handle the increasing demand.

Different roles' activities:

- The Guest
  - Chooses a dish from the changing menu.
  - Places the order with an employee.
  - Waits until it is their turn to pick up the order.
- The Employee
  - Enters the order into the Point of Sale (POS) and collects the money from the guest.
  - Sets up a buzzer and gives it to the guest ("When the buzzer rings, your order is ready").
  - Informs the chef about the order.
  - Triggers the guest's buzzer when the meal is ready and then hands over the meal to the guest when they come to collect it.
  - If the guest does not respond in five minutes, they will call the guest over the PA system. They will repeat this until the guest responds.
- The Chef
  - Prepares the meal and places it on the serving shelf.
  - Informs the employee when the meal is ready.

![exercise2_2](img/exercise2_2.png)

BPMN file: [exercise2_2.bpmn](bpmn/exercise2_2.bpmn)

Solution file: [Self-service-restaurant process.bpmn](bpmn/Self-service-restaurant%20process.bpmn)

## 3. Communication Patterns in Collaboration

How messages are exchanged between elements in a BPMN collaboration diagram determines if the communication is synchronous or asynchronous.

### 3.1 Synchronous Communication

The sender of a message expects an immediate response from the receiver before processing with the next activity.

As below example, a customer orders a book in an online store where they directly handle and confirm the order (typically a couple of seconds, so the customer can wait for the answer).

![book_order_synchronous](img/book_order_synchronous.png)

BPMN file: [book_order_synchronous.bpmn](bpmn/book_order_synchronous.bpmn)

### 3.2 Asynchronous Communication

The sender of a message does not wait for an immediate response from the receiver. They can continue with other activities while waiting for the response asynchronously.

![book_order_asynchronous](img/book_order_asynchronous.png)

BPMN file: [book_order_asynchronous.bpmn](bpmn/book_order_asynchronous.bpmn)

> [!tip]
> For asynchronous request/response calls, you can use a send task for the request, and a following receive task or receive message event, to wait for the response (like in the example)

## 4. Wrap Up - Key Takeaways

- **Messages enable the communication between processes and other systems.** (You can express messages as events, tasks, or flows).
- **The execution semantics of send and receive message events is identical** with send and receive tasks, so you can express the very same thing with tasks or events.
- **In a collaboration diagram each participant in a process is represented in a separate pool.** Message flows between pools illustrate how participants communicate. This enables you to highlight the collaboration between different processes or participants.
- **In synchronous communication,** the sender of a message expects an immediate response.
- **In asynchronous communication,** you can use a send task for the request, and use a following receive task or receive message event to wait for the response.

---

Last updated at 2026-12-15