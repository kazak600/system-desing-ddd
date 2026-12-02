# 2.9 Architecture styles: layered, hexagonal, clean

> Module 2 · 50 min · Previous: [2.8](08-repositories-persistence-ignorance.md) · Next: [2.10 Modular monolith](10-modular-monolith.md)

## Done when you can

- Draw the package structure of one capstone context in hexagonal style and show the direction of every dependency.
- Explain why the domain package must not import the database driver.
- Explain when a simple layered or CRUD structure is the better choice.

---

## What "architecture style" means inside one context

Module 1 was about boundaries *between* contexts. This chapter is about the structure *inside one* context: how its code is divided into parts and **which parts may depend on which**. The answer has a large effect on whether the domain model can stay clean ([2.8](08-repositories-persistence-ignorance.md)), be tested without infrastructure ([2.11](11-testing-domain-logic.md)), and survive a change of database, web framework or message broker.

The three styles in this chapter are variations on one idea, and they differ mostly in vocabulary:

- **Layered architecture:** horizontal layers with a fixed direction of calls.
- **Hexagonal architecture / ports and adapters:** the application in the middle, technology on the outside, connected through interfaces.
- **Clean architecture** (and its relative, **onion architecture**): concentric rings with one rule about dependencies.

---

## Layered architecture

The classic arrangement: **presentation → business logic → data access**. Each layer calls the one below it.

```
┌──────────────────────┐
│ Presentation (HTTP)  │
├──────────────────────┤
│ Business logic       │
├──────────────────────┤
│ Data access (SQL)    │   ← business logic depends on this
└──────────────────────┘
```

- **Strengths:** simple, familiar, little ceremony. It fits CRUD and Transaction Scripts well ([2.1](01-choosing-a-modeling-approach.md)).
- **The flaw for rich domains:** the business layer **depends on the data layer**. The domain code ends up calling SQL helpers, holding ORM types and being shaped by the schema. You can't test the rules without the database, and the persistence technology leaks upward. That's the mechanism behind the anemic model and the "model is the schema" failure.

A variant, **layered with dependency inversion**, lets the business layer own the interface that the data layer implements, which turns it into the architecture below.

---

## Hexagonal architecture (ports and adapters)

Alistair Cockburn's pattern (published 2005). His stated intent, paraphrased: let an application be driven equally by users, programs, automated tests or batch scripts, and be developed and tested in isolation from its run-time devices and databases.

The vocabulary:

- **Application (the hexagon):** the domain model and use cases. It contains the business, and knows nothing about HTTP, SQL or message brokers.
- **Port:** a point where the application talks to the outside, **defined by the purpose of the conversation**, as an interface. For example "place a reservation" or "store rentals".
- **Adapter:** technology-specific code that converts between a port's interface and the outside world's signals (an HTTP handler, a Postgres repository).
- **Primary (driving) side:** the outside *drives* the application: a web request, a CLI command, a test. Primary adapters call **inbound ports** (the application's use cases).
- **Secondary (driven) side:** the application *drives* the outside: a database, a payment provider, a message broker. Secondary adapters **implement outbound ports** that the application defines.

```mermaid
flowchart LR
  subgraph Primary["Primary (driving) adapters"]
    HTTP["HTTP handler"]
    CLI["CLI / tests"]
    MSG["Message consumer"]
  end
  subgraph App["Application hexagon"]
    UC["Use cases (application services)"]
    DOM["Domain model"]
    OP["Outbound ports (traits)"]
  end
  subgraph Secondary["Secondary (driven) adapters"]
    PG["Postgres repository"]
    PAY["Payment provider client"]
    BUS["Event publisher"]
  end
  HTTP --> UC
  CLI --> UC
  MSG --> UC
  UC --> DOM
  UC --> OP
  PG -. "implements" .-> OP
  PAY -. "implements" .-> OP
  BUS -. "implements" .-> OP
```

**The decisive detail:** on the secondary side the arrow of *control* goes outward (the application calls the database), but the arrow of **source-code dependency** goes **inward** (the Postgres adapter depends on the port trait, which the application owns). That reversal is **dependency inversion**, and it's the point of the whole style.

Why it matters:

- **The domain is testable alone.** In tests, swap the Postgres adapter for an in-memory one that implements the same trait ([2.8](08-repositories-persistence-ignorance.md)).
- **Technology is replaceable.** Switching from REST to gRPC, or from Postgres to another store, touches adapters only.
- **It documents the dependencies.** You can see on one page what the context needs from the world: its outbound ports.

---

## Clean architecture and onion architecture

Robert C. Martin's **clean architecture** (and Jeffrey Palermo's earlier **onion architecture**) draw the same idea as concentric rings: entities (the domain) in the centre, then use cases, then interface adapters, then frameworks and drivers on the outside. They share one rule:

> **The dependency rule:** source-code dependencies point only **inward**. Nothing in an inner ring knows anything about an outer ring.

| Concept | Layered | Hexagonal | Clean / onion |
|---|---|---|---|
| Business rules | Business layer | Domain model inside the hexagon | Entities |
| Use-case orchestration | Often inside the business layer | Application services (inbound ports) | Use cases |
| Technology | Presentation and data layers | Adapters | Interface adapters, frameworks and drivers |
| Dependency direction | Downward (business → data) | Inward, using ports | Inward |
| Interface owned by | The lower layer | The application | The inner ring |

**How they relate:** hexagonal says *"separate the application from technology with ports and adapters"*; clean/onion adds *"organize the inside into rings as well, and enforce the inward direction everywhere"*; layered with dependency inversion is the same shape drawn as stripes. In practice, a DDD context today is "hexagonal-ish with a clean-style rule". Don't spend energy on vocabulary arguments. Spend it on the **direction of the dependencies**.

[LDDD] (the chapter on architectural patterns) links these choices to the modeling approach. As that book presents it, Transaction Script and Active Record go naturally with a **layered** structure; a Domain Model goes with **ports and adapters**; and an event-sourced model goes with CQRS. Treat this as the usual pairing, not a law.

---

## The package structure of a hexagonal context in Rust

For Kestrel's Rental Operations. Rust gives you two tools for structure: **modules** (inside a crate) and **crates** (compilation units with explicit dependencies).

### Option 1: one crate, modules by layer

```
crates/rental_ops/
  Cargo.toml
  src/
    lib.rs            ← the context's public interface
    domain/           ← Rental, Car, Money use, RentalEvent, UpgradePolicy   (no I/O)
      mod.rs
      rental.rs
      car.rs
      events.rs
    application/      ← use cases: PickUpCar, RecordReturn; PORTS (traits)
      mod.rs
      pick_up_car.rs
      ports.rs        ← RentalRepository, CarLookup, EventPublisher
    adapters/         ← implementations of ports and drivers
      http.rs         ← primary: HTTP handlers call application
      postgres.rs     ← secondary: implements RentalRepository
      memory.rs       ← secondary: in-memory repository for tests
```

Dependency rules, inside the crate:

- `domain` imports nothing from `application` or `adapters`.
- `application` imports `domain`; **defines** the traits in `ports.rs`.
- `adapters` import `application` (to implement its traits) and `domain`.
- A single *composition root* (`main.rs` of the app crate) wires adapters into use cases.

The weakness: **modules in one crate can import each other freely.** Nothing stops a developer from writing `use crate::adapters::postgres` inside `domain`. You rely on review and discipline, or a test that scans imports.

### Option 2: crates per layer (enforced by Cargo)

```
crates/
  rental_ops_domain/       ← depends on: nothing (std only)
  rental_ops_app/          ← depends on: rental_ops_domain      (use cases + port traits)
  rental_ops_postgres/     ← depends on: rental_ops_app, rental_ops_domain, sqlx
  rental_ops_http/         ← depends on: rental_ops_app, axum
  app/ (binary)            ← depends on all: the composition root
```

```
app ──► rental_ops_http ──► rental_ops_app ──► rental_ops_domain
 │                              ▲
 └─► rental_ops_postgres ───────┘ (implements the traits that rental_ops_app defines)
```

