# Federated Subscription Architecture — v2

## Preamble

This document does not describe any specific project. Like Clean Architecture, FSD, or Event-Driven Architecture, it is a meta-architecture document defining a **discipline for folder, file, and role management** shared across projects.

The document has three parts:

- **Part I — Articles**: the rules themselves. Short and self-evident. The articles alone are the complete rule set.
- **Part II — Operation**: the decision tree for placing new code and the checklist for adopting a new project.
- **Part III — Commentary**: the reasons, edge cases, and depth behind the articles. Commentary never creates rules beyond the articles.

Reference notation: **(N-M)** = Chapter N, Article M. Commentary sections are linked to articles as "Commentary N-M".

Some articles are marked **(recommended)** — rules whose violation cost is local and whose right answer depends on context; follow them as the default, but a project may deviate by its own judgment (the article states the cost of deviating). Unmarked articles are rules to keep.

---

## The Structure at a Glance

`<segment>` is a role name declared in the segment dictionary (3-2) (e.g., `logic`=rust, `inference`=python). `<...>` marks slots the project fills in. A single-language project omits the `<segment>` layer entirely (3-5).

```
core/                            Infrastructure that modules subscribe to (Ch. 4). Create only the layers you need (4-3)
  contract/<segment>/              Types: contracts, shared models, primitives, published dataset schemas (4-7)
  policy/<segment>/                Rules: ownership and evaluation of policies and user settings (4-2)
  storage_io/<segment>/            State: the unified data I/O road (4-2)
  scheduler/<segment>/             Capacity: grants and revokes permits for registered work (4-6)
  event_bus/<segment>/             Events: publish/subscribe, propagation only (4-2)

integrations/                    Real bindings to external systems — contracts live in core/contract (5-3)
  <service_a>/<segment>/           e.g., a search SDK adapter
  <service_b>/<segment>/           e.g., a process IPC execution channel

modules/                         Features (active), the primary unit (2-3)
  <domain_a>/                      A domain is a basket. No code directly under it (2-4)
    <module_1>/<segment>/
    <module_2>/<segment>/
  <domain_b>/
    <module_3>/<segment>/
  <single_module>/<segment>/       A single module that is its own domain — one level, no name-only basket (2-4)

ui/                              The entire frontend — a separate tree that does not mirror domains (Ch. 9)
  shell/                           Entry point, routing, layout assembly
  screens/                         Sliced by screen/widget units
  services/                        Thin per-domain adapters — no judgment logic (9-2)
  shared/                          Design tokens, primitives, design system

app/
  <segment>/                       Composition root — it only wires (5-2). One per executable when there are several

infra/  docs/  …                 Not code — operations, assets, documentation; outside the articles (2-1)
```

---

# Part I — Articles

## Chapter 1. Foundations

**1-1 (Definition)** This architecture is defined in one sentence: **the center (core) provides only infrastructure, and feature modules subscribe to that infrastructure and act autonomously — a polyglot, vertically sliced, modular structure.**

**1-2 (Instance document)** Each project keeps exactly one **instance document** that inherits from this meta document (e.g., Shana's `architecture 룰.md`). An instance document does not restate the meta's rules; it fills in only what is project-specific: the segment dictionary (3-2), the chosen core layers (4-3), the domain/module list, the contract list, the collaboration case table (6-7), and the kind of call boundary (5-4). Where rules overlap, the meta wins, and the duplicated statement in the instance document is deleted — duplication is drift.

**1-3 (Meta versioning)** This meta document is a "published API" with respect to the projects, and therefore it is versioned. An instance document pins the meta version it follows, and meta revisions are never retroactive — a project upgrades by explicit migration. A version identifier is contract management, not history narration (10-2).

**1-4 (Governing principle)** There is one principle: not "who gives the orders," but **"provide common rules and services, and each module acts on its own."** A control plane — centrally monopolizing judgment, scheduling, or data ownership **over other modules' concerns** — is forbidden. Solely owning one physical resource or timing domain is not a control plane but that module's jurisdiction (2-3, 8-9). → Commentary 1-4

**1-5 (Facts > commands)** core carries no commands. It carries only **facts** — types, rules, state, events, capacity — and what to do with those facts (intent) always originates in modules. This is a rule about the core layers — contract declaring the **types** of commands and requests (types are facts) and the call chain (5-4) carrying requests have always been permitted; what is forbidden is core creating a command or choosing its recipient.

**1-6 (Content/application separation)** The content of a rule is owned by core; its application is performed mechanically by the subscribing modules.

**1-7 (Subscribe > own)** A module never keeps copies of **other parties'** facts (policies, paths, other modules' state); it subscribes to core. Datasets a module itself produces and owns (7-3) are authorship, not possession — what is banned is the copy, not the authorship. (The UI is the same: components subscribe to state rather than owning it.)

