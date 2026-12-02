# 2.6 Domain services and application services

> Module 2 · 40 min · Previous: [2.5](05-designing-aggregates-size.md) · Next: [2.7 Domain events](07-domain-events.md)

## Done when you can

- Explain the difference and give one example of each from the capstone.
- Recognize an "anemic domain model" where all logic leaked into services.

---

## Two different things called "service"

The word "service" covers three unrelated ideas in everyday speech, and mixing them is the origin of the anemic model:

| Kind | What it is | Where it lives | Has business rules? |
|---|---|---|---|
| **Domain service** | A stateless operation of the *domain* that doesn't naturally belong to one entity or value object | Domain layer | **Yes**, that is its whole purpose |
| **Application service** | The entry point of a *use case*: orchestrates loading, calling the domain, saving and publishing | Application layer | **No**, it only coordinates |
| **Infrastructure service** | Technical capability behind a port: sending email, calling the payment provider, a clock | Adapters | No |

(And "microservice" is something else again: a deployment unit, [1.2](../module_1/02-domain-subdomains-problem-solution-space.md).)

---

## Domain services

Evans' definition: when a significant process or transformation in the domain is not a natural responsibility of an entity or value object, add an operation to the model as a standalone **service**, expressed in the language of the domain. It should be **stateless**, and its interface should be defined in terms of other domain elements.

### When you need one

Use a domain service when the rule **needs several aggregates or external knowledge and belongs to none of them**:

- The rule involves **two or more aggregates** that you must not merge ([2.5](05-designing-aggregates-size.md)). The free-upgrade policy needs the rental's booked class, the number of ready cars of that class at the branch (from the `Car` aggregates) and the class order (from a catalog). No single aggregate owns all three.
- The rule is a **calculation over many things**: the one-way fee depends on the route, the fleet's imbalance and the current demand multiplier.
- The rule is a **policy that varies** and may be swapped: a rounding policy, a cancellation-fee policy.
- The rule doesn't have a natural *owner object* and forcing it into an entity would make the entity depend on things it shouldn't know.

The sketch below (condensed from a tested version) is a pure function in a struct, taking everything it needs as arguments:

```rust
pub struct UpgradePolicy;

impl UpgradePolicy {
    // Free upgrade: the next class up, only when the booked class has no ready car.
    pub fn free_upgrade(
        booked: CarClass,
        ready_in_booked: usize,
        order: &ClassOrder,
    ) -> Option<CarClass> {
        if ready_in_booked > 0 {
            return None;
        }
        let i = order.0.iter().position(|c| *c == booked)?;
        order.0.get(i + 1).copied()   // None when there is no class above
    }
}
```

(In Rust, `?` on an `Option` inside a function that returns `Option` returns `None` early. `.copied()` turns `Option<&T>` into `Option<T>` for `Copy` types.)

Properties to notice:

- **No I/O and no hidden state.** It doesn't read a database. The application service gathers the facts (`ready_in_booked`), and the policy decides. This is why it's trivial to test and why the rule lives in exactly one place.
- **Named in the ubiquitous language** (`UpgradePolicy`, `OneWayFeeCalculator`, `CancellationFeePolicy`), not `UpgradeManager` or `RentalHelper` ([1.5](../module_1/05-ubiquitous-language.md)).
- **It could be a free function.** In Rust a unit struct with associated functions, a module of functions or a trait object are all fine. Use a **trait** when the policy has several interchangeable implementations or must be swapped in tests; use a plain function otherwise. Don't create a trait for a single implementation just because you can.

### What a domain service is *not*

- **Not a place to dump logic you didn't want to put anywhere else.** First ask whether the rule belongs to an entity or a value object. `Money::allocate` belongs on `Money`; `Rental::extend` belongs on `Rental`.
- **Not stateful.** If it keeps state, it's probably an entity.
- **Not an I/O wrapper.** If it loads data from a database to decide, that's orchestration (application) plus a decision (domain).

---

## Application services

An **application service** implements one **use case** (or command): "pick up a car", "confirm a reservation", "extend a rental". It's the layer that **drives** the domain, called by an HTTP handler, a message consumer or a test.

Typical steps, in order:

1. **Load** the aggregate(s) through repositories.
2. **Gather** any facts from other aggregates or services (read-only).
3. **Call** the domain: aggregate methods and domain services.
4. **Save** the changed aggregate (the version check lives in the repository, [2.8](08-repositories-persistence-ignorance.md)).
5. **Publish** the events the aggregate collected, **only after** the save succeeded ([2.7](07-domain-events.md)).
6. Return a result (an id, a view) or a typed error.

It also owns **cross-cutting concerns** that aren't domain rules: the transaction boundary, authorization of the caller, mapping errors to a caller-friendly form, logging and tracing.

