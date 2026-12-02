# 2.1 Choosing a modeling approach

> Module 2 · 40 min · Previous: Module 1 index · Next: [2.2 Value objects](02-value-objects.md)

## Done when you can

- Describe each approach and its failure mode when used in the wrong place.
- Pick an approach for each capstone context and justify it.

---

## Why this comes first

Module 1 gave every subdomain a type: core, supporting or generic ([1.3](../module_1/03-core-supporting-generic-subdomains.md)). The type tells you *how much* to invest. This chapter turns that into a concrete choice of **how the business logic of one bounded context is organized in code**.

The choice is a spending decision. A rich domain model costs more to write and to learn than a script that reads a table and writes a table. It pays for itself only when the rules are many, intertwined and changing. Using it everywhere is as wasteful as using plain CRUD for a pricing engine.

Martin Fowler's *Patterns of Enterprise Application Architecture* names the options. Vlad Khononov ([LDDD], chapters on simple and complex business logic) lines them up by complexity. This chapter uses the four patterns below.

---

## The four patterns

### 1. Transaction Script

**One procedure per use case, written top to bottom.** It starts a transaction, reads what it needs, applies the rules inline, writes the result, commits.

```rust
// sketch: Billing, "issue the final invoice for a closed rental"
fn issue_final_invoice(db: &mut Db, rental_id: i64) -> Result<(), Error> {
    let tx = db.begin()?;
    let rental = tx.query_one("SELECT ... FROM rentals WHERE id = $1", &[&rental_id])?;
    if rental.status != "closed" {
        return Err(Error::NotClosed);
    }
    let km_over = (rental.km_driven - rental.km_included).max(0);
    let total = rental.base_amount + km_over * rental.rate_per_extra_km + rental.fuel_shortfall_fee;
    tx.execute("INSERT INTO invoices (rental_id, total) VALUES ($1, $2)", &[&rental_id, &total])?;
    tx.commit()
}
```

- **Fits when:** the logic is simple, mostly "validate, calculate, store", with few rules per use case, and there is little overlap between use cases. A lot of supporting and generic work is like this.
- **Strengths:** trivial to understand, fast to write, easy to follow in a debugger, great for reports and integrations.
- **Failure mode: duplicated rules and transaction-script sprawl.** When use cases share rules ("a grounded car can't be rented"), each script re-implements them. Over time the copies drift apart and every rule change requires a hunt through the scripts. There is no single place that *is* the business rule. The same logic is also hard to test without a database, because the rule and the SQL are in the same function.

### 2. Table Module

**One class per table, holding the logic for all rows of that table**, usually operating on a table-shaped record set. Fowler lists it as a middle ground; it is common in environments with strong record-set tooling (.NET DataSets) and rare in Rust. You will rarely choose it. It is mentioned because the failure mode, rules spread over table-shaped classes, looks like the anemic model below.

### 3. Active Record

**A record object wraps one table row and adds both the data access and some logic** (`rental.save()`, `Rental::find(id)`), so the object *is* the row.

- **Fits when:** the logic is CRUD with light validation and the shape of the objects follows the tables closely: reference data, admin tools, a loyalty-points ledger.
- **Strengths:** very little code for simple cases; the object maps 1:1 to storage.
- **Failure mode: the model is the schema.** The object's shape is dictated by columns, so rules about several rows have no home. Business logic gets tangled with persistence, so tests need a database. And as complexity grows, the record becomes a "god object" with 60 fields and dozens of conditional methods (Kestrel's Fleetman `cars` table, from [1.1](../module_1/01-why-ddd-exists.md)).
- **In Rust:** the Rails-style Active Record is not common. Rust's database libraries (for example `sqlx`, Diesel, SeaORM) lean toward typed queries and data mapping rather than self-saving objects, so in practice you will write either plain query functions (a Transaction Script) or a domain model plus a repository (below). Treat Active Record as the conceptual middle option, and don't expect a framework to hand it to you.

### 4. Domain Model