**1-8 (Two grades of rules)** The path, dependency, and language rules (Chapters 2, 3, 5) are mechanically verifiable. Semantic boundaries such as the wiring discipline (5-2) and the role disciplines (5-4, 9-2) cannot be judged by a machine — they are disciplines upheld in review, and this document does not hide that fact.

## Chapter 2. Areas and Placement

**2-1 (Five areas)** Code lives only in the five top-level areas `core`, `integrations`, `modules`, `ui`, `app`. `infra`, `docs`, etc. are not code — they are operations, assets, and documentation, outside the articles.

**2-2 (Roles of the areas)** core = common infrastructure that modules subscribe to (Ch. 4). integrations = real bindings to external systems — implementations only; contracts live in core/contract (5-3). modules = features (active), the primary unit. ui = the entire frontend (Ch. 9). app = the composition root (5-2).

**2-3 (Module)** A module has one responsibility and one public API. Its internals are free, but all collaboration with other modules happens within the six channels (Ch. 6) — multiple channels may be used together, but each collaboration must be nameable as one of the channels, and there is no collaboration outside the channels.

**2-4 (Domain = basket)** A domain is merely a folder grouping modules of similar character: no code directly beneath it, and no domain-level logic. When a single module is its own domain, do not create a name-only intermediate basket — collapse the domain layer only: `modules/<module>/<segment>/`. What collapses here is the domain layer, not the segment layer; omitting the segment layer applies only to single-language projects (3-5).

**2-5 (Path shapes)** Modules: `modules/<domain>/<module>/<segment>/`. Core layers: `core/<layer>/<segment>/`. External implementations: `integrations/<service>/<segment>/`. For omitting `<segment>` in single-language projects, see 3-5.

## Chapter 3. Segments

**3-1 (Segment = language)** Code in `core`, `integrations`, `modules`, and `app` lives inside segment folders, and segment name ↔ language is 1:1. One language per segment folder. (`ui` is a separate tree premised on a single language and is exempt.) → Commentary 3-1

**3-2 (Segment dictionary)** Segment names are not language names but **the role that language plays** (e.g., `logic`=rust, `inference`=python). Each project declares a name ↔ language ↔ role dictionary in its instance document.

**3-3 (Name-role fidelity)** Code that does not fit a segment's role definition does not go into that segment — rewrite it in the language of the segment where it belongs. Never create a gap between a segment's name and its actual role.

**3-4 (Uniform depth — recommended)** In a polyglot project, the default is that even a module with only one language gets a segment folder — uniform depth keeps globs and tree reading simple. If omitted, the project bears the cost of registering that module individually in the build globs (tree parsing is protected by 3-6).

**3-5 (Single-language collapse)** A project whose segment dictionary has exactly one language omits the segment layer project-wide — code lives directly under `core/<layer>/` and `modules/<domain>/<module>/` (the same logic as 2-4). Introduce the layer at the moment a second language actually appears (10-5). The choice must be uniform across the project — never per module.

**3-6 (Reserved words)** Names declared in the segment dictionary may not be used as domain or module names — the condition for the folder tree to parse uniquely even when the collapse rules (2-4, 3-5) combine.

**3-7 (Internals are free)** How to subdivide inside a segment is outside this document's scope. As long as the segment=language boundary holds, internal organization is the module's discretion.

## Chapter 4. core

**4-1 (Carrier definition)** Each core layer is **transport infrastructure carrying one kind of fact** (1-5). The test for whether a new core layer is legitimate is "has a new kind of shared fact appeared?", not "do we need a new decision-maker?".

**4-2 (Standard layers)** The names and roles of the layers are common to all projects:

| Layer | Fact carried | Role |
|---|---|---|
| `contract` | **Types** | Contracts (interfaces), shared models, primitives (4-7). The innermost layer; depends on nothing |
| `policy` | **Rules** | Ownership and evaluation of policies, rules, and user settings. Rule content is data; policy evaluates it and answers — it never decides what to do |
| `storage_io` | **State** | The unified I/O path and storage machinery for app-produced data. Derived data travels only on this road |
| `scheduler` | **Capacity** | Watches global resource signals and grants/revokes permits for work registered by modules (4-6). Knows nothing about the work's content |
| `event_bus` | **Events** | Receives and propagates events, nothing more. Subscribers decide what to do |

