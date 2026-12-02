# 2.5 Designing aggregates: size and boundaries

> Module 2 · 50 min · Previous: [2.4](04-aggregates-consistency-boundaries.md) · Next: [2.6 Domain services and application services](06-domain-and-application-services.md)

## Done when you can

- Take an oversized aggregate (for example, `Customer` containing all orders) and redesign it into smaller ones.
- Explain the business question you should ask before splitting an invariant across aggregates.
- Explain how aggregate size affects concurrency under high load.

---

## The central tension

Making an aggregate bigger buys you **stronger consistency**: more rules can be enforced in one atomic transaction. Making it bigger also costs you **contention, loading time and memory**. Aggregate design is the search for the smallest boundary that still protects the invariants the business truly cannot live without.

Vaughn Vernon's three-part essay "Effective Aggregate Design" ([EAD]) gives four rules of thumb. They're paraphrased here from memory, because the PDFs could not be extracted when this chapter was written; check the wording against the original.

1. **Model true invariants in consistency boundaries.** The boundary is defined by rules that must hold in one transaction, not by how objects are related.
2. **Design small aggregates.** Prefer a root with a few value objects and few (or no) child entities. Large clusters load slowly, lock widely and fail often under concurrency.
3. **Reference other aggregates by identity** ([2.4](04-aggregates-consistency-boundaries.md)).
4. **Use eventual consistency outside the boundary.** Rules that span aggregates are enforced after the fact, by reacting to events, and the business accepts the delay.

The rest of this chapter explains the first, second and fourth, and how to apply them.

---

## Why small aggregates are preferred

This is the cost side of the tension, and the third "Done when you can" line.

### 1. Contention and concurrency

An aggregate is the unit of **concurrency control**: when two requests change the same aggregate, one must wait or fail. The bigger the aggregate, the more *unrelated* operations touch it, and the more often two requests collide for no business reason.

**A worked example.** Suppose Kestrel's Lyon Airport branch is modeled as one aggregate `Branch`, containing all 300 cars and all active rentals. Every pickup, return, grounding and inspection at Lyon Airport changes that aggregate.

- With **pessimistic locking** (`SELECT ... FOR UPDATE` on the branch row, 3.5), each operation holds the lock for its whole transaction. If a transaction takes 20 ms including the network round trip, the branch can process at most **50 changes per second** serially. During the 8–10 am peak, with 40 counter agents and the turnaround crew, that's a queue.
- With **optimistic locking** (a version number, [2.8](08-repositories-persistence-ignorance.md)), requests don't wait, they race. When *k* requests read the same version, one wins and the other *k − 1* fail and must retry. If every round has exactly one winner, 20 simultaneous writers need `1 + 2 + … + 20 = 210` attempts to all succeed. Retries multiply work and latency, and under sustained load they never end. Optimistic locking works well when conflicts are rare, which small aggregates make true.

The conflicts are **false conflicts**: a return at one counter and a grounding at the workshop have nothing to do with each other, but the aggregate boundary says they conflict.

### 2. Loading and memory

Loading an aggregate means loading everything inside it. `Branch` with 300 cars and 2,000 rentals must be read and rebuilt to change one car's fuel level. As history accumulates, the cost grows without limit. A small aggregate loads in one row.

### 3. Transaction size and failure

More data written per transaction means longer locks, more to roll back, and more chances that something fails for an unrelated reason. Saving a big aggregate often means diffing and rewriting many rows.

### 4. Distribution

An aggregate is a unit that must live on one node, in one transaction. Large aggregates limit how you can partition data or split services later (Modules 7 and 9).

---

## Redesigning an oversized aggregate (worked example)

The roadmap's example is `Customer` containing all orders. Here is the same problem in Kestrel's world, so you can then do the customer/orders version yourself in the self-test.

### Before: `Branch` contains everything

```rust
// sketch: the oversized version (what to avoid)
pub struct Branch {
    id: BranchId,
    cars: Vec<Car>,           // 300 cars
    rentals: Vec<Rental>,     // all active and recent rentals
    class_capacity: HashMap<(CarClass, Day), ClassCapacity>,
}
impl Branch {
    pub fn pick_up(&mut self, rental_id: RentalId, car_id: CarId) -> Result<(), Error> { /* ... */ }
    pub fn ground(&mut self, car_id: CarId) -> Result<(), Error> { /* ... */ }
    pub fn sell(&mut self, class: CarClass, day: Day) -> Result<(), Error> { /* ... */ }
}
```

