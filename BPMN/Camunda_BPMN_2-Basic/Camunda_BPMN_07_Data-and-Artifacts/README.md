# BPMN - Data and Artifacts

- [BPMN - Data and Artifacts](#bpmn---data-and-artifacts)
  - [1. Artifacts](#1-artifacts)
    - [1.1 BPMN Artifacts Overview](#11-bpmn-artifacts-overview)
    - [1.2 Annotations - Make process steps clearer](#12-annotations---make-process-steps-clearer)
    - [1.3 Groups](#13-groups)
    - [1.4 Data Objects](#14-data-objects)
    - [1.5 Collection Data Object](#15-collection-data-object)
  - [2. Data - Data Stores](#2-data---data-stores)
  - [3. Exercise - A Library Book Loan Process](#3-exercise---a-library-book-loan-process)
  - [4. Wrap Up](#4-wrap-up)

## 1. Artifacts

### 1.1 BPMN Artifacts Overview

> [!note] Why Artifacts Matter?
> Not every element in a BPMN diagram represents a task or flow. Sometimes, you need to add context or categorize elements to clarify what's happening. This is the role of BPMN artifacts.

Artifacts are **optional**, but they become valuable when your process needs additional explanation, categorization, or supporting data. Use them to improve clarity for stakeholders without altering execution logic.

![artifact-opening](img/artifact-opening.png)

BPMN file: [artifact-opening.bpmn](bpmn/artifact-opening.bpmn)

- The group named **"Order information"** visually groups the tasks involved with order information.
- The order information is created and sent with the start of a process instance and used in the task **"Review order"**.
- An annotation is added to the **"Review order"** task to give the reader more context for what happens during this task.

Artifacts are visual elements that provide supporting information in a BPMN diagram. They don't influence how the process moves from one task to another, but they enhance model clarity, provide context, and make your model straightforward for stakeholders to understand.

Artifacts don't affect process flow, while using them helps you:

- Clarify the purpose of a task or subprocess
- Show related supporting data
- Group related tasks for visual organization
- Annotate decision or business rules

Use them when you want your model to communicate more than execution logic alone.

> Artifacts help you explain, clarify, and organize your models, without impacting execution. Use them to add context, document supporting data, or visually group related elements.

### 1.2 Annotations - Make process steps clearer

Annotation add textual explanations that clarify what's happening in a task or flow.

![annotation](img/annotation.png)

BPMN file: [annotation.bpmn](bpmn/annotation.bpmn)

In BPMN diagram, even small clarifications can prevent confusion. Annotation allow you to provide helpful context without altering the actual process flow.

> Definition:
> 
> An annotation is a small comment that adds context, clarification, or instructions to a BPMN element. The don't change how the process runs, they just help others understand it.

When should you use annotations?

- When a task needs explanation or a business rule isn't obvious
- When collaboration with developers or analysts who need extra context
- When reviewers might ask, "Why is this here?"
- When documenting assumptions or known limitations

> [!Tip]
> Keep annotations clear and concise. They should support your diagram, not overwhelm it.

![annotation-sample](img/annotation-sample.png)

BPMN file: [annotation-sample.bpmn](bpmn/annotation-sample.bpmn)

In this example, an annotation ("Verify sender") explains why the **"Review order"** task is performed. It adds clarity for both developers and business users.

### 1.3 Groups

Groups visually groups related tasks without affecting execution or sequencing.

Use groups in BPMN diagrams to visually cluster related steps. They help you organize information and improve readability, without altering the actual process flow.

![group](img/group.png)

BPMN file: [group.bpmn](bpmn/group.bpmn)

This group visually surrounds the **"Order received"** event and the **"Review order"** task, marking them as part of the same "logical" activity cluster.

A group appears as a **dashed rectangle** that surrounds multiple elements. It doesn't impact the flow; it simply shows which steps belong together.

The reason of using group is to organize related tasks visually, improving clarity without affecting flow or execution.

> [!Tip]
> Groups are especially helpful in complex diagrams, making it easier for viewers to follow related steps at a glance.

| Group | Subprocess |
| --- | --- |
|**Groups are about characterization and analysis:** They serve as visual markers for organization and do not affect execution. | **Subprocesses are about encapsulation and execution:** They include activities that are part of the process flow and influence the execution. |

> Groups make it easier for others to scan and understand your diagrams, especially in larger, more complex models.

### 1.4 Data Objects

Data objects show the flow of information used or created during the process.

Data objects show how information moves through your process. They clarify which tasks create or consume specific pieces of information.

![data-object](img/data-object.png)

BPMN file: [data-object.bpmn](bpmn/data-object.bpmn)

- What they are: data objects act as **visual indicators** for data that is used, produced, or referenced by a task in a process model. They help clarify which activities depend on or result in specific information.
- How they appear: a data object looks like a rectangle with the upper-right corner folded over, like a document icon. It may include annotation and connect to tasks or events using association lines.
- When to use them: use data object when a task generates, modifies, or relies on specific information. They help clarify dependencies in the process and make the diagram easier to interpret.

BPMN file: [data-object-sample.bpmn](bpmn/data-object-sample.bpmn)

![data-object-sample](img/data-object-sample.png)

- Order data: is created at the started of the process and is used in the task **"Check order"** and **"Print receipt"**.
- Receipt: is generated in **"Print receipt"** task and then used in **"Send parcel"** task.

> Data objects help clarify what information each activity needs or produces. This ensures your diagrams are not only correct but also easier to follow.

### 1.5 Collection Data Object

Why use a collection data object? When your process involves a set of data, such as multiple invoices, approval requests, or shipping items, you need a way to show it. That's where collection data objects come in.

They help you model **grouped or batch processes**, and ensure your diagram reflects real-world complexity in a clean, readable way.

A collection data object is a regular data object that includes a stack marker to indicate multiple instances of data. You can think of it like a folder that contains multiple documents.

- They represent sets of data: Use them when your process needs to manage a group of items, like a queue of tasks or a batch of approvals.
- They use a stack symbol: Look for the three vertical lines on the data object icon. That's the marker for a collection.
- They're still data objects: Aside from the stack symbol, they behave just like regular data objects in terms of flow and connection.


Use data objects when:

- You're modeling a process that handles multiple instances of the same thing
- You want to keep your diagram clean without duplicating objects
- You need to represent batch behavior

## 2. Data - Data Stores

A data store is a visual modeling element that represents a persistent location where process data can be stored and retrieved.

In BPMN diagrams, data stores use a cylinder symbol placed outside the main process flow, indicating the data exists independently of any single process instance.

While data objects represent data that is created, used, or updated within a specific process instance, data stores represent persistent data repositories shared across multiple instances. Examples include databases, document archives, or external systems.

Data association lines: Dotted arrows connected to a data store represent data associations. Indicating the direction in which data is read from or written to the store.

![data-store](img/data-store.png)

BPMN file: [data-store.bpmn](bpmn/data-store.bpmn)

BPMN data stores are primarily used for documentation and modeling, not execution. Key use cases include:

- Identifying points in a process where persistent data is read, updated, or stored
- Representing long-lived or shared data repositories outside the process runtime
- Clarifying dependencies between process steps and external systems
- Supporting stakeholder discussions by mapping out which systems store or influence data across workflows

> [!Tip]
> Use descriptive names (for example, "Invoice database" or "Customer repository") to clarify what type of data the store contains.

> Data stores clarify how processes connect with shared or persistent data, helping teams visualize dependencies and external data sources.

## 3. Exercise - A Library Book Loan Process

In this exercise, you'll model a real-world library system that digitizes its book loan process. You will build a diagram, add data elements, and reinforce contextual information without affecting the process flow.

Book loan process scenario: A library system is digitizing its book lending process. The process begins when a loan request is received. The availability of the book is checked, and based on the result:

- If available, the book is reserved.
- If not available, the request is rejected.

The requester is notified in either case.

My diagram: [exercise_book-loan_mine.bpmn](bpmn/exercise_book-loan_mine.bpmn)

![exercise_book-loan_mine](img/exercise_book-loan_mine.png)

Solution: [exercise_book-loan_solution](bpmn/exercise_book-loan_solution.bpmn)

![exercise_book-loan_solution](img/exercise_book-loan_solution.png)

## 4. Wrap Up

Artifacts do not affect the sequence flow.

Annotations serve as a means to add descriptive text or explanations to elements within a BPMN diagram.

Groups are used to visually categorize or cluster elements within a BPMN diagram.  

Data objects represent information that is input into, output from, or transformed within the process. 

Data stores symbolize a storage location for data that persists beyond the life of the process.

Collection data objects are specific types of data objects used when data consists of multiple elements, such as a list of orders.

---

Last updated at 2026-12-17