Now **the compiler and Cargo enforce the rule**: `rental_ops_domain` doesn't list `sqlx` in its `Cargo.toml`, so `use sqlx::...` in the domain fails to compile, and `cargo tree -p rental_ops_domain` shows an empty dependency list that you can check in CI. Cargo also **rejects dependency cycles** between crates: if the domain tried to depend on the adapter that depends on it, the build fails with `cyclic package dependency`.

The cost: more crates and more `Cargo.toml` files, and some friction (a `pub(crate)` item in the domain is not visible to the adapter crate that needs to rehydrate aggregates, so you provide a deliberate public function, see [2.8](08-repositories-persistence-ignorance.md)).

**A reasonable compromise** for this course: **one crate per bounded context** with modules by layer (Option 1) for contexts that are simple, and **separate crates for the domain** of your core context (Option 2's `domain` crate) so that the most important rule is compiler-checked. Capstone 2 asks for exactly this.

---

## Why the domain must not import the database driver

This is the second "Done when you can" line.

1. **Testability and speed.** Domain tests with a database driver in the dependency graph tend to acquire a database. Without it, they run in milliseconds, anywhere, deterministically ([2.11](11-testing-domain-logic.md)).
2. **The model should follow the business, not the schema.** A domain type decorated for a driver (`#[derive(sqlx::FromRow)]`, column names, nullable fields because the table has them) starts being shaped by the table. Over time the model becomes the schema ([2.1](01-choosing-a-modeling-approach.md): Active Record's failure mode).
3. **Replaceability and evolution.** A different database, a split into services, or storing the aggregate as events later shouldn't require touching business rules.
4. **Invariants should not be bypassable.** With a driver at hand, a "quick" `UPDATE` inside a domain method skips the aggregate's rules and the version check.
5. **Dependency direction is a design signal.** If the core must be recompiled whenever a driver upgrades, the core is not stable; the stable part should not depend on the volatile part.
6. **Cost of change.** Technology changes faster than business rules. Putting the volatile dependency at the edge puts the cost of change at the edge.

**Serialization derives.** A related question is whether domain structs may derive `serde::Serialize`. A serialization library isn't a database driver, but a derive couples the *shape* of the model to a format, and storage or wire formats outlive the model. A defensible rule: no format derives on domain types; map to dedicated record/DTO types in adapters. Where a team decides otherwise for pragmatism, write it in an ADR, not by accident.

---

## When layered or CRUD is better

This is the third "Done when you can" line. Hexagonal costs something:

- **More types and mapping code:** a domain struct, a record struct and a DTO for what could be one struct.
- **More indirection:** a trait, an adapter and a composition root for a database call you'll never swap.
- **A learning curve** for people new to the project.

These costs pay off when the **domain logic is complex and changing** ([2.1](01-choosing-a-modeling-approach.md)). Where it isn't, choose the simpler structure:

| Situation | Better structure |
|---|---|
| A supporting context that is mostly forms and tables (Kestrel's Customer Profile, Damage Claims today) | Layered or plain CRUD: handlers calling queries |
| A Transaction Script that reads, computes and writes (Billing's invoice run) | A function over a connection; maybe a thin module split |
| A thin integration over a vendor (Payments behind an ACL) | An adapter module plus a small translation; hexagonal ceremony around it adds little |
| An internal admin tool used by five people | CRUD, and get on with it |
| A prototype whose domain you don't understand yet | Keep it simple; extract the model when rules emerge |

**Step up when the signs appear:** rules are duplicated across handlers; tests need a database to check a business rule; a change in one rule requires editing many files; two features keep breaking each other. At that point move the logic into a domain module and introduce ports where you need to fake something. Because even a CRUD context can be structured as `handlers → queries`, you can take this step without a rewrite.

---

## How these styles fail in practice

- **Hexagonal in name only:** folders called `domain`, `application`, `infrastructure`, but `domain` imports the ORM, so the rule is decorative.
- **A trait for everything:** a port for every struct "for testability", producing a maze of single-implementation interfaces. Ports belong at **boundaries to the outside world**, not between your own classes.
- **Anemic domain behind a clean façade:** perfect layers, empty model ([2.6](06-domain-and-application-services.md)).
- **Leaky adapters:** a port returns a database row type or an HTTP status code, so the "inside" learns about the outside.
- **Framework in the middle:** a web framework's request type used in use cases.
- **Layers as teams:** one team per layer, so every feature crosses all teams. Organise by business capability (context), then by layer inside.
- **Using the style as a goal.** The purpose is a testable, changeable domain. If a diagram looks right but the domain can't be tested without a database, the style isn't working.

---

## Common misconceptions

- **"Hexagonal architecture is about having six sides."** The hexagon is a drawing convention; there is no required number of ports.
- **"Clean architecture and hexagonal are different things."** They express the same dependency rule in different vocabularies.
- **"The domain layer is at the bottom."** In layered thinking it sits above data access. In hexagonal/clean thinking it sits in the **centre** and depends on nothing.
- **"Ports are for swapping databases."** The main benefit is testability and isolation. Swapping a database is rare.
- **"Every context needs the full structure."** Use the cheapest structure that protects your rules.

---

## Try it (10 min)

Kestrel's Quoting context (core) has: a pricing model, an HTTP API for search, a consumer for `DemandForecastUpdated` events, a PostgreSQL store for rate plans, and a Redis price cache.

1. List its inbound ports and its outbound ports.
2. Draw the crate structure and the direction of every dependency.
3. Where do the Redis client and the Postgres driver appear in the dependency graph?
4. What would you fake in a unit test of the pricing rules?

---

## Apply it at work

- Draw your main service's dependencies at the module level. Does the domain depend on the database or framework types? Where is the first import that violates the rule?
- Find a context that is really CRUD but has hexagonal ceremony around it. What does the structure cost per feature?
- Pick one outbound dependency (payment, email, cache). Is there a port, or do use cases call the client directly?

---

## Self-test

**1. *Practice:* Draw the package structure of one capstone context in hexagonal style and show the direction of every dependency.**

<details>
<summary>What a good answer contains</summary>

- A diagram or tree with domain, application (use cases and port traits), and adapters (primary and secondary), plus a composition root.
- Arrows for every dependency, with all source-code dependencies pointing inward to the domain, including the secondary adapters pointing at the application's port traits.
- Port traits defined on the inside; implementations on the outside; an in-memory adapter for tests.
- A statement of whether you enforce the rule with crates (`domain` has no external dependencies in `Cargo.toml`) or only by convention, and how you would detect a violation (`cargo tree`, a CI check).
- At least one place where you deliberately did not add a port, with the reason.

</details>

**2. Why must the domain not import the database driver?**

<details>
<summary>Model answer</summary>

It keeps domain tests fast and database-free, stops the schema from shaping the model, makes technology replaceable at the edge, prevents rules from being bypassed by direct SQL, and puts the volatile dependency on the outside so that the stable business core doesn't change when a driver does. In Rust it is enforceable: the domain crate doesn't list the driver in `Cargo.toml`, so the import cannot compile.

</details>

**3. When is a simple layered or CRUD structure the better choice?**

<details>
<summary>Model answer</summary>

When the logic is simple (forms and tables, Transaction Scripts, thin integrations, internal tools, prototypes), because the mapping and indirection of hexagonal cost more than they return. Step up when rules get duplicated, tests need a database to check business rules, or changes ripple across files. A CRUD structure can be refactored into a domain module later without a rewrite.

</details>

**4. On the secondary side, control flows outward but the source-code dependency points inward. Explain.**

<details>
<summary>Model answer</summary>

At run time the application calls the repository, which calls the database (control goes outward). But the repository trait is defined by the application, and the Postgres adapter implements it, so the adapter's source code depends on the application, not the reverse. This is dependency inversion: the inner layer owns the interface, the outer layer conforms to it.

</details>

---

## Go deeper

- Alistair Cockburn, "Hexagonal architecture" (alistair.cockburn.us). *Why:* the original statement of intent and the primary/secondary distinction. A short read.
- [LDDD] Chapter 8 ("Architectural Patterns"). *Why:* matches each modeling approach to an architecture, with trade-offs.
- [IDDD] Vernon, "Architecture". *Optional:* layers, hexagonal, and CQRS in DDD terms.
- Robert C. Martin, "The Clean Architecture" (blog post) and Jeffrey Palermo's "The Onion Architecture". *Optional:* the dependency rule in the authors' words.