It is easy to call and "obviously consistent": one object, one truth. The business rules it hides:

- "A car on rent can't be grounded" involves one car and one rental.
- "A car is assigned to at most one rental at a time" involves the car and the active rentals.
- "Sold reservations per class and day never exceed the limit" involves only the capacity counters.

### Step 1: list the invariants and who they involve

| Invariant | Objects involved |
|---|---|
| A car is `OnRent` only while some rental is `PickedUp` with that car | One car, one rental |
| A rental's state transitions are legal | One rental |
| A car's status changes are legal (a `Grounded` car is never `Ready`) | One car |
| `sold <= sell_limit` for a (branch, class, day) | The counters only |

**No invariant needs all 300 cars and all rentals together.** The big aggregate protects nothing the smaller ones can't.

### Step 2: cut along the invariants

```
Before:  Branch { cars: 300, rentals: n, capacity: m }           (one transaction for everything)

After:   Rental        { id, status, car: CarId, check_out, check_in }
         Car           { id, status, fuel, odometer, marks, branch: BranchId }
         ClassCapacity { branch, class, day-or-period, sell_limit, sold, version }
         Branch        { id, name, opening_hours, ... }     (plain reference data)
```

Each is small, loads in one read, and conflicts only with requests that truly concern it: a pickup touches **one Rental** (and reads one Car), a grounding touches **one Car**.

### Step 3: handle the rule that crosses the cut

"A car is `OnRent` only while some rental is `PickedUp` with that car" now involves two aggregates. This is the moment for the business question (next section). At Kestrel the answer, from the counter staff, is: *it has to hold at the moment of pickup, but a few seconds of lag between "rental picked up" and "car marked on rent" is harmless, because the lot list is refreshed on return and never used to hand out a car that is currently being picked up.* So:

1. `Rental::pick_up` records the car and emits `CarPickedUp { rental, car }`.
2. A handler reacts to the event and calls `Car::mark_on_rent`, in its **own transaction**.
3. If the second step fails, it retries; if the car was grounded in the meantime, the rental raises a hot spot for a person. (More on failure handling in Modules 9 and 10.)

The aggregates are small, and the rule is enforced *eventually*, by process rather than by one transaction.

### The customer-and-orders version

For the roadmap's `Customer` with all orders, apply the same three steps yourself: list the invariants (is there any rule that involves *all* of a customer's orders at once? a credit limit? a loyalty tier?), cut along them, and decide what to do with the cross-cutting rule. That is the *Practice* item below.

---

## The business question before splitting an invariant

This is the second "Done when you can" line. Splitting an invariant across aggregates means giving up atomic enforcement. Don't decide that as a technical matter. **Ask the domain expert:**

> **"If this rule is broken for a moment, what happens? How long can it stay broken, and who fixes it?"**

Variants that tease out the answer:

- "What's the cost if two people do this at the same time and both succeed?"
- "How long can this be out of sync before anyone notices or is harmed?"
- "Do you already have a manual process for when it goes wrong?"
- "Whose job is it to keep this consistent: the system, or a person after the fact?"

Possible answers and what they mean:

| Answer | Design |
|---|---|
| "It must never happen, ever" | It's a **true invariant**: keep it in one aggregate, even if the aggregate has to be larger. |
| "It can be wrong for a few minutes, and we'd fix it" | **Eventual consistency** between aggregates, with a reaction to events. |
| "It happens sometimes already, and we deal with it" | Almost certainly eventual, and the existing manual process becomes a compensation. |
| "Different customers need different things" | Possibly different invariants per customer type, i.e. a design question, not a rule. |

**Beware of premature atomicity.** Engineers instinctively reach for "do it all in one transaction". The business often says "we already live with that". Vernon's essay makes the point that the strictness of a rule is a *business* property, and that the cost of unnecessary strictness is a system that can't scale.

**Beware also of premature relaxation.** For money, legal obligations and safety, "eventually" may be unacceptable. Ask rather than assume.

### The sell limit, as a worked design problem

Kestrel's Reservations context sells a **class** at a **branch** for a **date range**, with `sell_limit = fleet_size × 1.10` per **day**. The counter, condensed from a tested version:

