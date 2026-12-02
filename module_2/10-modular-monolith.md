# 2.10 Modular monolith

> Module 2 · 45 min · Previous: [2.9](09-architecture-styles.md) · Next: [2.11 Testing domain logic](11-testing-domain-logic.md)

## Done when you can

- Explain the advantages of a modular monolith over microservices for a new product.
- Show how Rust's visibility rules and crate boundaries prevent one module from reaching into another.
- Explain what makes a modular monolith easy to split later.

---

## What it is

A **modular monolith** is **one deployable unit** (one process, one release) whose code is divided into **modules aligned with bounded contexts** ([1.8](../module_1/08-bounded-contexts.md)), with boundaries enforced strictly enough that each module could, in principle, become a separate service.

It's not a ball of mud with folders, and it's not microservices in one process. Its properties:

1. **Modules map to bounded contexts.** Quoting, Reservations, Rental Operations, Billing and so on: your Module 1 boundaries.
2. **Each module has a small, explicit public interface.** Everything else is hidden.
3. **Each module owns its data.** Its tables are private. Nobody else reads or writes them.
4. **Modules communicate only through the public interfaces or through events**, not by reaching into each other's internals or database tables.
5. **One deployment, one process,** and typically one database server, with a separate schema per module.

Kamil Grzybek's widely cited sample ("Modular Monolith with DDD") demonstrates these ideas in .NET: in his example, modules communicate asynchronously through events, each module has its own data and its own public interface, and "only required types" are public, so each module is highly encapsulated. The principles carry over to any language.

---

## Why start here: advantages over microservices for a new product

This is the first "Done when you can" line.

Martin Fowler's "MonolithFirst" argues, in short: most successful microservice systems started as a monolith that grew too big and was then split; many systems built as microservices from the start ended up in serious trouble. Two reasons, both about early-stage uncertainty:

- **The "microservice premium".** Microservices cost extra: a network between every pair of parts, deployment and monitoring for each service, distributed failure handling, data consistency across services. That cost slows a team down, and it's only worth paying when the system is complex enough to need it.
- **Boundaries are hard to get right early.** Services need *stable* boundaries (bounded contexts), but at the start you don't yet know where they belong. **Refactoring across services is much harder than refactoring inside a monolith.** A module boundary that turns out wrong costs an afternoon of moving code; a service boundary that turns out wrong costs a migration.

His advice: build a modular monolith first and peel off services later, where there is a real reason. He calls the evidence tentative, and the choice is a judgment, not a law.

Concrete benefits, in Kestrel terms:

| Concern | Modular monolith | Microservices from day one |
|---|---|---|
| A call from Reservations to Quoting | A function call: nanoseconds, same transaction scope available, never fails by network | An HTTP/gRPC call: milliseconds, timeouts, retries, partial failure (10.1 later) |
| Refactoring a boundary | Move code between crates; the compiler finds all the breakages | Cross-service API and data migration, versioned contracts |
| Deploy | One artifact, one pipeline | N pipelines, N versions in production, compatibility matrix |
| Local development | `cargo run`, one process | Docker Compose with N services and brokers |
| Debugging | One stack trace, one debugger | Distributed tracing needed (10.6 later) |
| Data consistency | One database: ACID available *inside* a module; across modules, still avoid it | Eventual consistency everywhere, sagas, idempotency |
| Operations | One thing to monitor | A fleet |
| Team autonomy and independent scaling | Limited: shared release, shared failure domain | Real, if the boundaries are right |

**What a modular monolith does not give you:** independent scaling (a hot Quoting module scales with everything else), independent deployment (one bad release affects all), fault isolation (a panic in a module crashes the process, unless you contain it), and language/technology freedom per module. Move to services when those limits actually hurt (5.6 later: "Microservices: when and when not").

**The failure mode of modular monoliths:** boundaries erode. Without enforcement, a "quick" direct call or a join across module tables slips in, and within a year it is a ball of mud with a nice directory layout. Enforcement is the entire topic of the next section.

---

## Enforcing module boundaries in Rust

Go has the `internal/` directory convention. Rust has a stronger toolkit, because the compiler enforces **visibility** and **dependencies**.

### 1. A crate per module

Make each bounded context a **crate in a Cargo workspace**:

