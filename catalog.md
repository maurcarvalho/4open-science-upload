# Catalog of Architectural Smells in Modular Monolith Applications

Twelve smells in four families. Each smell is classified with respect to the microservices anti-pattern baseline as **inherited** (the same smell; the boundary type is immaterial), **transformed** (a microservices smell whose meaning changes because the boundary is internal to a single process rather than a network boundary), or **specific** (no microservices counterpart; an artifact of the single-process substrate). Every smell is paired with a build-time detection mechanism (an architectural fitness function).

## Boundary and Encapsulation (BE)

**BE1: Encapsulation Leakage** (transformed). A module re-exports or exposes internal types, or consumers import them directly, bypassing the public contract. *Consequence:* the provider's internal model is frozen by hidden consumers. *Detection:* public-surface test plus boundary lint forbidding cross-module references outside the declared API.

**BE2: Implicit Wiring** (transformed). Modules are coupled through framework mechanisms (DI containers, component scanning, auto-configuration) instead of declared dependencies. *Consequence:* coupling invisible to static analysis; modules fail to load in isolation. *Detection:* composition-root audit and a module-isolation load test.

**BE3: Shared Utility Creep** (transformed). A shared package drifts from domain-neutral primitives to cross-module domain logic. *Consequence:* modules couple through a hidden shared layer. *Detection:* dependency-graph rule constraining the contents and fan-in of shared packages.

## Structural Coupling (SC)

**SC1: Cyclic Module Dependency** (inherited). A dependency cycle among modules, possibly indirect. *Consequence:* independent testing and extraction become impossible. *Detection:* cycle check over the module dependency graph (blocking gate).

**SC2: Modular Monolith in Name Only** (specific). Modules are declared but coupling is pervasive, so the declared structure does not constrain change; the in-process mirror of the distributed monolith. *Detection:* aggregate boundary-violation count and change-coupling across declared modules above threshold.

**SC3: Over-Fragmentation** (inherited). The domain is sliced into modules too small to fulfill a business operation independently. *Consequence:* routine workflows require constant cross-module calls. *Detection:* cross-module call frequency per business workflow.

**SC4: God Module (Mega-Module)** (inherited). A single module accretes many unrelated responsibilities, the coarse-grained counterpart of over-fragmentation. *Consequence:* low cohesion, a wide change surface, resistance to isolated testing or extraction. *Detection:* per-module size, responsibility, and inbound-dependency (fan-in) metrics above threshold.

## Data and Communication (DC)

**DC1: Cross-Module Schema Access** (transformed). A module queries another module's tables directly. The single database is by design, so the smell is unbounded cross-schema access, not sharing per se. *Consequence:* a schema refactoring in the owner silently breaks the consumer. *Detection:* per-module schema isolation plus static analysis of query targets.

**DC2: Synchronous Call Chain** (transformed). A workflow chains modules through blocking in-process calls. *Consequence:* latency and failure propagate along the chain, which becomes an extraction blocker once a hop crosses the network. *Detection:* synchronous-to-asynchronous call ratio per workflow above threshold.

**DC3: Cross-Module Transaction Entanglement** (transformed). A single database transaction spans multiple modules. *Consequence:* partial failure is impossible in-process but becomes the default after extraction, so the transaction masks the failure modes the team will face. *Detection:* transaction-boundary analysis; presence of a saga or compensation for any multi-module operation.

## Evolvability (EV)

**EV1: Leaky Public Contract** (transformed). A module's published interface or event payload mirrors its storage schema rather than domain concepts. *Consequence:* storage changes break consumers though no business rule changed. *Detection:* contract-versus-schema drift check at the module API.

**EV2: Public Surface Bloat** (specific). The module's exported surface grows monotonically, each export becoming an external obligation. *Consequence:* the module becomes unchangeable by accretion of consumers. *Detection:* trend in export count and contract-stability metric across releases.

## Mapping summary

| ID | Smell | Microservices counterpart | Relation |
|----|-------|---------------------------|----------|
| BE1 | Encapsulation Leakage | Hardcoded endpoint / No API-gateway | transformed |
| BE2 | Implicit Wiring | (DI anti-patterns) | transformed |
| BE3 | Shared Utility Creep | Shared libraries / Wrong cuts | transformed |
| SC1 | Cyclic Module Dependency | Cyclic dependency / Knot service | inherited |
| SC2 | Modular Monolith in Name Only | Distributed monolith (absent from the 58) | specific |
| SC3 | Over-Fragmentation | Microservice greedy / Nano-service / Sand pile | inherited |
| SC4 | God Module | Mega service / God object | inherited |
| DC1 | Cross-Module Schema Access | Data service / Shared persistency | transformed |
| DC2 | Synchronous Call Chain | Service chain / Chatty service | transformed |
| DC3 | Cross-Module Transaction Entanglement | Transactional integration | transformed |
| EV1 | Leaky Public Contract | leaky payload; cf. Wrong cuts | transformed |
| EV2 | Public Surface Bloat | (none; interface accretion) | specific |
