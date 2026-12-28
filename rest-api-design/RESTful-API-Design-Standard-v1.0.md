---
shortName: APIDS
description: A single set of conventions for naming, versioning, error handling, security and lifecycle
  management, so that every REST API the organization builds behaves like part of one coherent platform
  rather than a collection of independently invented interfaces.
adoptionMetrics:
- Share of APIs in the catalog whose contract passes the automated conformance audit
- Share of new services instantiated from a conforming pattern rather than hand-built
impactMetrics:
- Median time from contract sign-off to first consumer integration
- Consumer-reported defects attributable to guessed-at semantics
tags:
- api
- integration
- design
softwareLifecycle:
- ARCHITECTURE_AND_DESIGN
- IMPLEMENTATION
solutionScope:
- SOFTWARE_ARCHITECTURE
- APIS_AND_INTEGRATIONS
architectureQualities:
- INTEROPERABILITY
- MAINTAINABILITY
- USABILITY
industryReferences:
- title: RFC 2119 — Key words for use in RFCs to Indicate Requirement Levels
  url: https://www.rfc-editor.org/rfc/rfc2119
- title: RFC 9457 — Problem Details for HTTP APIs
  url: https://www.rfc-editor.org/rfc/rfc9457
- title: RFC 9110 — HTTP Semantics
  url: https://www.rfc-editor.org/rfc/rfc9110
---

# RESTful API Design Standard for Enterprise Reuse

| Field | Value |
|---|---|
| **Short Name** | APIDS |
| **Version** | 1.0 |
| **Status** | Published |
| **Author** | Steven Fonseca |
| **Last Updated** | 2026-10-10 |

## Purpose

This standard exists so that every REST API the organization builds behaves like part of one
coherent platform rather than a collection of independently-invented interfaces — establishing a
single set of conventions for naming, versioning, error handling, security, and lifecycle
management that both API producers and consumers can rely on without re-learning them for each new
API.

## Value Proposition

- **Accelerated development** — settled conventions remove whole classes of design decisions from
  every project (naming, pagination, errors, and versioning are decided once, organization-wide);
  the contract-first workflow lets producer and consumer teams build in parallel against the agreed
  interface; and familiarity compounds across the catalog, so each API is faster to build and
  faster to consume than the last.
- **Most cost-effective development** — the interface is the most expensive part of an API to
  change once consumers depend on it. Catching design defects at review time costs a fraction of
  post-release remediation, and uniform contracts unlock automation — generated clients, mocks,
  documentation, and gateway policy — that bespoke designs must hand-build.
- **Consistent design quality** — the standard encodes the organization's accumulated design
  judgment, so every API reflects its best thinking rather than the varying experience of whichever
  team built it. Predictable, least-surprise interfaces also eliminate the consumer defects caused
  by guessed-at semantics.
- **Enablement of reuse** — reuse is the result of intentional design that considers a collection
  of use cases rather than a single consumer's. APIs governed by this standard are platform APIs:
  the embodiment of business domains with development longevity, built to serve workflows that
  don't yet exist as readily as the one that funded them.

## Scope

This standard applies to all RESTful APIs intended for broad enterprise reuse. Backend-for-Frontend
(BFF) APIs are recommended, but not required, to conform to this standard — with one exception they
shall observe, §8.11, which reserves the path segment that tells the two apart.

---

## 1. APIs as Products

### 1.1 Ensure every API has a known, committed adopter before development begins.

[REQUIRED] The first release of each API shall have at least one known, committed adopter of value, identified before development begins. *Rationale:* APIs built without a demonstrated consumer become unused surface area that still carries lifecycle and security cost.

### 1.2 Quantify and justify each service's return on investment before design proceeds.

[REQUIRED] ROI shall be quantified at the service level — a service being a collection of related APIs — during roadmap planning and stored with the service's product documentation; design shall not proceed until the return is deemed sufficient. *Rationale:* Front-loading the economic decision prevents sunk-cost commitment to low-value interfaces.

### 1.3 Design each API for reuse across multiple consumers.

[RECOMMENDED] APIs should be designed for reuse across multiple consumers, so a single design serves many workflows rather than a single point-to-point integration. *Rationale:* Reuse is where the standardization overhead pays back; single-purpose APIs multiply catalog size without multiplying value.

### 1.4 Package each service as a cohesive set of APIs that collectively fulfill customer needs.

[RECOMMENDED] Each service should be packed with a cohesive set of APIs — a well-defined product offering — that collectively fulfills customer needs, and the total number of services a customer needs should be kept convenient for them, since each subscription requires management. *Rationale:* A customer served by a few well-packaged services integrates and manages far less than one forced to assemble and administer many fragmented subscriptions.

### 1.5 Treat every API as a first-class product.

[REQUIRED] APIs shall be managed as first-class products on par with the organization's other software products — with product-management support, funding, a roadmap, and self-service enablement for consumers. *Rationale:* An API without product ownership and investment decays into unsupported infrastructure that consumers cannot adopt on their own.

### 1.6 Name each service and API to convey its scope, uniquely and intuitively.

[REQUIRED] Service and API names shall indicate the scope of capabilities and resources offered, be intuitive to external developers, differentiate the offering from all others, and be unique; name syntax is capitalized words separated by single spaces — a connector word (and, of, for, the, to, in, on) stays lowercase and is never first or last — terminated by the suffix "Service" or "API" respectively; a service domain follows the same syntax without a suffix. Names should be technology-independent, and abbreviations should be minimal and well known. *Rationale:* The name is the first thing a prospective consumer evaluates; it must communicate purpose at a glance. *Example:* E-Commerce Service, Identity and Organization Service (services); Update Cart API (API); Identity and Organization (domain)

## 2. Governance

### 2.1 Validate conformance automatically in the CI/CD pipeline.

[REQUIRED] CI/CD pipelines shall validate API definitions against this standard, and shall verify the API implementation against its OpenAPI contract definition. *Rationale:* Automated conformance checks catch drift on every build, where manual review cannot scale or keep pace.

### 2.2 Formally review every API design before implementation.

[REQUIRED] Every API design shall be formally reviewed at least once prior to implementation. *Rationale:* Interface mistakes are cheap to fix before code exists and expensive afterward, because the interface is the client contract.

### 2.3 Register every service in the service registry.

[REQUIRED] Every service shall be registered in the service registry, with the metadata — including owner, domain, and lifecycle stage — that makes it discoverable and subscribable. *Rationale:* A service that cannot be found or subscribed to delivers no reuse value regardless of its design quality.

### 2.4 Publish each service's lifecycle state and quality profile.

[REQUIRED] Each service shall publish its lifecycle state and a quality profile attestation so consumers know what they are getting before they depend on it. *Rationale:* Consumers can only make sound adoption decisions when maturity and quality are declared rather than discovered in production.

### 2.5 Limit and manage major version changes.

[REQUIRED] Major version changes shall be limited and actively managed: release only the minimum viable API — endpoint–verb combinations with clear business justification. *Rationale:* Every major version imposes migration cost on all consumers; shipping only well-understood, justified surface area minimizes the breaking changes that force one.

### 2.6 Batch backward-incompatible changes into a single major-version upgrade.

[RECOMMENDED] Accumulate breaking changes and release them together in one major version whenever practicable, rather than issuing frequent major version changes. *Rationale:* Each major upgrade imposes migration cost on every consumer; batching amortizes that cost.

### 2.7 Announce deprecations with the Deprecation response header.

[REQUIRED] Responses from a deprecated API version shall carry the Deprecation header (§10.15); the retirement date is communicated through the developer portal (§2.8), not a response header. *Rationale:* Machine-readable deprecation lets client tooling warn developers automatically, long before a human reads release notes.

### 2.8 Publish an end-of-life date whenever deprecating a version.

[REQUIRED] Deprecation shall record an end-of-life date, published to the developer portal where subscription occurs. *Rationale:* Consumers cannot plan migration without a firm retirement date.

### 2.9 Publish a migration plan for every major-version upgrade.

[REQUIRED] The provider shall supply a migration plan for every major version upgrade, published to the developer portal where subscription occurs. *Rationale:* A migration plan converts a breaking change from a surprise into a managed transition.

### 2.10 Rate-limit every API.

[REQUIRED] All APIs shall be rate limited. Where the limit is enforced — edge, gateway, or provider — and how limits are derived are deliberately left to the implementing platform. *Rationale:* An API with no limit lets a single consumer exhaust capacity every other consumer depends on, which is the part worth mandating organization-wide; fixing the mechanism as well would presume subscription tiers and traffic shapes that differ per platform and are often not yet known when the API is designed.

### 2.11 Give every service, and every service domain, a globally unique name and short code.

[REQUIRED] Every service shall have a globally unique business name and a globally unique **short code** of no more than six lowercase alphanumeric characters, both recorded before any artifact is created for the service — in the service registry (§2.3), or, for a service §8.13 keeps out of it, in the product's own declaration of the services it runs, which is what enforces uniqueness for that service; the top-level resource names a service owns (§7.1) shall likewise be unique across all services. *Rationale:* One governed short code lets a single identity name every artifact a service needs — deployment namespace, runtime identity, database and credentials, image repository, event topics — instead of an abbreviation improvised per artifact later; and because version-first URLs (§8.3) carry no service segment, globally unique resource names are what allow a request to be routed to exactly one service. *Example:* service `E-Commerce`, short code `ecom`, owning `/orders` and `/line-items`

[REQUIRED] Every service domain (§3.1) shall have a globally unique short code of the same form, recorded with the domain in the service registry (§2.3) and fixed once recorded. *Rationale:* Some artifacts belong to a domain rather than to any one of its services, and the domain's code names them the way a service's code names its own; the event types a domain's services publish are namespaced by it, so a type keeps its name when the service that publishes it is split or replaced. *Example:* domain `Identity and Organization`, short code `ident`, namespacing the event type `ident.organization-suspended.1`

### 2.12 Derive the deployment namespace from the short code and major version.

[REQUIRED] A service's deployment namespace shall be `<short code>-v<major version>`, and each new major version shall be deployed into its own namespace alongside the version it supersedes, for as long as both are supported. *Rationale:* Binding the namespace to the major version makes an upgrade a parallel deployment with a real cutover and rollback, rather than an in-place replacement; it also separates every version-scoped artifact — identity, database credentials, configuration — by construction instead of by discipline. Note the short code is an infrastructure identifier and never appears in a URL (§8.3). *Example:* `ecom-v1` and `ecom-v2` running side by side

## 3. Domain-Driven Design

### 3.1 Establish domain-driven boundaries.

[REQUIRED] Boundaries shall be domain-driven: bounded contexts each contain a set of domains, and every service shall be scoped within exactly one domain. *Rationale:* Boundaries drawn from the business domain keep services cohesive and ownership unambiguous; boundaries drawn from anything else drift as the organization changes.

### 3.2 Use an anti-corruption layer between bounded contexts.

[REQUIRED] Interactions between APIs in different bounded contexts shall pass through an anti-corruption layer. *Rationale:* Translating at the boundary keeps one context's model from leaking into and distorting another's.

### 3.3 Publish relevant business domain events.

[REQUIRED] All APIs shall publish their relevant business domain events. *Rationale:* Published events let other contexts react to state changes without synchronous coupling to the owning service.

### 3.4 Speak the language of the domain experts.

[REQUIRED] Within a given domain, resource names, fields, error codes, and documentation shall match the terms domain experts use. *Rationale:* A ubiquitous language eliminates translation between business and interface, where meaning is most often lost.

## 4. Architecture & REST Constraints

### 4.1 Give every resource a permanent, directly addressable URL and a UUID instance identifier.

[REQUIRED] Every resource shall be directly addressable by a stable URL, without prior navigation or session context; URLs are permanent — never recycled or repurposed for a different resource — and instance identifiers shall be unique and conform to UUID (RFC 4122). *Rationale:* Permanent, directly addressable identifiers keep references stable across distributed systems and prevent one resource's identity from silently becoming another's.

### 4.2 Represent all character-based interactions as JSON, with text, model, interchange and image representations where a resource has a natural form for them.

[REQUIRED] All character-based request content, and every response's default representation, shall be JSON (application/json). A resource read may also offer, chosen by Accept (§10.3):

- `text/plain`, `text/markdown` or `text/vnd.mermaid`, where the resource has a natural text form.
- A diagram's model representation, which every diagram offers (§4.18).
- A diagram's interchange representation, where its notation's own standard defines an interchange format (§4.20).
- A diagram's image representations, `image/svg+xml` and `image/png` (§4.21).

*Rationale:* JSON guarantees that every client can interoperate, and the other forms serve consumers that want them without a second resource kept in step. *Example:* `GET /v1/diagrams/{diagramId}` with `Accept: text/vnd.mermaid` returns Mermaid text.

### 4.3 Expose only the approved uniform verb set.

[REQUIRED] Only GET, POST, PUT, PATCH, DELETE, and HEAD shall be used, each honoring its required semantics (§9): GET is safe and idempotent; POST is neither safe nor idempotent; PUT is idempotent but not safe, and replaces a value whole (§9.7); PATCH is neither safe nor guaranteed idempotent; DELETE is idempotent but not safe; HEAD is safe and idempotent. *Rationale:* A constrained, uniform interface is what makes REST resources predictable across the whole API ecosystem.

### 4.4 Keep every interaction stateless.

[REQUIRED] APIs shall hold no in-memory client state between interactions; each request carries everything needed to process it in its headers, URL, and body. *Rationale:* Statelessness is what allows horizontal scaling and transparent failover.

### 4.5 Keep business APIs and Backend-for-Frontend APIs separate.

[REQUIRED] Business APIs and Backend-for-Frontend (BFF) APIs shall always be separated: business APIs are long-lived and designed for enterprise reuse; BFF APIs are short-lived and specific to a product user experience. *Rationale:* Mixing the two couples durable enterprise contracts to the churn of individual user experiences, so neither can evolve at its natural pace.

### 4.6 Make the common workflows the easiest ones to code.

[RECOMMENDED] APIs should make their common workflows the easiest ones to code. *Rationale:* The first developer experience of an API is decisive for adoption; developers embrace APIs whose everyday tasks take the least effort to code.

### 4.7 Design each API around a single, well-bounded responsibility.

[REQUIRED] Each API shall be designed around a single, well-bounded responsibility; endpoints that mix domains shall not be exposed. *Rationale:* A mixed-domain API couples unrelated consumers and evolution cycles, so no one can change without everyone paying.

### 4.8 Make every API independently deployable.

[REQUIRED] APIs shall be independently deployable. *Rationale:* Deployment coupling turns every release into a multi-team coordination event and erases the autonomy that service boundaries exist to provide.

### 4.9 Prohibit shared databases between services.

[REQUIRED] Services shall not share databases; data owned by another service shall be accessed only through that service's API. *Rationale:* A shared database is a hidden contract that bypasses the API, coupling services at the schema level where change is hardest to manage.

### 4.10 Route all traffic through a mediating intermediary.

[REQUIRED] All API traffic shall be routed through a platform-managed intermediary (such as an API gateway); direct client-to-service connections shall not be permitted, and clients shall not depend on the intermediary topology between themselves and the service. *Rationale:* The intermediary is where authentication, rate limiting, and observability are enforced — traffic that bypasses it bypasses every platform control — and topology independence leaves the provider free to change intermediaries without breaking clients.

