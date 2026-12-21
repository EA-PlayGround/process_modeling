# BPMN - Model Types

- [BPMN - Model Types](#bpmn---model-types)
  - [Introduction](#introduction)
  - [Model Types](#model-types)
    - [Strategic Process Models](#strategic-process-models)
    - [Operational Process Models](#operational-process-models)
  - [Exercise 1: Create a Strategic Model](#exercise-1-create-a-strategic-model)
  - [Exercise 2: Create an Operational Model](#exercise-2-create-an-operational-model)
  - [Exercise 3: Add Automation to Your Operational Model](#exercise-3-add-automation-to-your-operational-model)

## Introduction

Understanding BPMN model types helps you design process diagrams suited for different audiences. You'll explore two primary BPMN model types: Strategic and Operational.

Roles in the process:

- Process Analysts: These roles need detailed information so they can identify inefficiencies and suggest improvements.
- Process Managers or Process Owners: These roles only need a high-level understanding of how the overall process works.

Providing someone with excessive detail can overwhelm them, while giving too little prevents them from doing their job effectively. That's why BPMN provides two distinct ways to model.

- Strategic modeling, which provides a high-level overview
  - Imagine a house where the roof represents the strategic process model, which is a bird's-eye, high-level view of the process. This level helps stakeholders quickly understand the overall flow without getting lost in the details.
- Operational modeling, which provides low-level, specific detail about the workflow.
  - The base represents the operational process model, the detailed, low-level view that supports the entire structure. This view includes both human and technical workflow steps and shows how the process actually works in practice.

## Model Types

Understanding BPMN model types helps you select the appropriate level of detail for your audience. In this lesson, you'll examine how each model type serves different goals and roles in the process.

### Strategic Process Models

A strategic process model provides a high-level overview of a process. It is intentionally abstract, not meant for execution, and aims to help people understand what happens rather than how it happens.

Characteristics:

- High-level
- Logically abstract
- Not meant to be executable
- Mostly made up of undefined tasks
- Compact and easy to read
- Avoids complicated events or structures

BPMN file: [report-sick-leave.bpmn](bpmn/report-sick-leave.bpmn)

![report-sick-leave](img/report-sick-leave.png)

Goal: The goal of the strategic process model is to help anyone quickly understand the entire process, from start to finish, even those with no technical or BPMN experience.

While anyone can use a strategic process model, it is especially useful for roles focused on the big picture, such as:

- Process Managers
- Process Owners

### Operational Process Models

An operational process model shows a low-level, detailed view of a process.

It can document both:

- Human workflow, handled by process participants
- Technical workflow, handled by software or orchestration logic

This model type is logically concrete. In practice, it includes the level of detail needed to support execution and automation design. It often uses collaboration diagrams and may use lanes to show responsibility across participants or systems.

Characteristics:

- Low-level
- Logically concrete
- Coordinate details between human workflow and technical workflow
- Can be detailed and complex
- Often use collaboration diagrams instead of lanes

BPMN file: [call-center-support.bpmn](bpmn/call-center-support.bpmn)

![call-center-support](img/call-center-support.png)

Goal: The goal of the operational process model is to provide a detailed, executable view of the process. Roles that rely on operational models can include:

- Process Participants (focused on human workflow)
- Process Engineers(focused on technical workflow)
- Process Analysts (focused on the entire collaboration)

## Exercise 1: Create a Strategic Model

Strategic model best practices:

- Model the process end-to-end: Model the entire process from start to finish. Include start events and end events.
- Use a single pool with lanes: Include lanes only to show different participant responsibilities.
- Keep it compact: Aim for a maximum of eight steps so the model fits on a single page without scrolling.
- Model the "happy path": Include only the standard flow without errors or variations.
- Use a reduced symbol set: Keep the diagram simple by using only essential elements, including: Undefined start and end events, XOR and parallel gateways and Undefined tasks; You could also use timer events and message catch events.
- Add clarity, avoid details: Use annotations or data objects only when needed, but avoid adding unnecessary detail.

Scenario: You are a Process Analyst at Camundanzia Insurance Company. Your task is to create a strategic process model  for the invoice handling process. Use the participant descriptions below to understand how each role interacts with the process.

| Participant | Descriptions |
| --- | --- |
| Team Assistant | “I receive contractor invoices in the mail. When an invoice arrives, I first check it for plausibility. If it looks plausible, I can scan it and email it to the Invoice Approver. If it’s not plausible, I email the contractor to request a corrected invoice. I stop the process until the corrected invoice arrives. I also receive unapproved invoices for things that were not included in the initial statement of work. When that happens, I clarify the invoice with the contractor over the phone. If I’m able to clarify the invoice, I will send it over to the Invoice Approver. If not, I stop the process. We do not take further action on those invoices." |
| Invoice Approver | "When I receive an invoice, I first review it to ensure all necessary information is included. If so, I then approve it and forward the invoice email to the Team Manager so they can pay it. Otherwise, I send it back to the Team Assistant for clarification with the contractor." |
| Team Manager | "I check my email inbox for approval invoices once each day, and pay them all at once." |

BPMN file: [invoice-handling.bpmn](bpmn/invoice-handling.bpmn)

![invoice-handling](img/invoice-handling.png)

## Exercise 2: Create an Operational Model

Operational model best practices:

- Model separate pools for each participant’s view: [call-center-complete.bpmn](bpmn/call-center-complete.bpmn)
  ![call-center-complete](img/call-center-complete.png)
- Model participant interactions using message flows: Use message flows to model the interactions between participants.
- Use the full palette of symbols, if useful: Use any BPMN symbols that are useful. (If your company has guidelines around which symbols to use, always defer to those.)
- Include operational details: Include all operational details, such as message flows or gateway conditions.

Scenario: In the previous exercise, you created a strategic model to show the process at a high level.

Now, your task is to create an operational process model for the invoice process. In this version, focus on the human workflow: who performs each task, what information they send to one another, where decisions happen, and where the process may pause, stop, or loop back.

Do not add automation yet. For now, model how the collaboration works from the participants’ point of view.

BPMN file: [Ex. 2 Invoice Handling_ Operational (Human Flow).bpmn](bpmn/Ex.%202%20Invoice%20Handling_%20Operational%20(Human%20Flow).bpmn)

## Exercise 3: Add Automation to Your Operational Model

Task:

- Duplicate your operational process model and update it to show the complete collaboration with a stronger focus on the technical workflow.
- Add a new pool for the process engine. In this model, the process engine coordinates parts of the workflow so participants do not need to manage every handoff manually.
- The participants still perform the business work. The difference is that the process engine now helps route work, track status, and trigger the next step in the process.
- Use the same participant descriptions as before as your business context.

BPMN file: [Ex. 3 Invoice Handling_ Operational (Technical Flow).bpmn](bpmn/Ex.%203%20Invoice%20Handling_%20Operational%20(Technical%20Flow).bpmn)

---

Last updated at 2026-12-21