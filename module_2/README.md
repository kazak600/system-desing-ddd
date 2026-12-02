# Module 2 — Tactical DDD: modeling business logic

Phase 1 · 11 chapters · ~8.0 h of study · plus Capstone 2 (4–6 h) and Kata 2 (2–3 h)

**Module goal.** Module 1 drew the boundaries. Now you build what is *inside* one boundary. You can choose how much modeling a context deserves, write value objects, entities and aggregates that enforce business rules, keep the domain free of databases and frameworks, and test the rules without any infrastructure. You can also arrange several contexts in one deployable "modular monolith" that is easy to split later.

The module's main habit: **every business rule lives in exactly one place, in the language of the context, and a test can prove it without a database.**

---

## How to use this handbook

1. **One chapter = one session.** Reading takes 15–25 minutes. Use the rest for the "Try it" exercise and a short note in your own words (5–10 sentences).
2. **Each chapter opens with "Done when you can" and ends with a self-test.** Answer before you open a model answer. Items marked *Practice* are exercises with a checklist of what a good answer contains.
3. **Code is Rust** (see "Rust in this module" below). Snippets are short and illustrate one design point. Self-contained blocks were compiled as printed; blocks containing `/* ... */` or marked `// sketch` are condensed from versions that compiled and passed their tests, with imports and surrounding types left out. Items that ask you to implement something give requirements, tests to pass, hints and typical bugs, but never the full solution. You write it, then ask for a review.
4. **"Go deeper"** lists the original sources. They are optional.
5. **"Apply it at work"** prompts connect each chapter to your own system. Do at least one per chapter.

---

## Chapters

| # | Chapter | Time | The one idea to keep |
|---|---|---|---|
| 2.1 | [Choosing a modeling approach](01-choosing-a-modeling-approach.md) | 40 min | Model richness is a spending decision: match it to the subdomain's complexity. |
| 2.2 | [Value objects](02-value-objects.md) | 40 min | If it has no identity, make it a small immutable type that cannot hold an invalid value. |
| 2.3 | [Entities, identity and lifecycle](03-entities-identity-lifecycle.md) | 35 min | An entity is the same thing over time; guard every state change. |
| 2.4 | [Aggregates: consistency boundaries](04-aggregates-consistency-boundaries.md) | 60 min | An aggregate is the unit that must be consistent after each transaction, guarded by one root. |
| 2.5 | [Designing aggregates: size and boundaries](05-designing-aggregates-size.md) | 50 min | Small aggregates, with eventual consistency between them, unless the business truly needs more. |
| 2.6 | [Domain services and application services](06-domain-and-application-services.md) | 40 min | Rules go in the domain; services only orchestrate. |
| 2.7 | [Domain events](07-domain-events.md) | 45 min | An event is a fact in past tense; publish it only after the change is saved. |
| 2.8 | [Repositories and persistence ignorance](08-repositories-persistence-ignorance.md) | 40 min | The domain asks for aggregates as if from a collection; a version number stops lost updates. |
| 2.9 | [Architecture styles: layered, hexagonal, clean](09-architecture-styles.md) | 50 min | Dependencies point toward the domain; the domain never imports infrastructure. |
| 2.10 | [Modular monolith](10-modular-monolith.md) | 45 min | One deployable, strictly separated modules: the cheapest way to keep boundaries honest. |
| 2.11 | [Testing domain logic](11-testing-domain-logic.md) | 35 min | Domain tests are fast, pure and read like business rules. |
| — | [Capstone 2 — Modular monolith skeleton](capstone-2-modular-monolith-skeleton.md) | 4–6 h | Turn the Module 1 boundaries into a compiling Rust workspace. |
| — | [Kata 2 — Cinema seat booking](kata-2-cinema-seat-booking.md) | 2–3 h | Decide aggregate size for "a seat can only be sold once". |

**Suggested order:** 2.1 → 2.11 in sequence. 2.4 and 2.5 are the heart of the module: give them your best hours. Do Kata 2 after 2.5 (it needs aggregates) or after 2.8, and Capstone 2 last. Capstone 2 depends on **Capstone 1**: its contexts, glossaries and canvas are the input.

---

## Rust in this module

Rust is the practice language of this course (it replaced Go in the roadmap too). Where other languages use a different tool, the handbook points out the Rust equivalent: crate and `pub(crate)` visibility instead of Go's `internal/` directory (2.10), a test table in a `#[test]` function for table-driven tests (2.11), and traits for repository interfaces (2.8).

Rust features that make the design points easier to enforce, so you will see them often:

