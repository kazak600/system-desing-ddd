# 2.3 Entities, identity and lifecycle

> Module 2 · 35 min · Previous: [2.2](02-value-objects.md) · Next: [2.4 Aggregates: consistency boundaries](04-aggregates-consistency-boundaries.md)

## Done when you can

- Explain the difference between an entity and a value object using two capstone examples.
- Model an order lifecycle as explicit states with forbidden transitions (for example, a cancelled order cannot be shipped).
- Explain the trade-offs between generated UUIDs and database-generated IDs.

---

## What an entity is

An **entity** is an object defined by its **identity**, not by its attributes. It persists through changes: a specific car is the same car whether its fuel level is full or empty, whether it is on the lot or on rent, and even if it changes plate number after a re-registration. Where a value object answers "what is it?", an entity answers "*which* one is it?".

Evans' reference definition: an object defined primarily by its identity rather than its attributes, with a continuity through its life. Two consequences:

1. **Equality is by identity.** Two `Rental` objects with the same id are "the same rental", even if one is a stale copy that lacks the latest change. Two rentals with identical attributes but different ids are different rentals.
2. **It has a lifecycle.** An entity is created, changes state over time under rules, and often ends (closed, archived, deleted).

### Entity vs value object, with two examples

This is the first "Done when you can" line. The test is: *if two instances have identical attributes, does the business care which is which?*

| Concept (Kestrel) | Entity or value object? | Why |
|---|---|---|
| **Car** (plate GE-512-KT) | Entity | You hand a *specific* car to a driver and record *its* damage. Two white VW Golfs are not interchangeable. |
| **Car class** (`CDMR`) | Value object (or an enumeration of them) | Any `CDMR` is the same as any other; no history of its own. |
| **Rental** | Entity | It has a lifecycle and is referred to by number for weeks. |
| **Date range** (3–7 June) | Value object | The range 3–7 June is the same wherever it appears. |
| **Damage mark** (scratch, rear left door) | Depends | A *mark on one car's diagram with a photo* is an entity inside the inspection: it can be assessed, disputed and linked to a claim. The *kind* "scratch" is a value. |
| **Money** (€48.00) | Value object | See [2.2](02-value-objects.md). |
| **Driver's license number** | Value object | Defined by its content; no lifecycle in this context. |

Capstone-style examples (online store, for orientation; do your own in the practice item): a *customer account* and *a placed order* are entities; a *shipping address on an order* and a *price* are usually values. The same concept can differ by context: an address is a value object when printed on one order, but an entity in a context that manages a customer's address book with edits and a default flag. The answer depends on the model's purpose ([1.8](../module_1/08-bounded-contexts.md)).

---

## Identity

### What makes a good identity

- **Unique within its context** and **stable**: it never changes for the life of the entity.
- **Meaningless to the domain where possible.** Business-meaningful keys ("natural keys") look convenient but change: plates are re-issued, emails change, a tax number is entered wrongly. A stable surrogate id survives all of that.
- **Typed.** A `RentalId` is a different type from a `CarId`. The newtype pattern from 2.2 prevents `assign_car(car_id, rental_id)` from compiling with its arguments swapped:

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct RentalId(pub u64); // sketch; a UUID wrapper in a real system
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct CarId(pub u64);
```

### Equality by identity in Rust

`#[derive(PartialEq)]` compares *all* fields, which is value equality. For an entity, implement it by hand and compare only the id:

```rust
impl PartialEq for Rental {
    fn eq(&self, other: &Self) -> bool {
        self.id.0 == other.id.0
    }
}
```

Be sure this is what you want. Comparing two snapshots of the same rental with `==` will be `true` even if one has a different status. When you need to compare *state*, compare fields or the specific parts.

### The ways to choose an identity