### 4.11 Keep representations free of client- and channel-specific formatting.

[REQUIRED] Resource representations shall be free of client-specific or channel-specific formatting logic. *Rationale:* Formatting baked into a representation serves one consumer and burdens every other; presentation belongs to the client.

### 4.12 Allow verb-based endpoints where they are more natural, used judiciously.

[RECOMMENDED] Pure REST resource modeling should be bent to allow verb-based endpoints when a verb is more natural for developers to understand — applied judiciously, through the API types below. *Rationale:* Developers understand "cancel an order" faster than a contrived state mutation on the entity; pragmatism serves adoption better than purity.

### 4.13 Use Entity APIs to manipulate resource state.

[REQUIRED] An Entity API manipulates the state of a resource (CRUD); its state effects are on instances of that resource — **one instance**, or the explicitly named set addressed at `/batch` (§4.17), and never another resource — it uses the verbs GET, POST, PATCH and DELETE where each applies (and HEAD only by exception, §9.5), and its URL is the plural resource noun, optionally followed by `/batch`. *Rationale:* Anchoring state manipulation to the resource keeps CRUD uniform and predictable across every business object. *Example:* `/orders/{id}`

### 4.14 Use Function APIs to compute values.

[REQUIRED] A Function API computes a value and shall be pure — never producing side effects; changing nothing, it requires the service's read scope (§13.8). One that takes no input uses GET; one that takes input uses POST, with the input as its request body. Its URL is the verb as the last path segment: on the one resource instance it computes over, or, when it computes over no one instance, under the service name. *Rationale:* A declared-pure computation can be called freely from any workflow without state consequences, and one that answers about a single record is addressed where that record is; one with nothing to send is a read, so GET lets it be cached like one. *Example:* `GET /persons/{personId}/select-correspondence-details`; `POST /pricing/calculate`; `POST /media-files/{mediaFileId}/extract-text`

### 4.15 Use Task APIs to perform a business action on a single resource.

[REQUIRED] A Task API performs a business action whose state effects are confined to a single resource; it uses POST only, and its URL places the verb as the last path segment on that resource. *Rationale:* Naming the action on its resource keeps business operations discoverable without distorting the entity model with pseudo-attributes. *Example:* `/orders/{id}/cancel`

### 4.16 Use Orchestration APIs to perform a business action spanning multiple resources.

[REQUIRED] An Orchestration API performs a business action whose state effects span multiple resources; it uses POST only, and its URL places the verb as the last path segment, attached to the most prominent resource in the orchestration. *Rationale:* A single orchestration endpoint gives multi-resource workflows one addressable, governable home instead of scattering them across clients. *Example:* `/orders/{orderId}/fulfill`

### 4.17 Use `/batch` for the batch equivalent of a resource's own operations.

[REQUIRED] Where a resource needs an operation applied to many records at once, it shall be offered as `/batch` — the last path segment on the resource collection — taking the resource's **own verbs**: `POST /v1/<resource>/batch` creates many, `PATCH /v1/<resource>/batch` changes many, `DELETE /v1/<resource>/batch` removes many. Each shall apply **all or none** within a single transaction, and shall report the member that caused a refusal. A batch endpoint carries no semantics its single-record form does not: it is not a replacement of the collection, it does not create on PATCH, and a caller wanting the collection in a given end state issues the operations that differ. `DELETE /v1/<resource>/batch` carries its identifiers in a **request body** — deliberate, since a set that may run to dozens does not belong in a query string — and every gateway, proxy and client on the path shall forward that body rather than stripping it, which RFC 9110 permits but this platform does not. `batch` is a reserved segment on every resource collection: no instance identifier may take that value, which is already true while identifiers are UUIDs (§16.2). It is a **special case of the Entity API** (§4.13) — the same CRUD on the same resource, differing only in how many instances one call touches — and not a Task API (§4.15), which performs a business action and is POST only. It therefore carries `x-api-type: ENTITY` and requires the service's write scope by the ordinary rule (§13.8), with no new API type and no exception to the scope rule. A resource shall offer a batch form only where a caller genuinely needs the members to land together; one offered for convenience duplicates the single-record API at twice the surface. *Rationale:* Batch operations were previously left to each service to invent, which produced endpoints whose atomicity, partial-failure behaviour and naming a consumer had to learn per resource; naming them `/batch` with the resource's own verbs makes the shape predictable, keeps the entity model undistorted, and states the one property a caller cannot infer — that the set lands together or not at all. *Example:* `POST /v1/application-tools/batch` publishing the tools of one release, refused whole if any one of them names an effect its prefix contradicts.

### 4.18 Offer a diagram's model as a model representation.

[REQUIRED] A diagram resource shall offer the model it holds as `application/vnd.<custom name>.<model type>+json`.

- The custom name is §10.2's reserved prefix.
- The model type is its diagram type's `modelType`, written like a `resourceType` (§7.9) and fixed in the catalog.
- The body holds the model's records only, each in the schema of the resource that defines it, under that resource's plural name in lowerCamelCase.
- It is offered on the diagram and on each of its past revisions.

*Rationale:* A consumer that takes in a diagram's model reads it in schemas it already knows, without learning how the diagram stores or draws it.

*Example:* A Data Model diagram, whose type has `"modelType": "data-model"`, read with `Accept: application/vnd.dragonfly.data-model+json`, returns:

```json
{"objectOrientedClasses": [
  {"objectOrientedClassId": "0d1f5c2e-…", "name": "PurchaseOrder", "abstract": false,
   "attributes": [{"attributeId": "a1b2c3d4-…", "name": "orderNumber", "primitiveType": "STRING"}]},
  …]}
```

### 4.19 Publish the schema of every model representation.

[REQUIRED] Each model representation (§4.18) shall have a JSON Schema, draft 2020-12, served as `application/schema+json` at `<diagram type instance URL>/data-schema`. The diagram type lists the media type among its representations, and the schema embeds each record schema it uses.

*Rationale:* Consumers validate against the published schema, not a copy of their own, and there is one schema per diagram type. *Example:* `GET /v1/diagram-types/{diagramTypeId}/data-schema` returns the schema of `application/vnd.dragonfly.data-model+json`.

### 4.20 Offer a diagram in its notation's interchange format.

[OPTIONAL] A diagram whose notation's own standard defines an interchange format may be offered in that format, as its interchange representation, and created from a document in it. A diagram type that offers one follows these rules:

- The media type is the format's IANA-registered media type, or `application/xml` for an XML format that has none.
- The diagram type lists the media type among its representations.
- It is offered on the diagram and on each of its past revisions.
- A create carries the document as `Content` in text form (Governed Content Standard §2.4): `"interchange": {"dataContentType": "application/xml", "data": "<definitions …>"}`. The service assigns every identifier; the document's own identifiers serve only to resolve its references.
- A document that holds a construct the diagram type does not hold is refused with a problem that names each such construct.

*Rationale:* A consumer exchanges diagrams with other tools in the format the notation's standard defines, with no converter of its own, and nothing it sends is lost without being told. *Example:* A BPMN Process Diagram read with `Accept: application/xml` returns a BPMN 2.0 XML document that validates against the OMG BPMN 2.0 XML schemas, with its BPMN DI.

### 4.21 Offer a diagram as an image.

[OPTIONAL] A diagram may be offered as a picture of it, in `image/svg+xml` and `image/png`, drawn as the product's own editor draws it. A diagram type that offers one follows these rules:

- The diagram type lists each image media type among its representations.
- It is offered on the diagram and on each of its past revisions.
- The picture is drawn from the diagram as the request reads it: its elements, relationships, positions and styles, framed as the editor frames a picture of the whole diagram.
- A diagram larger than the service draws is refused with a problem that names the limit it exceeds.

*Rationale:* A document, a slide or a web page shows the diagram without a client of its own that draws the notation, and the picture matches what the diagram's editors see. *Example:* `GET /v1/diagrams/{diagramId}` with `Accept: image/png` returns a PNG of the diagram; the same request with `Accept: image/svg+xml` returns an SVG document of it.

## 5. Resilience

### 5.1 Tolerate retries and duplicate delivery.

[REQUIRED] All APIs shall tolerate retries and duplicate delivery (at-least-once semantics), whether through natural idempotency or idempotency keys (§10.20). *Rationale:* Networks redeliver; an operation that corrupts state on a second delivery fails exactly when the infrastructure is working as designed.

### 5.2 Prohibit client affinity.

[REQUIRED] No API implementation shall depend on client affinity; any instance of an API shall be able to handle any request. *Rationale:* Affinity-free handling is what makes horizontal scaling and transparent failover possible.

### 5.3 Enforce timeouts on all downstream calls and fail fast.

[REQUIRED] Every downstream call shall carry a timeout, and APIs shall fail fast rather than queue work indefinitely. *Rationale:* An unbounded wait converts one slow dependency into exhausted threads and connections everywhere upstream.

### 5.4 Use circuit breakers when consuming other APIs.

[RECOMMENDED] APIs consuming other APIs should implement circuit breakers to prevent cascading failures. *Rationale:* A tripped breaker turns a failing dependency into a fast, handled error instead of a platform-wide outage.

### 5.5 Apply the tolerant reader principle to responses.

[REQUIRED] Clients shall ignore unknown fields in responses rather than fail; request bodies, by contrast, shall conform to the schema, with undeclared fields rejected (§13.4). *Rationale:* Tolerant reading lets providers add response fields as compatible minor changes (§6.1) without coordinating every consumer, while strict request validation keeps the attack and error surface closed.

### 5.6 Avoid distributed transactions across APIs.

[REQUIRED] Transactions shall not span APIs; use eventual consistency, with failures undone through compensating actions per the Saga pattern. *Rationale:* A transaction spanning APIs holds locks across ownership boundaries and makes every participant's availability everyone's problem.

### 5.7 Degrade gracefully when optional dependencies are unavailable.

[RECOMMENDED] APIs should deliver partial functionality when optional dependencies are unavailable rather than failing the whole request. *Rationale:* Graceful degradation keeps the workflows that never needed the failed dependency alive.

### 5.8 Offer short operations synchronously and long-running operations asynchronously.

[REQUIRED] APIs shall answer synchronous requests within short, predictable response times; any operation that cannot shall be offered asynchronously via the operation job pattern (§14). *Rationale:* Long synchronous calls hold connections open, invite client timeouts, and hide progress that an operation job resource — a resource that tracks one asynchronous operation — would expose.

## 6. Versioning

### 6.1 Version every API and resource model as major.minor.

[REQUIRED] All APIs and resource models shall be versioned following `<major number>.<minor number>`: increment the major number for any backward-incompatible change and the minor number for changes that preserve the client contract. Only top-level resources are versioned (§7.8). *Rationale:* A predictable version contract lets consumers upgrade minors freely and plan for majors deliberately.

### 6.2 Recognize the common backward-incompatible API changes.

[REQUIRED] A backward-incompatible API change is any syntactic or semantic difference that can alter behavior a client was guaranteed; common cases are removing or renaming an operation, adding a required request parameter or field, removing or changing the semantics of an existing parameter, changing the meaning of a status code or error code, and tightening the authorization an operation requires. *Rationale:* A shared, precise definition prevents breaking changes from being mislabeled as minor.

### 6.3 Recognize the common backward-incompatible resource-model changes.

[REQUIRED] A backward-incompatible resource-model change alters what a client was guaranteed about the model; common cases are removing or renaming a field, changing a field's data type, format, or semantics, making an optional field required, tightening a constraint on an existing field, and removing or repurposing an enumeration value. Adding optional fields and adding new enumeration values are backward compatible (§5.5) — except values of the reserved 'state' enumeration, whose changes are always breaking (§7.12). *Rationale:* Model evolution stays honest when every provider judges compatibility by the same cases.

### 6.4 Constrain API and resource versions to the same major number.

[REQUIRED] When a resource is carried in an API request or response body, the resource model's major version number shall be the same as the API's major version number. *Rationale:* One major version across the interface and its payloads means a single compatibility judgment covers the whole exchange.

## 7. Resource Modeling

### 7.1 Name each resource as the noun of the business object it represents, plural for collections.

[REQUIRED] Every resource represents a coarse-grained business object, and its name shall be the information-oriented noun for that business object; multi-instance resources take plural names, and genuine singletons take singular names and omit the /\<ID\> pattern. Function-oriented (verb) resources require explicit approval and shall be rare. Names should be technology-independent, with abbreviations minimal and well known. *Rationale:* Naming the business object directly makes resource semantics self-evident to anyone who knows the domain. *Example:* `customers` (collection), `configuration` (singleton)

### 7.2 Model each resource around its essential attributes and relationships.

[REQUIRED] Resource design shall capture the business essence of the resource — its fundamental attributes and relationships — informed by how customers actually use it. *Rationale:* Modeling from real usage produces resources that fit customer workflows.

### 7.3 Ensure the resource model is a data abstraction over the implementation.

[REQUIRED] The resource model shall provide a data abstraction over the implementation: attributes that only the backend requires are not exposed, and the physical schema of backend capabilities shall not determine the resource design directly. *Rationale:* An abstracted model couples consumers to the business object rather than to persistence decisions that change beneath it.

### 7.4 Choose resource granularity from real customer usage.

[RECOMMENDED] Deliberately manage resource size, complexity, and the choice between referenced and embedded information based on consumer access patterns, avoiding both chatty micro-resources and monolithic blobs. *Rationale:* Right-sized resources minimize both over-fetching and chatty multi-call sequences.

### 7.5 Define resource structure in the organization's shared information model.

[REQUIRED] Resource structure and semantics shall be defined in, and adhere to, the organization's shared information model. *Rationale:* A shared information model is what lets the same concept mean the same thing across every API.

### 7.6 Assign each resource to exactly one owning domain.

[REQUIRED] Every resource belongs to exactly one approved domain, which namespaces it and sets development-ownership boundaries; resource code lives in a package named for the resource, nested in its domain package. *Rationale:* Single ownership prevents the diffusion of responsibility that leaves resources unmaintained. *Example:* `user/customers/CustomersResource.java`

### 7.7 Represent relationships as references or embedded data deliberately.

[RECOMMENDED] Choose between linking to a related resource and embedding its representation based on how consumers traverse the relationship and how independently the two evolve. *Rationale:* The reference-versus-embed choice drives both payload size and coupling; making it by default produces one or the other by accident.

### 7.8 Fold sub-resource changes into the parent resource's version.

[REQUIRED] Sub-resources follow the same naming standards as top-level resources but are not independently versioned; a breaking sub-resource change increments the parent version. *Rationale:* Consumers track one version per top-level resource rather than a matrix of sub-resource versions.

### 7.9 Carry common metadata in a top-level metadata attribute on every resource.

