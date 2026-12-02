# 2.7 Domain events

> Module 2 · 45 min · Previous: [2.6](06-domain-and-application-services.md) · Next: [2.8 Repositories and persistence ignorance](08-repositories-persistence-ignorance.md)

## Done when you can

- Explain the difference between `PlaceOrder` (command) and `OrderPlaced` (event).
- Explain why internal events and integration events should usually have different schemas.
- Explain the risk of publishing an event before the transaction commits.

---

## What a domain event is

A **domain event** is an immutable record of **something that happened in the domain that the business cares about**, named in the **past tense** in the ubiquitous language: `ReservationConfirmed`, `CarPickedUp`, `RentalClosed`, `CarGrounded`.

You met the idea in EventStorming ([1.7](../module_1/07-big-picture-eventstorming.md)): orange stickies on a timeline. Now the same facts become types in the code. Fowler's early description: an event captures the memory of something interesting that affects the domain.

Why events earn a place in the model:

- **They make implicit state changes explicit.** "A rental was closed" becomes a first-class thing that others can react to, instead of a status column that other code polls.
- **They decouple aggregates and contexts.** The rental doesn't know who cares that it was closed. Billing, Damage Claims, Loyalty and the data platform can each react independently ([2.5](05-designing-aggregates-size.md): eventual consistency between aggregates).
- **They give you an audit trail and a vocabulary** with the business, directly traceable to the EventStorming wall.
- **They're a stepping stone** to outbox, sagas, CQRS and event sourcing (Module 9).

---

## Command vs event

This is the first "Done when you can" line.

| | Command | Event |
|---|---|---|
| Tense | Imperative: "do this" | Past: "this happened" |
| Example | `PickUpCar` | `CarPickedUp` |
| Intent | A **request** that may be refused | A **fact** that cannot be refused |
| Recipients | **One** handler decides | **Zero or many** subscribers react |
| Can fail? | Yes: validation, rules, conflicts | No, it already happened; subscribers may fail, the fact stays |
| Who names it | The caller's intention | The domain's outcome |
| Mutability | Discarded after handling | Immutable forever |

The same moment seen from both sides:

```
caller ── PickUpCar{rental, car} ──►  Rental::pick_up()  ── may say: Err(CarGrounded)
                                         │ success
                                         ▼
                                    CarPickedUp{rental, car, at}   ← a fact, announced to anyone interested
```

Practical consequences:

- **A command is addressed to a specific handler; an event is broadcast.** If you find yourself naming an event after what a subscriber should do (`SendConfirmationEmail`), you've written a command wearing an event's name. Name it for what happened, and let subscribers decide.
- **An event can't be rejected.** The fact `CarPickedUp` is true. If a subscriber can't cope, it retries or raises a problem; it doesn't "undo the event". A later compensating event (`CarPickupReverted`, `PickupVoided`) records a *new* fact.
- **Don't confuse state-change events with notifications of intent.** `RentalExtensionRequested` is itself a fact (a request was made); `RentalExtended` is the later fact (it was approved).

### Good and bad names

| Bad | Why | Better |
|---|---|---|
| `RentalUpdated` | Says nothing; subscribers must diff | `RentalExtended`, `RentalClosed` |
| `CarStatusChanged { from, to }` | A CRUD event that leaks a status model | `CarGrounded`, `CarMadeReady` |
| `SendPickupEmail` | A command | `CarPickedUp` (the email handler is a subscriber) |
| `PickupDone` | Vague | `CarPickedUp` |
| `RentalSaved` | A persistence fact, not a business one | The business event that caused the save |

---

## Designing the event

An event should answer **what happened, to which thing, when, and the facts a subscriber needs to react**:

```rust
// sketch: internal domain event for the Rental aggregate
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum RentalEvent {
    CarPickedUp   { rental: RentalId, car: CarId, at: Timestamp },
    CarReturned   { rental: RentalId, car: CarId, at: Timestamp, branch: BranchId },
    RentalClosed  { rental: RentalId, at: Timestamp },
    RentalCancelled { rental: RentalId, at: Timestamp },
}
```