| Option | How it works | Pros | Cons |
|---|---|---|---|
| **Database-generated** (sequence / auto-increment / identity column) | The database assigns the id on insert | Compact, ordered, index-friendly, familiar | The entity has **no id until saved**, so events, references and logs before the insert are awkward; the id leaks the volume (guessable, enumerable); coordination across shards or services needs extra thought; round trip needed to learn the id |
| **Application-generated UUID v4** (random) | The app creates the id at construction | Known **before** saving: usable in events, commands and retries; unique across services and shards without coordination; hard to guess | 16 bytes; **random** values insert at random places in a B-tree index, causing page splits and poor cache locality (Module 11.1 explains why); not human-friendly |
| **Time-ordered UUID** (UUID v7 and similar) | The app creates a UUID whose leading bits are a timestamp | All the above, plus roughly sequential insertion, so friendlier to indexes | Leaks creation time; needs a library or a recent standard; clock issues across hosts (Module 8.2) |
| **Natural key** (plate, email, order number from the business) | An existing business identifier | Meaningful, readable by humans | Changes happen, can be wrong, can be reused, and invites coupling to its format; fine as a *secondary* lookup key, risky as *the* id |
| **Human-friendly business number** assigned by a service | e.g. "R-4821", from a sequence | Easy to read aloud at the counter | Needs a central sequence; keep it as a separate attribute, not as the technical id |

**Trade-off summary (the third "Done when you can" line).** Database-generated ids are simple and compact, but the entity can't have an identity until it is persisted, and ids are coupled to one database. Application-generated UUIDs let the domain create an entity with a complete identity at any time, which is what you want for commands, retries, domain events and, later, multiple services (Module 9.3, idempotency). Their cost is index behavior for fully random values, which time-ordered variants largely fix. In a DDD model the usual choice is **generate the id in the domain or application layer, before persistence**, and keep a separate human-friendly number if the business needs one.

An important side-effect: when the application generates the id, creating the same entity twice with the same id fails on a unique constraint. That makes *the id itself* an idempotency key for the creation (a useful property for retried requests, Module 4.9 and 9.3).

---

## Lifecycle and guarded state transitions

Entities change state under rules. The dangerous implementation is a `status` field plus setters: any code can set any status at any time.

The safer shape has three parts:

1. **Make the legal states explicit** as an enum.
2. **Make the legal transitions explicit** as methods named in the business language (`pick_up`, `record_return`, `close`, `cancel`), not `set_status`.
3. **Make every transition refuse illegal moves** by returning an error, and keep the status field private.

### Kestrel's rental lifecycle

This is also the structure to use for "a cancelled order cannot be shipped" in your capstone.

```
                 ┌──────────── cancel ──────────┐
                 │                              ▼
   (reserve) → Reserved ── pick_up ──► PickedUp ── record_return ──► Returned ── close ──► Closed
                 │
                 └──────── no_show ───► NoShow
```

| From \ Action | pick_up | record_return | close | cancel | no_show |
|---|---|---|---|---|---|
| **Reserved** | → PickedUp | ✗ | ✗ | → Cancelled | → NoShow |
| **PickedUp** | ✗ | → Returned | ✗ | ✗ | ✗ |
| **Returned** | ✗ | ✗ | → Closed | ✗ | ✗ |
| **Closed / Cancelled / NoShow** | ✗ | ✗ | ✗ | ✗ | ✗ |

A transition table like this is an excellent artifact to review **with the domain expert**: the empty cells are business questions. Can a rental be cancelled after pickup? (Probably: it becomes an "early return".) Can a no-show rental be reinstated by a manager? Each ✗ is a rule you are asserting.

### The enum-and-methods implementation (condensed from a tested version)

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum RentalStatus { Reserved, PickedUp, Returned, Closed, Cancelled, NoShow }

#[derive(Debug, PartialEq, Eq)]
pub enum RentalError {
    InvalidTransition { from: RentalStatus, action: &'static str },
    CarGrounded,
}

pub struct Rental { id: RentalId, status: RentalStatus /* private */, /* ... */ }

impl Rental {
    pub fn pick_up(&mut self, car_is_grounded: bool) -> Result<(), RentalError> {
        if self.status != RentalStatus::Reserved {
            return Err(RentalError::InvalidTransition { from: self.status, action: "pick up" });
        }
        if car_is_grounded {
            return Err(RentalError::CarGrounded);
        }
        self.status = RentalStatus::PickedUp;
        Ok(())
    }