```
kestrel/
  Cargo.toml            ← [workspace] members = [...]
  crates/
    quoting/
    reservations/
    rental_ops/
    billing/
    app/                ← the binary: the composition root that wires modules together
```

A crate can only use another crate that is listed in its own `Cargo.toml`. That makes every inter-module dependency **explicit, reviewable and greppable**.

### 2. A public API through `lib.rs`

Inside a crate, items are private by default. Only what you mark `pub` *and* make reachable from the crate root is visible outside:

```rust
// crates/quoting/src/lib.rs
mod domain {                                  // private module: invisible to other crates
    pub struct Quote { pub(crate) price_minor: i64 }
    impl Quote { pub fn new(p: i64) -> Self { Quote { price_minor: p } } }
}
// The context's public API: only what is re-exported here is visible outside.
pub use domain::Quote;
pub fn price_of(q: &Quote) -> i64 { q.price_minor }
pub(crate) fn internal_helper() {}            // visible inside this crate only
```

Visibility levels (Rust Reference, "Visibility and privacy"): private (the default: the current module and its children), `pub(super)` (the parent module), `pub(crate)` (anywhere in the current crate) and `pub` (everywhere the item is reachable). Use the narrowest one that works. The rule of thumb for modules-as-contexts: **`pub` only for what other contexts may use; `pub(crate)` for everything the context's own layers share.**

### 3. What the compiler says when someone reaches in

These are actual compiler messages from a three-crate experiment (`quoting`, `reservations`, `rental_ops`), where each case shows one way to cross a boundary and what stopped it.

**Reaching into a private module of another crate:**

```text
error[E0603]: module `domain` is private
 --> crates/reservations/src/lib.rs:3:32
```

**Reading a field that isn't part of the public API** (`price_minor` is `pub(crate)`):

```text
error[E0616]: field `price_minor` of struct `Quote` is private
 --> crates/reservations/src/lib.rs:3:54
```

**Calling a `pub(crate)` function from another crate:**

```text
error[E0603]: function `internal_helper` is private
 --> crates/reservations/src/lib.rs:3:26
```