**An object model of the business: entities, value objects and aggregates that contain both data and behavior, with persistence kept out of it.** Rules live inside the objects that own the data, expressed in the ubiquitous language: `rental.grant_free_upgrade(...)` refuses an illegal upgrade by itself.

- **Fits when:** the logic is complex: many rules, exceptions and interactions that change often. This is the core and any supporting subdomain whose rules are intricate.
- **Strengths:** each rule exists once; the model can be tested without infrastructure ([2.11](11-testing-domain-logic.md)); the code speaks the language of the experts ([1.5](../module_1/05-ubiquitous-language.md)); changes are local.
- **Costs:** more design effort and more code; a steeper learning curve for the team; a mapping layer between the model and storage ([2.8](08-repositories-persistence-ignorance.md)); wrong aggregate boundaries are expensive ([2.4](04-aggregates-consistency-boundaries.md)).
- **Failure mode: the anemic domain model.** The classes exist but only hold data (getters and setters), while the rules live in "service" functions. You pay for the model without getting its benefits (see below and [2.6](06-domain-and-application-services.md)).

Khononov also describes the **Event-Sourced Domain Model** as a fifth option, a domain model whose state is stored as events. It is for cases where the history is part of the business, such as money or audits. It comes in Module 9.

---

## How the four relate: a ladder of complexity

```
 rule complexity ───────────────────────────────────────────────►
 low                                                           high
 ┌──────────────────┬──────────────────┬──────────────────────────┐
 │ Transaction      │ Active Record    │ Domain Model              │
 │ Script           │                  │ (→ + Event Sourcing)      │
 ├──────────────────┼──────────────────┼──────────────────────────┤
 │ procedures       │ rows with logic  │ rules inside objects      │
 │ per use case     │                  │ owning the data           │
 └──────────────────┴──────────────────┴──────────────────────────┘
   generic / supporting  ·  simple supporting  ·  core / complex supporting
```

Two rules of thumb from [LDDD] to carry with you:

1. **Business logic complexity, not technical complexity, decides.** A high-volume, low-rule ingestion pipeline is still a Transaction Script.
2. **The shape of the data is a clue.** If a use case changes several related rows that must stay consistent together, you need aggregates. If each use case touches one row, you don't.

A third clue from the same book: ask how the use case *changes over time*. Rules that change monthly belong somewhere central and testable. Rules that were written in 2014 and never touched can live in a script.

---

## The anemic domain model, more precisely

Martin Fowler's 2003 essay calls it an anti-pattern: domain objects that are little more than bags of getters and setters, with the logic in service objects on top. He argues that it amounts to transaction scripts with the cost of a mapping layer and none of the benefits of the model.

In Rust it looks like this:

```rust
// sketch: the anemic version (what to avoid)
pub struct Rental {
    pub status: RentalStatus,   // anyone can set anything
    pub car_id: Option<i64>,
}

pub fn pick_up(rental: &mut Rental, car: &Car) -> Result<(), Error> {
    if car.status == CarStatus::Grounded { return Err(Error::CarGrounded); } // rule here...
    rental.status = RentalStatus::PickedUp;
    rental.car_id = Some(car.id);
    Ok(())
}
// ...and a second copy of the same check lives in the "extend rental" service
```

Symptoms:

- All fields are `pub`, and a `RentalService` mutates them.
- The same rule is repeated in two or three services.
- Nothing stops code from producing an invalid state (`status = PickedUp` with `car_id = None`).
- Tests of rules need a service plus a repository.

The cure is not more classes. It is **moving the rule to the object that owns the data**, and making the invalid state unrepresentable ([2.2](02-value-objects.md), [2.3](03-entities-identity-lifecycle.md)). Note that anemia is not a problem *where a Transaction Script is the right choice*; it is a problem where you wanted a domain model and ended up with a script wearing a costume.

---

## The failure mode of each approach in the wrong place

This is the first "Done when you can" line.