**4-3 (Only what is needed)** A project creates only the layers it needs (10-5). When it does, it uses these names and roles.

**4-4 (Promotion criteria)** Promote to core: shared types and interfaces, protocol and published-dataset record schemas (→ contract); policies, rules, settings (→ policy); paths and storage machinery for derived data (→ storage_io); work permit issuance (→ scheduler); event propagation (→ event_bus). Do not promote to core: the meaning, lifetime, and prune policy of domain data (→ owning module, 7-3); active capabilities and models (→ modules); external SDK clients themselves (→ integrations); production of derived datasets (→ the owning module publishes them per Ch. 7).

**4-5 (Control-plane litmus test)** Judge by what the system loses when the layer is removed: **if it loses carriage, the layer is infrastructure; if it loses the choosing of intent, it was a control plane**. A control plane cannot live in core. → Commentary 4-5

**4-6 (scheduler)** Work always originates in modules: a module registers its work with a cost class and awaits permits (leases) by subscription. The scheduler knows nothing about the work's content; it watches only global resource signals (declared per project — idle, battery, thermal, queue depth, rate limits, …) and grants and revokes permits. Under contention, the priority policy for allocation is owned as content by policy and applied mechanically by the scheduler (1-6). → Commentary 4-6

**4-7 (Contract is a declaration)** What contract holds is types, interfaces, and pure functions over its own types (primitives — no I/O, no state, no external dependencies). It never contains code that adds a mandatory runtime hop (no middlemen, no proxies). contract is **the destination of dependencies, not a waypoint of calls**: arrows pointing at contract in 5-1 are the direction of compile-time dependency, while runtime calls go directly from consumer to implementation — a call never passes through a "contract layer." (By contrast, storage_io is real runtime machinery — the road genuinely is traversed; do not confuse this with the usage in 6-3.)

**4-8 (No forced binding)** Contracts are defined so as not to block the cheapest binding (static dispatch): they do not force dynamic dispatch into signatures, and they assume no execution environment (heap allocation, a particular runtime, standard-library features). An implementation in the most constrained environment must still be able to implement the contract.

**4-9 (Binding-time choice)** Whether to bind statically, dynamically, or across a process boundary is the choice of the module and app, not of the architecture. The architecture fixes only "who defines the interface." → Commentary 4-9

## Chapter 5. Dependencies and Injection

**5-1 (Dependency graph)** Dependencies point inward only:

```
app → modules · core · integrations
modules → core only        (integration implementations are injected by app through contracts — 5-3)
integrations → core/contract only
core → core/contract only  (contract itself depends on nothing)
ui → app's command surface only  (5-4)
module → module  forbidden — no exceptions
```

Data sharing goes through published datasets (Ch. 7); synchronous queries go through contract subscription (6-1). → Commentary 5-1

**5-2 (app only wires)** Only `app` references and assembles modules, and modules do not know app. app contains **declarative assembly only** — injection, subscription hookup, command routing. The moment app code transforms a fact or chooses which module to call based on a condition, that judgment belongs to some module or to policy. A project with multiple executables has as many composition roots as executables — each follows this article, and how app is internally divided per executable is free.

**5-3 (Contract/implementation separation and injection)** Interfaces live in core/contract, the actual SDKs, processes, and serialization live in integrations, and injection is done by app. Putting an SDK client itself into contract is forbidden. Injection targets are not only modules but core layers as well (e.g., the resource signals the scheduler subscribes to — contract in contract, observation implementation in integrations, injected by app).

**5-4 (Call chain)** The standard call chain: `ui ──(call boundary)──▶ app ──▶ module ──(contract)──▶ implementation`. The kind of call boundary (IPC, HTTP, plain function call) is declared by the instance document. What is invariant: the ui never knows modules directly and always goes through app's command surface.

## Chapter 6. Collaboration Channels

Collaboration between modules happens only through the six channels below (6-1 to 6-6). Collaboration that cannot be expressed as a channel calls for re-examining the design (control-plane smell, 1-4). → Commentary Ch. 6

**6-1 (Contract subscription)** Meet through interfaces and shared models. Implementations are injected by app (5-3), and the implementor may be an integration or **another module**. A contract implemented by a module is the **only synchronous query channel** between modules — the consumer knows only the interface, and the provider is revealed only in app's wiring. What the module → module ban (5-1) forbids is coupling by name (direct imports, reaching into internals), not runtime calls through a contract. Contract-provision relationships are also recorded in the collaboration case table (6-7), and the provision graph must be acyclic too — enumerable from app's wiring, hence mechanically verifiable.