**Using a crate that was never declared as a dependency** (`rental_ops` doesn't list `quoting` in its `Cargo.toml`):

```text
error[E0433]: cannot find module or crate `quoting` in this scope
  = help: if you wanted to use a crate named `quoting`, use `cargo add quoting` to add it to your `Cargo.toml`
```

**Making two modules depend on each other** (a cycle: `quoting` → `reservations` → `quoting`):

```text
error: cyclic package dependency: package `quoting v0.1.0 (...)` depends on itself. Cycle:
```

Reading the results: **privacy stops reaching into internals; Cargo's dependency list stops unwanted coupling; and cycles are impossible.** That's the Rust answer to the roadmap's "show how `internal/` prevents one module from reaching into another", and it's stricter, because Go's `internal/` only restricts *where* a package may be imported from, while Rust additionally controls **what** a crate exposes (`pub`) and **whether** a crate is a dependency at all.

### 4. What the compiler cannot enforce

- **Misuse of the public API.** If `quoting` exposes `pub fn everything(&mut State)`, any context can call it. Design a *narrow* API: a few use-case functions and read-only queries.
- **A growing dependency graph.** Crate A may legally list crates B, C, D, E. Whether that's good design is a review question. Add a **check in CI** that inspects `cargo metadata` or `cargo tree` and fails when a forbidden edge appears (for example "no module may depend on `billing` except `app`"). This is an *architecture fitness function* (Module 13.6).
- **Database coupling.** A SQL join between `reservations.reservations` and `quoting.rate_plans` compiles and runs, and silently destroys the boundary. See "data ownership" below.
- **Shared types.** A `shared` crate that every module uses becomes a Shared Kernel and then a dumping ground ([1.9](../module_1/09-context-mapping.md)). Keep it tiny: ids and primitives, not domain concepts.

---

## How modules communicate

Two mechanisms, as in Grzybek's sample:

**1. Through the public interface (synchronous, in-process).** A module exposes a few operations other modules may call:

```rust
// crates/quoting/src/lib.rs — the module's published interface (sketch)
pub trait QuotingApi {
    fn get_quote(&self, req: QuoteRequest) -> Result<QuoteView, QuoteError>;
}
```

- **Use for queries and for commands that need an immediate answer.** Reservations asks Quoting for a price.
- **Pass and return plain, owned data** (`QuoteRequest`, `QuoteView`), not your aggregates, so the callee's model doesn't leak. This is the in-process equivalent of an Open Host Service with a Published Language ([1.9](../module_1/09-context-mapping.md)).
- **Inject the interface** (as a trait) into the consumer at the composition root. The consumer depends on the *trait*, and in tests you fake it. Later, the real implementation can be an HTTP client with no change in the consumer.

**2. Through events (in-process integration events).** A module publishes **integration events** ([2.7](07-domain-events.md)) that other modules subscribe to. Reservations publishes `ReservationConfirmed`; Rental Operations reacts and prepares for pickup.

- **Use for reactions and for data that other modules need to keep a local copy of**, so they don't have to call you at request time.
- **In-process delivery** can start as a simple dispatcher after commit, later move to an outbox plus a message broker (Module 9) without changing the shape.
- **A trade-off to decide consciously:** calls are simple and immediate but couple availability and latency; events decouple but make things eventually consistent and harder to follow (5.1 later).

**What is forbidden:** reading another module's tables, calling its internal types, sharing its aggregates, or sharing a database transaction across two modules. A transaction spanning modules is the most tempting leak: it works in a monolith and makes a later split a rewrite.

---

## Data ownership

- **One schema per module**, with database roles that can only access their own schema. If the `quoting` role can't `SELECT` from `reservations.*`, the database enforces the boundary where the compiler can't.
- **No foreign keys across schemas.** References across modules are plain ids ([2.4](04-aggregates-consistency-boundaries.md)).
- **No cross-schema joins in application code.** If Reservations needs rates, it asks Quoting, or keeps its own copy built from events.
- **Reporting queries** that span modules are a legitimate need. Serve them from a read model or a reporting schema fed by events, not by reaching into module tables.
- **Migrations are per module** and owned by that module's team.

This discipline is what makes the later split possible: moving a module's schema to its own database is a deployment change, not a data-model change.

---

## What makes a modular monolith easy to split later

This is the third "Done when you can" line. Splitting a module into a service is cheap when these hold:

1. **A narrow, explicit public interface.** The set of calls other modules make is small and known. That becomes the service's API.
2. **Plain data across the boundary.** No shared domain objects, only DTOs and ids, which can be serialized.
3. **Events with their own versioned schemas** ([2.7](07-domain-events.md)). They already work over a broker.
4. **Own data, no cross-module joins or transactions.** The schema can move; nothing joins across it.
5. **Dependencies injected, not constructed.** Replacing the in-process implementation of `QuotingApi` with an HTTP client is a change in the composition root only.
6. **No shared mutable state** (statics, global caches) between modules.
7. **Failure semantics already considered.** If every cross-module call is written as though it could fail or be slow (returns `Result`, has a timeout in the design), the move to a network adds little new.
8. **Clear ownership:** one team per module, so a service can follow the team (13.1 later: Conway's law).

Conversely, the **signs that a split will hurt**: modules that call each other in both directions (cycles, forbidden here by Cargo, which is a feature), cross-schema joins, a shared "common" crate full of domain types, and transactions across modules.

The **cost model of extraction** (Capstone 5 will do it): move the crate's public API behind HTTP/gRPC, give it its own deployment and database, replace the in-process calls with clients, replace the in-process event bus with a broker and an outbox. If the monolith was disciplined, these are mechanical steps.

---

## Trade-offs and failure modes

- **Rust-specific costs:** many crates mean a longer first build and more `Cargo.toml` files, though incremental builds and parallel crate compilation are good. Don't create a crate per tiny concept; one crate per bounded context is the right grain.
- **One failure domain:** a panic, a memory leak or an infinite loop in one module affects all. Mitigate with `Result` instead of panics in domain code, timeouts on I/O, and catching panics at the request boundary.
- **One scaling unit:** you scale the whole process. For most products this is fine for a long time; see Module 4.3.
- **Erosion:** the dominant risk. Counter with crate boundaries, schema permissions, a CI dependency check and code review of every new cross-module call.
- **Premature modularity:** twenty modules for a product with one team and three bounded contexts' worth of knowledge. Start with the contexts you identified in Module 1, merge when in doubt ([1.8](../module_1/08-bounded-contexts.md): wider first).

---

## Common misconceptions

- **"Modular monolith is a stepping stone I'm embarrassed about."** For most new products it's the right *destination* for years.
- **"It's just folders."** Without enforced visibility, dependency rules and data ownership, it is folders.
- **"We need a message broker for modules to be decoupled."** In-process events and well-designed interfaces decouple code. A broker is for decoupling processes.
- **"One database means shared tables."** One database *server* with a schema per module is fine. One shared schema that every module reads is not.
- **"We can enforce boundaries by convention."** Conventions erode under deadline pressure; compilers and CI don't.

---

## Try it (10 min)

Kestrel's Billing needs, at the end of a rental, the rental's closing time and charges from Rental Operations, and the corporate account's negotiated rate from Customer Profile.

1. For each, choose: call through a public interface, or subscribe to an event and keep a local copy. Justify it.
2. Sketch the public interface of Rental Operations that Billing is allowed to depend on (three items at most).
3. Which database access is forbidden, and what would stop it?

---

## Apply it at work

- If your system is a monolith, find the module boundary that is the most violated. What import or join crosses it, and what would make it impossible?
- If your system is microservices, find two services that always deploy together or call each other synchronously in both directions. Would a module with a clean API have been enough?
- Which of your cross-module calls would you be unable to turn into a network call today, and why?

---

## Self-test

**1. Explain the advantages of a modular monolith over microservices for a new product.**

<details>
<summary>Model answer</summary>

Early on, boundaries are uncertain, and refactoring a boundary is far cheaper inside one codebase than across services with their own deployments, data and contracts. Microservices carry a premium (network failures, distributed consistency, per-service pipelines and operations) that slows a young team before it's justified. A modular monolith gives in-process calls, one deployment and one stack trace, while still enforcing module boundaries, so services can be extracted later for real reasons such as independent scaling or team autonomy. It doesn't provide independent scaling, deployment or fault isolation, so the choice is a judgment.

</details>

**2. *Practice:* Show how Rust's visibility rules and crate boundaries prevent one module from reaching into another.**

<details>
<summary>What a good answer contains</summary>

- A workspace of at least three crates with an explicit public API in each `lib.rs` (private modules, selective `pub use`).
- Reproduced compiler errors for at least three violations: reaching into a private module, using a `pub(crate)` item from another crate, and using an undeclared dependency. Keep the messages in your notes.
- A sentence on the strictness gap versus Go's `internal/` (it controls *what* is exposed and *whether* a dependency exists, and cycles are rejected).
- An honest list of what the compiler can't enforce (API breadth, graph growth, database access) and how you cover each (narrow API, a CI dependency check, schema permissions).

</details>

**3. What makes a modular monolith easy to split later?**

<details>
<summary>Model answer</summary>

A narrow public interface, plain data across the boundary, events with versioned schemas, data owned by the module (no cross-module joins or transactions), injected dependencies, no shared mutable state, cross-module calls designed to fail, and one team per module. Then extraction is mechanical: put the API behind a network, give the module its own database, and replace in-process calls and events with clients and a broker.

</details>

**4. Why is a cross-module database transaction the most dangerous shortcut?**

<details>
<summary>Model answer</summary>

It works perfectly in a monolith, so it's tempting, but it silently couples two modules' data and lifecycles. Once they're separated into services, the transaction can't exist, so the code must be redesigned with events or sagas. Modules that never shared a transaction are already designed for eventual consistency.

</details>

**5. Where is the Rust boundary enforcement weakest?**

<details>
<summary>Model answer</summary>

At the database (a join across schemas compiles and runs), in a wide public API that exposes too much, and in graph growth where a crate legally depends on many others. Cover them with schema-level permissions, deliberately narrow interfaces and a CI check on the dependency graph.

</details>

---

## Go deeper

- [MF] Martin Fowler, "MonolithFirst" and "MicroservicePremium" (bliki). *Why:* the argument in 5 minutes each.
- Kamil Grzybek, "Modular Monolith with DDD" (GitHub: kgrzybek/modular-monolith-with-ddd) and his blog series on modular monoliths. *Why:* a full worked example of module APIs, events and data ownership (in .NET, but the design transfers).
- Rust Reference, "Visibility and privacy". *Why:* the precise rules for `pub(crate)`, `pub(super)` and friends.
- The Cargo Book on workspaces. *Optional:* how workspaces share a lockfile and target directory.
