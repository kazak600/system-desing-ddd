# 2.8 Repositories and persistence ignorance

> Module 2 · 40 min · Previous: [2.7](07-domain-events.md) · Next: [2.9 Architecture styles: layered, hexagonal, clean](09-architecture-styles.md)

## Done when you can

- Write a Rust repository trait for the order aggregate and explain where it is defined (domain or application module or crate) and why.
- Explain why there is no repository for child entities inside an aggregate.
- Explain how a version field prevents lost updates when two requests modify the same aggregate.

---

## What a repository is

A **repository** gives the domain **collection-like access to aggregates**. You ask for an aggregate by identity, change it, and put it back, as if aggregates lived in an in-memory collection, without the domain knowing *how* they're stored.

Evans' framing: the repository hides the machinery of persistence behind a simple interface, so that domain code reads like "get the rental, call `pick_up`, store the rental". Two properties define it:

1. **One repository per aggregate root** ([2.4](04-aggregates-consistency-boundaries.md)). It loads and saves *whole aggregates*, consistent as of one version.
2. **Its interface is expressed in domain terms** (`RentalId`, `Rental`), never in SQL, rows or ORM types.

### Persistence ignorance

**Persistence ignorance** means the domain model is unaware of how it is stored. In practice it means:

- the domain crate has **no dependency** on a database driver, an ORM or a serialization format used for storage;
- domain types carry **no storage annotations** (no table names, no column mappings, no `#[derive(sqlx::FromRow)]` on a domain struct);
- the same aggregate can be stored in Postgres, in memory or in a document store without changing a line of the model.

This is the "why" behind the third rule of [2.9](09-architecture-styles.md): the domain doesn't import the database. In Rust you can **enforce** it: the domain crate's `Cargo.toml` simply doesn't list `sqlx`, and the code can't compile if someone imports it.

Persistence ignorance is a goal with honest limits. The model *will* contain things that exist only because of persistence: an `id` assigned at creation, a `version` for concurrency control. Accept a small, well-understood leak rather than contorting the model.

---

## The trait

An example for Kestrel's `Rental`, taken from a version that compiled and passed its tests:

```rust
#[derive(Debug, PartialEq, Eq)]
pub enum RepositoryError {
    NotFound,
    // Someone else saved a newer version since this aggregate was loaded.
    Conflict { loaded: u64, stored: u64 },
    // Real implementations also have Storage(Box<dyn Error>) for I/O failures.
}

pub trait RentalRepository {
    fn get(&self, id: RentalId) -> Result<Rental, RepositoryError>;
    // Succeeds only if the stored version still equals the version this aggregate was loaded with.
    fn save(&self, rental: &Rental) -> Result<(), RepositoryError>;
}
```

Design choices, each one deliberate:

- **`get` by id, and `save`** (plus a creation method in a real one). Resist adding `find_by_status`, `find_by_date`, `find_by_whatever` for screens and reports. Those are **queries** and belong in a separate read side ([9.8 CQRS] later); the repository serves the *write* side, which loads an aggregate to change it. A few targeted lookups the domain truly needs (for example "find the active rental of this car") are fine.
- **Returns the whole aggregate**, never a part of it. Callers don't get a child to modify.
- **Errors are domain-level** (`NotFound`, `Conflict`), not database error codes. The adapter translates (a unique-violation or `rows_affected == 0` becomes `Conflict`).
- **No generic `Repository<T>` with `find_all`, `delete`, `update` for everything.** That's the CRUD interface and invites anemic models. Give each aggregate the operations its use cases need.
- **No transaction types in the signature.** The unit of work (transaction) is managed by the application layer or by the adapter, so the trait stays free of database concepts. How you thread a transaction through (a closure, a unit-of-work object) is a Module 3 and Capstone 3 topic.
- **`&self` rather than `&mut self`:** the repository is shared by many requests, and implementations use interior mutability or a connection pool.

If you use `async` in the real adapter, `async fn` in traits is supported by current Rust. Using the trait as `dyn Trait` then needs extra work, so most projects pass the concrete repository type as a generic parameter. See [2.6](06-domain-and-application-services.md).

### Where the trait is defined, and why

This is part of the first "Done when you can" line. Three places are common:

| Place | Argument |
|---|---|
| **Domain layer** (Evans and Vernon's classic answer) | The repository is part of the domain's vocabulary: "the collection of all rentals". The domain *describes* what it needs. |
| **Application layer** (common in hexagonal and clean architecture) | Only the application service calls the repository. The domain model itself doesn't load aggregates, so the trait is a **port** of the use-case layer ([2.9](09-architecture-styles.md)). |
| **Infrastructure / adapter crate** | **Wrong.** Then the application depends on the infrastructure, which inverts the dependency rule. |

Both of the first two are defensible. They share the essential point: **the trait is defined on the *inside* (next to the code that uses it), and the implementation lives on the *outside*** (an adapter that depends on the trait, not the other way round). This is the **dependency inversion principle**: high-level policy owns the interface, low-level detail implements it.

**Recommendation for this course:** define `RentalRepository` in the context's **application** layer (the "ports" module of the core crate), because that's where it is used, and keep the domain crate completely free of it, unless a domain service must itself call a repository. State your choice and reason in your ADR.

In a Cargo workspace the dependency direction is then checkable:

```
rental-ops-adapters-postgres ──depends on──► rental-ops-core (domain + application + ports)
                                    (never the other way)
```

The core crate does not list the adapter crate in its `Cargo.toml`, so the compiler won't allow the core to use the adapter.

---

## Why there is no repository for child entities

This is the second "Done when you can" line.

Child entities (the `DamageMark`s of an inspection, the lines of an invoice) are **part of the aggregate**. A repository for them would let code load and change a child **without going through the root**, which defeats the aggregate:

- The root couldn't enforce invariants that involve the child ("check-out marks are frozen after pickup", "the sum of the lines equals the total").
- Two requests could change different children of one aggregate in separate transactions, each valid alone, and break a rule that spans them.
- The version number lives on the root. A child saved separately wouldn't be covered by the version check.
- The aggregate would stop being the unit of load and save.

So children are reached **only via the root**: load the `Rental` (which brings its inspections), call a method on the root, and save the `Rental`. If you need to *display* damage marks across many rentals, that's a query on a read model, not a `DamageMarkRepository`.

Note what this implies for the adapter: it **maps the whole aggregate** to storage and back, perhaps to several tables (`rentals`, `inspections`, `damage_marks`), but the trait exposes only the root. Persistence details may be split, but the domain interface isn't.

---

## Optimistic concurrency with a version field

This is the third "Done when you can" line.

### The lost update

Two counter agents act on the same rental at the same moment. Without protection:

```
time ─────────────────────────────────────────────────────────────►
Agent A:  load rental (v=0, Reserved)
Agent B:  load rental (v=0, Reserved)
Agent A:  pick_up()  → status = PickedUp
Agent B:  cancel()   → status = Cancelled          (valid: B saw Reserved)
Agent A:  save  → stored: PickedUp
Agent B:  save  → stored: Cancelled    ← A's pickup is silently overwritten
```

Each agent's operation was valid against what they loaded. But the car is now on the road under a rental that says `Cancelled`. This is a **lost update**: the second write silently discards the first.

### The fix: compare-and-set on a version

Give the aggregate root a `version` (a number, starting at 0). It travels with the aggregate:

1. **Load:** the repository returns the aggregate with the version it has in storage (`version = 0`).
2. **Modify** in memory.
3. **Save:** the repository writes **only if the stored version still equals the loaded one**, and increments it. In SQL:

```sql
UPDATE rentals
   SET status = $1, version = version + 1
 WHERE id = $2 AND version = $3;     -- $3 is the version we loaded
-- rows_affected = 1 → success (stored version becomes 1)
-- rows_affected = 0 → someone else saved first: Conflict
```

Replaying the scenario:

```
Agent A:  load (v=0);  pick_up
Agent B:  load (v=0);  cancel
Agent A:  save WHERE version=0   → OK, stored v=1
Agent B:  save WHERE version=0   → 0 rows updated → Conflict { loaded: 0, stored: 1 }
```

The second writer is told, *at the moment of writing*, that its view was stale. Agent B must reload, see `PickedUp`, and re-decide (the cancel will now be refused by the domain). No update is lost.

A test that demonstrates it with the in-memory repository (from a passing test):

```rust
#[test]
fn second_writer_with_stale_version_is_rejected() {
    let repo = InMemoryRentals::new();
    repo.insert_new(&Rental::reserve(RentalId(1)));

    let mut a = repo.get(RentalId(1)).unwrap();   // both load version 0
    let mut b = repo.get(RentalId(1)).unwrap();
    a.pick_up(false).unwrap();
    b.cancel().unwrap();

    assert_eq!(repo.save(&a), Ok(()));
    assert_eq!(repo.save(&b), Err(RepositoryError::Conflict { loaded: 0, stored: 1 }));
}
```

### Properties and trade-offs

- **Optimistic** because it assumes conflicts are rare, takes no lock while the user thinks, and detects the conflict at save time. The alternative is **pessimistic locking** (`SELECT ... FOR UPDATE`), which prevents conflicts by making others wait (3.5 covers both in depth). Optimistic is the default choice for aggregates because it scales with small aggregates ([2.5](05-designing-aggregates-size.md)).
- **What to do on `Conflict`:** for an automated use case (a message handler), **retry the whole use case** (reload, decide again) a few times with a bounded count and some jitter. For an interactive request, report it ("this rental changed, please review") or retry if the command is safe to re-decide. Never blindly re-apply the old in-memory state on top of the new one, because that recreates the lost update.
- **It performs badly under high contention** on one aggregate, since many writers race and most retry ([2.5](05-designing-aggregates-size.md): 20 writers cause up to 210 attempts). The cure is smaller aggregates or a different design, not "more retries".
- **It protects the aggregate, not the world.** Rules that span aggregates still need other mechanisms (Module 3.4: isolation levels; Module 9: sagas).
- **A version-per-row is not the same as a timestamp.** Timestamps can collide and clocks can drift; an integer incremented by the writer is exact (Module 8.2).
- **Where the version lives:** on the aggregate root as a field maintained by the repository. This is the small, accepted leak mentioned earlier. The domain methods never touch it.

---

## Mapping between aggregate and storage

- **Keep a separate storage representation** (a "record" or "row" struct) in the adapter. The adapter converts `Rental ↔ RentalRecord`. This keeps `sqlx`-style derives and column names out of the domain, at the cost of mapping code. It's the price of persistence ignorance, and it's mostly mechanical.
- **Rehydration, not construction.** When loading, the adapter rebuilds the aggregate through a narrowly visible function (`pub(crate) fn rehydrate(...)`, like the one in the tested version of this sketch), **not** through the public factory that enforces creation rules and emits "created" events ([2.3](03-entities-identity-lifecycle.md)). In Rust, `pub(crate)` means the adapter in the *same crate* can use it, but other crates can't. If the adapter lives in a separate crate, you need either a public rehydration function (document that it's only for repositories) or a separate "snapshot" type that the domain can consume.
- **Value objects** map to columns or JSON; children to child tables; references to other aggregates to plain id columns.
- **Load the whole aggregate; save the whole aggregate.** Write only changed rows if you like (an optimization), but inside one transaction and one version check.
- **N+1 queries:** a repository that loads children with one query per child is a classic trap. Load the aggregate in a fixed, small number of queries.

