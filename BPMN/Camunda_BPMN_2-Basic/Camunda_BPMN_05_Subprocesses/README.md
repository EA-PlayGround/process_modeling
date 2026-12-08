# BPMN Subprocesses

- [BPMN Subprocesses](#bpmn-subprocesses)
  - [5.1 What are subprocesses and why use them?](#51-what-are-subprocesses-and-why-use-them)
  - [5.2 Embedded subprocesses](#52-embedded-subprocesses)
  - [5.3 Collapsed and Expanded Views](#53-collapsed-and-expanded-views)
  - [5.4 Boundary Events with Embedded Subprocesses](#54-boundary-events-with-embedded-subprocesses)
  - [Exercise 1](#exercise-1)
  - [Exercise 2](#exercise-2)
  - [Wrap up](#wrap-up)

## 5.1 What are subprocesses and why use them?

Reasons to use subprocesses:

- Subprocesses help you group related work inside a larger process. That makes your diagram easier to read, easier to explain, and easier to maintain.
- They also help you structure the workflow more clearly by putting connected steps into one defined area of the model instead of scattering them across the parent process.

Sample subprocess BPMN file: [sample subprocess](./bpmn_file/sample_subprocess.bpmn)

![sample subprocess](img/sample_subprocess.png)

In this example, choose add one `Sub-process (expanded)` from the context menu:

![add-subprocess-expanded](img/add-subprocess-expanded.png)

Using a subprocess can help you:

1. Simplify the parent process
2. Create a clearer visual distinction between related steps
3. Show where one chunk of work begins and ends
4. Create a useful scope for handling events around that work later

Sample "Invoice Handling" with subprocess: [Invoice_Handling.bpmn](./bpmn_file/Invoice_Handling.bpmn)

![Invoice_Handling](img/Invoice_Handling.png)

Key terms:

- Parent process: the main process that contains or calls other logic.
- Embedded subprocess: grouped logic that stays inside the parent process.
- Call activity: a reusable process that is stored separately and called from another process.

## 5.2 Embedded subprocesses

## 5.3 Collapsed and Expanded Views

## 5.4 Boundary Events with Embedded Subprocesses

## Exercise 1

## Exercise 2

## Wrap up

---

Last updated at 2026-12-07