```rust
pub struct ClassCapacity { sell_limit: u32, sold: u32, version: u64 }

impl ClassCapacity {
    pub fn try_sell(&mut self) -> Result<(), CapacityError> {
        if self.sold >= self.sell_limit { return Err(CapacityError::SoldOut); }
        self.sold += 1;
        Ok(())
    }
}
```

The invariant `sold <= sell_limit` is real, but a reservation can span five days, so it touches five counters. The size question is **how to group the counters**:

| Option | Boundary | Consistency | Contention | Cost |
|---|---|---|---|---|
| **A. One aggregate per (branch, class, day)** | One counter | A multi-day reservation needs 5 aggregates updated, so no single transaction | Lowest | Multi-aggregate workflow with compensation if day 4 is sold out after days 1–3 were taken |
| **B. One aggregate per (branch, class) holding a window of days** | A map of days → counters | A multi-day reservation is **atomic** | All requests for that class at that branch collide; August at an airport is hot | Loading a 365-day map per request; contention |
| **C. One aggregate per (branch, class, week)** | 7 counters | Atomic within a week; reservations crossing a week boundary touch two | Between A and B | Boundary cases |

**The business question:** "If a customer wants Tuesday to Saturday and Friday is sold out, what do we do: refuse the whole reservation, or offer different dates?" Answer: refuse and suggest alternatives. That means partial success is **not** acceptable to the customer, so either atomicity (B or C), or a workflow that rolls back day-by-day (A with compensation). And on the invariant itself: "if we oversell one car by one reservation, what happens?" Answer: *we upgrade someone or fix it at pickup, it happens already.* The tolerance already built into the limit (the 10%) is the business's way of saying that the invariant is soft at the edges.

A defensible design: **start with B for a short rolling window (14 days) per class and branch**, because simple atomic multi-day reservation matters more than concurrency at most branches, and **measure** contention at the busiest airports before adding complexity. If contention appears, split by week (C) or move to A with a compensating workflow. The decision and what would change it belong in an ADR ([Capstone 2](capstone-2-modular-monolith-skeleton.md)).

*(The Kata for this module asks you to make a decision of the same kind for a different problem: a unique resource sold once, with time-limited holds. Make that decision on its own merits rather than copying this one.)*

---

## Eventual consistency between aggregates: the mechanics

When the business accepts a delay, the aggregates communicate through **domain events** ([2.7](07-domain-events.md)):

```
Rental::pick_up ──► (save Rental + record CarPickedUp in the same transaction)
                          │
                          ▼  after commit, via an outbox or in-process dispatcher
                  handler: Car::mark_on_rent  ──► (its own transaction)
```

Design checks:

- **Is the reaction idempotent?** Events can be delivered twice (Module 9.3). Marking a car on rent twice must be harmless.
- **What if the reaction fails?** Retry with backoff; after a limit, alert a person. Never silently lose it.
- **What does the user see in the meantime?** A rental that says "picked up" and a car that still says "ready" for a few seconds. If that visible gap is unacceptable, you have found a true invariant.
- **Order and duplicates:** if two events about the same aggregate can arrive out of order, handlers must cope.

In a modular monolith ([2.10](10-modular-monolith.md)) you can dispatch these events **in-process, after the commit**. When contexts become services, the same design works with a message broker (Modules 5 and 9).

---

## Heuristics for sizing

- **Start with a root and value objects.** Add a child entity only when an invariant requires it.
- **Is there a rule that needs these objects together, in one transaction?** If not, they're separate.
- **Does this collection grow without bound?** (Rentals per customer, events per car.) Unbounded collections are almost never inside an aggregate: reference the children by id, and query them from their own repository.
- **Will two different users change parts of it at the same time?** Then splitting it reduces false conflicts.
- **Does the aggregate load much more than any single use case needs?** Split.
- **Reverse test:** if two aggregates always change together in the same use case and the business demands atomicity, merge them. Don't split for the sake of splitting.
- **Beware of read needs.** "I want to show the branch with all its cars on one screen" is a **query**, not a reason to put cars in the aggregate. Use a read model (9.8 later) or two queries.

---

## Common misconceptions

- **"Bigger aggregates are safer because everything is consistent."** They are consistent and also slow, contended and harder to change. Safety comes from knowing which rules truly need atomicity.
- **"Smaller aggregates mean more bugs."** They mean you must design the cross-aggregate rules, explicitly, with events, instead of hiding them in one big transaction.
- **"Eventual consistency means data is wrong."** It means a bounded delay that the business has accepted, with a mechanism that restores consistency.
- **"If entities are related, they belong in one aggregate."** Relationship is not an invariant. Customers and orders are related, but nothing says they must be consistent in one transaction.
- **"We can decide the size once."** Contention data and business rules evolve. Record the decision and what would make you revisit it.