**6-2 (Policy subscription)** Modules fetch rules themselves and apply them mechanically (1-6). app does not ferry policies around.

**6-3 (Data road)** Derived-data I/O travels on storage_io. Datasets shared between modules follow the discipline of Chapter 7.

**6-4 (Event broadcast)** Publish a state change to the event_bus, and interested subscribers act on their own.

**6-5 (Dataset subscription)** Read datasets published by their owning module, through the schema (contract) and the road (storage_io). Never import the producing module's code (7-4).

**6-6 (Assembly wiring)** Cross-cutting concerns whose signals converge only at the composition root are wired by app. Wiring is connection, not interpretation — the moment a signal is transformed or judged, that logic moves down into a module (5-2).

**6-7 (Collaboration case table)** The instance document maintains actual collaboration cases in a table, each tagged with its channel number (6-1 to 6-6) — this table is the module relationship map. The table must be mechanically checkable against the static enumeration in code (6-10), so that a check catches any disagreement between table and code. Collaboration not in the table must not exist.

**6-8 (Low-frequency principle)** Channels are for "something changed"-grade low-frequency signals. Putting a high-frequency tight loop on a channel is misuse — **hot paths live inside a module** (3-7). When a boundary must be crossed, amortize by batching rather than per item, and never place a process boundary on a path that needs real-time behavior (4-9). The low-frequency threshold cannot be fixed as a number, so the project declares it — litmus: when the channel's cost starts to look the same order of magnitude as the work itself, it is high-frequency.

**6-9 (Bounded channels)** Queues and buffers declare their capacity, and the overflow policy (drop oldest, reject new, backpressure) is part of the channel's declaration. An unbounded queue is a deferred outage.

**6-10 (Static enumeration)** Who subscribes to which channel must be a fact readable statically from code, not state accumulated at runtime — event subscription wiring concentrates in app, while policy and dataset subscriptions are enumerable from the subscribing module's code.

## Chapter 7. Published Data

**7-1 (Share as data)** Value-added datasets reused by multiple modules are shared **as data, not as code**. Data cannot back-reference code, so the one-way direction of code dependencies is guaranteed by structure rather than by rule. (Runtime causal cycles are handled by 8-8.) → Commentary 7-1

**7-2 (Schema and transport)** A dataset's record type lives in core/contract by the same logic as an event type (4-7). Transport is storage_io or a store contract defined in contract.

**7-3 (Single-writer)** Only the owning module writes. The dataset's meaning, lifetime, and prune policy are owned by its producer.

**7-4 (Reading)** Anyone may read — but only through the schema + the road. There is no path that imports the producing module's code.

**7-5 (Materialize judgments)** If what you want to share is judgment logic rather than data, the producer materializes the judgment's result itself as a dataset — consumers just read mechanically. Pure helpers that cannot be materialized become contract primitives (4-7).

**7-6 (Schema evolution)** Changes to a published dataset's schema are backward-compatible (additive) by default — adding fields is free, and consumers ignore unknown fields. For this to hold, the serialization format itself must be additive-tolerant — a dataset using a fixed-layout format publishes a new version for every change. Meaning changes and field removals are published as a new dataset version alongside the old, and the old version is deleted after consumers migrate (coexistence is not history, 10-2). This article governs datasets with two or more consumers — a dataset with no consumer yet, or only one, may evolve freely together with that consumer.

**7-7 (Ownership of contracts and schemas)** Single-writer applies to contracts and schemas as well: every contract and published schema has a declared owner (usually the producing module), only the owner changes it, and conflicting demands from consumers are arbitrated by parallel versions (7-6). A contract with no clear owner is not created. Only types actually shared by two or more areas live in contract — a type used by one module lives inside that module.

**7-8 (No hub privileges)** When several modules exist whose primary purpose is dataset production, they may be grouped into one domain basket (a "data processing domain"), but this basket has no privileges under the dependency rules (5-1). Since any module can publish its datasets the same way, there is no pressure to "move into the hub once sharing is needed." Dataset-owning modules still do not own UI/session state or user settings (settings belong to policy). Derived datasets of user behavior rightly belong to their owning module.

**7-9 (A read model is a module)** When a view joining several modules' datasets is needed, create a module whose single responsibility is that view. A read-model module subscribes to multiple datasets (6-5) and publishes the combined result as its own dataset (7-1 to 7-7) or serves it through a contract (6-1). It has no privileges (7-8) — it reads many and owns one, so dependencies always point one way. When consumers start duplicating the same join independently, that is the signal this module is needed.

