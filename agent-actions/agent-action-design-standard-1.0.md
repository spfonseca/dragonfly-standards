---
shortName: AGACT
description: >-
  How the actions a model or an agent takes in an application are designed: what an action is, its
  names and effect, what it accepts and returns, how reads are shaped, how far an action reaches,
  the fixed set of global actions, and the checks a release runs.
adoptionMetrics:
  - Number of global actions in the published catalog
  - Share of actions that pass every release check
  - Largest number of actions offered to a model on any one view
  - Share of experiences whose every control has a declared action or a recorded reason for having none
impactMetrics:
  - Share of requests answered by the first action a model calls
  - Share of action calls refused for a reason the model had no way to know
  - Size of the action definitions sent with each request to a model
tags: [agent-actions, ai-chat, action-catalog, global-actions, reach, model-driven-experiences]
softwareLifecycle: [ARCHITECTURE_AND_DESIGN, IMPLEMENTATION, VERIFICATION_AND_TESTING, RELEASE, MAINTAIN_AND_EVOLVE]
solutionScope: [SOFTWARE_ARCHITECTURE, APPLICATION_COMPONENTS, QUALITY_AND_TESTING]
architectureQualities: [MAINTAINABILITY, TESTABILITY, RELIABILITY, OPERABILITY]
---

# Agent Action Design Standard

| Field | Value |
|---|---|
| **Short Name** | AGACT |
| **Version** | 1.0 |
| **Status** | Draft |
| **Author** | Steven Fonseca |
| **Last Updated** | 2026-12-02 |

## Purpose

This standard governs agent actions: the named operations an application publishes so that a model
in a conversation, or an agent working on its own, can do in the application what a person does
there. It fixes what an action is, how it is named, what it accepts and returns, how a read is
shaped, how far an action reaches, which actions are global, and what a release checks.

## Value Proposition

- **A model is offered a set it can choose from** — the actions in front of a model are the ones
  that fit where the person is, plus four that work everywhere.
- **The global set stays the same size as the application grows** — a new resource joins the
  global actions by registering, and the number of actions stays four.
- **One request has one action** — each thing a person asks for is answered by a single action, so
  a model's first call is the right one.
- **An action reads the same in every experience** — every action follows one grammar of names,
  effects and answers, so a model that has used one experience can use the next.
- **A release proves the catalog** — the checks run on every release, so a published action is one
  the application can run.

## Scope

Applies to every action an application publishes to the action catalog, to the experiences that
declare them, and to the people who design, review and release them.

How a model is chosen, how a conversation is stored, and how an agent is run are outside this
standard.

## Glossary

| Term | Definition |
|---|---|
| Action | A named operation a model or an agent calls to do one thing a person does in the application. |
| Experience | A place in the application where a person does a particular piece of work, made of one or more views. |
| View | One screen of an experience, at one route. |
| Declaration | What an action says about itself: its names, description, effect and arguments. The declaration is published. |
| Binding | The code that runs an action in the application. |
| Effect | The kind of change an action makes: `READ`, `DRAFT`, `CREATE`, `UPDATE`, `DELETE`, `GRANT` or `NAVIGATE`. |
| Reach | How far from its own experience an action is offered: local, adjacent or global. |
| Kind | A type of record a person names in conversation, such as a standard, a product or a persona. |
| Catalog | The published set of actions and experiences that a model is offered actions from. |

## 1. What an Action Is

### 1.1 Declare the actions a person takes in the experience.

[REQUIRED] An experience's actions shall be found by walking its screens from the one it opens on
and naming each thing a person does there: find a record, open one, start a new one, read it, change
it, arrange it, save it, discard the changes. Each is declared as an action, or recorded with the
reason it has none. *Rationale:* Actions drawn from a resource's verbs stop at the record. A model
then holds a change action and a save action and has no way to open the record they act on.
*Example:* The Capability Map experience opens on a list of maps. Its actions include opening a map
and starting a new one, as well as changing and saving the open map.

### 1.2 Declare opening, starting and discarding as actions.

[REQUIRED] An action that moves the person, such as opening a record or starting a new one, and an
action that discards pending changes, shall each be declared. *Rationale:* Every editor has Save and
Cancel side by side, and a person who asks a model to undo what it just drafted is asking for
Cancel.

### 1.3 Give each action name one meaning.

[REQUIRED] An action name shall mean one thing across the whole catalog. Experiences that share an
action share one declaration. *Rationale:* A model learns an action by its name. Two actions under
one name make the model's choice depend on where the person happens to be.

### 1.4 Publish what an action says, and keep what it does in the application.

[REQUIRED] An action shall have a declaration, which is published, and a binding, which runs it.
Every published declaration has a binding in the release that publishes it, and every binding has a
declaration. *Rationale:* A model offered an action the application cannot run calls it and loses a
turn to an error.

## 2. Names and Effect

### 2.1 Give every action three written names.