---

## Try it (10 min)

Kestrel's **Fleet Planning** context has a `DailyPlan` aggregate for one branch and one day, containing: the demand forecast per class, planned inbound and outbound repositioning moves, and a list of 300 `CarAllocation`s (which car is planned for which class).

1. Which invariants involve all of these together?
2. Propose a split. For each cross-cutting rule you leave outside an aggregate, write the question you'd ask the fleet planner.
3. What contention problem would you expect, and when?

---

## Apply it at work

- Find the biggest "object" in your domain (the one with the most collections). Which invariants *actually* need all those collections together? List them.
- Find a hot row in your database: a row updated by many requests (a counter, a balance, a "last updated" field). Is it a true invariant or a convenience?
- Ask a domain expert the question from this chapter about one rule that your code enforces with a big transaction.

---

## Self-test

**1. *Practice:* Take an oversized aggregate (for example `Customer` containing all orders) and redesign it into smaller ones.**

<details>
<summary>What a good answer contains</summary>

- A list of the invariants, each marked with the objects it involves. At least one that you have identified as spanning several orders (a credit limit, a loyalty tier, "one open basket"), with a decision on whether it is truly atomic.
- The cut: `Customer` (small, with identity and contact data), `Order` (root with its lines as children or values), referenced by `CustomerId`; the order history is a **query**, not a collection.
- For each rule that crosses the cut, the business question you would ask and your assumed answer, and how it is enforced: eventually (event + handler) or by merging.
- Which boundaries you expect to produce contention, and why.
- A statement of what you gave up (atomic enforcement of X) and what would make you revisit.

</details>

**2. What business question do you ask before splitting an invariant across aggregates?**

<details>
<summary>Model answer</summary>

"If this rule is broken for a moment, what happens, how long can it stay broken, and who fixes it?" The strictness of a rule is a business property. If the answer is "never, ever", it's a true invariant and stays inside one aggregate. If the business can tolerate a bounded delay or already has a manual fix, the rule can be enforced eventually through events. Don't assume either way.

</details>

**3. How does aggregate size affect concurrency under high load?**

<details>
<summary>Model answer</summary>

An aggregate is the unit of concurrency control, so every request touching it conflicts with every other. A big aggregate makes unrelated operations collide. With pessimistic locks they queue (about 50 changes per second if each transaction holds the lock for 20 ms); with optimistic versioning they race, and `k` simultaneous writers cause up to `k(k+1)/2` attempts (210 for 20). Large aggregates also load and write more data per operation. Small aggregates limit conflicts to genuinely related requests, so optimistic locking, which works best when conflicts are rare, becomes viable.

</details>

**4. When would you deliberately keep an aggregate large?**

<details>
<summary>Model answer</summary>

When a true invariant spans several objects and the business says it can never be broken, even briefly, and when the contention is acceptable for the load. Example: a multi-day reservation that must be refused as a whole if any day is sold out, where a window-per-class aggregate (option B) is simplest and contention is low. Measure before splitting further, and document the decision.

</details>

**5. Why is "I need to show all of X's Ys on one screen" not a reason to put Ys inside X?**

<details>
<summary>Model answer</summary>

Because it's a read concern. Aggregates are shaped by write-side invariants. Displaying data together can be done by a query joining or composing several aggregates' data (a read model), without forcing them into one consistency boundary.

</details>

---

## Go deeper

- [EAD] Vernon, "Effective Aggregate Design", parts 2 and 3. *Why:* the four rules, the example of an oversized aggregate being split, and the guidance on eventual consistency. The rules here are paraphrased from memory; check the exact wording against the original PDFs at dddcommunity.org.
- [LDDD] Chapter 6, the aggregate section, and Chapter 10 ("Design Heuristics"). *Why:* a compact view of consistency boundaries and how to choose their size.
- [IDDD] Vernon, "Aggregates", the section on designing around true invariants. *Optional:* the extended version of the same argument.
- *Optional, later:* [DDIA] Kleppmann on preventing lost updates (Module 3.5), for the database-level view of the same retry arithmetic.
