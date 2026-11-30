# BPMN Overview (Camunda Academy)

Course link: https://academy.camunda.com/bpmn-overview/

- [BPMN Overview (Camunda Academy)](#bpmn-overview-camunda-academy)
  - [1. Introduction](#1-introduction)
  - [2. Gateways](#2-gateways)
    - [Exclusive Gateway](#exclusive-gateway)
    - [Parallel Gateway](#parallel-gateway)
  - [3. Challenge Practice](#3-challenge-practice)


## 1. Introduction

## 2. Gateways

### Exclusive Gateway

The exclusive gateway is:

- also known as **XOR**, which stands for "exclusive OR". This means the process can go in only one direction, so only one outgoing sequence flow can be chosen.
- **Data-Based**: meaning the decision does not occur at the gateway. The gateway only evaluates available data, you need a task to make the decision before reaching the gateway.
- can be **splitting** or **merging**.
  - Splitting Exclusive Gateway: The gateway (left one) has two outgoing sequence flows: one for skipping insurance and one for adding insurance.
  - Merging Exclusive Gateway: The gateway (right one) has two incoming sequence flows, merging them the insurance check since you only send the items once.
- It's common to place a **decision task** -- `Check insurance requirements` --before the gateway.

![exclusive-gateway-splitting-merging-sample](img/exclusive-gateway-splitting-merging-sample.png)

BPMN file: [exclusive_gateway_splitting-merging.bpmn](./exclusive_gateway_splitting-merging.bpmn)

Best practice - use separate gateways for splitting and merging flows: while it is possible to use a single gateway for both splitting and merging, this design is harder to read and more prone to errors. It's best to avoid both splitting and merging in one gateway.

Bad practice - combine splitting and merging in a single gateway: In this model the second gateway is combining splitting and merging: both incoming flows and outgoing flows are coming in and out of it. This makes the diagram hard to read.

See compared diagram between [exclusive_gateway_splitting-merging_good.bpmn](./exclusive_gateway_splitting-merging_good.bpmn) vs. [exclusive_gateway_splitting-merging_bad.bpmn](./exclusive_gateway_splitting-merging_bad.bpmn).

### Parallel Gateway

The parallel gateway does not need a label, as it is not based on a decision.

Its behavior is determined by the **incoming and outgoing sequence flows** and it supports **parallelization and synchronization**.

- Parallelization (left one): with one incoming and two or more outgoing flows, the gateway activates all outgoing paths and generates one token for each outgoing path.
- Synchronization (right one): with two or more incoming and one outgoing flow, the gateway waits for all incoming tokens to arrive before merging them into one to continue.

![parallel-gateway-p-s-sample](img/parallel-gateway-p-s-sample.png)

BPMN file: [parallel-gateway-p-s-sample.bpmn](./parallel-gateway-p-s-sample.bpmn)

## 3. Challenge Practice

---

Last updated at 2026-11-29