[REQUIRED] Every textual resource representation shall carry a top-level metadata JSON object (§16.1) holding, at minimum: createdAt and lastUpdatedAt timestamps (ISO 8601, §16.3), resourceType (the resource's type name, e.g. order, cart), and resourceVersion (the resource model version, §6.1). For an org-scoped resource it shall additionally carry organizationId (the owning organization), createdById (the identifier of the user who created it) and updatedById (the identifier of the user who last changed it) — read-only provenance the server assigns from the authenticated caller and never reads from client input (§13.7); consumers treat all three as informational and never send them on write. organizationId and createdById are set once and are immutable; updatedById is rewritten on every change. A resource that supports conditional writes additionally carries etag, its own ETag (§17.12). updatedById names the most recent writer and nothing more — it is not a change history, which stays a per-resource decision rather than a platform guarantee — and neither identity attribute is ever a basis for an authorization decision (§13.3). *Rationale:* Uniform metadata in one predictable place lets consumers and tooling handle provenance, freshness, and versioning identically across every resource; carrying the owning organization and creator here — rather than as domain attributes — states ownership without inviting clients to build logic on tenancy, and gives cross-organization viewers (a guest or collaborator, for whom the owning organization is not their own) the context to display it. Pairing lastUpdatedAt with the identity behind it answers "who last touched this", the question every governance, support and audit conversation reaches, from the same predictable place — and the identity is already recorded on every row for that purpose, so publishing it costs nothing and withholding it only forces each consumer to ask the owning team. Both identity attributes travel with the representation, so an API whose editors must not be disclosed to a reader it serves records that as an architecture exception rather than varying the block. *Example:*

```json
"metadata": {
  "createdAt": "2026-07-15T09:30:00Z",
  "lastUpdatedAt": "2026-07-16T14:05:00Z",
  "resourceType": "order",
  "resourceVersion": "1.4",
  "organizationId": "b3f1c2a0-4e5d-4a1b-9c8e-7d6f5a4b3c2d",
  "createdById": "9d2c7e10-1a2b-3c4d-5e6f-7a8b9c0d1e2f",
  "updatedById": "4e8a1b90-2c3d-4e5f-6a7b-8c9d0e1f2a3b"
}
```

### 7.10 Enumerate the lifecycle states of every stateful resource.

[REQUIRED] Resources with a lifecycle shall enumerate its possible states. Whether a lifecycle resource supports hard DELETE, a terminal state, or both is the resource designer's decision, made per resource. *Rationale:* An explicit state enumeration makes resource behavior reviewable, testable, and predictable to every consumer instead of emergent from implementation.

### 7.11 Expose the current lifecycle state in the reserved state attribute.

[REQUIRED] The current lifecycle state shall be exposed in a top-level 'state' attribute of the resource representation; the attribute name 'state' is reserved platform-wide for this purpose and shall not be used for any other meaning. *Rationale:* One reserved attribute means every consumer finds the lifecycle state the same way on every resource.

### 7.12 Treat any change to the state set as backward-incompatible.

[REQUIRED] Adding, removing, or renaming a state is a breaking change requiring a major version increment (§6.1). *Rationale:* Clients reasonably branch on the enumerated state values; an unknown state breaks client logic.

### 7.13 Name a scoped attribute for its concept, then its scope, then its state.

[REQUIRED] Where the same question is answered at more than one scope — the platform’s answer, a tenant’s, and the one actually in force — each attribute shall be named `<concept><scope><state>`, with the scope in the middle and the state as the suffix, in camelCase (§11.1). The scope segment is `Platform`, `Organization` or `Effective`. The effective attribute is read-only, server-computed, and is what a consumer reads: the resolution rule belongs to the API, not to every client. *Rationale:* A consistent order makes the three readable at a glance and keeps unrelated states — required, enabled, permitted — from being confused with one another, which a suffixed scope (`mfaRequiredPlatform`) obscures by putting the varying part last. *Example:* `mfaPlatformRequired`, `mfaOrganizationRequired`, `mfaEffectiveRequired`; `stepupPlatformMaxAgeSeconds`, `stepupOrganizationMaxAgeSeconds`, `stepupEffectiveMaxAgeSeconds`

## 8. URL Structure

### 8.1 Target the endpoint base that matches the environment.

[REQUIRED] Endpoints shall use the endpoint base for their environment, following the pattern `api.<environment>.<domain name>`, where environment is one of dev, stage, qa, perf, or sandbox and is omitted for production. *Rationale:* Environment-specific bases keep traffic for each environment cleanly separated.

| Environment | Prefix | Endpoint Base |
|---|---|---|
| Production | *(none)* | `https://api.example.com` |
| Development | `dev` | `https://api.dev.example.com` |
| Staging | `stage` | `https://api.stage.example.com` |
| Quality Assurance | `qa` | `https://api.qa.example.com` |
| Performance | `perf` | `https://api.perf.example.com` |
| Sandbox | `sandbox` | `https://api.sandbox.example.com` |

### 8.2 Compose every path segment as lowercase words separated by dashes.

[REQUIRED] All URL path segments shall use lowercase alphabetic characters only, with a dash between words. *Rationale:* A single, case-safe segment syntax eliminates the casing mismatches that plague clients, servers, and documentation. *Example:* `/purchase-orders`

### 8.3 Place the API major version immediately after the endpoint base.

[REQUIRED] The first path segment after the endpoint base shall be the major version number of the API, in the form `v<number>`. *Rationale:* Version-first URLs make the contract in play unambiguous for every request. *Example:* `https://api.example.com/v1/orders`

### 8.4 Address a collection resource as the versioned endpoint base plus the plural resource name.

[REQUIRED] The URL of a collection resource shall be `<endpoint base>/v<number>/<plural resource name>`. *Rationale:* One predictable collection address per resource means any consumer can find it from the resource name alone. *Example:* `https://api.example.com/v1/orders`

### 8.5 Serve the latest minor version and identify it in a response header.

[REQUIRED] Because URLs carry only the major version, the API shall serve the latest minor version of that major and shall identify the version actually returned in the API-Version custom response header (§10.17), in the form `<major number>.<minor number>`. *Rationale:* Consumers receive compatible improvements automatically while every response remains self-identifying.

### 8.6 Address a resource instance as the collection URL plus its identifier.

[REQUIRED] The URL of an instance of a collection resource shall be `<endpoint base>/v<number>/<plural resource name>/<resourceId>`: the collection URL (§8.4) followed by the instance identifier as a path segment, never as a query parameter. *Rationale:* Instance addresses derived mechanically from the collection address keep every object individually addressable and cacheable. *Example:* `https://api.example.com/v1/orders/7c9e6679-7425-40de-944b-e07fc1f90ae7`

### 8.7 Nest sub-resource URLs shallowly, reserving the deepest level for truly exceptional cases.

[REQUIRED] A sub-resource is addressed by appending its name and instance identifier to the parent instance URL, `<endpoint base>/v<number>/<plural resource name>/<resourceId>/<sub-resource name>/<sub-resourceId>`, and a sub-sub-resource by one further name and identifier pair, `.../<sub-resource name>/<sub-resourceId>/<sub-sub-resource name>/<sub-sub-resourceId>`; nesting a third level (sub-sub-sub resources) shall be reserved for truly exceptional cases. *Rationale:* Shallow nesting keeps URLs comprehensible and stops deep object graphs from being encoded as identifiers. *Example:* `https://api.example.com/v1/orders/{orderId}/line-items/{lineItemId}`

### 8.8 Address elements of array-valued sub-resources by server-assigned identifier.

[REQUIRED] When a sub-resource or sub-sub-resource collection is an array, an element shall be addressed by a server-assigned, immutable UUID path segment (§16.7), with the path parameter named `<singular element name>Id`; positional (index-based) addressing shall not be used. *Rationale:* Positional indexes shift as elements are added and removed, so a held reference can silently come to address a different element; a server-assigned identifier keeps every reference stable for the element's lifetime. *Example:* `https://api.example.com/v1/persons/{personId}/secondary-addresses/{addressId}`

### 8.9 Serve interface metadata from the reserved metadata endpoints.

[REQUIRED] The API provider shall serve the reserved metadata endpoints for every top-level resource, each returning both HTML and JSON, exposing interface documentation, version history, and release notes; when the request headers do not specify a representation, JSON is returned. *Rationale:* A uniform metadata surface lets consumers and tooling discover documentation the same way for every resource.

| Endpoint | Returns |
|---|---|
| `<top-level resource name>/interface-doc` | Interface documentation |
| `<top-level resource name>/version-history` | Version history (version, lifecycle state, end-of-life date) |
| `<top-level resource name>/release-notes` | Release notes |

### 8.10 Serve a resource instance's own metadata from a reserved sub-resource endpoint.

[REQUIRED] Every resource instance shall expose its §7.9 metadata object at
`<instance URL>/metadata`, answering GET only. *Rationale:* Provenance — when an instance was
created, when it last changed, and which resource model version the representation follows — is the
one part of a representation a consumer may need without the representation itself: a cache
deciding whether to refetch, a synchroniser comparing timestamps, or a client checking a model
version before parsing. Requiring it uniformly means none of those has to read a whole resource, or
guess whether this particular resource happens to offer the shortcut. *Example:*
`https://api.example.com/v1/orders/{orderId}/metadata`

Distinct from §8.9, which serves metadata about the resource *type* — its documentation, versions
and release notes — and is addressed on the collection rather than an instance.

### 8.11 Segregate Backend-for-Frontend endpoints behind a reserved `bff-` path prefix.

[REQUIRED] A Backend-for-Frontend endpoint shall be addressed as `<endpoint base>/v<number>/bff-<group>/<path>`, where `<group>` is the grouping §8.12 requires, and no enterprise resource shall take a top-level name beginning `bff-`. *Rationale:* §4.5 requires business APIs and BFF APIs to be separated, and a reserved prefix makes that separation observable in the URL itself rather than only in repository layout — a consumer, a gateway rule, or a reviewer can tell from the path alone whether an endpoint is built for enterprise reuse or shaped to one product's screen and free to change with it. This is a deliberate exception to §7.1 and §8.4: the prefix is a tier, not a business noun, and it is exactly its non-resource character that carries the meaning. Paths below the group are governed rather than mechanised, since a BFF is owned by the one experience it serves. *Example:* `https://api.example.com/v1/bff-account/preferences`

### 8.12 Group Backend-for-Frontend endpoints by one product area or one service domain.

[REQUIRED] Every Backend-for-Frontend endpoint shall belong to a group that is either one product area or one service domain (§1.6), and that group shall name the path prefix it is served under, as `bff-<group>` in the syntax of §8.2. A product enumerates its own areas. A group shall hold endpoints of one kind only, and no endpoint shall be served under the bare prefix `bff`. *Rationale:* The tier has no resource names to organise it, so without a grouping every screen of every product accumulates under one prefix: nothing in the path says who owns an endpoint, a gateway cannot route one group to the deployable that serves it, and the tier can only be split later by changing every URL in it. A product area is usually the grouping that fits, because a service domain is drawn around a body of data and a user experience is drawn around what a person is doing; the domain is there for a tier whose endpoints follow one service's own surface. The group is part of a single segment rather than a segment of its own so that each group is independently routable — a gateway matching `/v<number>/bff` as a prefix captures every group beneath it, which leaves the first deployable to claim the tier owning all of it. *Example:* `/v1/bff-ai` serves the AI area and `/v1/bff-community-hub` serves the community hub; `/v1/bff-ai/application-catalog` is one of the first's endpoints

### 8.13 Keep Backend-for-Frontend endpoints out of the enterprise catalogue.

[REQUIRED] A Backend-for-Frontend endpoint shall not be published to the developer portal, registered as an API of the service that serves it (§2.3), or carried in that service's API bundle; its contract shall be authored and versioned separately, for the product's own application. *Rationale:* §4.5 makes a BFF endpoint short-lived and shaped to one experience, free to change whenever that experience does. Publishing one offers an external consumer a contract nobody intends to keep, and every such consumer then has to be considered before a screen can change — which is the coupling §4.5 exists to prevent. There is also nothing for a catalogue entry to serve: §13.8 grants these endpoints by a scope pair held by the product's browser application and no other client, so no consumer who found one could call it. A service that also serves enterprise resources is still registered under §2.3, for those alone; a service that serves only this tier is not registered at all, because the registry exists to make an API discoverable and subscribable and nothing in this tier is either.

## 9. HTTP Methods

### 9.1 Use GET for safe, idempotent reads only.

[REQUIRED] GET shall be read-only, safe, and idempotent, never modifying server state. *Rationale:* Safe reads can be cached, prefetched, and retried freely by intermediaries.

### 9.2 Use PATCH to update existing resources, never to create.

[REQUIRED] PATCH shall apply a partial update to an existing resource: an absent field is left unchanged and a null field is cleared (§16.6); the request body is ordinary application/json (§16.1), and PATCH to a nonexistent resource returns 404. A singleton sub-resource shares its parent's existence: PATCH against an empty value sets it (a set failing the sub-resource's validation yields 400), and 404 applies only when the parent itself does not exist. *Rationale:* Restricting PATCH to existing resources keeps creation semantics unambiguous.

### 9.3 Use POST to create resources, returning the new resource URL.

[REQUIRED] POST shall create a new resource and return its URL; POST is neither safe nor idempotent and shall never be used to update. *Rationale:* A single creation verb, distinct from update, keeps write intent explicit.

### 9.4 Use DELETE to remove resources idempotently.

[REQUIRED] DELETE shall remove the resource and be idempotent (not safe); subsequent access returns Not Found. *Rationale:* Idempotent deletion lets clients retry after a lost response without special-casing.

### 9.5 Document HEAD only by exception, with a stated rationale.

[REQUIRED] An API shall answer HEAD wherever it answers GET, returning exactly the headers the GET would produce with no body — RFC 9110 requires that of every general-purpose server, so it is not a per-endpoint decision. It shall not be *documented* as an operation by default. A HEAD operation shall appear in the OpenAPI definition only where a consumer need exists that GET does not meet — typically a large representation whose existence, size, or freshness is checked far more often than it is read, or a cache, monitor, or crawler contract that requires it — and that operation's description shall state the rationale. *Rationale:* Answering HEAD costs nothing and is obligatory; publishing it does not and is not. Application clients GET, because the headers arrive with the body anyway, so a documented HEAD beside every GET is an operation almost nobody calls that doubles the contract, its reference documentation, its tests, and its generated clients. Keeping the published surface to the operations consumers actually call is what makes the contract readable.

### 9.6 Reject any verb outside the approved set.

[REQUIRED] Verbs outside GET/POST/PUT/PATCH/DELETE/HEAD shall be rejected with 405, and the Allow header shall list supported methods. *Rationale:* Explicit rejection with Allow tells the client exactly what it may do instead.

### 9.7 Use PUT to replace a value whole.

[REQUIRED] PUT shall replace the entire value of the resource or sub-resource it addresses with the representation supplied — every attribute of that value, nothing partial — and shall be idempotent (not safe): repeating a PUT leaves the same state. PUT shall never create; a PUT to a nonexistent resource returns 404. Use it for values that change as a whole — a single-valued sub-resource such as a status — where PATCH's field-by-field merge would misdescribe the operation; use PATCH (§9.2) for partial updates of a resource. *Rationale:* A state change is a replacement, not a merge; naming it PUT tells the client the whole value is being set and that a retry is harmless. *Example:* `PUT /v1/rest-resources/{restResourceId}/status` with `{"status": "IN_REVIEW"}`.