[REQUIRED] An action shall carry a name a model calls, a name a person reads in a list, and a phrase
a person would say to ask for it. Each is written by its author. *Rationale:* A name derived from
another gives a name a model cannot call, a label nobody would read, or a phrase nobody would say.
*Example:* `read_stored_standards`, "Read a standard", "what does APIDS say about versioning?"

### 2.2 Form the model's name from an effect prefix and the resource.

[REQUIRED] The name a model calls shall be one of these prefixes followed by the resource as its API
spells it, with a further word where one resource has several actions of one effect:

| Prefix | Effect | What the action does |
|---|---|---|
| `read_stored_` | `READ` | Reads records as they are saved. |
| `read_draft_` | `READ` | Reads the record on screen with its pending changes. |
| `put_draft_` | `DRAFT` | Changes what is on screen, held until it is saved. |
| `create_` | `CREATE` | Writes a new record at once. |
| `update_` | `UPDATE` | Writes a change at once, including saving a draft. |
| `delete_` | `DELETE` | Removes a record at once. |
| `grant_` | `GRANT` | Gives or withdraws access at once. |
| `navigate_` | `NAVIGATE` | Changes what is on the person's screen and nothing else. |

*Rationale:* The prefix tells a model, and the person approving a call, what kind of change is
about to happen before either reads the description.

### 2.3 Declare one effect, and make the name agree with it.

[REQUIRED] An action shall declare exactly one effect, the one its name's prefix gives.
*Rationale:* Approval, reach and the record of what a model did are all decided from the effect.

### 2.4 Write the display name as a person would read it.

[REQUIRED] The name a person reads shall be a short phrase in plain words, grammatical as written,
that begins with what the action does. *Rationale:* The list of actions is read by people deciding
what to allow. *Example:* "Find an implementation backlog", "Save the standard".

## 3. What an Action Accepts and Returns

### 3.1 Take names, and resolve them inside the action.

[REQUIRED] An action shall accept a record by the name a person uses for it, and its binding shall
resolve that name to the record. A read returns names. *Rationale:* A model passes on whatever it is
given. Handed an identifier, it shows the identifier to the person, who can do nothing with it.

### 3.2 Resolve a name the way a person means it.

[REQUIRED] Resolving a name shall ignore case and surrounding space, and where versions share a
name shall take the newest version in force. *Rationale:* A model repeating a name from an earlier
answer is repeating what it read, and a person naming a standard means the one that binds now.

### 3.3 Answer a name that reaches nothing with what was asked and what there is.

[REQUIRED] When a name matches no record, the action shall answer in a sentence that repeats the
name and lists the nearest records there are. *Rationale:* A model corrects itself from that
sentence in one turn. From "not found" it gives up or repeats the call.

### 3.4 Describe the action for a reader who has never seen the screen.

[REQUIRED] An action's description shall say what the action does, on what, and what state it leaves
behind, in words that stand without the screen. *Rationale:* The description is the whole of what
decides whether a model chooses the action.

### 3.5 Say in a schema what each argument means.

[REQUIRED] Each argument shall carry its own description of what it means and what values it takes.
*Rationale:* A model fills an argument from its description, and the validator that checks the
model's call is derived from the same schema.

### 3.6 Return every outcome as a sentence.

[REQUIRED] An action shall answer success, refusal and failure alike with a sentence saying what
happened and, where it was refused, what would let it proceed. *Rationale:* A model acts on what it
is told. An error with no sentence ends the turn.

### 3.7 Refuse a move that would lose work.

[REQUIRED] An action that would replace what is on screen while changes are pending shall refuse and
say that the changes are saved or discarded first. *Rationale:* The application asks a person the
same question before they leave an editor.

## 4. Reads

### 4.1 Give a resource one read of its stored records.

[REQUIRED] A resource shall have one stored read. Given nothing, it lists the records. Given a
record's name, it reads that record. Given a part of the record, it reads that part.
*Rationale:* Finding a record and reading it are one question asked at two depths. Two actions for
them make a model choose between actions that answer the same request. *Example:* "which standards
are there?", "what is in APIDS?" and "what does APIDS say about versioning?" are one action with
none, one and two arguments.

### 4.2 Design a read from the questions people ask.

[REQUIRED] A read shall carry what answers the questions people ask of the resource.
*Rationale:* A model answers only from what a read gave it. *Example:* People ask which capabilities
carry a tag, which is about a subject, and what sits under another, so the read of capabilities
carries tags, description and parent.

### 4.3 Say in a read what can be done next.

[REQUIRED] When an experience's other actions wait on a state, such as a record being open, its read
shall end with a sentence saying how to reach that state. *Rationale:* A model offered reads alone
concludes it may only read, and tells the person they lack permission.

## 5. Reach

### 5.1 Offer an action at one of three reaches.

[REQUIRED] An action shall be offered to a model at exactly one of these reaches:

| Reach | Where the action is offered |
|---|---|
| Local | On the views of an experience that lists the action. |
| Adjacent | On the views of another experience that names the action as one it permits. |
| Global | Everywhere. |