## Chapter 8. Consistency

**8-1 (Default model)** The default consistency model of this structure is **causal eventual consistency**. Global atomicity is not offered — instead, the scope of atomicity is narrowed (8-2, 8-6), and all other inconsistency is made to converge (8-5, 8-8). → Commentary Ch. 8

**8-2 (Default for atomic invariants)** Atomic invariants live inside a module by default — co-location is the cheapest atomicity: two datasets that must change together atomically are usually one dataset with one owner. When merging modules would conflict with single responsibility, escalate to 8-6 — merging is the default, not the only answer. Cycle-boundary atomicity inside a module — latching the inputs, commands, and state to be used in one cycle as one completed version — is also an instance of this article.

**8-3 (Broadcast after commit)** An event is a past-tense fact. Publish after the state write completes — then a subscriber that reads after receiving the broadcast always sees at least the new state.

**8-4 (Reads never tear)** "One read is always one completed version" is a contract of the storage_io road. It is not a problem each consuming module solves on its own, and the implementation follows the deployment shape — atomic swap and version tags on a single node, snapshot isolation on distributed storage.

**8-5 (Idempotent, recomputable)** Subscribers must be idempotent, and derived data must be recomputable wholesale from its source. Results converge under duplicated, lost, or reordered facts. Broken consistency must be a temporary delay, never permanent damage.

**8-6 (Declared strong consistency)** State that needs commit atomicity or pre-commit validation declares its invariants on the state side, and core enforces them mechanically at commit time — what is checked is the proposed transition itself, so who proposed it is irrelevant to the check. Strong consistency is not a global property but a per-state declaration, coexisting in the same structure with state living under the defaults (8-2 to 8-5). Atomic invariants that cross module boundaries are absorbed the same way: bundle the co-changing state into one state object with declared invariants, let multiple modules propose transitions, and let the gate enforce atomicity — here single-writer (7-3) generalizes to **single-sequencing**: proposers may be many, but commit (ordering and application) happens in one place.

**8-7 (Provenance)** A significant state transition records "which actor, under which policy, and because of what (the identifier of the triggering fact, the dataset version read)" as data. This is the precondition for verification, audit, and retroactive recovery — where the collaboration case table (6-7) is the design-time flow map, causal identifiers are the means of reconstructing runtime flow.