| Approach used in the wrong place | What goes wrong | Kestrel example |
|---|---|---|
| **Transaction Script for complex core logic** | Rules duplicated across scripts; drift; no single source of truth; changes ripple; hard to test | Quoting as a set of SQL-and-if functions: the clamp-to-floor rule appears in the search script, the broker script and the batch repricer, and one gets a different rounding |
| **Active Record for logic spanning several rows** | The model mirrors tables; cross-row rules have no home; god objects; persistence tangled with rules | Putting "free upgrade" rules on a `cars` row object: the rule involves the rental, the booked class and every car at the branch |
| **Domain Model (full ceremony) for simple CRUD** | Over-engineering: aggregates, events and repositories around a table with no rules; slower delivery; harder onboarding | A rich, event-published aggregate for Loyalty points that only increments a counter |
| **Anemic Domain Model** | All the cost of a model, none of the benefit | Rental Operations with `pub` fields and a `RentalService` full of `if` statements |
| **Event sourcing for a simple context** | Versioning, projections and replay complexity with no business value in the history | Event-sourcing Customer Profile address changes |

---

## Choosing per context: a worked example (Kestrel)

The input is Module 1's classification and canvases. The output is one choice per context, with a reason.

| Context | Type (1.3) | Business logic | Approach | Reason |
|---|---|---|---|---|
| **Quoting** | Core | Many interacting pricing rules, experiments, frequent change | **Domain Model** | Rules must live in one place, be testable, and change weekly |
| **Fleet Planning** | Core | Forecast-driven allocation, constraints, trade-offs | **Domain Model** (possibly with solver components behind it) | Complex, evolving decisions; separate numeric optimization from the model |
| **Rental Operations** | Supporting, but with real rules | Pickup rules, upgrade policy, inspections, state machine | **Domain Model**, moderate | State transitions and invariants appear in many use cases; mistakes are costly at the counter |
| **Reservations** | Supporting | Sell limits with tolerance, cancellation rules, price guarantee | **Domain Model-lite** around the sell-limit and reservation aggregates; the rest simple | One real invariant (capacity), the rest are forms |
| **Billing** | Supporting | Compute invoice lines from closed rentals; export to ERP | **Transaction Script** | "Read, calculate, write"; rules change rarely |
| **Damage Claims** | Supporting | Long workflow, liability decision, but mostly case management | **Active Record / CRUD** now; revisit if the rules grow | Mostly data entry and status; no frequently changing logic yet |
| **Payments** | Generic | Thin layer over a provider | **Transaction Script** behind an ACL | The provider owns the complexity |
| **Customer Profile** | Supporting/generic | CRUD plus a vendor lookup | **Active Record / CRUD** | No rules worth modeling |

Notice that a context's approach can change: Damage Claims starts as CRUD and may become a domain model if its liability rules grow. **Choose the cheapest approach that can still carry the rules you have, and be ready to step up.** Stepping up is cheaper when the code is already separated into layers ([2.9](09-architecture-styles.md)).

A context can also be **mixed inside**. Reservations is a domain model around one invariant and CRUD elsewhere. Don't apply one style to every file in the repository.

---

## Common misconceptions

- **"DDD means a rich domain model everywhere."** DDD includes the decision *not* to model richly. Strategic design tells you where to spend.
- **"Transaction Script is a bad pattern."** It's the right pattern for simple logic and for glue code. It fails only when the logic grows complex.
- **"Domain Model means lots of classes."** It means rules inside the objects that own the data. A small model with strong rules beats a large anemic one.
- **"An ORM makes it a domain model."** An ORM makes mapping easier. If the classes are getter/setter bags, it's still anemic.
- **"I can pick once."** Complexity moves, and so do the right approaches. Keep the code layered so a context can step up.

---

## Try it (10 min)

For each Kestrel use case, name the approach you would use and give one reason:

1. Pricing analysts publish a new season's rate plan, which must pass 12 validation rules (floors below ceilings, no gaps in dates, no overlapping fences).
2. Export all closed rentals of the day to the ERP as a CSV.
3. Counter agent grants a free upgrade, assigning a car of a higher class.
4. Marketing edits the text of the "Kestrel Pass" landing page.
5. A pricing change must be applied consistently to the search results, the broker feed and the nightly repricing.