*Rationale:* Reach is the person's setting for how far a model may act from where they are, and it
needs every action to stand at one distance.

### 5.2 Offer an action only when it can run.

[REQUIRED] An action shall be offered when the person's reach setting allows it, the release holds
its binding, and the binding says it can run in the screen's present state. The list a person sees
shows every action with its standing and the reason. *Rationale:* Whether an editor has loaded, a
record is selected, or anything is pending is known only at the moment of offering.

### 5.3 Keep a draft in its own experience.

[REQUIRED] An action whose effect is `DRAFT` shall be local. An adjacent action reads, or writes at
once. *Rationale:* A draft waits in its own experience's editor, and a person who reached it from
another experience has nothing on screen saying that editor holds unsaved work.

### 5.4 Keep what one view offers within forty actions.

[RECOMMENDED] The actions offered to a model on one view, counting local, adjacent and global,
should number forty or fewer. *Rationale:* Every offered action is sent to the model with every
request, and a model chooses less reliably from a longer list.

## 6. Global Actions

### 6.1 Make a global action general.

[REQUIRED] A global action shall serve every kind of record, taking the kind as an argument.
*Rationale:* A global action for one resource adds an action to every conversation in the
application for the sake of one screen, and the set then grows with the number of resources.

### 6.2 Keep the global set to these four actions.

[REQUIRED] An application's global actions shall be these four:

| Action | What it does | Arguments |
|---|---|---|
| List the places | Lists every area, section and experience a person can be taken to, with what each is for. | None |
| Go to a place | Takes the person to an area, a section or an experience, by its name. | The place |
| Read records | Lists the kinds there are; lists the records of a kind; reads a record of a kind; reads a part of that record. | The kind, the record's name, the part |
| Go to a record | Takes the person to a record of a kind, shown as read. | The kind, the record's name |

*Rationale:* These are the four things a person asks for from anywhere: where they can go, to be
taken there, what a record says, and to be shown it. Everything else a person asks for belongs to an
experience they are in or next to. *Example:* "take me to the API design standard" is Go to a record
with the kind `standard`. "What does APIDS say about versioning?" is Read records with the kind
`standard`, the record `APIDS` and the part `versioning`.

### 6.3 Register a kind to take part in the global actions.

[REQUIRED] A resource whose records a person should reach from anywhere shall register its kind,
stating the kind's name as a person says it, how a record is found by name, what a list and a read
of it return, the parts a record has, and where a record opens. *Rationale:* The registration is
the resource's whole contribution, so adding a resource leaves the number of global actions at four.

### 6.4 Give every registered kind the same three operations.

[REQUIRED] A registered kind shall support listing its records, reading one, and going to one.
*Rationale:* A model that has read one kind expects to go to it, and expects the next kind to work
the same way.

### 6.5 Reach a registered kind's stored records through the global actions.

[REQUIRED] A resource whose kind is registered shall have its stored read and its go-to served by
the global actions on every view, its own experience's included. *Rationale:* A resource's own read
beside the global one gives a model two actions for one request.

### 6.6 Limit a global action to reading and navigating.

[REQUIRED] A global action's effect shall be `READ` or `NAVIGATE`. *Rationale:* A write belongs to
the experience that shows its result. A write from next door is what adjacency is for.

### 6.7 Change the global set by changing this standard.

[REQUIRED] A fifth global action shall be added by a new version of this standard that names it.
*Rationale:* The global set costs every conversation, so its size is decided once, for the whole
application.

## 7. Release

### 7.1 Run the catalog checks on every release.

[REQUIRED] A release shall fail when any of these does not hold:

| Check | What it proves |
|---|---|
| Name and effect agree | Each action's name begins with the prefix of its declared effect. |
| One meaning for each name | Each action name has one declaration. |
| Every declaration has a binding, and every binding a declaration | What is published can run, and what can run is published. |
| Every action is described | Each action and each argument has a description. |
| The global set is the standard's | The global actions are the four of guideline 6.2. |
| A global action reads or navigates | Each global action's effect is `READ` or `NAVIGATE`. |
| A registered kind is whole | Each registered kind lists, reads and opens. |
| A registered kind has one stored read | A resource whose kind is registered declares no stored read or go-to of its own. |
| A draft stays local | No adjacent action has the effect `DRAFT`. |
| Every screen is a view | Each route that renders a screen is a view of an experience, or is recorded as none with its reason. |

*Rationale:* A check a release runs holds for every action. A rule a reviewer remembers holds for
the actions that reviewer saw.

### 7.2 Publish the catalog from the application's deploy.

[REQUIRED] The catalog shall be published by the deploy of the release that holds its bindings.
*Rationale:* A catalog published separately describes a different release from the one running.

### 7.3 Report the size of what a model is offered.

[RECOMMENDED] Each release should report the number of global actions and the largest number of
actions offered on one view. *Rationale:* The growth of the offered set is visible in the release
that causes it.
