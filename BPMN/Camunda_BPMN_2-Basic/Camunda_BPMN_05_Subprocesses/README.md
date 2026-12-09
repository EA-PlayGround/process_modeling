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

Use an embedded subprocess when the logic belongs inside the parent process and does not need to be reused somewhere else.

An embedded subprocess groups related steps inside the same (parent) process. It helps you clean up the model without turning that logic into a separately managed process. It

- Stays inside the parent process, not a separate reusable process
- Starts when the flow reaches it -- when the token in the parent process enters this grouped section.
- Finishes after the last step inside it -- completes when the final step inside the grouped section is done.

BPMN file: [embedded_subprocess.bpmn](./bpmn_file/embedded_subprocess.bpmn)

![embedded_subprocess](img/embedded_subprocess.png)

> [!Note]
> - Use Embedded Subprocess when the work belongs to this process, the steps are tightly related, and reuse is not the main goal
> - Avoid Embedded Subprocess when the same grouped logic should be across multiple processes, that is usually a sign to use a call activity instead.

## 5.3 Collapsed and Expanded Views

Collapsed and expanded views change how the subprocess looks in the model. They do not change how the subprocess runs.

Use **Collapsed View** when you want a cleaner parent diagram and do not need to show the internal steps right now:

BPMN file: [Invoice_Handling_Collapsed.bpmn](./bpmn_file/Invoice_Handling_Callapsed.bpmn)

![Invoice_Handling_Collapsed](img/Invoice_Handling_Collapsed.png)

Use **Expanded View** when the internal logic matters and learners need to see what happens inside the subprocess:

BPMN file: [Invoice_Handling_Expanded.bpmn](./bpmn_file/Invoice_Handling_Expanded.bpmn)

![Invoice_Handling_Expanded](img/Invoice_Handling_Expanded.png)

## 5.4 Boundary Events with Embedded Subprocesses

Use a boundary event when you need the subprocess to react to a condition, delay, or exception without forcing that logic into the main path.

Avoid it when you cannot explain what triggers the alternate path or why the reaction belongs at the subprocess boundary.

## Exercise 1

## Exercise 2

## Wrap up

---

Last updated at 2026-12-08