```rust
pub struct PickUpCar<'a, R: RentalRepository, C: CarLookup, P: EventPublisher> {
    pub rentals: &'a R,
    pub cars: &'a C,
    pub publisher: &'a P,
}

impl<'a, R: RentalRepository, C: CarLookup, P: EventPublisher> PickUpCar<'a, R, C, P> {
    pub fn execute(&self, rental_id: RentalId, car_id: u64) -> Result<(), AppError> {
        let mut rental = self.rentals.get(rental_id)?;     // 1. load
        let grounded = self.cars.is_grounded(car_id);      // 2. gather a fact from another aggregate
        rental.pick_up(grounded)?;                         // 3. the domain decides
        self.rentals.save(&rental)?;                       // 4. save, with version check
        self.publisher.publish(rental.take_events());      // 5. publish after a successful save
        Ok(())
    }
}
```

Reading the Rust:

- `R: RentalRepository` is a **generic bound**: the service works with any type that implements the repository trait, such as the in-memory version in tests or the Postgres version in production. The compiler generates code for each concrete type (static dispatch, no runtime cost). The alternative is a trait object (`&dyn RentalRepository`), which allows choosing the implementation at run time at the price of a pointer indirection and some trait restrictions. For application services, either is fine; generics are often simpler when you wire things in one place.
- `?` returns early with the error if a step fails, converting the error type through `From` implementations. That's how `RentalError` and `RepositoryError` both become `AppError`.
- If your repository calls are `async` (database access usually is), write `async fn` and be aware that using `async fn` in a trait is supported in current Rust, but using such a trait as a **trait object** (`dyn`) needs extra care or a helper crate. This handbook avoids async in the domain core on purpose: the domain stays synchronous and pure, and async lives in adapters and application services.

**The litmus test for an application service:** can you read the whole method and see *no business rule*, only sequencing? The only `if` statements should be about orchestration ("not found", "conflict, retry"), never about the business ("the car may be upgraded only if...").

### What belongs where: a decision table

| Question | Domain (entity, value object, domain service) | Application service |
|---|---|---|
| "A grounded car cannot be rented" | ✔ | |
| "Only the next class up may be given as free upgrade" | ✔ (domain service) | |
| "Load the rental and the car, then call the domain" | | ✔ |
| "Run in one transaction" | | ✔ |
| "Check that the caller is a counter agent" | | ✔ (authorization) |
| "Convert an `OpenTravel` request into a command" | | adapter |
| "Send the pickup confirmation email" | | ✔ via a port, or a handler reacting to `CarPickedUp` |
| "Retry on version conflict" | | ✔ |
| "Round the total up to the next 5 cents" | ✔ (`Money`) | |

---

## Recognizing an anemic domain model

This is the second "Done when you can" line. Fowler's critique ([MF] "AnemicDomainModel") describes domain objects that are "bags of getters and setters" with all behavior in services. In Rust, the signs are visible at a glance:

```rust
// What the anemic version looks like (sketch):
pub struct Rental {
    pub id: RentalId,
    pub status: RentalStatus,     // pub: anyone may set it
    pub car: Option<CarId>,       // pub
    pub extension_days: u32,      // pub
}

pub struct RentalService { /* repos */ }
impl RentalService {
    pub fn pick_up(&self, id: RentalId, car: CarId) -> Result<(), Error> {
        let mut r = self.repo.get(id)?;
        if r.status != RentalStatus::Reserved { return Err(Error::BadState); }   // rule, in the service
        let car = self.cars.get(car)?;
        if car.status == CarStatus::Grounded { return Err(Error::Grounded); }     // rule, in the service
        r.status = RentalStatus::PickedUp;                                        // direct mutation
        r.car = Some(car.id);
        self.repo.save(&r)
    }
    pub fn extend(&self, id: RentalId, days: u32) -> Result<(), Error> {
        let mut r = self.repo.get(id)?;
        if r.extension_days + days > 28 { return Err(Error::TooLong); }           // another rule, here
        r.extension_days += days;
        self.repo.save(&r)
    }
}
```

**A checklist for detecting it:**

- [ ] **Fields are `pub`** (or there are getters *and* setters for everything).
- [ ] The entity struct has **no `impl` block with behavior**, or only constructors and accessors.
- [ ] The services are named `*Service` or `*Manager` and contain `if` statements about business states.
- [ ] You can **put the entity in an invalid state** from outside (`r.status = PickedUp` with `r.car = None`) and nothing complains.
- [ ] **The same rule appears in two services** (grounded check in `pick_up` and again in `swap_car`).
- [ ] A new developer asks, "Where is the rule for X?" and the answer is "grep the services".
- [ ] Tests of rules require a service **and** a repository (or a mocking framework).
- [ ] Struct fields mirror table columns one-to-one.

**The fix** is mechanical, and it's the shape from [2.3](03-entities-identity-lifecycle.md) and [2.4](04-aggregates-consistency-boundaries.md): make fields private, move each rule into the object that owns the data (`Rental::pick_up`, `Rental::extend`), and slim the service down to orchestration. The service above shrinks to the five-line `PickUpCar::execute` from earlier.

**Remember when anemic is fine.** If the context is a Transaction Script by design ([2.1](01-choosing-a-modeling-approach.md)), the shape above is simply *the design*, and you shouldn't dress it up. Anemia is a problem when you intended a model and ended up with a script.

