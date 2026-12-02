# 2.4 Aggregates: consistency boundaries

> Module 2 · 60 min · Previous: [2.3](03-entities-identity-lifecycle.md) · Next: [2.5 Designing aggregates: size and boundaries](05-designing-aggregates-size.md)

## Done when you can

- Define "invariant" and give three examples from the capstone.
- Explain why external code may only change an aggregate through its root.
- Explain why aggregates reference each other by ID, not by object pointer.

---

## The problem aggregates solve

Entities and value objects give you the pieces. A real rule usually involves *several* pieces at once:

- "A rental's check-in inspection can only exist after its check-out inspection."
- "The damage marks recorded at pickup can't be changed after the car has been picked up."
- "The sum of a rental's extension days can't exceed 28."

Rules like these span more than one object. If any code can modify any object at any time, nobody can say where a rule is enforced, and two requests changing related objects at the same time can break the rule even if each request looks correct alone.

An **aggregate** answers two questions at once:

1. **Which objects belong together so that their rules can be enforced?** (the *consistency boundary*)
2. **Which object do I talk to?** (the *root*)

Evans' definition: a cluster of associated objects treated as a unit for the purpose of data changes, with one entity as the root that outsiders may refer to. Vlad Khononov's version is shorter: an aggregate is a **consistency enforcement boundary**.

---

## Invariants

An **invariant** is a business rule that must be **true at every moment a transaction is committed**. Not "usually" or "after the nightly batch". Always, as seen by anyone who reads the data.

Properties of a true invariant:

- It concerns **data inside one aggregate** (otherwise you can't enforce it in one transaction without locking other aggregates).
- It is a **fact about state**: "this is always true", not "this should happen eventually".
- Breaking it would make the data **meaningless or illegal** for the business, and not merely suboptimal.

### Kestrel examples (the first "Done when you can" line, with examples)

Numbers are illustrative.

| Aggregate | Invariant | Where checked |
|---|---|---|
| **Rental** | A rental in state `PickedUp` always has exactly one assigned car, and one in `Reserved` has none. | In `pick_up` and in the constructor/rehydration |
| **Rental** | A check-in inspection can be recorded only if a check-out inspection exists. | In `record_return` |
| **Rental** | The total of extension days never exceeds 28. | In `extend` |
| **Reservation** | `return_date` is after `pickup_date`, and the quoted price is never below the plan's floor at the time of quoting. | In the constructor |
| **Car** | A grounded car is never marked `Ready`. | In `ready` and `ground` |
| **Class capacity** (one branch, one class, one day) | `sold <= sell_limit`. | In `try_sell` |

For your capstone, the *Practice* item below asks for three of your own. A good test of whether something is an invariant: "If this were false in the database right now, would the business consider the data wrong?" If the answer is "it would be a bit annoying but we'd fix it tonight", it's not an invariant: it's a policy that can be eventually consistent ([2.5](05-designing-aggregates-size.md)).

### Invariant vs validation vs policy

- **Validation of input** (the plate has 2–10 characters) is enforced at the edge or inside value objects ([2.2](02-value-objects.md)). It concerns one value.
- **An invariant** concerns relationships inside an aggregate and is checked every time the aggregate changes.
- **A policy or process rule** ("notify the branch manager when a car has been grounded for more than 3 days") spans time and aggregates. It runs after the fact, through events ([2.7](07-domain-events.md)).

---

## Anatomy of an aggregate

```
┌─────────────────────── Rental aggregate ────────────────────────┐
│                                                                 │
│  Rental (root entity)  ← the only thing the outside can hold   │
│    id: RentalId                                                 │
│    status, version                                              │
│    reservation: ReservationId   ← reference by id, outside      │
│    car: Option<CarId>           ← reference by id, outside      │
│    ├── check_out: Inspection    (child entity/value object)     │
│    │      └── marks: Vec<DamageMark>                            │
│    ├── check_in: Option<Inspection>                             │
│    └── extension_days: u32      (value)                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
        ▲ one repository (Rental)         ▲ one transaction ↔ one aggregate
```

- **Root:** the aggregate's single entry point, with the **global identity** (`RentalId`). All outside references point to the root.
- **Inside:** entities (with **local identity**, unique only within the aggregate, like a damage mark's index) and value objects.
- **Boundary:** whatever must be consistent together *by the business's rules*, no more.

### Why external code may change an aggregate only through its root

This is the second "Done when you can" line.

1. **The root is the only place where all the aggregate's invariants can be checked.** If code outside could add a `DamageMark` directly to the check-out inspection after the car was picked up, it would bypass the rule "check-out marks are frozen at pickup". The root knows the rental's state; the child doesn't.
2. **A single entry point makes the aggregate understandable.** To learn what can happen to a rental, you read the root's methods. Nothing else changes it.
3. **Consistency is a property of the whole, not the parts.** Many invariants involve several members at once (the sum of extensions, the presence of an inspection). Only the root sees the whole.
4. **It gives you one unit of locking, loading and saving.** The repository loads and saves the whole aggregate through its root ([2.8](08-repositories-persistence-ignorance.md)), and a version number on the root guards concurrent changes ([2.5](05-designing-aggregates-size.md)).
5. **It limits the blast radius of change.** Internals can be restructured without touching callers.

Evans' rule is more precise: outside objects can hold a reference **only to the root**. If something internal must be visible, the root hands out a *copy* or a *read-only view*, never a handle that can mutate state.

### How Rust helps enforce this

Rust turns "only through the root" into something the compiler checks:

```rust
pub struct Inspection {
    marks: Vec<DamageMark>,           // private: no outside code can push or remove
}

impl Inspection {
    pub fn marks(&self) -> &[DamageMark] { &self.marks }   // read-only view
    pub(crate) fn record_mark(&mut self, description: String) { /* ... */ } // only this crate
}

pub struct Rental {
    id: RentalId,
    reservation: ReservationId,       // by id, not by value
    car: Option<CarId>,               // by id, not by value
    check_out: Inspection,            // owned by the root
}

impl Rental {
    pub fn record_damage_at_pickup(&mut self, description: String) -> Result<(), RentalError> {
        // the root checks the rule, then delegates to its child
        /* if self.status != Reserved { return Err(...) } */
        self.check_out.record_mark(description);
        Ok(())
    }
    pub fn check_out(&self) -> &Inspection { &self.check_out } // &, not &mut: look, don't touch
}
```

- **Ownership:** `Rental` *owns* its `Inspection`, which owns its `Vec<DamageMark>`. There is exactly one path to a mark: through the root.
- **`&` versus `&mut`:** the getter returns `&Inspection` (a shared, read-only reference). Outside code can read marks but can't call a method that needs `&mut self` on them.
- **Visibility levels:** `pub` means outside the crate; `pub(crate)` means only this crate (the bounded-context crate, [2.10](10-modular-monolith.md)); private means this module and its children. Use the narrowest.
- **One writer at a time:** Rust allows only one `&mut` borrow at a time, which mirrors the aggregate rule "one transaction modifies one aggregate". The match is a nice coincidence, not a substitute for database-level concurrency control, because two *requests* are two separate in-memory copies.

---

## Why aggregates reference each other by ID

This is the third "Done when you can" line. A `Rental` refers to its reservation and car by `ReservationId` and `CarId`, not by holding a `Reservation` or a `Car` object.

The rule (Vernon's Effective Aggregate Design, which states it as one of its rules of thumb) exists for several reasons:

1. **It makes the boundary explicit.** A pointer to another aggregate's object invites the idea that you can reach through it and change it. An id says "that's somewhere else, ask for it if you need it".
2. **Transaction scope stays clear.** If `Rental` held a `Car`, the code could modify the car and the rental in one method, i.e. in one transaction, and the boundary would quietly become "Rental + Car + everything the car points to". The rule "one transaction modifies one aggregate" would be broken by habit.
3. **Loading cost is bounded.** With pointers, loading a rental means loading its car, the car's branch, the branch's other cars, and so on. This is the object-graph explosion that makes naive ORMs slow. With ids you load exactly what you need.
4. **Aggregates can live in different places.** With ids, the `Car` can be in another context, another database, or another service ([1.8](../module_1/08-bounded-contexts.md)). A pointer cannot cross a process boundary. This is what lets you split a modular monolith later ([2.10](10-modular-monolith.md)).
5. **Consistency expectations are honest.** A held pointer implies the other object is "live" and consistent. An id says the other aggregate may have changed since, which is true.
6. **Smaller memory and simpler persistence.** One row (or document) per aggregate, with foreign keys as plain values.

**Rust specifics.** The language pushes you toward this anyway. A struct that holds a reference to another aggregate needs a **lifetime** (`&'a Car`), or shared ownership with `Rc<RefCell<Car>>` / `Arc<Mutex<Car>>`. Both produce awkward, hard-to-save structures. Ids are plain `Copy` values that cross threads, requests and databases without friction. If you find yourself reaching for `Rc<RefCell<..>>` between domain objects, treat it as a design smell: it often means you are trying to link two aggregates by pointer.

**Using the other aggregate.** When the rental needs something from the car (is it grounded?), the **application service** loads both aggregates, and a **domain service** or the caller passes the needed facts into the method, as in `rental.pick_up(car.is_grounded())` or `rental.pick_up(&car_view)`. The rental doesn't fetch it ([2.6](06-domain-and-application-services.md)).

**What an ID reference does not give you.** Referential integrity. The database can still enforce a foreign key inside one database, but across contexts nobody does: a `ReservationId` might refer to a reservation that was deleted. That's the price of independence, and why consumers must handle "not found" gracefully.

---

## One transaction, one aggregate

The practical rule that falls out of the above:

> A single transaction should create or modify **one** aggregate.

Why:

- Locking, version checks and rollback apply to one unit, so contention stays predictable.
- If a use case seems to need two aggregates changed atomically, one of three things is true: the boundary is wrong (they're really one aggregate), the second change can be eventually consistent (use an event, [2.5](05-designing-aggregates-size.md) and [2.7](07-domain-events.md)), or you've found a rare case that justifies breaking the rule consciously.
- It prepares you for distribution: once aggregates live in different services, a transaction across them isn't available at all (Module 9).

A transaction *may* read other aggregates. The rule is about what you **write**.

---

## Aggregate roots, repositories and identity

- **One repository per aggregate root** ([2.8](08-repositories-persistence-ignorance.md)), none for children.
- **Children have local identity.** A `DamageMark` can be addressed as "mark 3 of this inspection of rental R-4821". Outside the aggregate, nobody refers to a mark without naming the root.
- **Creating and deleting:** the root's lifecycle governs the children. When you delete the root, the children go with it (in Rust, they're dropped with it; in a database, a cascading delete or a single-document delete).

---

## How aggregates fail in practice

- **Too big:** loads slowly and contends on hot rows (the subject of [2.5](05-designing-aggregates-size.md)).
- **Wrong boundary:** a rule that really spans two aggregates is "enforced" with a read-then-write across two transactions, with a race in between.
- **Anemic root:** the root is a bag of data and the rules live in a service that mutates `pub` fields ([2.1](01-choosing-a-modeling-approach.md)).
- **Leaked children:** a getter returns `&mut Vec<DamageMark>`, and the invariant "marks frozen after pickup" is now unenforceable.
- **Child by reference:** `Rental` holds a `Car`, and a save of the rental silently saves the car.
- **No version check:** two concurrent requests each load the aggregate, modify it and save it, and the second silently overwrites the first ([2.8](08-repositories-persistence-ignorance.md)).

---

## Common misconceptions

- **"An aggregate is a group of related tables or objects."** It's a group of objects that must be **consistent together**. Mere relatedness isn't enough: customers relate to orders, but that doesn't make them one aggregate.
- **"The root should expose everything for convenience."** The root exposes *behavior* and read-only views, not internals.
- **"Aggregates are mainly about performance."** They're about consistency. Performance is a consequence of keeping them small.
- **"Child entities can reference anything."** Children can refer to other entities *inside* the same aggregate and to other aggregate **roots by id**.
- **"The database foreign key is the aggregate boundary."** The boundary is a business consistency requirement; foreign keys are a storage detail.

---

## Try it (10 min)

Kestrel's **Car** in Rental Operations has: id, plate, class, branch, status (`Ready`, `OnRent`, `Grounded`, `InTurnaround`), fuel level, odometer, a list of `DamageMark`s from the last inspection, and a list of `ServiceRecord`s (maintenance history).

1. Write two invariants that involve more than one field.
2. Is `ServiceRecord` inside the `Car` aggregate? What question decides it?
3. Which references would be by id?

(Model answer in the self-test.)

---

## Apply it at work

- Find one class in your code that is *already* behaving like an aggregate root (everything goes through it). Find one that should be but isn't (many callers poke at its children).
- Write down two invariants that your system enforces, and where each is checked. Is it checked in one place or several?
- Find one place where two entities are saved in the same transaction. Is there a single invariant that justifies it?

---

## Self-test

**1. Define "invariant" and give examples.**

<details>
<summary>Model answer</summary>

An invariant is a business rule that must hold true whenever a transaction commits, concerning data inside one aggregate: for example "a rental in `PickedUp` always has exactly one assigned car", "check-in cannot exist without check-out", "extension days never exceed 28", or "sold never exceeds the sell limit". If breaking it would make the data illegal or meaningless for the business, it's an invariant. If breaking it would merely be undesirable and can be repaired later, it's a policy that can be eventually consistent.

</details>

**2. *Practice:* Give three invariants from the capstone domain and the aggregate each belongs to.**

<details>
<summary>What a good answer contains</summary>

- Three rules phrased as "always true" facts about *your* ShopFlow aggregates, each involving more than one field or child object.
- For each: the aggregate that owns it, the method that enforces it, and what would happen to the business if it were briefly false (to confirm it's a true invariant).
- At least one example that you decided is **not** an invariant after asking that question, with a note on what eventually consistent mechanism handles it.
- No invariant that spans two aggregates without a comment about why this means they might be one.

</details>

**3. Why may external code change an aggregate only through its root?**

<details>
<summary>Model answer</summary>

Only the root can see the whole aggregate and so can check invariants that involve several members. If outside code could change a child directly, it could bypass those rules (adding a damage mark after pickup, for example). A single entry point makes the aggregate understandable, gives one unit of loading, saving and locking, and lets the internals change without touching callers. In Rust you enforce this with private fields, read-only getters (`&T`) and narrow visibility (`pub(crate)`).

</details>

**4. Why do aggregates reference each other by ID and not by object pointer?**

<details>
<summary>Model answer</summary>

IDs make boundaries explicit and keep one transaction to one aggregate: a pointer invites reaching through it and modifying another aggregate in the same transaction. They bound loading cost (no object-graph explosion), let aggregates live in other contexts, databases or services, and are honest about consistency (the other aggregate may have changed). In Rust, references between aggregates would need lifetimes or `Rc<RefCell<..>>`, which complicates persistence; plain `Copy` ids avoid that.

</details>

**5. What does "one transaction modifies one aggregate" imply when a use case seems to need two?**

<details>
<summary>Model answer</summary>

Either the two are really one aggregate (a missed invariant ties them together), or the second change can be eventually consistent through a domain event and a later reaction, or it's a rare case where you consciously accept a larger transaction. Reading other aggregates inside a transaction is fine; the rule concerns writes.

</details>

**6. Try-it answer: Kestrel's `Car` aggregate.**

<details>
<summary>Model answer</summary>

Two invariants: "a `Grounded` car is never `Ready`" (status and reason together), and "odometer never decreases" (compares a new reading with the current one). `ServiceRecord`s are probably **not** inside the Car aggregate in Rental Operations: the deciding question is "does any invariant of the car need the service history to be consistent in the same transaction?" Servicing and its history are Maintenance's concern (in Fleetman today), and keeping history inside the car would make it grow without bound. By id: `branch`, `class` (a value), and service records by `CarId` in their own context.

</details>

---

## Go deeper

- [LDDD] Chapter 6 ("Tackling Complex Business Logic"), the aggregate section. *Why:* the clearest short definition: aggregate as a consistency boundary, and the transaction rule.
- [EAD] Vernon, "Effective Aggregate Design", part 1. *Why:* the foundation, with the argument that invariants, not object graphs, define the boundary. Note: the essay's rules are paraphrased here from memory, because the PDFs could not be extracted when this handbook was written. Read the original and check the wording.
- [DDDR] Evans, "Aggregates". *Why:* the original definition of root, boundary and "outside references go to the root only".
- [IDDD] Vernon, "Aggregates" chapter. *Optional:* the long treatment with the Scrum-management example.