### 9.8 Address an array element by its own identifier, or by its position when it has none.

[REQUIRED] An element of an array-valued attribute is addressed by its own identifier when it has one, and by its position in the array only when it has none — never by both. An element's identifier is its own: server-assigned (§8.8), named for the element, and the identifier `…/segments/{segmentId}` would take — never another record's id. When a PATCH carries an array attribute, the elements sent are matched to the stored ones by that rule — by identifier where elements have one, by position where they do not; the array sent becomes the stored array, in the order sent, and an element not sent is removed. An absent array attribute is left unchanged and a null one is cleared (§9.2, §16.6). *Rationale:* An element's own identifier survives reordering, insertion and removal, so an element another part of the record refers to stays the same element across a PATCH; position is the only handle an element without one has. Using one or the other, never both, means a PATCH's outcome is a pure function of its body. *Example:* `PATCH {"strengths": ["Brand", "Reach"]}` leaves the record with exactly those two strengths, matched by position; `PATCH {"segments": [{"segmentId": "a1…01", …}, {"name": "Corporate travel", …}]}` keeps the segment a1…01 as itself and adds one new segment, whose identifier the service assigns.


### 9.9 Change an element that is edited on its own through its own endpoint.

[REQUIRED] When the elements of an array are created, changed or removed one at a time, the array shall be served as a sub-resource collection whose elements carry their own server-assigned identifiers (§8.8), and an element shall be changed by PATCH on its own URL, `.../<sub-resource name>/<sub-resourceId>`, with a body carrying only the attributes being changed; it is created by POST to the collection and removed by DELETE on its URL. The parent's PATCH shall not carry such an array. Replacing an array whole through the parent's PATCH (§9.8) is reserved for small arrays that are written as a unit, such as a list of tags. *Rationale:* A request that names the one element it changes carries the least data, cannot overwrite another client's change to a different element, and lets each element carry its own ETag (§17), where a whole-array PATCH resends every element and races every concurrent edit to the record. *Example:* an assessor records one finding with `PATCH /v1/well-architected-assessments/{wellArchitectedAssessmentId}/best-practice-findings/{bestPracticeFindingId}` and the body `{"riskFound": "HIGH"}`, rather than resending all of the assessment's findings in a PATCH of the assessment.

## 10. HTTP Headers

### 10.1 Use only the essential header set.

[REQUIRED] APIs shall use only the headers defined in this section — an essential set kept deliberately small, as with the approved status codes (§12.1); further standard headers are adopted only by updating this standard. *Rationale:* Reducing unnecessary complexity aids adoption and ease of use for producers and consumers alike.

### 10.2 Compose custom headers as a reserved custom name plus the header name.

[REQUIRED] Request and response. Custom headers shall be used only where no standard HTTP header exists, and follow `<custom name>-<header name>`, words separated by hyphens; the custom name is a reserved prefix, such as an organization, platform, or product name. *Rationale:* A reserved prefix prevents collisions with standard or third-party headers.

### 10.3 Use Accept to negotiate the response representation.

[REQUIRED] Request. Accept states the representation the client wants: JSON, a text form (§4.2), a diagram's model representation (§4.18), its interchange representation (§4.20) or an image of it (§4.21). The metadata endpoints (§8.9) return JSON or HTML. When Accept is absent, JSON is returned, and an Accept naming only representations the resource does not offer is answered 406 (§12.21). *Rationale:* Standard negotiation lets any client obtain a representation it can process.

### 10.4 Use Accept-Charset to declare UTF-8.

[REQUIRED] Request. Accept-Charset is UTF-8 (§16.2). *Rationale:* One declared encoding eliminates charset-negotiation failures.

### 10.5 Use Authorization to carry the caller's credentials.

[REQUIRED] Request. Every request carries the caller's access credentials in Authorization, per the organization's approved authentication scheme (§13.2). *Rationale:* A single, standard credential location lets every API and intermediary validate identity uniformly.

### 10.6 Use Content-Type to make every payload self-describing.

[REQUIRED] Request and response. Every payload shall declare its representation via a correct Content-Type carrying a standard, IANA-registered media type: application/json for representations, application/problem+json for error bodies (§12.17), JSON or HTML for the metadata endpoints, an interchange representation's own media type (§4.20), and `image/svg+xml` or `image/png` for an image of a diagram (§4.21). *Rationale:* Self-describing payloads let any client and intermediary interpret content without out-of-band knowledge.

### 10.7 Use Content-Encoding for standard compression.

[RECOMMENDED] Request and response. Standard content encodings (e.g. gzip) apply in both directions per the HTTP specification. *Rationale:* Standard content coding reduces bandwidth without bespoke compression schemes.

### 10.8 Use Cache-Control to declare cacheability on every response.

[REQUIRED] Response. Every response carries Cache-Control per the caching rules (§17.1–§17.3); origin services never set Age, which belongs to intermediary caches (§17.2). *Rationale:* Explicit cacheability on every response replaces heuristic caching with declared intent.

### 10.9 Use Allow with every 405.

[REQUIRED] Response. Every 405 shall carry Allow listing the supported methods (§9.6). *Rationale:* Explicit rejection with Allow tells the client exactly what it may do instead.

### 10.10 Use Expires only for legacy compatibility.

[OPTIONAL] Response. Expires may accompany Cache-Control for legacy consumers; it shall not substitute for it (§17.2). *Rationale:* Cache-Control is the authoritative mechanism; Expires exists for clients that predate it.

### 10.11 Use Last-Modified for legacy compatibility and If-Modified-Since validation.

[OPTIONAL] Response. Last-Modified may accompany Cache-Control (§17.2) and enables If-Modified-Since validation where provided (§17.6). *Rationale:* Modification timestamps enable validation without retransmitting the representation, at legacy-client fidelity.

### 10.12 Use Location with 302 and 201.

[REQUIRED] Response. Location is required with 302, carrying the new location, and is set to the new resource URI on 201. *Rationale:* A machine-readable target lets clients follow moves and find created resources without parsing bodies.

### 10.13 Use Retry-After with 503 and 429.

[REQUIRED] Response. A request exceeding the consumer's rate limit shall receive 429 with Retry-After set; 503 responses shall set Retry-After to a computed time when determinable, otherwise 2 seconds by default, applying exponential back-off to Retry-After on repeated 503s; and GETs of non-terminal asynchronous operation status include Retry-After as a polling hint (§14.5). When over-limit traffic becomes excessive, the platform may silently block it, owing the client no particular response. *Rationale:* A machine-readable back-off signal lets well-behaved clients recover without hammering the service.

### 10.14 Use WWW-Authenticate with every 401.

[REQUIRED] Response. Every 401 carries WWW-Authenticate describing the required authentication (§13.2). *Rationale:* The challenge tells the client how to authenticate rather than leaving it to guess.

### 10.15 Use Deprecation on responses from deprecated API versions.

[REQUIRED] Response. Responses from a deprecated API version carry the Deprecation header (§2.7); only APIs are deprecated, never the resources they utilize. *Rationale:* Machine-readable deprecation lets client tooling warn developers automatically.

### 10.16 Use Example-Result-Set-Count on every collection response.

[REQUIRED] Response (custom). Whenever a collection is returned, Example-Result-Set-Count carries the element count (§15.4). *Rationale:* Clients can render totals and plan paging without a separate count call.

### 10.17 Use API-Version to identify the version served.

[REQUIRED] Response (custom). Every response carries an API-Version custom header following the `<custom name>-<header name>` pattern (§10.2), stating the version served as `<major number>.<minor number>` (§8.5). *Rationale:* Self-identifying responses remove all ambiguity about which contract produced them. *Example:* `Dragonfly-API-Version: 1.5`

### 10.18 Use Correlation-Id to relate the requests of a business workflow.

[REQUIRED] Request and response (custom). Applications conducting a multi-request conversation with another application or platform shall carry the same Correlation-Id custom header, following the `<custom name>-<header name>` pattern (§10.2), on every request in the conversation, and responses echo it. *Rationale:* A conversation-level identifier is what ties the many requests of one business workflow together across applications. *Example:* `Dragonfly-Correlation-Id: 7c9e6679-7425-40de-944b-e07fc1f90ae7`

### 10.19 Use Request-Id to trace a single request end to end.

[REQUIRED] Request and response (custom). Every request shall carry exactly one Request-Id custom header following the `<custom name>-<header name>` pattern (§10.2), generated at the first platform-controlled component the request cannot bypass — the gateway for externally originated traffic, the receiving API for calls originating inside the platform — then propagated unchanged across the full request/response path (§22.1) and echoed on the response. The value shall be generated by that component, never derived from a header a caller can set, and shall be recorded alongside whatever distributed-trace identifier accompanied the request (§22.1). A client-supplied Request-Id shall never be adopted as the request's identifier, though it may be recorded for the caller's own correlation, and any identifier an intermediary mints for its internal diagnostics is not the Request-Id and shall not appear in a contract. *Rationale:* Uniqueness is what makes this value usable as the error supportId (§12.19), and only an identifier the platform generates is unique — an edge trace identifier reads as authoritative but is client-settable, so a caller could collapse every request onto one support handle or replay another's. Recording it beside the trace identifier preserves the join to traces and to edge access logs without making the quoted string depend on caller input. *Example:* `Dragonfly-Request-Id: 4bf92f3577b34da6a3ce929d0e0e4736`

### 10.20 Use Idempotency-Key where duplicate creation is costly.

[REQUIRED] Request (custom). A POST operation whose duplicate execution is costly — e.g. payments, order placement, provisioning — shall accept a client-supplied Idempotency-Key custom header following the `<custom name>-<header name>` pattern (§10.2), and a retried request carrying the same key shall not create a duplicate resource; other POST operations need not support the key. *Rationale:* Networks drop responses; where a duplicate create is expensive, the key is what makes retry safe — and where it is harmless, the bookkeeping is not worth mandating. *Example:* `Dragonfly-Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000`

### 10.21 Use ETag to identify the representation returned.

[REQUIRED] Response. Cacheable and concurrency-sensitive representations carry an ETag; ETags used for concurrency are strong validators (§17.5). *Rationale:* The ETag is the validator underpinning both conditional retrieval and optimistic concurrency.

### 10.22 Use Vary to declare representation variance.

[REQUIRED] Response. When any request header influences the representation returned for a URL, the response declares that header in Vary (§17.4). *Rationale:* Without accurate Vary, caches serve one consumer's representation to another.

### 10.23 Use If-None-Match for conditional retrieval.

[REQUIRED] Request. Clients may present a held ETag in If-None-Match on GET and HEAD; the API honors it, returning 304 when the representation is unchanged (§17.6). *Rationale:* Validation avoids retransmitting representations the client already holds.

### 10.24 Use If-Match for optimistic concurrency.

[REQUIRED] Request. Writes that must not clobber concurrent updates require If-Match carrying the resource's current ETag; a stale or missing precondition yields 412 (§17.7). *Rationale:* The precondition is what turns a lost-update race into a detectable, retryable failure.

### 10.25 Use If-Modified-Since where Last-Modified is provided.

[RECOMMENDED] Request. Where a resource provides Last-Modified (§10.11), the API should honor If-Modified-Since on GET and HEAD (§17.6). *Rationale:* Timestamp validation gives legacy clients conditional retrieval without ETag support.

### 10.26 Use Delegation-Session-Token to carry the session a platform service acts in.

[REQUIRED] Request (custom). A platform service acting for a user (§13.9) carries exactly one Delegation-Session-Token custom header following the `<custom name>-<header name>` pattern (§10.2) on every such request; its value is the signed session token the platform's access management issued for the delegation session the request is made in. A provider answers 403 `permission-denied` to a request whose token is not validly signed, has expired, or names a grantee other than the caller. *Rationale:* A signed token lets the provider verify the session locally, as it verifies an access token, rather than look it up on every request. *Example:* `Dragonfly-Delegation-Session-Token: eyJhbGciOiJSUzI1NiIsImtpZCI6ImRzLTEifQ…`

## 11. Request Parameters

### 11.1 Name parameters in camelCase.

[REQUIRED] Parameter names use camelCase — first word lowercase, subsequent words capitalized, characters [a-zA-Z] only, no spaces. A parameter may address a nested attribute one level deep as a dotted path — two camelCase segments joined by a single `.` — so an attribute carried inside a structured object, notably the metadata block (§7.9), is addressable for filtering, sorting, and individual pass-in; nesting deeper than one level is not permitted. *Rationale:* A single casing convention removes a whole class of "was it snake or camel?" integration errors; permitting exactly one level of dotted nesting lets consumers query standard nested attributes such as `metadata.organizationId` without flattening the model, while the one-level cap keeps parameters parseable and index-friendly. *Example:* `pageSize`, `lastModifiedDate`, `metadata.organizationId`

### 11.2 Reserve the standard query-parameter names for their defined purposes.

[REQUIRED] The reserved query-parameter names are standardized across all APIs and shall not be repurposed. *Rationale:* Reserved names mean a consumer learns page/pageSize/sort/q once and reuses them everywhere.

| Parameter | Purpose |
|---|---|
| `page` | Page of the result set to return; page 1 is the first |
| `pageSize` | Maximum number of results per page |
| `q` | OData query expression for complex searches |
| `sort` | Result-set ordering criteria |
| `expand` | Related resources to embed in the representation (§18.1) |
| `omit` | Attributes to leave out of the representation (§18.3) |

### 11.3 Never use matrix parameters.

[REQUIRED] Matrix parameters (name–value pairs qualifying a single path segment) shall not be used. *Rationale:* Matrix parameters are uncommon and add parsing complexity for little benefit.

### 11.4 Keep parameter semantics consistent within the bounded context.

[REQUIRED] Parameter names shall be nouns, intuitive, technology-independent, aligned with the vocabulary of their domain (§3.4), and semantically consistent across the APIs of their bounded context, with abbreviations minimal and well known. *Rationale:* Same-name-same-meaning within a bounded context lets a parameter be understood without consulting each API's docs.

### 11.5 Pass multiple values by repeating the parameter for each value.

[REQUIRED] A request parameter carrying multiple values shall be repeated once per value, never packed into a single delimited string. *Rationale:* Repetition is the standard HTTP form that every framework parses natively; delimiter packing forces bespoke parsing and escaping onto every consumer. *Example:* `?status=open&status=pending`

## 12. Responses

### 12.1 Use only the essential status-code set.

[REQUIRED] APIs shall return only the status codes defined in this section; 1xx codes are never returned, and adherence is the joint responsibility of API implementers and the hosting platform. *Rationale:* Reducing unnecessary complexity aids adoption and ease of use for producers and consumers alike.

### 12.2 Use 200 OK for success without resource creation.

[REQUIRED] 200 is returned for any successful GET, PATCH, DELETE, or HEAD. *Rationale:* A single everyday success code keeps the common case unambiguous.

### 12.3 Use 201 Created when POST creates a resource.

[REQUIRED] 201 is returned for a successful POST, with Location set to the new resource URI (§10.12) and the created resource's representation as the body. *Rationale:* Returning the representation spares every consumer an immediate follow-up GET for the resource it just created.

### 12.4 Use 202 Accepted when the operation continues after the response.