---

## Testing with an in-memory repository

Because the trait is an interface, the in-memory implementation is the test double used by all domain and application tests, and it is also a **contract** that the real adapter must satisfy. Write the contract tests once ("saving then loading returns the same aggregate", "a stale version conflicts", "a missing id is `NotFound`") and run them against both implementations. Capstone 2 uses the in-memory version; Capstone 3 adds PostgreSQL and the same tests.

---

## How repositories fail in practice

- **Leaky repository:** returns query builders, ORM entities or raw rows. Domain code now depends on the storage.
- **Generic CRUD repository for everything:** `find_all`, `update(entity)` and `delete(id)` for every aggregate, which gives callers permission to bypass rules.
- **Business logic in the repository:** "if status is closed, skip saving". The decision belongs in the domain.
- **No version check:** `save` is an unconditional `UPDATE`, so lost updates are silent. The most common and most dangerous mistake.
- **Saving partial aggregates:** updating only the status column "for speed", skipping the invariants.
- **Repositories for children:** see above.
- **A repository per table instead of per aggregate.**
- **Hidden transactions:** `save` opens its own transaction, so a use case that must change an aggregate and write an outbox row can't make them atomic. Make the transaction boundary explicit.

---

## Common misconceptions

- **"A repository is a DAO."** A DAO wraps a table; a repository wraps an aggregate and speaks the domain's language.
- **"An ORM is my repository."** The ORM is a tool *inside* the adapter. The repository is the domain-facing interface.
- **"Persistence ignorance means the model can't have an id or a version."** It means no storage *dependencies* and no storage *logic*, with those two small attributes tolerated.
- **"Repositories need `find_by_*` for every screen."** Screens query a read model. The repository loads aggregates to change them.
- **"Version fields are only for databases."** The in-memory repository enforces the same rule. It's part of the repository's contract.

