# Capstone 2 — Modular monolith skeleton

> Module 2 practice · 4–6 hours, in two or three sessions · Rust · No database yet

## The task (from the roadmap)

Create the Rust modular monolith: one module per bounded context from Capstone 1, hexagonal structure inside the core context, a `Money` value object, an `Order` aggregate with invariants and a state machine, domain events collected in the aggregate, in-memory repositories, full table-driven tests. Write your first ADR (architecture decision record) explaining the module structure.


---

## What this builds on and what comes next

**Depends on Capstone 1.** You need these files from `docs/strategic/`: the business premise, the subdomain classification (to decide how rich each context's model is, [2.1](01-choosing-a-modeling-approach.md)), the bounded contexts with their purposes, the glossaries (these become type and method names), the context map (it decides which crates may depend on which) and the Bounded Context Canvas of the core context (its business decisions become invariants). If Capstone 1 left a context vague, fix it now, because a vague purpose becomes a vague crate.

**What later capstones need from this one:**

| Later step | What it needs from your skeleton |
|---|---|
| Capstone 3 (PostgreSQL) | Repository **traits** that a Postgres adapter can implement; a `version` on every aggregate root; the in-memory tests reused as a contract |
| Capstone 4 (HTTP API) | Use-case functions callable from a handler; typed errors that map to status codes; a composition root |
| Capstone 5 (extract Payments) | Payments as a crate with a narrow public API and its own data; no other crate reaching into its internals |
| Capstone 9 (events and sagas) | Domain events and a separate integration-event type; handlers that are idempotent |

---

## Rules of the exercise

- **You write the code; Claude reviews it.** Ask for review, not for the solution. A prompt for that is at the end.
- **Language: Rust, edition of your toolchain's default, standard library plus at most:** a UUID or ID generator crate, `thiserror` (optional) and a test helper like `rstest` (optional). No database driver and no web framework in this capstone.
- **No `unwrap()`/`expect()` in domain or application code** outside tests.
- **No `f32`/`f64` for money.**
- Keep a `docs/adr/` folder and a `notes/` folder with one short note per chapter, as the study method suggests.

---

## Suggested layout

Adapt it to *your* contexts from Capstone 1:

```
shopflow/
  Cargo.toml                    ← [workspace]
  docs/
    strategic/                  ← Capstone 1
    adr/
      0001-module-structure.md  ← written in step 8
  crates/
    <core>_domain/              ← your core context's domain: no external dependencies
    <core>_app/                 ← use cases + port traits; depends on <core>_domain
    <core>_memory/              ← in-memory adapters; depends on <core>_app
    <context_b>/                ← a simpler context: one crate, modules by layer
    <context_c>/
    shared_kernel/              ← only if you decided on a Shared Kernel in Capstone 1; keep it tiny
    app/                        ← binary: the composition root that wires everything
  ci/
    check-deps.sh               ← step 6
```

You don't need a crate per layer in *every* context. The roadmap asks for hexagonal structure in the **core** context; other contexts can be one crate each, with modules, and for a supporting context that's a Transaction Script, a few functions are enough ([2.9](09-architecture-styles.md)).

---

## Steps

### Step 0 — Decisions before code (20 min)

Write down, in `notes/`, for each Capstone 1 context: the modeling approach ([2.1](01-choosing-a-modeling-approach.md)), one reason, and whether it gets one crate or the layered set. Only the core context needs the full set. This is the raw material for your ADR.

### Step 1 — Workspace and boundaries (30 min)

- Create the workspace with one crate per context, plus `app`.
- Translate the **context map** into `Cargo.toml` dependencies: a crate may depend on another only if the map says so (an upstream/downstream relationship). Write the allowed edges in a table in your notes before you add them.
- Give each context crate a `lib.rs` that exposes **only** its intended public API. Start with an empty API and add items as use cases need them.
- Check: `cargo build` passes and `cargo tree` for each crate matches your table.

### Step 2 — `Money` (45–60 min)

Implement `Money` as specified in [2.2](02-value-objects.md#implementing-money-requirements-tests-hints-your-exercise): own module, private fields, currency, checked arithmetic, explicit rounding rule, `allocate`, tests first. Decide where it lives: in the core domain crate, or in the context that owns prices. **Do not put it in a shared crate "because everyone needs Money"** without writing down why: that's a Shared Kernel ([1.9](../module_1/09-context-mapping.md)).

Also implement **at least two more value objects** from your Capstone 1 glossary (candidates you listed in the 2.2 practice item), each with a validated constructor and tests.

### Step 3 — The `Order` aggregate (60–90 min)

The core context is whatever Capstone 1 identified (it may not be called "Orders"). Model its central aggregate, called `Order` in the roadmap. If your core context's main aggregate has another name, keep your name and treat "Order" as that aggregate.

Requirements:

1. **Identity:** a typed id (`OrderId`), created outside the aggregate (passed in or generated by a factory function), with equality by identity ([2.3](03-entities-identity-lifecycle.md)).
2. **A state machine:** an enum of states and business-named methods for transitions. Write the full **transition table** in your notes first, with every ✗ cell, and take any unclear cell to a (pretend) expert.
3. **At least four invariants** from your canvas or glossary, written as "always true" sentences, each enforced in exactly one place. At least one involves two or more fields or child objects.
4. **Fields private;** read-only getters; no `set_*`.
5. **References to other aggregates by id only** ([2.4](04-aggregates-consistency-boundaries.md)).
6. **Children:** at most one child entity or collection (for example order lines), reachable only through the root, returned as `&[T]` or by value.
7. **A `version: u64`** on the root, set only by the repository ([2.8](08-repositories-persistence-ignorance.md)).
8. **A factory** (`Order::place(...)` or similar) that returns `Result` and cannot create an invalid order.
9. **Check-then-mutate:** every method verifies all conditions before changing anything.

### Step 4 — Domain events (30 min)

- An event enum for the aggregate, with past-tense names from your glossary.
- Events pushed into a private list by the methods, after the checks; `take_events()` using `std::mem::take`.
- Decide: which events would other contexts need (integration events later) and which are internal? Write that down; don't build integration events yet.
- Time comes from a **parameter or a `Clock` trait**, not from the system clock.

### Step 5 — Repositories and an application service (60 min)

- A repository **trait** for the aggregate, defined on the inside (application crate, or the domain crate if you decide so, with the reason in your ADR). Domain-level errors only.
- An **in-memory implementation** with version checking (`Conflict { loaded, stored }`), thread-safe (`Mutex<HashMap<..>>` is fine).
- At least **two use cases** as application services (for example `PlaceOrder`, `CancelOrder`) that load, call the domain, save, and publish events **after** a successful save, through an `EventPublisher` trait with a recording fake.
- At least **one domain service** if a rule truly needs several aggregates ([2.6](06-domain-and-application-services.md)); if none does, say so in your notes.
- A second aggregate or another context's use of the first one **through its public API only**, to prove the boundaries work in practice.

### Step 6 — Enforce the boundaries (30 min)

1. **`cargo tree` check.** Write `ci/check-deps.sh` (or a Rust test using `cargo metadata`) that fails if a forbidden dependency appears. At minimum: `<core>_domain` has **no** dependencies other than the standard library and, if you must, an ID crate; no crate depends on `app`; the dependency edges match your table from Step 1.
2. **Provoke the compiler** deliberately and keep the messages in your notes: reach into a private module of another crate; call a `pub(crate)` function from outside; use a crate you didn't declare. Compare them with the ones in [2.10](10-modular-monolith.md).
3. Try to create a cycle between two contexts and note Cargo's error.

### Step 7 — Table-driven tests (60 min)

- A transition table test covering **every cell** of your transition table ([2.11](11-testing-domain-logic.md)), with case names in the assertion messages.
- Invariant tests: each invariant has at least one test that breaks it and expects `Err`.
- A "refusal changes nothing" test: after a refused command, state and events are unchanged.
- Event tests in given–when–then form.
- Application-service tests with fakes: success publishes events; refusal and conflict publish nothing.
- A **concurrency test**: two loaded copies of one aggregate, saved in sequence; the second gets `Conflict`.
- `cargo test` passes in under a few seconds, with no network and no files.

### Step 8 — ADR 0001: module structure (30 min)

Write `docs/adr/0001-module-structure.md`. Template:

```markdown
# ADR 0001: Module structure of the ShopFlow modular monolith

Status: accepted · Date: YYYY-MM-DD

## Context
What forces led to this decision: the contexts from Capstone 1, the team (one person today,
several later), the need to extract a service in Capstone 5, my experience with Rust.

## Decision
- One crate per bounded context, plus an `app` composition root.
- The core context is split into domain / app / memory (and later postgres) crates.
- Allowed dependencies: (a table).
- Where the repository traits live, and why.
- How modules communicate: public API for queries and commands, in-process events for reactions.
- Data: one schema per context (from Capstone 3), no cross-schema joins or foreign keys.

## Alternatives considered
1. One crate with modules (cheaper, but the compiler cannot enforce the rules).
2. A crate per layer for every context (more enforcement, more ceremony than the simple contexts need).
3. Microservices now (premium too high before the boundaries are proven).
(Write the real ones you considered.)

## Consequences
- Good: ...
- Costs: ...
- What would make me revisit this decision: ...
```

---

## Self-review checklist

**Boundaries**
- [ ] `cargo tree -p <core>_domain` shows nothing but the standard library (and at most an id crate).
- [ ] No crate depends on another except along an arrow on your context map.
- [ ] Each context's public API is a few functions or traits, with no aggregates handed out.
- [ ] No cycles (Cargo would refuse them anyway), no `shared` crate full of domain types.

**Value objects**
- [ ] `Money` and at least two other value objects, each in its own module with private fields.
- [ ] No floats; no plain `+` on amounts.

**Aggregate**
- [ ] Private fields; no setters; business-named methods.
- [ ] A written transition table; every ✗ cell tested.
- [ ] At least four invariants, each enforced in one place.
- [ ] References to other aggregates by id; children reachable only via the root.
- [ ] Refused commands change nothing.

**Events and services**
- [ ] Past-tense events collected inside the aggregate, taken after a successful save.
- [ ] Application services contain no business rules.
- [ ] The system clock is never read in domain code.

**Repositories**
- [ ] Trait on the inside; in-memory adapter on the outside; domain-level errors.
- [ ] Version check on save, tested with a stale writer.

**Tests**
- [ ] Table-driven tests with case names; all fast and database-free.
- [ ] Test names read as business rules.

**ADR**
- [ ] Alternatives, consequences and revisit conditions are filled in honestly.

---

## Common mistakes

- **Copying the roadmap's context list** instead of using your Capstone 1 result.
- **A domain crate that imports a web, database or serialization crate** "just for the derive".
- **Public fields on the aggregate** "because the tests need them".
- **A `RepositoryError::Other(String)`** that swallows everything; keep errors typed.
- **One giant `OrderService`** with every use case as a method. One type or function per use case reads better.
- **Business rules in the application service** (`if order.status == ...`).
- **Events published inside the aggregate method** or before the save.
- **A shared `common` crate** that every context depends on, quietly becoming the real model.
- **Over-modularizing:** twelve crates for one person and three contexts. Start with the contexts from Capstone 1; split further when there is a reason.
- **Tests that mutate the aggregate's private fields** to arrange state instead of using its public methods.
- **Skipping the ADR** because "it's obvious". It won't be in six months.

---

## Getting feedback

Review is the point of writing this yourself. A prompt that works:

> "I'm learning tactical DDD in Rust. Below are my workspace layout, the dependency table, my `Money` module, my `Order` aggregate with its transition table and invariants, my repository trait and in-memory adapter, my application services and tests, and ADR 0001. Act as a demanding reviewer. Don't rewrite my code. Point out: anemic spots, rules that live in two places, public fields or `pub` items that leak, dependency edges that don't match my context map, missing tests for invariants or refusals, any `unwrap` in domain code, and decisions in the ADR without a real alternative. Ask me questions where my reasoning is missing, and mark each finding as bug, design smell or style."

Paste the actual code, not a summary. Then fix the findings, and add a short "Revisions" section to the ADR.

---

## Done when

- `cargo test` is green and quick; `cargo clippy` is quiet.
- Your dependency check passes in CI or locally, and you can explain each allowed edge.
- You can walk someone through one use case: command → application service → aggregate method → events → repository → publisher, and say where each rule lives.
- ADR 0001 is written.