**8-8 (Causal convergence)** Even with an acyclic code graph, runtime causality can cycle (A's dataset → B's reaction → A's re-write). Where a causal cycle is needed, declare its convergence condition (fixed point, damping, deduplication) alongside it — a cycle whose convergence cannot be stated is a design defect.

**8-9 (Workflow module)** A long-running procedure that needs ordering, retries, and compensation across modules becomes a module whose single responsibility is that workflow. Its progress is a dataset the module owns (state machine = data); it subscribes to step-completion facts and publishes its own state, importing and commanding no one. The difference from a control plane (1-4) is jurisdiction — a workflow module's jurisdiction is its one workflow. If 8-2 is the answer for atomicity, this is the answer for long-running procedures. → Commentary 8-9

## Chapter 9. UI

**9-1 (Separate tree)** `ui/` is not split by domain — mirroring the backend domain tree scatters a single screen across many folders. Its baseline substructure is fourfold: **shell** (entry point, routing, layout assembly), **screens** (sliced by the screen/widget units users actually see), **services** (thin per-domain adapters — names aligned with app's command groups), **shared** (design tokens, primitives, design system). Extending or subdividing this skeleton is free — what is invariant is the ban on domain mirroring and 9-2.

**9-2 (No judgment)** Domain alignment applies to the services layer only; everything above it is organized by screen. services contain no policy or judgment logic — judgment belongs to policy and the owning module. The ui never knows backend modules directly (5-4).

**9-3 (Strings as keys)** The backend emits user-facing messages not as natural language but as **stable keys/codes plus parameters**; the frontend owns display strings by rendering the keys. This is a rule for products with user-facing surfaces — internal tools and CLIs are not its subject, and log and test messages are for developers and exempt as well. → Commentary 9-3

## Chapter 10. Documentation and Code Discipline

**10-1 (Single authority)** The instance document is one per project and the single source of authority for rules. Do not duplicate rules elsewhere (READMEs, comments, wikis).

**10-2 (Current state only)** Never leave history or deprecation narration ("was A, changed to B," "deprecated") in docs, comments, or READMEs — explain B itself, not the trace of the change. History belongs to git and TODO documents. Unused rules and contracts are deleted, not dragged along with labels. This rule governs internal code and documents — the deprecation cycle of an externally published API (semver, deprecation markers) is separate contract management and outside this rule (the same logic as 1-3).

**10-3 (Comments may be residue)** When comments or READMEs conflict with the instance document, fix or delete the comment/README side.

**10-4 (Naming)** From a folder or identifier name alone, it must be decidable "what must not go here." Use concrete names revealing the signal source, the data, or the action, instead of broad words (index, hub, storage, manager alone).

**10-5 (No preemptive structure)** Do not build layers, branches, or abstractions before they are needed. When one becomes actually necessary, confirm (with a human) and add it then. Core layers are the same (4-3).

**10-6 (Minimal documentation — recommended)** One or two README lines per folder. That rules live only in the instance document (10-1) remains a rule as is.

---

# Part II — Operation

## Decision Tree — "Where Does This Code Go"

When new code appears, ask in order from the top:

1. **Is it a real binding to an external system?** (SDK calls, process spawning, serialization) → `integrations/<service>/` — but the interface goes to `core/contract` first (5-3).
2. **Is it a common service that modules come and use, without giving them orders?** → `core/<layer>/` — whichever standard layer of 4-2 fits the role. If no layer fits, it probably isn't core (4-1).
3. **Is it an active feature with a single responsibility?** → `modules/<domain>/<module>/` — if it needs to collaborate with other modules, pick one of the channels of Chapter 6. If the collaboration can't be expressed as a channel, re-examine the design (1-4).
4. **Is it production of a derived dataset that multiple modules will read?** → the owning module publishes it as a dataset (Ch. 7) — schema in contract, transport via storage_io, writes by itself only.
5. **Is it a screen?** → `ui/screens` — if it needs backend calls, add a thin wrapper in `ui/services` (9-1).
6. **Is it wiring, injection, or a cross-cutting concern tying multiple modules together?** → `app/` (5-2).

If it matches none of these: its responsibility has not yet been defined as one thing. Split the responsibility before placing the code.

## Checklist — Adopting a New Project

1. **Declare the segment dictionary** (3-2) — role name ↔ language mapping. If there is only one language, also state that the segment layer is omitted (3-5).
2. **Choose core layers** (4-3) — only those needed now, out of the five in 4-2. contract is virtually always needed.
3. **Write the domain/module list** (2-3, 2-4) — give each module a one-line responsibility. If it can't be written in one line, the responsibility is probably not singular.
4. **Define the standard pipeline in one line** — e.g., `detect → broadcast → process → assemble → ui`. Distinguish the always-on axis, the batch axis, and the immediate-execution axis.
5. **Write the collaboration case table** (6-7) — module relationships in a table, each tagged with its channel number.
6. **Write the instance document** (1-2) — containing only items 1–5 above. Do not restate meta rules; pin the meta version (1-3).
7. **Wire the build globs** — each language toolchain's workspace collected via segment globs (Commentary 3-1).

---

# Part III — Commentary

## Commentary 1-1 — Lineage: A Deliberate Synthesis

This style is a synthesis in which what to take and what to discard was chosen explicitly from each lineage. The list of those choices is the definition of this architecture:

| Lineage | What we take | What we discard (and why) |
|---|---|---|
| **Clean Architecture** | Dependencies point inward only; contract/implementation separation | Global horizontal layering (entities/usecases/…) — horizontal layers scatter one feature across many folders |
| **Hexagonal (Ports & Adapters)** | port = `core/contract`, adapter = `integrations` — adopted as-is | Nothing (this part is used in its original form) |
| **Feature-based / Vertical Slice** | The feature (module) is the primary unit; one concern is cohesive in one folder | Free references between slices — module → module imports are forbidden |
| **FSD (Feature-Sliced Design)** | The segment vocabulary and directional import rules — extended to the backend | Segment = technical concern (ui/api/model) — redefined as segment = **language** |
| **Event-Driven (choreography)** | No central orchestrator; collaboration via broadcast–subscribe | The purism of "all collaboration through events only" — events are just one channel of six (6-4) |
| **Microservices** | Module autonomy; boundaries met only through contracts | Process/network separation — this is a discipline **inside** a monorepo/monolith |
| **Data Mesh** | Data products: sharing via contracted datasets; only the owner writes (single-writer) | Org/platform-scale governance — adopted in reduced form as the dependency rules inside the monorepo (Ch. 7) |

## Commentary 1-4 — The Governance Metaphor: State Agencies and Local Governments

core is the state agencies providing infrastructure; modules are the local governments that subscribe to that infrastructure and handle their own concerns autonomously. integrations is the foreign ministry handling connections to the outside; app is the composition root; ui is the service counter where users are met. When an orchestrator seems necessary, that is a signal for decomposition into core layers, not for a control plane: policy if it's rules, event_bus subscription if it's ordering, scheduler if it's load control.

## Commentary 3-1 — Glob Completeness

The segment=language rule makes workspace globs complete. Each language's toolchain (cargo, uv, pnpm, …) collects with a single `**/<segment>` glob, and even if languages physically mix inside one module folder, build boundaries separate cleanly. In a single-language project (3-5), the whole tree is one workspace.

## Commentary 4-5 — Applying the Control-Plane Litmus Test

- **Remove the scheduler**: only pacing disappears; all work still happens greedily — carriage (the capacity signal) lost. Infrastructure.
- **Remove the event_bus**: reactions stop because facts are no longer delivered — but what vanished is carriage, not the judgment of what to do. Infrastructure.
- **Remove policy**: the carriage and evaluation of the rules fact disappears — the choice of action was in the modules all along. Infrastructure. Here "judgment" means intent (the choosing of what to do); policy's rule evaluation is not judgment but evaluation of declared data (4-2).
- Conversely, if removing a layer makes the *choosing of what to do* disappear with it, that layer held intent — a control plane.

Auxiliary litmus test: **"Does this give modules orders, or is it a service modules come and use?"** If the former, it cannot live in core.

## Commentary 4-6 — A Permit Is Not an Order

Modules await permits by subscription — not polling "may I do this?" repeatedly, but sleeping as if waiting on a semaphore, proceeding when the permit arrives and backing off when it is revoked. A permit is not an order: the module already wanted to do the work; the scheduler merely released backpressure.

## Commentary 4-9 — The Three Binding Times

| Binding time | Example (Rust) | Cost | Where |
|---|---|---|---|
| **Static** (compile time) | generics + monomorphization | Runtime 0 — machine code identical to calling the implementation directly; inlinable (paid for in compile time and binary size) | Hot paths, embedded, real-time. The default |
| **Dynamic** (runtime, in-process) | `dyn` vtable | ~a few ns of indirect call; blocks inlining | Wiring flexibility and test injection on low-frequency paths |
| **Process boundary** | IPC + serialization | µs–ms | Language (segment) boundaries. The real cost lives here |

Since app does the injection (5-3), this choice concentrates in one place. On a hot path where the implementor set is closed, enum dispatch (static dispatch + runtime selection) is also legitimate. Read the Rust examples as their per-language counterparts (interfaces, vtables, generics, …).

## Commentary 5-1 · Ch. 6 — Why Direct module → module References Are Banned

Allow one direct import and exceptions accumulate, the dependency graph tangles sporadically, and the collaboration case table (6-7) can no longer serve as the single source of truth for module relationships. What the ban blocks is coupling by name — runtime calls through contracts (6-1) and sharing through data (Ch. 7) push coupling out of the code graph and make it flow in one direction only.

## Commentary 5-2 — Managing app Wiring at Scale

All injection and subscription wiring converges in app, so app grows as modules multiply. But what grows is a list, not logic — wiring is declarative (5-2), so growth is mostly line-by-line additions, and splitting app internally into per-domain wiring files is free (no rule says the composition root must be one file). That the "wiring only" boundary is a review discipline (1-8) is a real weakness, but the mechanical cross-check between the collaboration case table and the wiring (6-7) gives app the strongest checking leverage — the place that grows heaviest is also the most checkable.

## Commentary 6-1 — The Ceremony Cost of Synchronous Collaboration

For A to ask B a single value, it takes a contract definition + app injection + a case-table entry. This friction is design, not defect: coupling between modules is made visible the moment it is born, and the speed bump exists only at the **first relationship** between two modules — the cost is per relationship, not per call, and the marginal cost of adding one more query to an existing contract is near zero. Runtime cost is not a concern either: with static binding (4-9) the call equals a direct call. When the friction genuinely hurts, the escape hatch already exists: **a frequently asked query is not a query but state** — B materializes the answer as a dataset (7-5), and A just reads it through schema + road (6-5), with no contract and no injection. What remains on the synchronous contract channel is only genuinely parameterized computed queries, and keeping those few is the point. The opposite misuse — streaming request/response records over the road to use the dataset channel as RPC — violates the low-frequency principle (6-8). Where performance actually suffers is that misuse, not the ceremony.

## Commentary 6-8 — Rationale for the Low-Frequency Principle

The indirection cost of collaboration channels applies only at module boundaries; loops inside the boundary are outside the rules (3-7). When the source is batch-natured (like file-change detection), broadcast facts in batches too — per-item events are unamortized waste. Real-time deadlines are guaranteed not by the architecture but by the runtime (scheduler, priorities) — the architecture's job is not to get in the way, and static binding (4-9) plus keeping hot paths internal are that condition.

## Commentary 7-1 — Why the Unit of Sharing Is Lowered to Data

Instead of carving a "shared module exception" into the module → module ban, lowering the unit of sharing to data turns one-way flow from a rule (something people keep) into structure (something that cannot be broken). Sharing judgment is solved the same way: instead of exporting judgment logic, materialize the judgment's result (7-5), and consumers are left with mechanical reads only.

## Commentary Ch. 8 — Why Global Atomicity Is Abandoned

What is abandoned here is **global atomicity as the default** — a world where all state implicitly sits inside one transaction and one lock. In that world every module must join one transaction, and that is exactly the control plane and coupling this architecture forbids. Autonomy and global atomicity are a trade-off, and this structure buys autonomy. Why the price is affordable: in observation- and derivation-centric systems, the source of truth (the filesystem, the outside world) is asynchronous to begin with, so a perfect global snapshot does not exist even in principle; and derived data is recomputable (8-5), so inconsistency is not permanent damage. That the window is small is comfort, not a solution — so the rules (8-2 to 8-8) fix logic, not speed.

What is not abandoned is **atomic commit of a declared scope** (8-6). The pattern "gather (await) several pieces of work and commit them in one final transaction" does not conflict with this philosophy — it is exactly 8-6 when three conditions hold:

1. **What you gather must be proposals** — gather side-effect-free transition proposals so that nothing becomes fact before the commit. Bundling results each party has already committed and broadcast (8-3) is not atomicity — someone may have seen the intermediate states, and a broadcast cannot be recalled.
2. **The commit point is the declared state's gate** — if app gathers and commits, that violates 5-2; if an ad-hoc coordinator module does, that is a control plane (1-4). Bundle the co-changing state into one state object with declared invariants, and let core's gate verify and apply mechanically.
3. **Stability during the waiting window comes from optimistic validation, not locks** — proposals carry the versions they read; the gate checks the versions at commit and rejects/retries on mismatch. A global lock is the coupling this structure rejected.

**A pipeline is a chain of commits.** A pipeline where B subscribes to A's dataset and processes and records it (A commits and broadcasts → B reads → B commits) is normal with multiple commits, and is not a situation that needs 8-6 — B's output is derived data, so the intermediate state "A is new, B not yet" is not an invariant violation but causal eventual consistency (8-1) at work. The only atomicity needed is the per-dataset write atomicity (7-3, 8-4). Races here do not disappear — they converge: the source may change again mid-processing and orderings may invert, but B is the single-writer of its own output, so it serializes its writes, and using the source version in provenance (8-7) it mechanically applies the monotonic check "discard output derived from a source older than what is already recorded" — the result is staleness at worst, always converging to the latest, never corrupted (8-5). The litmus test between the two situations: **"May a third-party consumer see the intermediate state where only one side is updated?"** If yes — chain of commits (the default). If it must never be seen separately — the two are not a pipeline but one declared state: do not join them with events; bundle them under 8-6.

**Recomputable ≠ cheap to recompute.** 8-5's "recomputable wholesale" is a last-resort guarantee — the principle that derivation from the source must be deterministic — not the everyday path. Derivations that are expensive to recompute (large-scale inference outputs, …) include incremental recomputation and checkpoints in the dataset's design, using source version tags (8-7): re-derive only the changed source range, and keep full recomputation as the road of damage recovery.

## Commentary 8-9 — The Boundary Between Facts and Commands

If you publish a "next-step fact" and exactly one module moves on seeing it, it easily becomes a command that is a fact in name only (event-as-command). The three form disciplines of 8-9 (publish your own state / never know consumers by name / valid with zero subscribers) are the boundary line. This boundary is review's responsibility, not machine verification's (1-8).

## Commentary 9-3 — Why Keys, Not Canonical Natural Language

If natural-language strings are the canonical form, the frontend ends up pattern-matching strings for parameterized messages — a structure where editing backend copy silently breaks frontend display. With stable keys/codes as the canonical form, display language and copy are wholly frontend-owned, and i18n becomes just adding one more language to the keys.