---

## Try it (10 min)

Kestrel's `Reservation` aggregate has a root and a list of `AddOn`s (child seat, GPS).

1. Write the repository trait (three methods at most).
2. Which operations would you *not* put on it, and where do they go?
3. Two agents add an add-on to the same reservation at the same time. Draw the timeline with versions, and say what each agent sees.
4. Would you retry automatically on `Conflict`? What is the condition?

---

## Apply it at work

- Find the code that persists your most important aggregate. Is there a version check? What happens if two requests save at the same time?
- Does a domain class import a database or ORM type? What would it take to remove it?
- List the `find_*` methods on your biggest repository. Which are writes' needs and which are screens' needs?

---

## Self-test

**1. *Practice:* Write a Rust repository trait for the order aggregate and explain where it is defined and why.**

<details>
<summary>What a good answer contains</summary>

- A trait with `get(id)` and `save(&aggregate)` (and creation if you separate it), in domain types only.
- Domain-level errors (`NotFound`, `Conflict`), no storage types.
- A stated location (application layer or domain layer), the dependency-inversion argument, and the point that the implementation lives in an adapter that depends on the trait.
- A note on what you deliberately left out (`find_all`, `delete`, `update`, query methods) and where those needs go.
- A sentence on how the Cargo dependency direction makes the rule checkable.

</details>

**2. Why is there no repository for child entities inside an aggregate?**

<details>
<summary>Model answer</summary>

Because children must be changed only through the root, which enforces the aggregate's invariants and holds the version. A child repository would allow loading and saving a child alone, bypassing those rules and the version check, and letting two requests change one aggregate in separate transactions. The aggregate is the unit of load, save and concurrency control, so the repository is per root.

</details>

**3. Explain how a version field prevents lost updates.**

<details>
<summary>Model answer</summary>

Each aggregate carries a version number loaded with it. On save, the repository writes only if the stored version still equals the loaded one (`UPDATE ... WHERE id = ? AND version = ?`) and increments it. If two requests loaded version 0, the first save succeeds (stored version 1), and the second finds 0 rows updated and reports a conflict instead of silently overwriting. The second request must reload and re-decide.

</details>

**4. *Practice:* Implement the in-memory repository with version checking and a test of the two-writer scenario.**

<details>
<summary>What a good answer contains</summary>

- `get` returns a clone or a rebuilt aggregate with the stored version; the stored state isn't aliased with the caller's copy.
- `save` compares versions, writes and increments atomically (under a lock), and returns `Conflict` with both versions.
- A test where two loaded copies are changed and saved in sequence, asserting the second fails and the first change survives.
- A test that an unknown id returns `NotFound`.
- A concurrency test with several threads and a retry loop that ends with every change applied exactly once.

</details>

**5. What should an application service do on `Conflict`?**

<details>
<summary>Model answer</summary>

Reload the aggregate and run the use case again (the domain may now refuse), with a bounded number of attempts and jitter for automated handlers, or report the conflict to an interactive caller. It must never re-apply the stale in-memory state on top of the new stored one.

</details>

---

## Go deeper

- [IDDD] Vernon, "Repositories". *Why:* collection-oriented vs persistence-oriented repositories, and where the interface lives.
- [DDDR] Evans, "Repositories". *Why:* the original contract: one per aggregate root, domain-facing interface.
- [EAD] Vernon, part 1 and the concurrency discussion. *Why:* optimistic concurrency as the default for small aggregates (paraphrased here from memory; check the original).
- [DDIA] Kleppmann, the section on preventing lost updates (Module 3.5). *Optional now:* the database-level view of the same problem.