[REQUIRED] 202 is returned when an asynchronous operation is successfully initiated (§14.3): the work continues after the response, whose body carries the tracking representation. *Rationale:* A distinct acceptance code tells the client the request was valid but the outcome is still pending.

### 12.5 Use 302 Found when a logical endpoint has moved.

[REQUIRED] 302 is returned when a logical endpoint has moved and the platform knows the new location, carried in Location (§10.12). *Rationale:* A machine-readable redirect keeps clients working across endpoint moves.

### 12.6 Use 304 Not Modified on conditional reads of unchanged resources.

[REQUIRED] 304 is returned for a conditional GET where the representation is unchanged, with an empty body. *Rationale:* Validation without retransmission saves bandwidth on every cache hit.

### 12.7 Use 400 Bad Request for malformed or invalid requests.

[REQUIRED] 400 is returned when the request body cannot be parsed or input fails validation against its declared types and constraints (§13.4). *Rationale:* A clear syntax-and-validation signal tells the developer the fix is in the request itself.

### 12.8 Use 401 Unauthorized when credentials are absent or invalid.

[REQUIRED] 401 is returned when credentials are missing or insufficient, with WWW-Authenticate (§10.14). *Rationale:* A distinct authentication signal, with its challenge, tells the client how to get in — not merely that it can't.

### 12.9 Use 403 Forbidden for authorization and business-rule denials.

[REQUIRED] 403 is returned when a properly authenticated request is not permitted — an authorization failure (§13.3), or a violated business-logic constraint that no change of resource state would lift. Where the client can change state and resubmit the same request successfully, §12.12 applies instead. *Rationale:* Separating "who are you" from "you may not" lets clients react correctly to each; reserving 403 for denials the client cannot resolve keeps it from being read as "stop asking" where the answer is "settle the account and retry".

### 12.10 Use 404 Not Found when no resource exists at the location.

[REQUIRED] 404 is returned when no resource exists at the requested location. *Rationale:* A definitive absence signal lets clients distinguish a missing resource from a failing service.

### 12.11 Use 405 Method Not Allowed for unsupported verbs.

[REQUIRED] 405 is returned for any verb outside the approved set or unsupported by the resource, with Allow listing the supported methods (§9.6, §10.9). *Rationale:* Explicit rejection with Allow tells the client exactly what it may do instead.

### 12.12 Use 409 Conflict when the request is incompatible with resource state.

[REQUIRED] 409 is returned when the request cannot be applied to the current state of the resource — including state held on a resource the request depends on rather than on the target itself, such as an owning organization's standing or a parent's lifecycle state, where the identical request would succeed once that state changed. *Rationale:* A state-conflict signal tells the client to re-read and reconcile rather than blindly retry; the discriminator against 403 (§12.9) is whether a successful resubmission is possible with no change in the caller's authorization.

### 12.13 Use 412 Precondition Failed when a write's precondition is stale or missing.

[REQUIRED] 412 is returned for a conditional write whose If-Match precondition is stale or absent (§10.24, §17.7). *Rationale:* The precondition failure is what turns a lost-update race into a detectable, retryable failure instead of a silent overwrite.

### 12.14 Use 429 Too Many Requests when the rate limit is exceeded.

[REQUIRED] 429 is returned when the consumer exceeds its rate limit, with Retry-After set (§10.13). *Rationale:* A machine-readable back-off signal lets well-behaved clients recover without hammering the service.

### 12.15 Use 500 Internal Server Error for uncovered server-side failures.

[REQUIRED] 500 is returned for any server-side error not covered by another approved code. *Rationale:* A catch-all failure code separates "we failed" from every condition the client can act on.

### 12.16 Use 503 Service Unavailable for capacity shortfalls.

[REQUIRED] 503 is returned when a request within SLA cannot be served for capacity reasons, with Retry-After set (§10.13). *Rationale:* Separating "we are overloaded" from "we failed" lets clients retry the first and report the second.

### 12.17 Return the standard problem-details error body on every error.

[REQUIRED] Every implementation shall catch every exception and return the standard error body, based on RFC 9457 Problem Details — type, title, status, and detail as the RFC defines them — plus the supportId extension member (§12.19). type is a URI identifying the specific error condition, dereferencing to its documentation, and treated by clients as an opaque, permanent identifier. supportId is always equal to the Request-Id of the failing request (§10.19). Every error response shall declare Content-Type: application/problem+json (§10.6), while success responses remain application/json, so the media type alone distinguishes an error payload from a representation. This body is required of every error a consumer can receive from the API or from the API gateway answering on its behalf, including gateway-originated errors raised before the request reaches the implementation. *Rationale:* One RFC-based error shape lets every consumer parse failures with a single code path; status carries the standardized coarse classification, the type URI is at once the branchable identifier and the documentation address, and the distinct media type lets any client or intermediary recognize the standard error shape without prior knowledge of the API. Binding the gateway to the same shape matters most of all, since a gateway error is the one failure a service cannot fix and the consumer cannot influence.

| Field | Content |
|---|---|
| `type` | URI identifying the specific error condition, dereferencing to its documentation; opaque and permanent |
| `title` | Short, human-readable summary of the condition, stable across occurrences |
| `status` | The HTTP status code of this response, as a JSON number |
| `detail` | Human-readable explanation of this specific occurrence |
| `supportId` | Extension member: globally unique identifier of the occurrence — always equal to the request's Request-Id (§10.19) |

*Example:*

```json
{
  "type": "https://errors.example.com/order-already-shipped",
  "title": "Order already shipped",
  "status": 409,
  "detail": "Order 7c9e6679 has already shipped and cannot be cancelled.",
  "supportId": "550e8400-e29b-41d4-a716-446655440000"
}
```

### 12.18 Make 4xx messages instructive and minimize 5xx external detail.

[REQUIRED] Client-side (4xx) errors are resolvable by the developer, so messages shall be rich and instructive; server-side (5xx) errors are not developer-resolvable, so external detail is minimized while the body carries references to internal debugging information. *Rationale:* Detail helps where the developer can act; on 5xx errors it helps no one and discloses internal system details to the public — an information-disclosure risk (§13.4).

### 12.19 Include a unique support ID on every error.

[REQUIRED] Each error response shall carry a globally unique supportId identifying the occurrence; the supportId is always equal to the Request-Id of the failing request (§10.19). *Rationale:* A correlation handle turns a support conversation into a single-lookup investigation.

### 12.20 Reuse the standard domain-independent error types; declare API-specific types per API.

[REQUIRED] The error-type slugs below are standard and domain-independent; when an API returns one of these conditions it shall use the standard slug — resolved against the service's error type base URI — rather than minting its own. Error types specific to an API shall be declared per API in the service's API endpoint requirements, as a list of type slugs, before implementation. *Rationale:* Consumers branch on the type URI; a shared vocabulary for the universal conditions keeps that branching identical across every API, while the per-API list makes domain-specific conditions reviewable up front instead of invented mid-build.

| Type slug | Status | Condition |
|---|---|---|
| `validation-error` | 400 | Malformed request, or input failing the declared types/constraints (§12.7) |
| `protected-field` | 400 | Attempt to clear or change a field the API declares protected |
| `immutable-identifier` | 400 | Client supplied or changed a server-generated identifier |
| `invalid-reference` | 400 | Request references a resource that does not exist or cannot be used |
| `authentication-error` | 401 | Credentials absent or invalid (§12.8) |
| `permission-denied` | 403 | Authenticated but not authorized (§12.9) |
| `not-found` | 404 | No resource at the location (§12.10); APIs may declare resource-specific `<resource>-not-found` types instead |
| `method-not-allowed` | 405 | Verb not supported at the path (§12.11) |
| `not-acceptable` | 406 | Accept names no representation the resource offers (§12.21) |
| `precondition-failed` | 412 | Conditional-write precondition stale or missing (§12.13, §17.7) |
| `rate-limit-exceeded` | 429 | Rate limit exceeded (§12.14) |
| `internal-error` | 500 | Uncovered server-side failure (§12.15) |
| `service-unavailable` | 503 | Capacity shortfall (§12.16) |

### 12.21 Use 406 Not Acceptable when Accept names no representation the resource offers.

[REQUIRED] 406 is returned, with the `not-acceptable` problem type, when every representation an Accept header names is one the resource does not offer (§4.2, §10.3). *Rationale:* A plain refusal tells the client to ask for JSON or for a text form the resource lists, rather than receiving a representation it did not ask for.

## 13. Security

### 13.1 Expose API endpoints over HTTPS only.

[REQUIRED] API endpoints shall be exposed over HTTPS only. *Rationale:* Transport encryption is the baseline that every other control depends on.

### 13.2 Authenticate at the gateway, then re-verify locally in every API.

[REQUIRED] Requests shall present a centrally issued, short-lived, scope-bearing access token in the Authorization header. The gateway performs full authentication — signature, expiry, issuer, audience, revocation — and forwards the validated JWT; each API re-verifies the token locally and statelessly, then applies its own authorization (§13.3). Missing or invalid credentials yield 401 with WWW-Authenticate (§10.14). *Rationale:* Heavy checks run once at the gateway; cheap local re-verification keeps every API safe regardless of how a request arrived; authorization stays where the business rules live.

### 13.3 Authorize through the platform authorization engine.

[REQUIRED] APIs shall perform authorization through the core platform's authorization engine; a properly authenticated but unauthorized request yields 403. *Rationale:* One shared authorization engine gives every API the same policy model and audit trail, instead of per-API reinventions that drift.

### 13.4 Own the application-layer security checks in every implementation.

[REQUIRED] The web application firewall (WAF) filters known attack patterns; the implementation owns every check that requires knowledge of the contract, the domain, or the caller. These checks are required regardless of upstream controls:

- Validate every request against the published OpenAPI contract — types, bounds, required fields — and reject anything that does not conform (§12.7), including undeclared fields.
- Verify the bearer token locally (§13.2); never accept identity from plain headers.
- Enforce authorization per object (§13.3): the caller must be entitled to the specific resource and fields being read or written, with all queries scoped to the caller's tenancy.
- Access data stores only through parameterized queries; encode all output for its destination context.
- Fail closed before side effects, and return standard error bodies (§12.17) that never echo input or leak internals.

*Rationale:* Upstream controls can be bypassed, misconfigured, or removed; the checks owned by the implementation are the ones that hold no matter how a request arrived.

### 13.5 Protect and minimize sensitive data and PII.

[REQUIRED] Sensitive data and PII shall be minimized in payloads, never placed in URLs or log output, encrypted in transit and at rest, and handled per the applicable privacy and data-governance policies. *Rationale:* Data not collected or not exposed cannot be leaked; URLs in particular persist in logs and history.

### 13.6 Keep secrets out of URLs, logs, and source code.

[REQUIRED] Credentials, tokens, and keys shall never appear in URLs, log output, or source repositories. *Rationale:* Each of these is routinely retained and widely readable, making them the most common source of credential leaks.


### 13.7 Assign tenancy and ownership from the authenticated identity, never from the client.

[REQUIRED] For a request made by a user, or by a machine account acting as its own organization, a resource's owning organization (its tenancy) and its creator shall be assigned by the server from the authenticated caller's identity at creation, and shall be immutable thereafter. The identity of the most recent writer is likewise taken from the authenticated caller and never from client input, but is rewritten on every change rather than being immutable (§7.9). The API shall never read tenancy, ownership or either identity from client input: a create or update payload carrying any of them is rejected, or the fields are ignored — never honored. Reads may expose them only as read-only provenance metadata (§7.9). A platform service acting for a user follows §13.9, which assigns all three from the delegation it acts under; a platform service operating in an organization, or calling a provider with its caller's user, follows §13.10, which assigns them from the token it exchanged. *Rationale:* Deriving tenancy from the token and never the payload is what prevents a caller from creating or moving a resource into another organization's scope (a tenancy-escape / IDOR class of flaw); making ownership server-assigned and immutable keeps a resource with its owning organization independently of who created it or who later edits it — the organization owns the resource through the member who created it, but that ownership does not follow the user out of the organization.


### 13.8 Publish one read and one write scope per service, and decide everything finer in the authorization engine.

[REQUIRED] Each service shall publish exactly two OAuth scopes, `<short code>:read` and `<short code>:write`, named for its short code (§2.11) and covering every resource it serves: an operation using GET or HEAD requires the read scope, and so does a Function API (§4.14), which is pure whether it uses GET or POST; every other operation — an Entity API write, a Task API, an Orchestration API — requires the write scope. A service shall not publish a scope per resource, per endpoint or per operation; which records a caller may reach and what it may do to them is decided per request by the authorization engine (§13.3). Backend-for-Frontend endpoints (§8.11) are the one exception: they are granted by a pair of their own, `bff:read` and `bff:write`, held by the product's browser application and no other client. A missing scope yields 403, never 401. *Rationale:* A scope is a coarse grant to a client, carried in every token the client holds; one pair per resource grows the token with every resource built and duplicates, at a coarser grain, decisions the authorization engine already makes per record. Two per service keeps the token small, lets a new resource or endpoint ship without a new grant, and leaves one place where access is decided. *Example:* the Business Architecture Service (`eabus`) publishes `eabus:read` and `eabus:write`, which govern its capabilities, capability maps and capability map projections alike

### 13.9 Act for a user only under a delegation the user granted.

[REQUIRED] A platform service — a service the platform runs for every organization, calling as its own machine account — creates, reads, changes or deletes a resource for a user who is not present only under a delegation, and the provider serves such a request as follows:

1. A delegation has two parts, both held in the authorization engine. The **consent** is the user's standing permission: it names the user, the user's organization and the platform service it is granted to, and it is written only on the authority of a request the user made themselves. A **session** is one bounded use of the consent by that service: it is opened by the service, at most one at a time, and ends when the service closes it or when it expires. Both end when the consent is revoked or the user leaves the organization.
2. What a platform service may do in any session is the set of permissions its subscription to the provider requested for delegation and the provider approved. A subscription grants no delegation unless it requests one, and the set is the same for every user who consents. The set is fixed for a major version of the service: a different set is a new major version, which runs under its own machine account and holds no consent given to the previous one.
3. Access management issues, when the session opens and whenever the service renews it, a session token: a short-lived token it signs, naming the session, the consent's user, organization and service, and the approved set, and expiring a few minutes after issue and never after the session. It issues one only while the consent is in force and the user is a member of the organization, so revoking a consent takes effect when the last token issued under it expires. The service sends the token in the Delegation-Session-Token header (§10.26) on every request it makes in the session.
4. The provider verifies the token's signature against the keys access management publishes and its expiry, and serves the request only when the token's service is the caller and its approved set covers the resource type and the permission the endpoint checks; otherwise it answers 403 `permission-denied`.
5. The provider assigns a created resource's owning organization from the token's organization, and its creator and most recent writer from the token's user (§7.9); §13.7 then holds them fixed as for any other resource. Tenancy and ownership still never come from the payload.
6. The provider authorizes the request as the token's user (§13.3) and then against the token, so a delegated request does only what the user may do and the approved set covers.
7. The provider logs the calling service and the session with every delegated request.