- **Privacy is the default and works per module.** Struct fields are private unless marked `pub`, and "private" means visible in the defining module and its children. That is what makes a value object impossible to build in an invalid state (2.2) and an aggregate's children untouchable from outside (2.4).
- **Ownership.** An aggregate root *owns* its children. You cannot hold two `&mut` references to the same data, which mirrors "one writer per aggregate".
- **Enums with data and exhaustive `match`.** Lifecycle states and events are enums, and the compiler tells you when a new state is not handled (2.3, 2.7).
- **No null, no exceptions.** `Option<T>` is "may be absent"; `Result<T, E>` is "may fail". Domain rules return `Result`.
- **Cargo workspaces.** A crate can only use crates listed in its `Cargo.toml`. This makes a dependency rule visible and reviewable (2.9, 2.10).

If you've never written Rust, expect to be slow at first. For every snippet, the chapter explains any non-obvious idiom in a comment or sentence. Read the first chapters of *The Rust Programming Language* ("the book", doc.rust-lang.org/book) alongside this module: ownership and borrowing (ch. 4), structs and enums (ch. 5–6), error handling (ch. 9), traits (ch. 10) and tests (ch. 11) cover everything used here.

---

## The running example: Kestrel Rentals, continued

Module 2 continues with **Kestrel Rentals**, the European car rental company from [Module 1](../module_1/README.md#the-running-example-kestrel-rentals). Facts the chapters rely on, all consistent with Module 1:

- 140 branches, about 25,000 cars, about 1.2 million rentals a year, a 10–15% no-show rate and therefore **overbooking**.
- Bounded contexts from Module 1 ([1.8](../module_1/08-bounded-contexts.md#kestrels-bounded-contexts-the-result-of-this-module-so-far)): Rate Management, **Quoting** (core), **Fleet Planning** (core), **Reservations**, Broker Gateway, **Rental Operations**, Damage Claims, **Billing**, **Payments**, Customer Profile, and the legacy **Fleetman**.
- Terms from the Rental Operations glossary: *Rental*, *Car*, *Car Class*, *Pickup*, *Check-out / Check-in Inspection*, *Damage Mark*, *Free Upgrade*, *Ready*, *Grounded*, *Car Return*, *One-way Rental*, *Grace Period*.

New facts for this module, used as worked examples:

- **Money in Quoting.** A quote is `Base Rate × Demand Multiplier`, clamped to a floor and ceiling, plus a one-way fee. Amounts are in EUR, CHF or PLN. (Money is covered in 2.2.)
- **Rental lifecycle.** `Reserved → PickedUp → Returned → Closed`, with `Cancelled` and `NoShow` as exits from `Reserved`. (2.3)
- **Sell limit.** For each *branch, car class and day*, Reservations may sell up to `fleet size × 1.10` (the overbooking factor). This is the example for aggregate size in 2.5. It is a **counter with a tolerance**, deliberately different from Kata 2's problem of a *unique* seat sold once, so the handbook does not solve your kata.
- **Free upgrade policy.** The next class up, only when the booked class has no ready car at the branch, with a reason code. This needs cars (one aggregate) and class order (a catalog), so it is the example for a domain service (2.6).
- **Oversized aggregate to fix:** a `Branch` that contains all its `Car`s and all its `Rental`s. (2.5)
- **Which approach per context** (2.1): Quoting and Rental Operations get a rich domain model; Reservations a lighter one; Billing a transaction script; a future Loyalty module active-record style CRUD.

**Where the capstone and the kata fit.** The capstone domain, ShopFlow (an online store), and this module's kata, a cinema seat booking, never appear as worked examples. Your capstone and kata are where you apply the same moves to them.

---

## Conventions

- **Snippets** that compile were checked with a recent stable Rust toolchain using only the standard library. Snippets marked `// sketch` are not complete programs. No `unwrap()` appears in domain code except inside tests.
- **Naming:** types in `PascalCase`, functions and variables in `snake_case`, events as past-tense type names (`RentalClosed`).
- **Sources** use the roadmap's abbreviations: [LDDD] Khononov, [IDDD] Vernon, [DDDR] Evans' *DDD Reference*, [EAD] Vernon's *Effective Aggregate Design*, [MF] martinfowler.com. Details of [EAD] are paraphrased from memory because the essay PDFs could not be extracted when this module was written; check them against the original.

---

## After the module

- [ ] Capstone 2 done: the workspace builds, `cargo test` passes, and the first ADR is written.
- [ ] Kata 2 done, with your aggregate-size decision justified in writing.
- [ ] One paragraph, "Which of my system's classes are really aggregates, and where does a rule live in three places?", added to your notes.