    pub fn cancel(&mut self) -> Result<(), RentalError> {
        match self.status {
            RentalStatus::Reserved => { self.status = RentalStatus::Cancelled; Ok(()) }
            from => Err(RentalError::InvalidTransition { from, action: "cancel" }),
        }
    }
    // record_return, close, no_show follow the same shape
}
```

Points worth noting:

- **`match` is exhaustive.** If you add `RentalStatus::OnHold`, every `match self.status { ... }` without a wildcard stops compiling until you handle it. Prefer explicit arms over `_ => ...` in these matches, so the compiler finds all the places to update.
- **`&mut self` plus `Result`.** The method changes the entity in place, and may refuse. If it refuses, **the state is unchanged**: check all conditions *before* mutating.
- **The status is private and has a getter only.** No `set_status` exists.
- **Errors carry data** (`from`, `action`) so messages and logs explain what happened, in business words.

### Alternative: typestate

Rust can encode states as **types**, so illegal transitions don't compile:

```rust
pub struct Reserved;
pub struct PickedUp;
pub struct Rental<S> { id: u64, _state: S }

impl Rental<Reserved> {
    pub fn pick_up(self) -> Rental<PickedUp> { Rental { id: self.id, _state: PickedUp } }
}
// Rental<PickedUp> has no `pick_up` method: calling it twice does not compile.
```

`pick_up` takes `self` by value (it *consumes* the old state), so the old `Reserved` value can't be used after the transition.

| | Enum + methods returning `Result` | Typestate |
|---|---|---|
| Illegal transition | Caught at **run time**, as a business error you can report | Caught at **compile time** |
| Loading from a database | Easy: one type; status read from a column | Awkward: you must pick the type from the stored value, usually through an enum anyway |
| Event-driven or dynamic callers | Fine | Hard, since the caller must know the state statically |
| Readability for newcomers | Good | Steeper |
| Fits | Most domain aggregates in applications | Protocols and builders in code where all states are known statically |

**Recommendation:** use the enum-and-methods style for aggregates that are loaded from storage and driven by commands (nearly all of them); consider typestate for in-memory, short-lived flows like builders. An aggregate that is saved and reloaded must be able to *be in any state when it's loaded*, which is awkward for typestate.

### Where the state machine stops being a table

If the table grows to 12 states and 30 transitions, or states have their own data (a `PickedUp` state carrying the car id and the pickup time), put the data **inside the enum variants**:

```rust
// sketch
pub enum RentalState {
    Reserved,
    PickedUp { car: CarId, picked_up_at: u64 },
    Returned { car: CarId, returned_at: u64 },
    Closed,
    Cancelled,
}
```

A `PickedUp` rental *always* has a car, and a `Reserved` rental never does. The invalid combination (`status = PickedUp, car = None`) can't be represented. It is the entity-level version of "make invalid states unrepresentable".

---

## Creating entities: factories

Creating an entity can be complex: choosing the id, checking that required parts exist, setting up an initial state and collecting an initial event. Keep creation in **one named place** so no invalid entity can be built:

- an **associated function** on the type, with a business name (`Rental::reserve(...)`, `Rental::open(...)`), that returns `Result<Self, Error>` when creation can fail;
- a **builder** for entities with many optional parts;
- a **domain service or factory** when creation needs outside knowledge (for example, a policy or a catalog lookup, [2.6](06-domain-and-application-services.md)).

Keep struct fields private and give the type no public constructor except these. In Rust a struct literal `Rental { .. }` is only legal where the fields are visible, so privacy forces everyone through your factory.

**Rehydration vs creation.** Loading an entity from the database is a different operation from creating one: the data was already valid when saved, so don't re-run creation rules (or emit `RentalReserved` events) when loading. Give the repository adapter a separate, narrowly-visible way to rebuild an entity (for example a `pub(crate)` function), distinct from the public factory ([2.8](08-repositories-persistence-ignorance.md)).

---

## Common misconceptions

- **"An entity is a database table row."** It's a domain object with identity. It may be stored across several tables or in a document.
- **"Identity must be the primary key."** Identity is a domain concept. The storage key often matches it, but the domain id shouldn't depend on how a database generates keys.
- **"Equal ids means equal state."** Two snapshots with the same id can differ. Equality by id says they are the same thing at different moments.
- **"A status enum is a state machine."** Only when transitions are guarded. A public enum field is just a label that anyone can overwrite.
- **"Auto-increment ids are always wrong in DDD."** They're a fine choice in a single-database monolith when you accept their limits. They mostly cost you in event creation and distribution.

---

## Try it (10 min)

Kestrel's **Car** entity in Rental Operations has these statuses in the glossary: *Ready*, *OnRent*, *Grounded*, *InTurnaround*, *Defleeted*.

1. Draw the transition table with at least two ✗ cells you would take to a domain expert as questions.
2. Which of the transitions is triggered by a *rental* event (pickup, return) rather than by an action on the car itself? What does that tell you about the boundary between the Car and the Rental?
3. Which fields would you move inside enum variants?

---

## Apply it at work

- Find an entity in your system whose status is a `String` or `int` that any code can set. List the statuses and write the transition table. How many of the ✗ cells are enforced today?
- What identity does your most important entity use? Could you create one without a database round trip?
- Find a natural key that changed in production (an email, a username). What did it cost?

---

## Self-test

**1. Explain the difference between an entity and a value object using two examples.**

<details>
<summary>Model answer</summary>

An entity is defined by identity and persists through changes. A value object is defined by its values and is interchangeable with any equal value. A specific Kestrel car (plate GE-512-KT) is an entity: its fuel and location change but it stays the same car, and two identical-looking cars aren't interchangeable. Money (€48.00) or a car class (`CDMR`) is a value object: any equal instance is as good as another. The test: if two instances have identical attributes, does the business care which is which? (Your capstone example pair is the practice item below.)

</details>

**2. *Practice:* Model an order lifecycle as explicit states with forbidden transitions (a cancelled order cannot be shipped).**

<details>
<summary>What a good answer contains</summary>

- A `status` enum with private storage and business-named methods (`place`, `pay`, `ship`, `cancel`), no `set_status`.
- A transition table covering every state against every action, with ✗ cells written down and a note on which ones you would take to a domain expert.
- Methods that check before mutating and return `Result` with a descriptive error; the state is unchanged on error.
- Table-driven tests with at least one case per ✗ cell, including "cancelled cannot ship" and "shipped cannot be cancelled".
- Data that belongs to a state kept inside the variant, if you chose that design, with a sentence on why.
- A comment on why you chose enum-and-methods or typestate.

</details>

**3. Explain the trade-offs between generated UUIDs and database-generated IDs.**

<details>
<summary>Model answer</summary>

Database-generated ids (sequences) are compact, ordered and index-friendly, but the entity has no identity until it is persisted, so events, commands and references created before the insert are awkward. Ids are enumerable and tied to one database. Application-generated UUIDs are known up front, unique across services and shards without coordination, and act as natural idempotency keys. Their costs are size and, for random v4 values, poor index locality because inserts land at random places (page splits). Time-ordered UUIDs mostly fix that at the cost of leaking creation time. The usual DDD choice is to generate the id before persistence and keep a separate human-friendly number if the business needs one.

</details>

**4. Why is equality by identity implemented by hand for an entity, and what is the risk?**

<details>
<summary>Model answer</summary>

`#[derive(PartialEq)]` compares every field, which is value equality. An entity should compare only its identity, so you implement `PartialEq` by comparing ids. The risk is that two snapshots of the same entity with different state compare equal, so code that uses `==` to detect change gets the wrong answer. Compare fields explicitly when state matters.

</details>

**5. Why does `match` without a wildcard help with state machines?**

<details>
<summary>Model answer</summary>

When a new state is added to the enum, every `match` without `_` fails to compile until it handles the new variant. The compiler finds every place where behavior must be decided, instead of letting the new state fall through a wildcard arm.

</details>

---

## Go deeper

- [LDDD] Chapter 6 ("Tackling Complex Business Logic"), the entity section. *Why:* identity, and why behavior belongs inside the entity.
- [IDDD] Vernon, "Entities". *Why:* an extended treatment of identity strategies (user-provided, application-generated, persistence-generated, another bounded context), which is where the options table above comes from.
- [DDDR] Evans, "Entity" and "Factory". *Why:* the original statements.
- *Optional:* the Embedded Rust Book's chapter on type-state programming (search for "typestate" in the book at docs.rust-embedded.org). *Why:* a worked example of compile-time state machines. Check the exact title yourself; I did not verify it.