*Rationale:* A platform service that works for many organizations, for one user at a time and on a schedule when that user is absent, belongs to none of them, so its own token cannot say whose resource it is creating. A consent the user granted, held where every provider can check it, carries that answer without a credential per organization, without a stored user token, and without letting the service name an organization or a user itself. Taking the service's permissions from a subscription the provider approved keeps them to the least the work needs and out of the service's own hands; bounding each session by time, and each token by minutes, ends the service's power when its work or the user's authority ends, while letting every provider verify a request without a lookup. *Example:* a user activates an ingestion order with their own request, writing a consent to the Content Ingestion Service; each ingestion job opens a session of it, expiring at the job's maximum duration, in which the service holds what its subscription to the Media Service requested for delegation and the Media Service approved — `can_create_resource`, `can_view`, `can_edit` and `can_delete` on `media-file`; the Media Service, given the session's token in `Dragonfly-Delegation-Session-Token`, creates each media file in that organization, owned by that user.

### 13.10 Operate in an organization, or call a provider with the caller's user, only with a token the identity provider exchanged for it.

[REQUIRED] A platform service doing its own work in an organization, with no user to act for, does so as follows, and a provider serves such a request as follows:

1. The service's subscription to the provider names an **operating set**: the permissions it exercises in every organization. Approving the subscription approves the set. Only a service consumer of the platform organization may name one; the subscription service refuses any other request naming one.
2. For each organization and provider, the service exchanges its own access token at the platform's identity provider (OAuth 2.0 token exchange, RFC 8693) for an **operating token**: `org_id` is the organization, `act` names the service (its subject, client and the platform organization), the audience is the one provider, and it expires five minutes after issue. The identity provider issues one only to a machine account of the platform organization that holds an operating grant, for an organization that exists, and refuses otherwise; the organization's standing never refuses it, since a standing restricts the organization's own users and not the platform acting in it.
3. The provider verifies the token as any other and refuses with 403 `permission-denied` a token whose `act` does not name a machine account of the platform organization.
4. The provider authorizes the request against the permission the endpoint checks; an operated permission is held in every organization by the services whose approved operating set names it.
5. The provider assigns a created resource's owning organization from the token's `org_id`, and its creator and most recent writer from the token's `sub` (§7.9): the user whose act the record comes from, such as a user signing up, or otherwise the service's own account.
6. The provider logs the operating service with every such request.

*Rationale:* A platform service runs the product inside every organization, and its own token names only the platform organization. A token the identity provider signs for one organization, naming the service as the actor, carries the organization tamper-evidently through every gateway and provider; an operating set approved with the subscription keeps each service to the permissions its work needs, in one mechanism rather than a platform relation per case. *Example:* the Notification Service exchanges its token for one for Northwind Trading with the audience `idorg-v1`, and reads a recipient's correspondence details there under the operating set its identity subscription names.

[REQUIRED] A platform service that serves a caller who is present, and calls another provider to do so, calls that provider with the caller's user as the subject, and a provider serves such a request as follows:

1. The caller's token is addressed to the service, and the service's audience also names the service's machine account. The service never passes the caller's token on.
2. For each provider it calls, the service exchanges the caller's token at the platform's identity provider (OAuth 2.0 token exchange, RFC 8693) for a token addressed to that provider: `sub` is the caller's user, `azp` is the service's machine account, the scopes are those of the provider that the service's own subscription holds, and it expires no later than the caller's token. The identity provider issues one only to a client the caller's token names in `aud`.
3. The provider verifies the token as any other and authorizes the request as the token's user (§13.3), so the request does only what the user may do and what the service's subscription covers.
4. The provider assigns a created resource's owning organization from the token's `org_id`, and its creator and most recent writer from its `sub` (§7.9).
5. The provider logs the service the token's `azp` names as the party acting, with every such request.

*Rationale:* The caller's token is addressed to the service it called; passed on, it would let that service call any other API as the user. A token the identity provider exchanges is addressed to one provider, so each provider authorizes the caller's user as it does any caller and learns from a signed claim which service acted, and only the service the caller addressed can obtain one. *Example:* Orders Build Client, a service consumer of Northwind Trading, calls the MCP server, which the AI Model Service serves, with a token addressed to `mcp-v1`. To find the standards that apply to a piece of work, the AI Model Service exchanges that token for one addressed to the EA Guidance Service, `eagov-v1`, whose `sub` is Orders Build Client's user and whose `azp` is the AI Model Service's machine account. The EA Guidance Service lists the standards Orders Build Client's user may read and logs the AI Model Service as the party acting.

## 14. Asynchronous Operations

### 14.1 Keep the API runtime free of blocking work.

[REQUIRED] An API runtime requirement, invisible to the API contract: request handling shall never be stalled by blocking work. Slow or processor-heavy operations run outside the request-handling path using the framework's mechanisms for that purpose; background work is always supervised; and every outbound call carries a timeout (§5.3) and explicit limits on connections and concurrent calls. *Rationale:* One blocking operation in the request-handling path stalls every request that worker is serving.

### 14.2 The asynchronous operation pattern: apply it to any work exceeding the synchronous threshold.

[REQUIRED] An asynchronous operation is one whose result is not returned in the initiating response; any operation that cannot reliably complete within the synchronous response threshold — 10 seconds at the 99th percentile — shall be designed as one. What runs before the response depends on which kind the operation is:

- **Synchronous:** all validation and authorization run before the response; a request that fails any of them is refused.
- **Asynchronous:** the initiating request runs authentication, the scope check (§13.8) and validation of the request against its schema, and accepts every request that passes them. Checks that depend on other records, other services or state that may change before the work runs — whether a referenced record exists, a fact-based authorization decision, a provider's verdict — run as part of the work, and a failure is recorded on the tracking resource (§14.3) with its reason.

*Rationale:* A fixed threshold, set safely below every gateway and client timeout, keeps the sync-versus-async choice deliberate and reviewable. An asynchronous operation exists because its work cannot be bounded in the request; checks that reach other services share that cost and would bring back the latency, and the dependency on those services' availability, that the pattern removes. Confining the initiating request to the caller's identity, scope and the request's shape keeps acceptance fast and predictable, and the tracking resource already tells the consumer why accepted work did not complete. *Example:* `POST /v1/email-messages` answers 202 for a well-formed message to any `userId`; a user who does not exist is recorded on the message as recipient `FAILED` `USER_NOT_FOUND`.

### 14.3 Asynchronous operations — initiation: return 202 Accepted and track progress on the resource itself.

[REQUIRED] Initiation returns 202 Accepted (§12.4) with the resource representation carrying its status; the resource being operated on is the tracking object. An explicit operation job resource is defined only when the operation has no natural resource (e.g. bulk import, recomputation), and then follows all normal resource conventions. *Rationale:* Tracking on the natural resource avoids a parallel operation job catalog for every operation.

### 14.4 Asynchronous operations — status: use the standard vocabulary on operation job resources.

[REQUIRED] Where an explicit operation job resource tracks the operation (§14.3), its `state` (§7.11) is a closed vocabulary — PENDING, RUNNING, SUCCEEDED, FAILED, CANCELED (§16.4) — with created, started, and finished timestamps (§16.3). A FAILED operation job carries `failureReason`, one of the Backend Job Design Standard's failure categories (its §4.5: INVALID_INPUT, NOT_AUTHORIZED, DEPENDENCY_FAILURE, TIMEOUT, RETRY_EXHAUSTED, RESOURCE_EXHAUSTED, DEFECT), and a CANCELED one carries `cancelReason`, its resource's own vocabulary; the diagnostic is in the service's logs, and the GET reading the resource returns 200. The standard error body (§12.17) is the response to a request that fails. Processing progress shall never be encoded in a resource's business state machine (§7.10): where the resource itself is the tracking object, in-flight processing is signaled by Retry-After on its GET responses (§14.5). *Rationale:* A resource's state is a business construct; processing is not, so it travels as metadata rather than distorting the domain model. A typed reason can be queried and acted on across services, where an error body embedded in a record is free text describing a request that never happened.

### 14.5 Asynchronous operations — polling: make all produced state retrievable by GET at any time.

[REQUIRED] All asynchronously produced state shall be retrievable via standard GET at any time; queryable state is the source of truth and the universal floor — every consumer, first-party or external, can always poll. While an operation is in flight, the GET returns the full current representation with Retry-After (§10.13): the header's presence signals the representation is current but non-final, its value is the polling hint, and such responses cap their cache lifetime accordingly — Cache-Control: no-store or a max-age no longer than the hint (§17.2). The contract declares how long completed operation state remains retrievable and what is returned after expiry. *Rationale:* A queryable floor stays correct for every consumer regardless of how notifications behave, and the pending signal rides a header so processing never leaks into the business representation.

### 14.6 Asynchronous operations — completion: publish a thin event for every terminal transition.

[REQUIRED] Every terminal status transition shall publish a completion event to the platform notification service (§20), carrying only the resource identifier and new status; consumers fetch the representation. Notification is an accelerator over the queryable floor (§14.5), never a substitute: consumers reconcile by query on connect, reconnect, or delivery gap. *Rationale:* Thin events avoid duplicating representations in flight, and the queryable floor keeps correctness independent of delivery.

## 15. Collections

### 15.1 Return a JSON object, never a bare array, from a collection GET.

[REQUIRED] A GET on a collection resource shall return a JSON object — never a top-level array — whose items attribute carries the array of embedded resource representations, alongside the collection's _links (§19.4). *Rationale:* The envelope gives navigation links, and any future collection-level attribute, a home that a bare array can never gain without a breaking change. *Example:*

```json
{
  "_links": {
    "self": { "href": "https://api.example.com/v1/orders?page=2&pageSize=25" },
    "next": { "href": "https://api.example.com/v1/orders?page=3&pageSize=25" }
  },
  "items": [
    {
      "orderId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "state": "OPEN",
      "_links": { "self": { "href": "https://api.example.com/v1/orders/7c9e6679-7425-40de-944b-e07fc1f90ae7" } }
    }
  ]
}
```

### 15.2 Paginate collections with page and pageSize.

[REQUIRED] All APIs shall support pagination via page and pageSize, where page 1 is the first page. *Rationale:* One pagination idiom across the catalog means clients write paging logic once. *Example:* `page=1&pageSize=25` returns the first 25 elements.

### 15.3 Specify the maximum page size in the API contract.

[REQUIRED] Every API contract shall specify its maximum page size; requests above the maximum are capped at it, and requests exceeding the available elements return all remaining elements. *Rationale:* A declared, enforced maximum protects the service from unbounded result sets while giving each resource sensible tuning.

### 15.4 Return the element count on every collection response.

[REQUIRED] Whenever a collection is returned, the Example-Result-Set-Count header shall be set to the element count. *Rationale:* Clients can render totals and plan paging without a separate count call.

### 15.5 Accept complex queries through the q OData parameter.

[RECOMMENDED] Complex queries are expressed via q using OData $filter syntax, restricted to the inexpensive subset defined by the grammar below and applied only to the query parameters the API already exposes for individual pass-in. q shall not be combined with domain query parameters (those qualifying the resource, e.g. name), though system parameters like page/pageSize and sort may accompany it, as may groupBy, sum and percentile (§15.9). *Rationale:* The subset keeps every predicate index-friendly and cheap to evaluate while retaining the grouping and cross-field OR that individual parameters cannot express.

Expressions are bounded in three ways. Nesting shall not exceed 3 levels of parenthesized grouping, keeping expressions readable and evaluation predictable. An expression shall contain at most 10 predicates, capping the total work a single query can demand. An in-list shall contain at most 20 values, keeping membership tests cheap. An expression exceeding any of these bounds, or referencing any other field, is rejected with 400.

```
<query>      := <predicate> { ("and" | "or") <predicate> }
<predicate>  := <comparison> | "not" <predicate> | "(" <query> ")"
<comparison> := <field> <operator> <value>
              | <field> ("eq" | "ne") null
              | <field> "in" "(" <value> { "," <value> } ")"
              | "startswith" "(" <field> "," <string> ")"
<operator>   := "eq" | "ne" | "gt" | "ge" | "lt" | "le"
<field>      := a query parameter the API exposes for individual pass-in
<value>      := <string> | <number> | <boolean> | <date-time>   (dates per ISO 8601, §16.3)
<boolean>    := "true" | "false"   (bare, never quoted — a boolean field refuses 'true')
```

*Examples:*

| Query | Meaning |
|---|---|
| `?q=status eq 'OPEN'` | Equality on one field |
| `?q=age ge 21 and age lt 65` | Range via comparisons |
| `?q=status in ('OPEN','PENDING')` | Membership in a bounded list |
| `?q=location eq 'Petaluma' and (age lt 30 or status eq 'OPEN')` | Cross-field OR with grouping |
| `?q=startswith(lastName, 'Fon') and closedDate eq null` | Prefix match and null check |
| `?q=enabled eq true and locked ne false` | Boolean fields, bare literals |

### 15.6 Order results through the sort parameter.

[RECOMMENDED] Ordering is expressed via sort with syntax `[-]FieldName{"|"[-]FieldName}`, where each field shall be a query parameter the API exposes for individual pass-in (the same field set available to q, §15.5), a leading `-` means descending, and left-to-right order sets precedence. *Rationale:* A compact, uniform sort grammar covers multi-key ordering without bespoke parameters. *Example:* `?sort=-age|lastName` orders by age descending, then last name ascending.

### 15.7 A replace of a whole set shall carry across the server-owned fields of unchanged members.

[REQUIRED] Where a PUT replaces a nested set whole, each member that is unchanged shall keep its
server-owned values; only a member whose client-owned fields change shall have them recomputed.
*Rationale:* a replace rebuilds every member, so a field such as "when this was last decided" is
otherwise stamped afresh on every save, and the one question it exists to answer is lost the first
time anything else in the set changes. Observed 2026-10-05 in the AI service, where an
organization's stance on a model carries when it was taken.

### 15.8 Server-owned members of a representation shall be refused on write, not ignored.

[REQUIRED] A write that supplies a server-owned member shall be refused with a validation error
naming it. *Rationale:* silently discarding it leaves a caller believing they set something they did
not. The cost is that a read-modify-write must strip what it just read, which is the correct trade:
a caller that cannot see which fields are theirs will get it wrong in both directions.

### 15.9 Answer grouped counts through the groupBy parameter.

[REQUIRED] Every collection that has a groupable field shall answer with counts per group instead of its elements when requested via groupBy with syntax `<field>[":"<period>]{"|"<field>[":"<period>]}`. Each field shall be one the API exposes to q (§15.5), and shall be an enumeration (§16.4), an identifier (§16.7), a country code (§16.8), or a date; a date field shall name the period it is grouped by, and no other field shall name one. At most two fields may be named, and a date field may be named twice with two different periods. The grouping applies to exactly the elements the request would otherwise return — after q, and only those the caller is authorized to read (§13.3) — so a count can never disclose an element its caller could not open. Such a collection shall therefore also support q (§15.5). A collection with no groupable field — one with no individual filters, or none of those kinds — is exempt. A request naming more than two fields, a field not exposed to q, a period on a non-date field, a date field without one, or one field twice with the same period is rejected with 400. *Rationale:* A chart over a collection needs counts per state, per owner or per month, and counting in the client is correct over one page and quietly wrong over the rest; a parameter on the collection reuses its filter and its authorization rather than duplicating both in a separate reporting endpoint, and binding the grouped fields to those already exposed to q keeps every grouping as cheap as the filter it follows. A collection with nothing to group by — a user's sessions, an organization's email domains — has no chart to serve, so requiring it to invent filters would add surface for no reader.