- **An enum per aggregate** keeps the events for that aggregate together and lets `match` be exhaustive: adding a new event makes every handler that doesn't cover it fail to compile, if you write handlers without a wildcard arm. That is a deliberate property, which turns "a new event was added" into a to-do list.
- **Immutable by construction:** the fields are plain data, and nobody mutates an event after creation.
- **Identity of the thing:** carry the aggregate id.
- **Time:** the moment it *occurred* (domain time), which differs from when it was *recorded* or *processed*. Obtain it from a clock that you can fake in tests ([2.11](11-testing-domain-logic.md)) and never read the system clock inside domain logic.
- **Just enough data.** Include what subscribers will reasonably need (the car, the branch), not the entire aggregate. Chapter 5.3 discusses thin vs fat events across contexts; inside a context there is less at stake because the producer and consumers deploy together.
- **No behavior.** An event is data.

### Collecting events inside the aggregate

The aggregate records the events of its own changes in a list, and the application service takes them after saving. A condensed version of code that compiled and passed its tests:

```rust
pub struct Rental {
    // ...
    events: Vec<RentalEvent>,
}

impl Rental {
    pub fn pick_up(&mut self, car_is_grounded: bool) -> Result<(), RentalError> {
        /* checks, which return Err(..) before anything changes */
        self.status = RentalStatus::PickedUp;
        self.events.push(RentalEvent::CarPickedUp { rental: self.id.0 });
        Ok(())
    }

    // Hands the collected events to the caller and leaves an empty list behind.
    pub fn take_events(&mut self) -> Vec<RentalEvent> {
        std::mem::take(&mut self.events)
    }
}
```

`std::mem::take` swaps the vector out for an empty one and returns the old contents: in one move you hand over the events without cloning and make sure they can't be dispatched twice.

**Why record events inside the aggregate and not publish directly from `pick_up`?**

- The aggregate stays **free of infrastructure** (no message bus, no I/O, [2.9](09-architecture-styles.md)).
- **No event escapes a failed use case.** If `pick_up` returns `Err`, nothing was pushed (checks come first). If the later save fails, the caller never publishes the list.
- Tests can assert "given this state, when this command, then these events" with no broker ([2.11](11-testing-domain-logic.md)).

---

## Internal vs integration events

This is the second "Done when you can" line.

- **Internal (domain) events** are used **inside one bounded context**: between aggregates, and between modules of the same context. The producer and the consumers are developed together and deployed together.
- **Integration events** (sometimes "public events") are published **to other bounded contexts**. They are part of the context's **public contract**, a Published Language ([1.9](../module_1/09-context-mapping.md)). Other teams depend on them, perhaps in other services or other releases.

They usually shouldn't be the same type, for these reasons:

1. **Coupling.** If other contexts consume your internal event, they depend on your internal model. Every refactor of your aggregate becomes a breaking change for them, and you lose the freedom that bounded contexts are supposed to give you.
2. **Different audiences, different content.** An internal event may carry `damage_marks: Vec<DamageMark>` with internal ids and fields. The outside world needs a stable, minimal, documented shape (an event for Billing needs the rental id, the closing time and the charges, not your inspection structure).
3. **Different language.** Inside Rental Operations it's `RentalClosed`. For a published stream, a more precise, context-neutral name and fields may be right. Another context may need to translate your event into its own language anyway.
4. **Versioning and evolution.** Internal events change whenever the model does. Integration events need an explicit version and compatibility rules (Module 5.4).
5. **Privacy and security.** Internal events may contain data other contexts must not receive (driver's license details). The public event includes only what is permitted.
6. **Granularity.** Many internal events collapse into one meaningful public event (`RentalClosed` after a sequence of internal steps), or one internal event fans out into several.

So the flow is: **aggregate → internal domain event → (inside the context) a handler translates it → integration event** with its own versioned schema → published (through the outbox, Module 9).

```mermaid
flowchart LR
  A["Rental aggregate"] -->|"internal: RentalEvent::RentalClosed"| H["Handler in Rental Operations"]
  H -->|"translate"| I["Integration event: rental.closed v1"]
  I --> B["Billing"]
  I --> C["Damage Claims"]
  H -->|"internal reaction"| K["Car aggregate: mark ready for turnaround"]
```

A sketch of the integration event, with an envelope (the details of the envelope are the topic of chapter 5.3; here you only need the idea that it's a separate, versioned contract):

```text
{
  "event_id":     "6a0c...",            // unique, for idempotent consumers
  "type":         "rental.closed",
  "version":      1,
  "occurred_at":  "2026-06-07T10:14:00Z",
  "rental_id":    "R-4821",
  "pickup_branch":"LYS-AIR",
  "return_branch":"GVA-AIR",
  "km_driven":    842,
  "fuel_shortfall_l": 6
}
```

When is it fine to use one type for both? Inside a **very small, young context** where nothing is published yet, it's pragmatic to start with internal events only and add integration events when the first consumer outside the context appears. Don't expose the internal enum to other crates by accident ([2.10](10-modular-monolith.md)): in Rust, keep it `pub(crate)` until you consciously publish.

---

## Dispatching: when events are delivered

Once the aggregate has collected events, there are two common ways to deliver them to handlers *inside* the context:

1. **In the same transaction, before commit.** The handler runs while the transaction is open and can change other aggregates in the same transaction. Handy, but it breaks "one transaction, one aggregate" ([2.4](04-aggregates-consistency-boundaries.md)), grows transactions and makes failures in a handler abort the original change.
2. **After commit.** The application service saves, commits, *then* dispatches. Each handler runs in its **own** transaction, and handlers are eventually consistent with the original change. This is the default recommendation, and what the earlier `PickUpCar` does.

For delivery *across* contexts, you want reliability beyond a function call: the **transactional outbox** (Module 9.4).

---

## The risk of publishing before the commit

This is the third "Done when you can" line. Suppose `PickUpCar` publishes `CarPickedUp` and *then* commits.

**Failure case 1: the ghost event.** The publish succeeds. The transaction then fails: the version check loses a race ([2.8](08-repositories-persistence-ignorance.md)), the database is down, or a constraint is violated. Subscribers have been told that a car was picked up, Billing starts a rental, the loyalty module awards points, and the rental is still `Reserved` in the database. The system has **announced a fact that never happened**, and nobody can easily retract a published event.

**Failure case 2: the race with a fast subscriber.** The event is delivered and a subscriber immediately **reads** the data to react ("load the rental"), before the transaction commits. It sees the old state (still `Reserved`) or nothing at all, and acts on stale information, or fails with "not found".

**Failure case 3 (the reverse, when you publish *after* commit):** the commit succeeds, then the process crashes before publishing. The fact happened, and **nobody was told**: the car is on rent but Billing never knows. This is the **dual-write problem**: you can't atomically write to a database and to a broker. It is solved by writing the event to an **outbox table in the same transaction** as the state change and publishing from there, giving at-least-once delivery (Module 9.4). For now, remember the rule: **publish after commit, never before, and understand that "after commit" alone still has a crash window that the outbox closes.**

A rule of thumb for this module: **state change and "intent to publish" are made durable together; actual publishing happens afterwards.**

---

## Events and the rest of the design

- **Eventual consistency between aggregates** ([2.5](05-designing-aggregates-size.md)) is implemented by handlers reacting to events. Make them **idempotent**, because events can be delivered more than once (Module 9.3).
- **Ordering:** events from one aggregate are ordered by its version. Across aggregates there's no global order to rely on.
- **Event sourcing** (Module 9.9) is the step where the events are the stored state. Here events are a by-product of changes and the state is stored normally.
- **EventStorming** ([1.7](../module_1/07-big-picture-eventstorming.md)) is where the event names come from. Reuse the wording from the wall.

---

## Common misconceptions

- **"Events are messages on a broker."** A domain event is a concept in the model. A broker is one way to deliver it.
- **"An event can be a command in the past tense."** If it names what the receiver should do, it's a command.
- **"One event type for everything."** `EntityChanged { old, new }` carries no meaning. Subscribers must reverse-engineer what happened.
- **"Internal and integration events are the same, to avoid duplication."** The duplication is the price of independence. Share only what must be shared.
- **"Publish early so subscribers are faster."** You trade a little latency for ghost events and races.

---

## Try it (10 min)

Kestrel's Reservations context cancels a reservation.

1. Write the command, the internal domain event(s) and the integration event, with names.
2. Which fields would the internal event hold that the integration event must **not** expose?
3. Which subscribers (inside and outside the context) react, and does any of them need an atomic guarantee with the cancellation?
4. What happens to a subscriber that receives the event twice?

---

## Apply it at work

- Find a place in your code that publishes a message right after (or inside) a database transaction. Which of the three failure cases can happen there?
- List the "events" your system emits today. Which are business facts and which are `EntityUpdated` noise?
- Find one consumer outside your team that depends on an event shape. What would break if you renamed a field?

---

## Self-test

**1. Explain the difference between `PlaceOrder` (command) and `OrderPlaced` (event).**

<details>
<summary>Model answer</summary>

`PlaceOrder` is an imperative request addressed to one handler that decides whether to do it, and it can be refused. `OrderPlaced` is a past-tense, immutable fact that something already happened, broadcast to any number of subscribers, who can react but not reject it. The naming test: if the name says what the receiver should do, it's a command. An event is named for what happened in the domain.

</details>

**2. Why should internal events and integration events usually have different schemas?**

<details>
<summary>Model answer</summary>

Integration events are a public contract between teams, so they need to be stable, minimal, versioned and in a language other contexts can use. Internal events change whenever the model does and may contain data (internal ids, personal information) that must not leave the context. Sharing one type couples other contexts to your internal model, so every refactor becomes a breaking change. Translate internal events into integration events at the boundary.

</details>

**3. Explain the risk of publishing an event before the transaction commits.**

<details>
<summary>Model answer</summary>

If the transaction later fails, subscribers have acted on a fact that never became true (a ghost event), and a published event can't be retracted. A fast subscriber may also read the data before the commit and see stale or missing state. The fix is to publish after commit. After-commit publishing alone can still lose the event if the process crashes between commit and publish, which the transactional outbox (writing the event into the same transaction) solves with at-least-once delivery.

</details>

**4. *Practice:* Implement domain events collected in an aggregate (`take_events`) and a test that proves nothing is published when the use case fails.**

<details>
<summary>What a good answer contains</summary>

- An event enum for one capstone aggregate, past-tense names, ids and a time source passed in.
- Events pushed only after all checks pass, so a failed command leaves the event list unchanged.
- `take_events` using `std::mem::take`, and a test that calls it twice and sees an empty list the second time.
- An application-service test with a fake publisher: a refused command (invalid state) publishes nothing; a version conflict on save publishes nothing; a success publishes exactly the expected events once.
- No clock reads or I/O inside the aggregate.

</details>

**5. Why shouldn't a domain event be named `SendConfirmationEmail`?**

<details>
<summary>Model answer</summary>

It's a command (an instruction for a particular receiver), not a fact. Naming the event for what happened (`ReservationConfirmed`) lets any number of subscribers, including the email handler, decide how to react and lets you add subscribers without changing the producer.

</details>

---

## Go deeper

- [IDDD] Vernon, "Domain Events". *Why:* modeling events, what to put in them, and publishing mechanics.
- [MF] "Domain Event" (eaaDev). *Why:* the original framing as memory of something interesting that happened.
- [LDDD] Chapter 6 (domain events in the model) and Chapter 9 ("Communication Patterns"). *Why:* the distinction between domain and integration events, and the outbox preview.
- [MS] microservices.io, "Transactional outbox" (Module 9.4 reading). *Optional now:* the standard fix for the dual-write problem mentioned here.