(Model answers in the self-test.)

---

## Apply it at work

- List the five largest modules in your codebase. For each, say whether it is really a Transaction Script, Active Record or Domain Model, and whether that matches the complexity of its rules.
- Find one rule that appears in at least two places. Which approach produced the duplication?
- Find one module with an elaborate model that is really CRUD. What does the ceremony cost the team?

---

## Self-test

**1. Describe each approach and its failure mode when used in the wrong place.**

<details>
<summary>Model answer</summary>

- **Transaction Script:** one procedure per use case, doing validation, calculation and storage inline. Good for simple logic. In complex logic it duplicates rules across scripts, which drift apart, with no single place that is the rule.
- **Active Record:** an object wrapping a table row, with some logic and its own persistence. Good for CRUD. When logic spans several rows or grows, the model mirrors the schema, rules have no home, persistence is tangled with logic, and records become god objects.
- **Domain Model:** entities, value objects and aggregates holding both data and behavior, free of persistence. Good for complex, changing rules. Applied to simple CRUD it is over-engineering that slows delivery. Applied sloppily it becomes an anemic model: all cost, no benefit.
- (Event-sourced domain model: for cases where history matters; costly elsewhere.)

</details>

**2. What is an anemic domain model, and how do you recognize one?**

<details>
<summary>Model answer</summary>

Domain classes that only hold data with getters and setters, while business logic lives in services that manipulate them. Signs: public fields everywhere, the same rule implemented in several services, invalid states that nothing prevents, and rule tests that need services and repositories. It carries the mapping cost of a model and the duplication of scripts. Cure: move each rule into the object that owns the data and make invalid states unrepresentable.

</details>

**3. *Practice:* Pick an approach for each capstone context and justify it.**

<details>
<summary>What a good answer contains</summary>

- One approach per context from your Capstone 1 list, with the subdomain type (1.3) as the first reason.
- At most two or three contexts with a full domain model, and a statement that the rest are deliberately simpler.
- At least one context where you chose Transaction Script or CRUD on purpose, and what would make you step up.
- At least one context that is mixed inside, and which part gets which approach.
- A sentence on which rules you expect to change most often, and where they live.

</details>

**4. Which approach for each use case in "Try it"?**

<details>
<summary>Model answer</summary>

1. Domain Model (a `RatePlan` that validates itself): many interacting rules that must hold wherever the plan is created. 2. Transaction Script: read, transform, write a file. 3. Domain Model in Rental Operations: it involves a state machine, an upgrade policy and several invariants. 4. CRUD / content management: no business rules. 5. Domain Model in Quoting with one pricing implementation used by all three entry points: the point is a single source of truth for the rules.

</details>

**5. Why is "business logic complexity", not technical complexity, the deciding factor?**

<details>
<summary>Model answer</summary>

Because the benefit of a domain model comes from concentrating many changing rules in one testable place. High throughput, distributed data or tricky protocols are infrastructure problems. They add effort in adapters, not in the rules. A pipeline that moves millions of telematics readings with trivial rules is a script; a low-volume rate-plan validator with 12 interacting rules is a model.

</details>

---

## Go deeper

- [LDDD] Chapter 5 ("Implementing Simple Business Logic": transaction script and active record) and Chapter 6 ("Tackling Complex Business Logic": domain model). *Why:* the clearest comparison and the "which one" heuristics.
- [MF] Martin Fowler, "AnemicDomainModel" (bliki, 2003). *Why:* the origin of the term and the argument against it; a 10-minute read.
- Martin Fowler, *Patterns of Enterprise Application Architecture*, the "Domain Logic Patterns" chapter (Transaction Script, Table Module, Domain Model) and the Active Record entry. *Optional:* the source of these four names.
- *Optional:* the Rust Book, chapters 5–6 (structs, enums), if enums with data are new to you.