A period is one of `day`, `week`, `month`, `quarter`, `year`, `weekday` or `hour`. The periods `day` to `year` place an element in the calendar period that contains it, and a week begins on Monday. The period `weekday` places an element in its day of the week, and `hour` places it in its hour of the day, across every week the request selects. Every period is evaluated at the UTC offset the API contract documents for the date field, and at UTC where the contract documents none. An API documents an offset for a date field where each element records the offset beside the date: a commit records its author's offset, so `committedAt:hour` places a commit with `committedAt` `2026-11-22T02:30:00Z` and offset `-05:00` in hour 21, the hour its author wrote it. *Rationale:* A question about when work happens is a question about its author's day, and that day is visible only at the offset the author was at.

Each group carries one aggregate. With no aggregate parameter, each group carries `count`, the number of its elements. The parameter sum, with syntax `<field>`, names a numeric field the API exposes to q, and each group carries `sum`, the field's total over the group's elements. The parameter percentile, with syntax `<field>":"<p>`, names a numeric field the API exposes to q and a whole number p from 1 to 99, and each group carries `percentile`, the smallest value of the field that at least p percent of the group's elements are at or below; `percentile=timeToMerge:50` gives each group's median time to merge. A sum and a percentile are each written in the field's own representation (§16.4), and a percentile is always a value one of the group's elements holds. An element with no value for the field is left out of the sum or percentile, and a group in which no element has a value carries no sum or percentile (§16.6). A request naming both sum and percentile, a field that is not numeric or not exposed to q, a p outside 1 to 99, or either parameter without groupBy is rejected with 400. *Rationale:* A total and a typical value answer the two questions a chart asks of a measure, and choosing the percentile from the elements keeps an integer field an integer.

The response is the collection envelope (§15.1) with a groups attribute in place of items. Each group carries a key and its `count`, `sum` or `percentile`. The key holds the value of each grouped field under the field's name, omitted where the elements have none (§16.6). Where a date field is named twice, the key holds each of its values under `<field>:<period>`, as in `"committedAt:weekday"`. A date field's value takes its period's form: `day` to `year` give the date the period begins (§16.3), as in `2026-11-01` for November 2026; `weekday` gives the enumeration `MONDAY`, `TUESDAY`, `WEDNESDAY`, `THURSDAY`, `FRIDAY`, `SATURDAY` or `SUNDAY` (§16.4); and `hour` gives an integer from 0 to 23 (§16.4). Groups are ordered by key, with weekdays in order from `MONDAY` to `SUNDAY`, unless sort names `count`, `sum` or `percentile`; page and pageSize page the groups, and Example-Result-Set-Count (§15.4) carries the number of groups. *Examples:*

| Query | Meaning |
|---|---|
| `?groupBy=state` | Elements per lifecycle state |
| `?groupBy=likelihood\|impact&q=registerId eq '7c9e6679-7425-40de-944b-e07fc1f90ae7'` | One register's risks on a likelihood × impact grid |
| `?groupBy=createdAt:month&q=createdAt ge '2025-11-01T00:00:00Z'` | Elements created per month over the last year |
| `?groupBy=ownerId&sort=-count&pageSize=10` | The ten owners with the most elements |
| `?groupBy=country&sum=headcount` | Total headcount per country |
| `?groupBy=committedAt:weekday\|committedAt:hour` | Commits per hour of each day of the week, in each author's own day |
| `?groupBy=mergedAt:week&percentile=timeToMerge:50` | Median time to merge of the pull requests merged each week |

```json
{
  "_links": { "self": { "href": "https://api.example.com/v1/risks?groupBy=likelihood|impact" } },
  "groups": [
    { "key": { "likelihood": "RARE", "impact": "MINOR" }, "count": 3 },
    { "key": { "likelihood": "RARE", "impact": "MAJOR" }, "count": 1 },
    { "key": { "impact": "MINOR" }, "count": 2 }
  ]
}
```

```json
{
  "_links": { "self": { "href": "https://api.example.com/v1/commits?groupBy=committedAt:weekday|committedAt:hour" } },
  "groups": [
    { "key": { "committedAt:weekday": "MONDAY", "committedAt:hour": 9 }, "count": 31 },
    { "key": { "committedAt:weekday": "MONDAY", "committedAt:hour": 10 }, "count": 44 }
  ]
}
```

```json
{
  "_links": { "self": { "href": "https://api.example.com/v1/pull-requests?groupBy=mergedAt:week&percentile=timeToMerge:50" } },
  "groups": [
    { "key": { "mergedAt": "2026-11-09" }, "percentile": 15840 },
    { "key": { "mergedAt": "2026-11-16" }, "percentile": 9120 }
  ]
}
```


## 16. Data Formats & Types

### 16.1 Represent all textual payloads as JSON.

[REQUIRED] All textual request and response representations shall use application/json (§4.2); binary content is outside this rule. *Rationale:* One representation format keeps client and server serialization simple and universally supported.

### 16.2 Encode all text as UTF-8.

[REQUIRED] All textual representations use UTF-8 encoding; binary content is outside this rule. *Rationale:* A single encoding eliminates mojibake and charset-negotiation failures.

### 16.3 Format dates and times as ISO 8601.

[REQUIRED] Dates and timestamps shall be ISO 8601 / RFC 3339 strings, and timestamps shall carry an explicit UTC offset (Z for UTC). *Rationale:* An unambiguous, sortable, timezone-explicit format prevents the most common data-interchange defects. *Example:* `2026-07-15T09:30:00Z`

### 16.4 Represent numbers, booleans, and enumerations consistently.

[REQUIRED] 32-bit integers and floating-point values shall be JSON numbers. 64-bit integers shall be strings, regardless of magnitude. Exact decimal values shall be strings. Booleans shall be JSON true/false (never "true"/0/1). Enumerations shall be documented UPPER_SNAKE_CASE string tokens, and shall never include a catch-all value such as OTHER — absence means undeclared (§16.6), and a genuinely new case gets a new documented token, which is a compatible change (§6.3). *Rationale:* Consistent scalar conventions prevent precision loss and brittle truthiness checks. *Example:* `"count": 42, "enabled": true, "status": "IN_PROGRESS"`

### 16.5 Represent money as a structured value, never a bare number.

[REQUIRED] Monetary amounts shall be represented as an object with currencyCode (ISO 4217, §16.8), units (whole currency units, a 64-bit integer carried as a string per §16.4), and nanos (nano-units as a 32-bit integer number, between -999,999,999 and +999,999,999, carrying the same sign as units). *Rationale:* A structured amount makes the currency explicit and keeps arithmetic exact, eliminating both float rounding and ambiguous unit conventions. *Example:* `"price": { "currencyCode": "USD", "units": "7", "nanos": 650000000 }` represents US$7.65

### 16.6 Give absent and null identical semantics.

[REQUIRED] An absent field and a null field carry the same meaning: the field has no value. A field with no value shall be omitted rather than sent as null, and a received null shall be interpreted as the field having no value. The one exception is a PATCH request body (§9.2), where an absent field means "leave unchanged" and a null field explicitly clears the value. *Rationale:* One universal equivalence removes the per-field, case-by-case interpretation that distinct absent and null semantics force on every consumer, while the PATCH exception preserves partial updates.

### 16.7 Format identifiers as UUIDs.

[REQUIRED] Resource instance identifiers shall be UUIDs (RFC 4122), represented as canonical lowercase strings. *Rationale:* Opaque UUIDs decouple identity from any internal sequence or storage scheme. *Example:* `"customerId": "7c9e6679-7425-40de-944b-e07fc1f90ae7"`

### 16.8 Use the designated standard codes for currency, country, and language.

[REQUIRED] Use ISO 4217 for currency, ISO 3166-1 alpha-2 for country, and BCP 47 for language tags. *Rationale:* Standard code sets make cross-API and cross-system data directly comparable. *Example:* `"currency": "USD", "country": "US", "language": "en-US"`

### 16.9 Prefix an identifier assigned by an external system with external.

[REQUIRED] An attribute holding an identifier that a system outside the platform assigned shall be named `external<Role>Id`, where the role says what the identifier is to the resource and never names the external system, and shall be a string in the external system's own format, exempt from §16.7. *Rationale:* The prefix tells a reader the value is not a platform identifier and cannot be resolved by any platform API, and naming the role rather than the vendor keeps the attribute's name when the provider changes. *Example:* `"externalProviderMessageId": "b7bc2f4a-e38e-4336-af7d-e6c392c2f817"`, the email provider's id for a message, rather than `providerMessageId` or `postmarkMessageId`

---

## 17. Caching & Optimistic Concurrency

### 17.1 Declare cacheability explicitly on every response.

[REQUIRED] Every response shall carry a Cache-Control header; no response may be silent on cacheability. *Rationale:* In the absence of explicit directives, intermediaries apply heuristic caching — silence does not mean "not cached," it means "cached unpredictably."

### 17.2 Set freshness directives where caching is acceptable.

[REQUIRED] Cacheable responses shall set Cache-Control with an explicit max-age and a public or private scope directive; private shall be used for any representation that varies by consumer. Expires and Last-Modified may be included for legacy compatibility but shall not substitute for Cache-Control. Origin services shall not set Age (it is an intermediary-cache header). *Rationale:* Explicit freshness and scope metadata let clients and shared caches (gateways, CDNs) cache safely; Cache-Control is the authoritative HTTP/1.1+ mechanism and overrides Expires.

### 17.3 Prohibit caching of sensitive representations.

[REQUIRED] Responses containing PII, credentials, tokens, or other data classified as sensitive under §13 shall set Cache-Control: no-store, and error responses shall set Cache-Control: no-store. *Rationale:* Explicit suppression is the only reliable protection against sensitive data persisting in shared or client caches.

### 17.4 Declare representation variance with Vary.

[REQUIRED] When any request header influences the representation returned for a URL — including Accept or Accept-Encoding — the response shall declare that header in Vary. *Rationale:* Without accurate Vary, caches serve one consumer's representation to another, producing wrong-language, wrong-format, or wrong-version responses.

### 17.5 Provide ETags on cacheable and concurrency-sensitive resources.

[REQUIRED] Cacheable resource representations, and any resource supporting conditional writes (§17.7), shall carry an ETag; ETags used for concurrency shall be strong validators. *Rationale:* The ETag is the validator underpinning both conditional retrieval (§17.6) and optimistic concurrency (§17.7); weak validators are not valid for If-Match preconditions.

[REQUIRED] An ETag shall identify one resource instance as well as one state of it: two distinct instances shall never carry the same ETag, whatever URL they are served from. A validator derived from a version counter shall therefore incorporate the instance's identifier (for example `"<id>:<version>"`), and a validator derived from a hash of the representation shall include the instance's identifier in the hashed input. This applies with particular force to any URL whose representation depends on the caller — an alias such as `/me` — because a cache keyed by URL will present one caller's validator on behalf of the next, and an API that recognises it will answer 304 for a representation the client never held. *Rationale:* A validator that is unique only within one instance is unique only while a URL names one instance; an alias names a different one per caller, and a bare counter that happens to coincide across two of them turns conditional retrieval into disclosure of one caller's data to another. The identifier costs nothing to include and makes the validator unique in every path a cache can take.

### 17.6 Support conditional retrieval with 304.

[REQUIRED] APIs shall honor If-None-Match on GET and HEAD, returning 304 Not Modified when the representation is unchanged; a 304 response shall carry the same ETag, Cache-Control, and Vary values as the equivalent 200 response, and no body. Where Last-Modified is provided, If-Modified-Since should likewise be honored. *Rationale:* Validation avoids retransmitting unchanged representations, saving bandwidth and latency; incomplete 304 headers corrupt downstream cache state.

### 17.7 Enforce optimistic concurrency with If-Match.

[REQUIRED] Writes that must not clobber concurrent updates shall require an If-Match precondition carrying the resource's current ETag. A stale or missing precondition yields 412 Precondition Failed with the standard error body (§12); the client remedy is to re-GET the resource and retry with the fresh ETag. 412 is distinct from 409 Conflict, which is reserved for business-state conflicts (e.g. an invalid state transition). *Rationale:* Optimistic concurrency prevents lost updates without server-side locking; preserving the 412/409 distinction lets clients automate the refetch-and-retry loop. **⚠ Open decision:** 412 must be admitted to the approved status set in §12 (304 is already approved, §12.6).

### 17.8 Invalidate platform-controlled caches on write.

[RECOMMENDED] A successful PATCH, POST, or DELETE affecting a resource should invalidate that resource's cached representations in gateway and CDN caches under platform control. *Rationale:* Client caches cannot be invalidated remotely — max-age values shall therefore reflect genuine staleness tolerance — but platform-controlled caches can and should serve fresh state after writes.

### 17.9 Confine cacheability to GET and HEAD.

[REQUIRED] Only responses to GET and HEAD are cacheable. A Function API (§4.14) that takes no input is served via GET and is cacheable; one that takes input is served via POST and is therefore not cacheable, notwithstanding its side-effect-free semantics. *Rationale:* Confining caching to safe methods keeps cache correctness independent of application semantics.

### 17.10 Define the outcome of a write that loses a concurrent race.

[REQUIRED] A write whose precondition was checked and then overtaken shall answer deterministically, never with a 5xx: if the resource was changed by another write after this request read it, 412 (§12.13); if the resource was deleted after this request read it, 404 (§12.10); a DELETE that finds the resource already gone answers 404 (§9.4). The version check and the write shall be atomic — one statement or one transaction — so no interleaving produces a lost update or a half-applied change. *Rationale:* Concurrent edits are normal in a multi-user system; a stable, documented outcome lets a client recover (reload and retry, or return to the list) where an internal error leaves it guessing.

### 17.11 Answer every successful write with the new ETag of what it changed.

[REQUIRED] A successful write to a resource that supports conditional writes (§17.7) shall answer with the new ETag of the resource it changed. A write to a sub-resource — its PUT, PATCH, POST or DELETE — changes its parent, and shall answer with the parent's new ETag; a DELETE, which answers 200, carries it too. *Rationale:* A client that writes again with If-Match needs the current ETag; a write that answers none sends the client back to read the resource only to learn it, which doubles the requests of every multi-step save. *Example:* `DELETE /v1/standards/{standardId}/requirements/{requirementId}` answers `200` with `ETag: "a91f…"`, the standard's new ETag, and the client's next `PATCH /v1/standards/{standardId}` carries `If-Match: "a91f…"` without reading the standard first.

### 17.12 Carry each resource's own ETag in its representation.

