---
shortName: GCONT
description: >-
  Every attribute's data is governed by a schema: every attribute is declared, and a document is held
  as Content, whose registered media type and pinned schema govern it and against which a service
  validates it on every write.
adoptionMetrics:
  - Count of open schemas in each service's contract, schemas and event payload schemas
  - Share of document attributes held as Content
  - Share of structured Content writes validated against a pinned schema
impactMetrics:
  - Defects caused by a document that did not conform to the shape its readers expected
  - Incidents caused by a schema fetched at run time changing or failing to load
tags: [schema, json-schema, content, media-type, documents, validation, cloudevents, openapi]
softwareLifecycle: [ARCHITECTURE_AND_DESIGN, IMPLEMENTATION, VERIFICATION_AND_TESTING]
solutionScope: [SOFTWARE_ARCHITECTURE, APIS_AND_INTEGRATIONS, DATA_AND_PERSISTENCE]
architectureQualities: [INTEROPERABILITY, MAINTAINABILITY, RELIABILITY, SECURITY]
industryReferences:
  - {title: CloudEvents 1.0 — Specification, url: https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md}
  - {title: RFC 6838 — Media Type Specifications and Registration Procedures, url: https://www.rfc-editor.org/rfc/rfc6838}
  - {title: RFC 4151 — The 'tag' URI Scheme, url: https://www.rfc-editor.org/rfc/rfc4151}
  - {title: JSON Schema 2020-12, url: https://json-schema.org/draft/2020-12}
  - {title: OpenAPI Specification schemas, url: https://spec.openapis.org/}
---

# Governed Content Standard

| Field | Value |
|---|---|
| **Short Name** | GCONT |
| **Version** | 1.0 |
| **Status** | Draft |
| **Author** | Steven Fonseca |
| **Last Updated** | 2026-12-12 |

## Purpose

This standard governs the data every attribute holds. Every attribute is declared by a schema. A
document, whose shape is set by a format rather than by the resource that holds it, is held as
`Content`: its registered media type, the URI of the one fixed version of the JSON Schema it
conforms to, and the document itself. A service validates a structured document against that
schema on every write, using copies of the schemas it holds.

## Value Proposition

- **Every value has a schema** — a reader of any attribute finds what it holds in a schema, and a
  generated client, a model's input and a report all read the same declaration.
- **A document carries its own description** — its media type and schema travel with it, so any
  service, the app and a model know how to read it without knowing who wrote it.
- **A document that does not conform is refused at the write** — the writer is told which
  attribute and which rule, and no reader meets it later.
- **Validation is predictable** — every schema is a pinned copy the service already holds, so a
  write never waits on, or changes with, a server outside the platform.

## Scope

Applies to every schema a service publishes: the schemas of its resources, its OpenAPI contract,
and the payload schemas of its event types. Applies to every attribute that holds a document: an
OpenAPI document, a JSON Schema, a diagram model, Markdown, HTML, an image, a PDF.

`Content` uses the names CloudEvents gives the same three things, `datacontenttype`, `dataschema`
and `data`, written in the platform's camelCase, with the meaning CloudEvents gives them. The
platform's own event envelope carries its body as `payload`, validated against its event type's
payload schema, and maps to a CloudEvent when an event is delivered outside the platform (Eventing
Standard §7.3).

## Glossary

| Term | Definition |
|---|---|
| **Open schema** | A schema that leaves an attribute's value undeclared: an object schema that lists no `properties`, an array schema with no `items`, or a schema that states nothing of its value. |
| **Content** | The platform's type for a document: `dataContentType`, and `dataSchema` and `data`, or `mediaFileId`. Defined once in the service SDK as `content-schema.json`. |
| **Structured form** | A document whose media type is `application/json` or ends in `+json`. Its `data` is a JSON value governed by the schema `dataSchema` names. |
| **Text form** | A document whose media type is `text/*`, `application/xml`, `application/yaml`, `application/sql`, `application/javascript`, `application/ecmascript`, `application/vnd.oai.openapi`, or ends in `+xml` or `+yaml`. Its `data` is a string governed by its media type. |
| **Binary form** | A document of any other media type. It is held in a media file, which `mediaFileId` names. |
| **Pinned schema** | A schema held by the platform under a URI that names one fixed version, whose content never changes. |
| **Platform schema** | A schema a platform service owns and registers. Its URI is `tag:dragonflyarchitect.ai,2026:schemas/<short code>/<name>/<major>.<minor>`. |
| **Outside schema** | A schema published outside the platform, such as OpenAPI's schema or JSON Schema's meta-schema, which the platform holds as a pinned copy under its own URI. |

## 1. Declared Attributes

### 1.1 Declare every attribute.

[REQUIRED] No schema shall be open. Each object schema lists its `properties`, each array schema
gives its `items`, and each attribute's schema states its value: a `type`, a `$ref`, an `enum`, a
`const` or a composition. A member of `allOf`, and a member of `oneOf` or `anyOf` beside its
parent's own `properties`, narrows its parent and needs no shape of its own. A file of shared
definitions holds its schemas under `$defs`. *Rationale:* An attribute that declares nothing can
hold anything, so no client, report, model or migration can rely on what it holds, and no change to
it can be judged compatible or not.

*Example:* A dashboard widget's settings are declared as `settings: {type: object, properties:
{metric: {type: string}, period: {type: string, enum: [DAY, WEEK, MONTH]}}}`. A schema of
`settings: {type: object}` is open.

### 1.2 Hold data whose shape its owner sets as Content, with a schema its owner registers.

[REQUIRED] An attribute whose shape is set at run time by the record's owner, such as an agent's
input parameters or an integration's settings, shall be held as `Content` in structured form, and
its owner shall register the schema that governs it before the first write that names it (§3.2).
*Rationale:* The shape is still declared; it is declared by the owner, as a schema the service
holds and validates against, rather than in the service's contract.

*Example:* An AI agent's task template declares its parameter schema, which the AI Agent Service
registers as `tag:dragonflyarchitect.ai,2026:schemas/aiagnt/plan-review-parameters/1.0`. Each task
created from the template carries its parameters as `{"dataContentType": "application/json",
"dataSchema": "tag:dragonflyarchitect.ai,2026:schemas/aiagnt/plan-review-parameters/1.0", "data":
{"planName": "Checkout Redesign"}}`.

### 1.3 Pass the contract audit's check for open schemas.

[REQUIRED] A service's contract, the schemas beside it and its event types' payload schemas shall
pass `dragonfly-deliver audit-contract`, which reports every open schema as a finding of RESTful
API Design Standard §21.8. A service clears its findings before it moves to the release of the
delivery package that brings the check. *Rationale:* An open schema is found by reading every
schema, which a reviewer does not do and the audit does on every run.

## 2. Content

### 2.1 Hold every document as Content.

[REQUIRED] An attribute that holds a document shall `$ref` the platform's `Content` schema,
`content-schema.json`, which each service copies into its `schemas/` directory from the service SDK
and never edits. `Content` has four attributes. `dataContentType` is always present; the form it
names decides which of the other three are present. *Rationale:* One type for every document lets
every service, the app and a model read any document the same way, from its media type and schema.

*Example:*

```json
{ "specification": { "$ref": "content-schema.json" } }
```

### 2.2 Name the document's registered media type, with its parameters.

[REQUIRED] `dataContentType` shall be the document's media type as registered with IANA, or a
`vnd.` type the format's own publisher defines, with the parameters that type defines, written in
lower case. *Rationale:* A registered media type is how every tool already recognises a format, and
its parameters carry what distinguishes one variant from another, such as the OpenAPI version or
the Markdown flavour.

*Example:* `application/vnd.oai.openapi+json;version=3.1`, `text/markdown;variant=GFM`,
`application/pdf`.

### 2.3 Hold a structured document as a JSON value with its schema.

[REQUIRED] A document in structured form shall carry `data` as a JSON value and `dataSchema` as
the URI of the schema `data` conforms to. `data` is the document itself, never the document escaped
into a string. *Rationale:* A JSON value is read, queried and validated as JSON; a string holding
JSON hides the document from every one of them and doubles every quote in it.

### 2.4 Hold a text document as a string, governed by its media type.

[REQUIRED] A document in text form shall carry `data` as a string and omit `dataSchema`.
*Rationale:* The media type is what governs a text format, and the text is the document.

*Example:* `{"dataContentType": "text/markdown;variant=GFM", "data": "## 1.1\n\nOrders can be listed by customer."}`

### 2.5 Hold a binary document in a media file.

[REQUIRED] A document in binary form shall carry `mediaFileId`, naming the media file that holds
it, and neither `data` nor `dataSchema`. *Rationale:* The media service stores, scans and serves
binary files, and a record that names one stays small enough to read, list and cache as JSON.

*Example:* `{"dataContentType": "application/pdf", "mediaFileId": "3f6c2a9e-8d41-4b7a-9e15-2c0d7b6a4f88"}`

### 2.6 Store a document that has a JSON form in its JSON form.

[REQUIRED] A document whose format has both a JSON form and a text form shall be stored in its JSON
form. A service that accepts the text form converts it on write, sets the JSON form's media type
and the schema that governs it, and validates the result. *Rationale:* One stored form means one
schema validates every document of the format, and every reader reads it one way.

*Example:* A REST service's OpenAPI document sent as YAML, `{"dataContentType":
"application/vnd.oai.openapi;version=3.1", "data": "openapi: 3.1.0\n…"}`, is stored as
`{"dataContentType": "application/vnd.oai.openapi+json;version=3.1", "dataSchema":
"https://spec.openapis.org/oas/3.1/schema/2025-09-15", "data": {"openapi": "3.1.0", …}}`.

## 3. Schemas

### 3.1 Name one fixed version in every dataSchema.

[REQUIRED] A `dataSchema` URI shall name one version of one schema, and the schema held under that
URI shall never change. A change to a schema is a new version under a new URI. *Rationale:* A
document validated against a schema stays valid against it, so a document written once reads the
same way for as long as it is kept.

### 3.2 Register a platform schema where the platform registers its kind, under its tag URI.

[REQUIRED] A platform schema shall be identified as
`tag:dragonflyarchitect.ai,2026:schemas/<short code>/<name>/<major>.<minor>`, where the short code
is the owning service's, and registered by the service that owns it where the platform registers
that kind of schema. A resource's schema is a model version in the Software Engineering Design
registry, `/v1/rest-resources`, by name, major and minor, which `dragonfly-deliver register`
publishes from the service's `schemas/` on every deploy and which the registry serves. An event
type's payload schema is a version of the event type in the Notification Service. A diagram type's
model schema is served by the Diagrams Service at the type's `/data-schema`. A schema an owner sets
at run time (§1.2) is held by the service that holds the owner's record. *Rationale:* A tag URI
(RFC 4151) identifies a schema without being a location anything fetches, and each kind of schema
stays registered where its readers already find it.

*Example:* Version 1.0 of the Software Engineering Design service's `rest-services` model is
`tag:dragonflyarchitect.ai,2026:schemas/swedes/rest-services/1.0`.

### 3.3 Copy an outside schema onto the platform and pin it.

[REQUIRED] An outside schema shall be held as a copy in the service SDK, under the URI its
publisher gives the version, with the copy's SHA-256 recorded beside it in
`dragonfly_service_sdk/schemas/pinned/pinned.json`. An outside schema the platform does not yet
hold is added by a release of the service SDK. *Rationale:* A copy with a recorded hash cannot
change without a release that says so, and every service that pins the release holds the same copy.

The service SDK holds these outside schemas:

| URI | Schema |
|---|---|
| `https://spec.openapis.org/oas/3.1/schema/2025-09-15` | OpenAPI 3.1 documents, with its dialect `https://spec.openapis.org/oas/3.1/dialect/2024-11-10` and vocabulary `https://spec.openapis.org/oas/3.1/meta/2024-11-10` |
| `https://spec.openapis.org/oas/3.0/schema/2024-10-18` | OpenAPI 3.0 documents, with `http://json-schema.org/draft-04/schema` |
| `https://json-schema.org/draft/2020-12/schema` | JSON Schema 2020-12 documents, with its seven vocabulary meta-schemas |

### 3.4 Resolve every schema from the copies the service holds.

[REQUIRED] A service shall resolve every `dataSchema`, and every `$ref` within a schema, from the
schemas it holds: the pinned copies in the service SDK and the platform schemas it has registered or
copied into its repository. A reference to any other URI is refused. *Rationale:* A schema fetched
at run time can change, be slow, or be unreachable, and each of those turns into a write that fails
or a document validated against something other than its pinned version.

## 4. Validation on Write

### 4.1 Validate structured data against its schema on every write.

[REQUIRED] A service shall validate the `data` of every structured `Content` a create or an update
carries against the schema its `dataSchema` names, before anything changes, and shall refuse a
document that does not conform with `400` `validation-error`, naming the attribute, the schema and
each failure. *Rationale:* A document refused at the write tells its writer what to fix; one
accepted and refused later by a reader tells nobody.

*Example:* `400` `validation-error`, detail `specification: data does not conform to
https://spec.openapis.org/oas/3.1/schema/2025-09-15: (the document): 'info' is a required property`.

### 4.2 Refuse Content that breaks its form.

[REQUIRED] A service shall refuse with `400` `validation-error` a `Content` value whose
`dataContentType` is not a media type, a structured document whose `dataSchema` is missing, names
no version or names a schema the service does not hold, a structured document escaped into a
string, a text document whose `data` is not a string, and a binary document that carries inline
`data`. *Rationale:* Each is a document no reader can govern by its media type and schema.

### 4.3 Compile a validator once for each schema, and keep it.

[REQUIRED] A service shall compile the validator of each schema once, on its first use, and keep
it for the life of the process. *Rationale:* A schema never changes under its URI (§3.1), so its
validator never needs rebuilding, and a write pays only for validation.

### 4.4 Validate with the service SDK.

[REQUIRED] A service shall validate `Content` with the service SDK: `check_content` for one value,
and `OwnedRecord.content` for the attributes of an owned record, which the core checks on create and
update. *Rationale:* One implementation of the forms, the conversion, the registry and the cache
gives every service the same refusals for the same document.

## 5. The App's Recognised Content

### 5.1 Render recognised content in its own form, and show every other type in its form.

[REQUIRED] The app shall render the `Content` it recognises as the table gives, and shall show any
other `Content` in its form: a structured document as JSON, a text document as text, and a binary
document as its media file. Every media type is accepted and passed on whether or not the app
recognises it. *Rationale:* A short list of formats the product's users read every day earns its
own rendering, and every other document still reaches its reader.

| Content | `dataContentType` | `dataSchema` | Rendered as |
|---|---|---|---|
| OpenAPI document | `application/vnd.oai.openapi+json;version=3.1` or `;version=3.0` | `https://spec.openapis.org/oas/3.1/schema/2025-09-15` or `https://spec.openapis.org/oas/3.0/schema/2024-10-18` | API reference documentation |
| JSON Schema document | `application/schema+json` | `https://json-schema.org/draft/2020-12/schema` | A tree of the schema's attributes |
| Diagram model | `application/vnd.dragonfly.<model type>+json` | The diagram type's model schema (§3.2) | The diagram, in the diagram editor |
| Markdown | `text/markdown`, with its `variant` | — | Formatted text |
| HTML | `text/html` | — | Formatted text |

## Worked Case: a REST service's specification

The Software Engineering Design registry holds each REST service's OpenAPI document on the
service's versions and APIs. The steps below follow one document from its schema to a read.

1. **The schema.** `schemas/rest-service-schema.json` declares the attribute as Content:
   `"specification": {"$ref": "content-schema.json", "description": "The API's OpenAPI document."}`,
   and `schemas/content-schema.json` is the copy from the service SDK. `dragonfly-deliver
   audit-contract` reports no open schema.
2. **The service.** The registry's `OwnedRecord` names the attributes:
   `content=("apis[].specification", "versions[].specification")`. Nothing else is written: the
   OpenAPI schemas are pinned in the service SDK.
3. **A write in structured form.** A deploy's `dragonfly-deliver register` sends
   `{"dataContentType": "application/vnd.oai.openapi+json;version=3.1", "dataSchema":
   "https://spec.openapis.org/oas/3.1/schema/2025-09-15", "data": {"openapi": "3.1.0", "info":
   {"title": "Order Management Service", "version": "1.0"}, "paths": {…}}}`. The SDK compiles the
   OpenAPI 3.1 validator on the first such write, validates `data`, and stores the value as sent.
4. **A write in text form.** An architect imports a document as YAML: `{"dataContentType":
   "application/vnd.oai.openapi;version=3.1", "data": "openapi: 3.1.0\ninfo: …"}`. The SDK parses
   the YAML, sets `application/vnd.oai.openapi+json;version=3.1` and the OpenAPI 3.1 schema, validates
   the JSON form with the validator compiled in step 3, and stores the JSON form.
5. **A refused write.** A document with no `info` is answered `400` `validation-error`, detail
   `apis[0].specification: data does not conform to
   https://spec.openapis.org/oas/3.1/schema/2025-09-15: (the document): 'info' is a required
   property`. The record is unchanged.
6. **A read.** The app reads `specification`, recognises `application/vnd.oai.openapi+json` and the
   pinned OpenAPI schema, and renders API reference documentation from `data`.
