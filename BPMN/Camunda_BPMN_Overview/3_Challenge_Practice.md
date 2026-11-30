# BPMN Overview (Camunda Academy)

- [BPMN Overview (Camunda Academy)](#bpmn-overview-camunda-academy)
  - [1. Introduction](#1-introduction)
  - [2. Gateways](#2-gateways)
  - [3. Challenge Practice](#3-challenge-practice)

## 1. Introduction

## 2. Gateways

## 3. Challenge Practice

Scenario: Hiring process

Business requirements:

1. We first verify if the data is complete.
    - If the data is complete: we continue with an interview.
    - If the data is not complete: we immediately reject the application
    - Sometimes, for some roles we do a background check in parallel. In that case we move forward with the interview only if both the background check and the data verification are successful.
2. If the candidate is successful after the interview we continue with the contract negotiation.
    - If not: we send a rejection email.
3. If the contract negotiation is successful: we hire the candidate.
    - If not: we lose the candidate.

![hiring-process](img/hiring-process.png)

BPMN practice file: [hiring-process](./hiring-process.bpmn)

---

Last updated at 2026-11-29