---

## Services and boundaries

- **Application services are the context's "inbound" API** internally. Other contexts don't call your domain services. They call your published interface ([2.10](10-modular-monolith.md)), which usually delegates to application services.
- **One use case per type or function**, named for the use case (`PickUpCar`, `ConfirmReservation`), keeps them small and focused. A single huge `RentalService` with 25 methods grows into the "manager" antipattern.
- **Don't call one application service from another** to share logic. If two use cases share a rule, the rule is a domain concept: move it into the domain. If they share orchestration, extract a function.
- **Transactions** are opened by the application service around the repository calls, and the in-process event dispatch happens after commit (in Module 9, with the outbox, the event is stored in the same transaction and published afterwards).

---

## Common misconceptions

- **"Services are where business logic goes."** Business logic goes in the domain model. Services coordinate it. A domain *service* is the narrow exception for rules with no natural owner.
- **"A domain service and an application service are the same thing in different layers."** One decides; the other orchestrates.
- **"Every aggregate needs a service."** No. Each use case needs one entry point. An aggregate with rich methods needs very little service code.
- **"Interfaces for every service."** A trait is justified by multiple implementations or a need to fake an *outbound* dependency. A trait for a pure domain service with one implementation adds indirection and nothing else.
- **"Thin application services mean there's no logic."** There's plenty of logic, in the domain. The service is thin because the model is rich.

---

## Try it (10 min)

For each Kestrel behavior, decide *entity method*, *value object method*, *domain service* or *application service*:

1. "Compute the one-way fee for Lyon → Geneva using today's imbalance and the quote's demand multiplier."
2. "When a rental closes, issue the final invoice and release the deposit hold."
3. "Add two `Money` amounts in the same currency."
4. "Check that the counter agent has the 'grant upgrade' permission."
5. "Decide whether a no-show rental's prepayment is refundable."

---

## Apply it at work

- Open the largest `*Service` in your code. For each method, mark each `if` as "business rule" or "orchestration". What fraction is business rules? Where would they live in a model?
- Find a rule that is implemented in two services. Which object owns the data it uses?
- Name one domain service you'd extract (a rule over several aggregates). Which facts does it need passed in?

---

## Self-test

**1. *Practice:* Explain the difference between a domain service and an application service and give one example of each from the capstone.**

<details>
<summary>What a good answer contains</summary>

- Domain service: stateless, expresses a domain rule that doesn't belong to one entity or value object, takes everything it needs as arguments, no I/O, named in the ubiquitous language. *Your* ShopFlow example (for instance a shipping-cost or discount policy that needs the cart, the customer tier and a rate table).
- Application service: one use case, loads, calls the domain, saves, publishes after save, owns the transaction and authorization, contains no business rule. *Your* example (for instance "place order").
- A sentence on how you'd test each (domain service with plain values; application service with fake repositories).
- No example where the domain service reads the database.

</details>

**2. How do you recognize an anemic domain model?**

<details>
<summary>Model answer</summary>

Domain structs with public fields or getters and setters for everything, no behavior beyond accessors, and services full of `if` statements about business states. You can put an entity in an invalid state from outside, the same rule is duplicated across services, rule tests need services and repositories, and the structs mirror tables. The fix is to make fields private and move each rule into the object that owns the data, leaving services with only orchestration. It's not a problem when a Transaction Script was the intended design.

</details>

**3. Why does the application service publish events only after the save?**

<details>
<summary>Model answer</summary>

Otherwise subscribers may react to something that then rolls back, or read data that isn't committed yet. The service saves first, and publishes the collected events only if the save succeeded (Module 9's outbox makes that reliable across crashes). See [2.7](07-domain-events.md).

</details>

**4. Try-it answers.**

<details>
<summary>Model answer</summary>

1. Domain service (needs route, imbalance and multiplier from several places; the application service gathers the facts). 2. Application service reacting to `RentalClosed`: orchestration across Billing and Payments (no new rule). 3. Value object method (`Money::checked_add`). 4. Application service (authorization). 5. A domain rule on `Reservation` (a cancellation-fee policy may be a domain service if it needs data from several places).

</details>

**5. When should a domain service be a trait?**

<details>
<summary>Model answer</summary>

When there are several interchangeable implementations (different cancellation-fee policies per market) or when tests need to swap it. For a single, pure implementation, a plain function or unit struct is simpler, and a trait only adds indirection.

</details>

---

## Go deeper

- [IDDD] Vernon, "Services" and "Application" sections of the chapter on architecture and services. *Why:* the clearest separation of domain, application and infrastructure services.
- [LDDD] Chapter 6, the domain service section, and Chapter 8 ("Architectural Patterns"). *Why:* when a domain service is justified and how application services fit the layers.
- [MF] "AnemicDomainModel". *Why:* the critique in the author's own words.
- [DDDR] Evans, "Services". *Optional:* the original three characteristics of a good domain service.
