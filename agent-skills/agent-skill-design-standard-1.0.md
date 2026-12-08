---
shortName: AGSKL
description: >-
  How an agent skill is designed: the statechart that governs an agent's behavior, its states,
  its tasks and calls, its working memory, its handling of failure and waiting, and its use of
  model sessions. A skeleton: the sections are fixed and the guidelines are written once the first
  platform skills exist.
adoptionMetrics:
  - Share of agent skills that pass every check at save
impactMetrics:
  - Share of agent executions that end in a final state without a person stepping in
tags: [agent-skills, statecharts, agents, agent-tasks, working-memory, model-sessions]
softwareLifecycle: [ARCHITECTURE_AND_DESIGN, IMPLEMENTATION, VERIFICATION_AND_TESTING]
solutionScope: [SOFTWARE_ARCHITECTURE, APPLICATION_COMPONENTS, QUALITY_AND_TESTING]
architectureQualities: [RELIABILITY, MAINTAINABILITY, TESTABILITY, SECURITY]
industryReferences:
- title: W3C — State Chart XML (SCXML), State Machine Notation for Control Abstraction
  url: https://www.w3.org/TR/scxml/
---

# Agent Skill Design Standard

| Field | Value |
|---|---|
| **Short Name** | AGSKL |
| **Version** | 1.0 |
| **Status** | Draft |
| **Author** | Steven Fonseca |
| **Last Updated** | 2026-12-08 |

## Purpose

This standard governs the design of an agent skill: one statechart that says what an agent does,
in what order, and what it does when a step fails or waits. It guides the people and the models
that design agent skills toward statecharts that are small, readable and safe to run.

## Value Proposition

- **A skill is readable** — a person follows its statechart and knows what the agent will do.
- **A skill's reach is known before it runs** — its tasks come from templates that declare their
  calls, effects and permissions.
- **Every skill fails and stops the same way** — the agent skill base carries what is common.

## Scope

Applies to every agent skill the platform provides or sells, and guides every agent skill an
organization writes. The schemas of the agent skill and the agent task template are in
`dragonfly-common-svs-ai-agents`, and the design they follow is the AI identity and activity
history design in `dragonfly-common-svs-ai-models`.

## Status

Section 1 holds the rules the AI Agent Service already checks when a skill is saved. The sections
that follow it are named in "Sections to be written", and their guidelines are written from the
first platform skills.

## 1. The shape of a skill

### 1.1 Make each agent skill one statechart.

[REQUIRED] An agent skill is one State Chart of the Diagram Service. A larger piece of work is a
skill with more states, or two skills an agent holds. *Rationale:* One statechart is one thing to
read, check and version, and the permissions a skill needs are computed from it alone.

### 1.2 Use the agent skill base once, with every other element inside it.

[REQUIRED] A skill's statechart holds one agent skill base and places every other element inside
it. *Rationale:* The agent skill base carries the entry guard, the handling of an unhandled
failure, suspension and retirement, so every skill behaves the same way in those cases.

### 1.3 Take every task from an agent task template.

[REQUIRED] A state's task names an active agent task template. Work that two skills share is one
reusable template. *Rationale:* A template declares its calls, effects and permissions once, so a
skill's reach is known before it runs.

### 1.4 Give every state a path to the final state.

[REQUIRED] The final state is reachable from every state. *Rationale:* An execution that can
always end is one the organization can account for and the platform can close.

## Sections to be written

| Section | What its guidelines cover |
|---|---|
| Scope and grain | How much one skill does, when two skills serve better than one, and how a skill is described so a deterministic match finds it. |
| States, tasks and calls | When a step is a state and when it is a call within a task, the use of entry, doActivity and exit, and the effects a call declares. |
| Working memory, triggers and guards | Naming, what belongs in working memory and what stays in a call's result, and how a guard is written so a reader follows it. |
| Failure, retries and compensation | Which failures a skill handles itself, how many retries a call states, and how a task is ordered so its work can be undone. |
| Waiting on a user | When a skill asks a user, how long it waits, and what it does when no answer comes. |
| Model calls and model sessions | When judgment belongs in a skill, how a model session is bounded by its actions, limits and result schema, and which writes wait for approval. |
| Review and release | The checks a skill passes before it is active, its evaluation cases, and how a new version replaces an old one. |