[REQUIRED] Every representation of a resource that supports conditional writes (§17.7) shall carry `metadata.etag` (§7.9): the same strong value the resource's own GET answers in the ETag header. It is carried in every response that contains the resource — a single read, each item of a collection, an expanded reference (§18.1), a write's answer — and a write's If-Match accepts it. The ETag header keeps describing the whole response it is on: a collection's header validates the page, and each item's `metadata.etag` validates that item. *Rationale:* A client that drew a record from a collection already holds the record; without its version in the body, every write that follows a list has to read the record again only to learn its ETag, which doubles the requests of an ordinary edit. *Example:* `GET /v1/event-topics` answers items each carrying `"metadata": {"etag": "\"5b1c…:4\"", …}`, and the client's `PATCH /v1/event-topics/{eventTopicId}` carries `If-Match: "5b1c…:4"` taken from the item, with no read in between.

## 18. Resource Expansion and Omission

### 18.1 Optionally expand referenced top-level resources, one level deep, on GET only.

[OPTIONAL] An API may support resource expansion, on GET operations only, for the top-level resource IDs carried within a resource — and that single level is the only expansion supported. The resource IDs to expand are those named in the expand query parameter (§11.2); all expansions are returned in an extra attribute added to the response — a top-level _resourceExpansions JSON object, where each attribute name is the resource ID name and its value is the expanded resource; the resource representation itself is unchanged. Requests naming an unsupported expansion are rejected with 400. *Rationale:* One-level expansion collapses N+1 request patterns into a single call while keeping payload size and evaluation cost strictly bounded. *Example:* `?expand=customerId` returns `"_resourceExpansions": { "customerId": { ...the customer resource... } }`

### 18.2 Keep expanded representations identical to their canonical form.

[REQUIRED] (where expansion is offered) An expanded resource shall be represented exactly as a direct GET of that resource's own URL (§8.6) would return it, at the same version. *Rationale:* One schema per resource, however it arrives, keeps client parsing single-pathed.

### 18.3 Optionally omit attributes named by the omit parameter.

[OPTIONAL] An API may support attribute omission on GET operations, for instance and collection responses alike, through the omit query parameter (§11.2). Each value names one attribute to leave out, in dot notation relative to a single resource representation, repeated once per value (§11.5); within a collection the path is applied to every element, not to the collection envelope. Omitting nothing returns the whole representation — an API shall not withhold an attribute the consumer did not ask it to, except one the consumer is not authorized to read. Authorization is the one other reason an attribute is absent: an attribute the caller may not read is left out of the representation, as if it had no value (§16.6), and its absence is never reported as an omission. An attribute the operation's response schema declares required shall not be omittable, and a request naming an unknown or non-omittable attribute shall be rejected with 400. *Rationale:* Some attributes are large enough to dominate a response — a stored contract, an embedded document — and a consumer that wants the rest of the resource has no other way to decline them; making omission explicit rather than the default keeps a consumer that has never heard of the parameter from silently receiving a partial resource it cannot distinguish from an incomplete one. *Example:* `?omit=versions.specification&omit=apis.specification`; an agent's `receivedNotifications`, which only its owner and AI Agent Manager may read, is absent from the agent read by a user who may view the agent and nothing more, with or without `omit`

### 18.4 Leave the entity tag unchanged by omission.

[REQUIRED] (where omission is offered) The entity tag of a response shall identify the version of the resource, not the rendering returned, and shall therefore be unaffected by omit. *Rationale:* A consumer that trimmed a read must still be able to write the resource back; an entity tag that varied with the attributes returned would make every omitted read useless for If-Match, which is the one thing a read before a write is for.

## 19. HATEOAS Links

### 19.1 Include hypermedia links in a _links object, each link an object.

[RECOMMENDED] Resource representations should carry a top-level _links JSON object relating the resource to itself, its associated resources, and the legal next actions: each attribute name is a relation name (§19.3), and each value is an object carrying at minimum href — an absolute URL requiring no client-side interpolation — plus the HTTP method where it is not GET. A link value shall always be an object, never a bare string. *Rationale:* Links make relationships and permitted transitions discoverable from the representation itself, and the object shape can later gain title, type, or deprecation metadata without the breaking change (§6.3) that a bare string would force. *Example:* `"_links": { "self": { "href": "https://api.example.com/v1/orders/7c9e6679-7425-40de-944b-e07fc1f90ae7" }, "cancel": { "href": "https://api.example.com/v1/orders/7c9e6679-7425-40de-944b-e07fc1f90ae7/cancel", "method": "POST" } }`

### 19.2 Always include a self link, including on embedded items.

[REQUIRED] (where links are provided) Every representation shall include a self relation identifying the resource's canonical URL — including each embedded item in a collection. *Rationale:* A canonical self-reference keeps identity unambiguous whether a resource is fetched directly, embedded, or expanded.

### 19.3 Draw relation names from the standard vocabulary defined here.

[REQUIRED] (where links are provided) Relation names shall come from this vocabulary: the IANA-registered relations below where they apply, and organization-vocabulary names for business relations (e.g. cancel, approve), governed with the same registry discipline as custom headers (§10.2). *Rationale:* Shared relation names are what allow a generic client to interpret links across the whole API ecosystem.

| Relation | Meaning |
|---|---|
| `self` | The canonical URL of this resource |
| `next` | The next page of a collection (§19.4) |
| `prev` | The previous page of a collection |
| `first` | The first page of a collection |
| `last` | The last page of a collection |

### 19.4 Provide navigation links on top-level collection GET responses.

[REQUIRED] Every GET response from a top-level resource collection shall carry first/prev/next/last links alongside the standard pagination parameters. For sub-resource collections, navigation links are optional — each API declares in its endpoint requirements whether its sub-resource collection GETs generate them (warranted when the collection is large enough to paginate). *Rationale:* Navigation links let clients page by following links instead of recomputing page numbers; small, bounded sub-resource collections are returned whole, where navigation links add size without value.

## 20. Event Publication

### 20.1 Publish a state-transition event on every state change.

[REQUIRED] Whenever a resource's state changes, the owning API shall publish an event to the platform bus communicating entry into the new state; creation counts as entry into the initial state and requires an event. *Rationale:* State-transition events let the rest of the platform react to lifecycle progress without polling the resource.

### 20.2 Treat state-transition events as the floor, not the ceiling.

[REQUIRED] State-transition events are the minimal required event set, not a ceiling: APIs shall additionally publish business events for other externally meaningful changes per the domain-event rule (§3.3). *Rationale:* Lifecycle entry alone does not capture every change other contexts need to react to.

## 21. Documentation

### 21.1 Describe every API in a machine-readable OpenAPI definition.

[REQUIRED] Each API shall publish a machine-readable OpenAPI (3.x) definition, kept in sync with the implementation, documenting every endpoint and operation the API offers — its parameters, request and response schemas, status codes, and headers. *Rationale:* A machine-readable contract covering the full surface powers client generation, mock servers, and automated conformance checks (§2.1); an undocumented endpoint is invisible to all of them.

### 21.2 Model every top-level resource as a standalone schema referenced by the contract.

[REQUIRED] Every top-level resource shall be modeled as its own standalone JSON Schema file, and
the OpenAPI definition shall reference those files rather than redefining the resource inline.
*Rationale:* One schema file per resource gives the model a single authoritative definition that
every contract references instead of copies.

### 21.3 Scope each OpenAPI specification to a single service.

[REQUIRED] An OpenAPI specification shall contain only the APIs of a single service.
*Rationale:* One contract per service keeps ownership, versioning, and review boundaries aligned
with the unit that ships.

### 21.4 Publish release notes for every version.

[REQUIRED] Each version shall publish release notes, served from the release-notes metadata endpoint (§8.9). *Rationale:* Release notes are how consumers learn what changed and whether they must act.

### 21.5 Mark each top-level resource schema with `x-top-level-resource`.

[REQUIRED] The standalone JSON Schema of a top-level resource (§21.2) shall carry `"x-top-level-resource": true` at its root, and no other schema shall carry it. *Rationale:* The flag makes a schema's role machine-readable. Documentation tooling can present the resources first and the shapes they compose beneath them, and the generators that derive request schemas from a resource can find their inputs without relying on a file-naming convention. *Example:*

```json
{ "title": "Person", "type": "object", "x-top-level-resource": true, "properties": { "...": "..." } }
```

### 21.6 Provide titled examples in `x-examples` on every top-level resource schema.

[REQUIRED] Every top-level resource schema shall carry an `x-examples` array with at least one entry. Each entry is an object with `title`, `description`, and `jsonInstance`, where `jsonInstance` is a complete representation that validates against the schema. [RECOMMENDED] Any other schema may carry `x-examples` in the same form. *Rationale:* JSON Schema's own `examples` keyword holds bare values with nowhere to say what each one shows. A titled, described instance tells the reader which situation it illustrates, and validating each instance in CI (§2.1) keeps the examples from drifting from the model. *Example:*

```json
"x-examples": [
  {
    "title": "Person with a work email",
    "description": "A person whose only contact channel is a verified work address.",
    "jsonInstance": { "personId": "9b2e…", "firstName": "Ada", "lastName": "Lovelace", "primaryEmail": { "emailAddress": "ada@example.com", "type": "WORK" } }
  }
]
```

### 21.7 Name every operation with `x-api-name`.

[REQUIRED] Every operation in an OpenAPI definition — each path and verb, which is what an API is (§2.5) — shall carry an `x-api-name` extension: the API's business name in the §1.6 syntax, ending in `API` (for example `Register Model Version API`), unique within the service. [RECOMMENDED] An operation may carry `x-api-type`, one of `ENTITY`, `FUNCTION`, `TASK` or `ORCHESTRATION` (§4.13–§4.16); absent, the API is an Entity API. HEAD operations and the reserved endpoints (§8.9, §8.10, §22.5) are not APIs of their own and carry neither. *Rationale:* The service registry (§2.3) records one entry per API, and its name is a business fact — what a consumer looks for — that no `operationId` or summary states reliably. Declaring it in the contract lets registration be derived from the contract on every deploy instead of maintained by hand. *Example:*

```yaml
paths:
  /rest-resources:
    post:
      operationId: createRestResource
      x-api-name: Register Model Version API
      x-api-type: ENTITY
```

### 21.8 Declare every attribute, and hold a document as Content.

[REQUIRED] No schema in a contract, in the resource schemas it references, or in an event type's payload schema shall be open: each object schema lists its `properties`, each array schema gives its `items`, and each attribute's schema states its value. An attribute that holds a document `$ref`s the platform's `Content` schema, as the Governed Content Standard defines it. `dragonfly-deliver audit-contract` reports each open schema as a finding of this guideline. *Rationale:* A declared attribute is one every consumer, generated client and compatibility check can read; a document held as `Content` carries the media type and the pinned schema that govern it. *Example:* `"settings": {"type": "object", "properties": {"period": {"type": "string", "enum": ["DAY", "WEEK", "MONTH"]}}}`; `"specification": {"$ref": "content-schema.json"}`

## 22. Observability

### 22.1 Propagate the Request-Id across every request path.

[REQUIRED] Each request/response shall be associated with its unique Request-Id (§10.19), surfaced to consumers as the error supportId, carried through internal processing, and recorded in structured logs together with whatever distributed-trace identifier accompanied the request, so that a Request-Id quoted by a consumer resolves to that request's logs and, through them, to its trace. *Rationale:* A per-request identifier carried end to end is what makes a single failing request traceable across services; recording it alongside the trace identifier is what keeps a support conversation, an access log, and a trace joinable as one investigation instead of three, without the quoted identifier having to be a value the caller could have set.

### 22.2 Preserve the conversational context carried by the Correlation-Id.

[REQUIRED] Logs and traces shall record the Correlation-Id (§10.18) whenever one is present, preserving the conversational context that ties a client's multiple discrete communications into one business workflow. *Rationale:* Workflow-level troubleshooting needs the whole conversation, not just the single request in hand.

### 22.3 Record the serving infrastructure internally, never in responses.

[REQUIRED] The serving container and routing path shall be recorded internally — in structured logs and traces keyed by the Request-Id (§22.1) — and never exposed in response headers. *Rationale:* Operators still locate the exact instance behind a fault, without leaking backend topology to clients.

### 22.4 Log and expose metrics for every API.

[RECOMMENDED] APIs should emit structured logs and operational metrics (traffic, error rates, latency) sufficient to monitor health and support the standard's adoption and impact metrics. *Rationale:* Without metrics, both operational health and the standard's own value are unmeasurable.

### 22.5 Expose a health endpoint for every API.

[REQUIRED] Every API shall expose a health endpoint at the reserved path segment health, reporting its own liveness and readiness: 200 when able to serve, 503 otherwise. The response body is exactly `{ "status": "UP" }` with 200 and `{ "status": "DOWN" }` with 503 — a single status attribute whose only values are UP and DOWN. The endpoint is probed internally, is exempt from authentication and rate limiting, and shall not be exposed through the public gateway. *Rationale:* Orchestrators and load balancers route and restart on the API's own verdict; a probe that needs credentials or rate budget cannot be trusted precisely when things are failing, and one fixed body shape keeps every prober trivial. *Example:* `GET .../health` returns 200 with `{ "status": "UP" }`

## Normative References

This standard depends on: RFC 2119 (requirement keywords), RFC 4122 (UUID), RFC 3339 / ISO 8601 (date-time), the HTTP specifications (RFC 7230–7235 / RFC 9110), RFC 9457 (Problem Details), RFC 6749 (OAuth 2), OData $filter (query syntax), ISO 4217 (currency), ISO 3166 (country), and BCP 47 (language tags). *Rationale:* Naming the normative basis keeps settled questions settled and points implementers to the authoritative source.

## Glossary

Key terms are defined here and used consistently throughout. *Rationale:* A shared glossary prevents the same word from carrying different meanings across sections.

| Term | Definition |
|---|---|
| API | A named, versioned, branded product: a logical grouping of resources offered to consumers through a subscription. |
| Service | A logical aggregate of related APIs, packaged, registered, and subscribed to as one product offering. |
| Resource | A coarse-grained business object, addressable by URL; every API operation is performed in the context of a resource, its corresponding business object. |
| Domain | An approved namespace that groups resources and sets development-ownership boundaries. |
| Bounded Context | A boundary within which a domain model and its ubiquitous language are consistent; each bounded context contains a set of domains. |
| Anti-Corruption Layer | A translation layer through which APIs in different bounded contexts interact, keeping one context's model from leaking into another's. |
| Guideline | A single requirement: a directive, its normative statement, rationale, obligation level, and examples. |
| Waiver | An explicit, documented, approved exception to a requirement. |

---

## Backlog — Statements to Reconcile

Statements displaced from their original guideline pending a proper home elsewhere in the standard.

- (from 1.3) APIs should be understandable within minutes, appropriately granular, well abstracted, consistent, documented, and discoverable.
- (from old 4.5) Resources shall be typed and assigned to their architectural layer — Business Resources in the Business Resource Layer, Core Resources in the Core Resource Layer.
- (from old 16.9) Internationalization of human-facing content (e.g. honoring Accept-Language) — likely an application-layer concern rather than an API-standard requirement; reconcile with the application/BFF standards.
- (from 1.4) Group related resources into cohesive APIs.
- (from 1.4) Limit the total number of APIs so the catalog stays small and discoverable.
- (from 1.4) Separate resources with sharply different evolution profiles, with cohesion generally taking precedence over evolvability.
