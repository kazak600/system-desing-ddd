# 2.11 Testing domain logic

> Module 2 · 35 min · Previous: [2.10](10-modular-monolith.md) · Next: [Capstone 2](capstone-2-modular-monolith-skeleton.md)

## Done when you can

- Write table-driven tests for the order aggregate's invariants.
- Explain why domain tests should not need a database or network.

---

## Why domain tests are the payoff

Everything in this module was designed to make this chapter easy. If aggregates enforce their own rules ([2.4](04-aggregates-consistency-boundaries.md)), live free of infrastructure ([2.9](09-architecture-styles.md)) and record their own events ([2.7](07-domain-events.md)), then testing a business rule means: build an aggregate in memory, call a method, assert on the result or the events. No database, no HTTP, no mocks.

### Why domain tests should not need a database or network

This is the second "Done when you can" line.

1. **Speed.** A pure test runs in microseconds. A suite with 2,000 rule tests finishes in a second, so you run it on every save. A suite that needs a database takes minutes, and gets run less.
2. **Determinism.** No network, no clock, no shared state: no flaky tests, no "passes locally, fails in CI". A flaky test suite teaches a team to ignore red.
3. **Focus.** When a rule test fails, the *rule* is wrong. With a database in the loop, it might be the schema, a migration, the driver or a timeout.
4. **Design feedback.** If you can't test a rule without a database, that's evidence that the rule is tangled with persistence ([2.1](01-choosing-a-modeling-approach.md): the anemic model; [2.9](09-architecture-styles.md): the dependency rule). Tests are the cheapest architecture check.
5. **Coverage of edge cases.** Business rules have many corner cases (every ✗ cell of a transition table). Cheap tests make it affordable to cover all of them.
6. **Documentation.** A test named `free_upgrade_only_to_next_class_up` is a rule written in the ubiquitous language, verified on every build.

**Where infrastructure tests still belong:** at the adapters (does the Postgres repository really persist and conflict correctly?), and in a few end-to-end checks. Those are a thin layer on top, not the foundation. A healthy shape is many fast domain tests, fewer application-service tests with fake adapters, and few slow integration tests.

---

## Rust testing basics (as used here)

From the Rust Book's chapter on writing tests:

- A function annotated with `#[test]` is a test. `cargo test` builds a test runner that executes all of them.
- Unit tests conventionally live in a `#[cfg(test)] mod tests { ... }` at the bottom of the file they test. The module is compiled only for tests, and `use super::*;` brings the surrounding module's items into scope. It's an ordinary module with ordinary visibility rules, but because it's a *child* of the module under test, it can also see that module's **private** items.
- `assert!`, `assert_eq!` and `assert_ne!` check conditions and, on failure, print both sides (types need `Debug` and `PartialEq` for `assert_eq!`: another reason to derive them on events and errors).
- `#[should_panic]` passes only if the code panics. **Avoid it for domain rules:** domain methods return `Result`, so assert the `Err(...)` value. That's more precise and doesn't conflate a deliberate refusal with a bug.
- Integration tests in a crate's `tests/` directory can only use the crate's **public** API. They're the right place to test a module the way other modules see it ([2.10](10-modular-monolith.md)).

**A guideline about privacy in tests:** the in-file test module can reach private fields, which is convenient and risky. Prefer asserting through the public behavior (methods, returned events, `status()`); reach for private fields only to *arrange* a state you cannot otherwise create without long setup, and ask whether a rehydration helper would be cleaner.

---

## Given–when–then with events

For event-emitting aggregates ([2.7](07-domain-events.md)) the natural structure is:

> **Given** this history or state, **when** this command, **then** these events or this error.

- **Given:** build the aggregate into the required state *through its own public methods* (`reserve`, `pick_up`), so the setup can't create an impossible state.
- **When:** call the one method under test.
- **Then:** assert on the `Result`, the **events** returned by `take_events()`, and, where relevant, observable state.

An example, from a passing test:

```rust
#[test]
fn events_are_collected_then_taken() {
    // given a reserved rental
    let mut r = Rental::reserve(RentalId(7));
    // when it is picked up
    r.pick_up(false).unwrap();
    // then exactly one event is recorded, and taking it empties the list
    assert_eq!(r.take_events(), vec![RentalEvent::CarPickedUp { rental: 7 }]);
    assert!(r.take_events().is_empty());
}
```

Useful companion checks:

- **A refused command produces no events**, and leaves the state unchanged ([2.7](07-domain-events.md)).
- **Events carry the right facts** (the car id, the branch).
- **Ordering of events** when one command produces several.

The style also fits **event-sourced** aggregates (Module 9.9): *given* a list of past events, *when* a command, *then* new events. You'll use the same test shape there.

---

## Table-driven tests in Rust

Table-driven tests put the *cases* in data and the *procedure* in one loop. For aggregates with many forbidden transitions ([2.3](03-entities-identity-lifecycle.md)), this is the most compact way to cover every cell of the transition table.

A table (from a passing test), using function pointers for setup and action:

```rust
#[test]
fn transitions_table() {
    struct Case {
        name: &'static str,
        setup: fn(&mut Rental),                           // bring the rental into the starting state
        act: fn(&mut Rental) -> Result<(), RentalError>,  // the action under test
        want_ok: bool,
    }
    let cases = [
        Case { name: "reserved can be picked up",     setup: |_| {},                     act: |r| r.pick_up(false), want_ok: true  },
        Case { name: "cancelled cannot be picked up", setup: |r| r.cancel().unwrap(),    act: |r| r.pick_up(false), want_ok: false },
        Case { name: "grounded car is refused",       setup: |_| {},                     act: |r| r.pick_up(true),  want_ok: false },
        Case { name: "return needs a pickup first",   setup: |_| {},                     act: |r| r.record_return(), want_ok: false },
    ];
    for c in cases {
        let mut rental = Rental::reserve(RentalId(1));
        (c.setup)(&mut rental);
        assert_eq!((c.act)(&mut rental).is_ok(), c.want_ok, "{}", c.name);
    }
}
```

Reading the Rust: `|r| r.pick_up(false)` is a **closure**; because the closures don't capture anything, they coerce to plain `fn` pointers, which is why the struct can use `fn(&mut Rental)` types. The last argument to `assert_eq!` is a format string and arguments for the failure message: **always put the case name there**, because a loop reports only the line of the `assert`, not which row failed.

### Trade-offs of this pattern

| | One `#[test]` looping over a table | One `#[test]` per case |
|---|---|---|
| Output when one case fails | Only the first failure is reported; later cases don't run unless you collect failures | Each case is reported separately by `cargo test` |
| Adding a case | One line | A new function |
| Readability | Compact; cases are data | Very explicit |
| Fix | Collect failures in a `Vec` and assert it's empty at the end; or generate separate tests | — |

**Options for per-case reporting:** a small `macro_rules!` that expands each row into its own `#[test]`; or the `rstest` crate (an external dependency), whose `#[case(...)]` attribute produces one test per row. Both are fine; pick one and be consistent. For the capstone, a plain table with names in the assertion message is enough.

**Property-based testing** is a complement for value objects and arithmetic: instead of listing cases, state a property and let a library such as `proptest` generate inputs. For `Money::allocate`, the property "the parts always sum to the original and differ by at most one minor unit" is stronger than any five examples. Treat it as optional for now.

---

## Testing the other pieces

- **Value objects:** pure functions: construct valid and invalid values, assert on results and `Err`. Include boundaries (zero, maximum, overflow).
- **Domain services:** call with plain values and assert the result. The upgrade policy test needs no setup beyond a `ClassOrder`:

```rust
#[test]
fn upgrade_policy_next_class_only_when_booked_class_has_no_ready_car() {
    let order = ClassOrder(vec![CarClass("CDMR"), CarClass("IDMR"), CarClass("FDMR")]);
    assert_eq!(UpgradePolicy::free_upgrade(CarClass("CDMR"), 0, &order), Some(CarClass("IDMR")));
    assert_eq!(UpgradePolicy::free_upgrade(CarClass("CDMR"), 3, &order), None);
    assert_eq!(UpgradePolicy::free_upgrade(CarClass("FDMR"), 0, &order), None); // nothing above
}
```

- **Application services:** use **fake adapters** (in-memory repository, a recording publisher) and test sequencing: it loads, calls the domain, saves, publishes after a successful save, publishes nothing after a refusal or a conflict ([2.6](06-domain-and-application-services.md), [2.8](08-repositories-persistence-ignorance.md)).
- **Time and randomness:** domain code must not read the system clock or a random number generator directly. Pass a `Clock` (a trait with `fn now(&self) -> Timestamp`) or the timestamp itself, and use a fixed fake in tests. Likewise for id generation.
- **Concurrency rules:** the in-memory repository's version check (two loaded copies, second save conflicts) tests the optimistic-concurrency design without a database ([2.8](08-repositories-persistence-ignorance.md)).
- **Repository contract tests:** write the behavior once and run it against the in-memory and the real adapter (Capstone 3).

### Test names as business rules

Name tests for the rule, in the ubiquitous language ([1.5](../module_1/05-ubiquitous-language.md)): `grounded_car_cannot_be_picked_up`, `cancelled_rental_cannot_be_closed`, `extension_over_28_days_is_refused`. A domain expert should be able to read the list of test names and recognize their own rules. When a rule changes, you find its test by name.

---

## Pitfalls

- **Testing through the database "to be realistic".** You get slow, flaky tests that fail for non-domain reasons.
- **Mocking everything.** If a test sets up five mocks to check one rule, the rule is too entangled with collaborators. Prefer real domain objects and fakes at the *boundaries* only.
- **Asserting on implementation details** (private fields, the order of internal calls) instead of behavior (results, events, observable state). Such tests break on refactors that preserve behavior.
- **Overusing private-field access** in the in-file test module, which hides missing public behavior.
- **`unwrap()` in the domain itself** (not in tests): a panic in a rule is a crash, not a refusal. Return `Result`.
- **Non-deterministic setup:** real clock, random ids, hash-map iteration order leaking into assertions.
- **One giant table** mixing unrelated rules. One table per method or invariant keeps failures understandable.
- **Missing the refusal-leaves-state-unchanged test,** which is where "partial mutation before error" bugs hide.

---

## Common misconceptions

- **"Unit tests need mocks."** Pure domain code needs *no* mocks. Fakes are for the outer boundary.
- **"Test coverage percentage tells me the rules are tested."** Cover every ✗ cell and every invariant on purpose; a number doesn't.
- **"Table-driven tests are a Go thing."** They're a general technique. In Rust you write them with arrays of structs, macros or `rstest`.
- **"Integration tests should be most of the suite."** They're the slowest and least precise; keep them few.
- **"`#[should_panic]` is how Rust tests errors."** For `Result`-returning domain methods, assert the error value.

---

## Try it (10 min)

For Kestrel's `ClassCapacity` ([2.5](05-designing-aggregates-size.md)), write on paper the table of cases you would test for `try_sell` and `release`: columns *name*, *given (limit, sold)*, *action*, *expected result*, *expected sold*. Include at least three boundary cases. Which one would you write as a property test instead?

---

## Apply it at work

- Pick the business rule you most fear changing. How would you test it today, and how long does that test take to run?
- Count how many of your tests need a database to check a rule. Which rule moved out of the database would let you delete the most?
- Find a test with more than three mocks. What does it say about the design?

---

## Self-test

**1. *Practice:* Write table-driven tests for the order aggregate's invariants.**

<details>
<summary>What a good answer contains</summary>

- A table with one row per ✗ cell of your transition table and at least one valid row per transition, each with a descriptive name used in the assertion message.
- Setup done through the aggregate's public methods; no direct field writes.
- Assertions on the `Result` value and on the emitted events, plus a case showing a refused command leaves state and events unchanged.
- No database, no network, no clock reads; any time dependence uses a fake or an argument.
- Tests named for business rules; a domain expert can read the names.
- A note on how you'd get per-case failure reports (collect failures, a macro or `rstest`).

</details>

**2. Why should domain tests not need a database or network?**

<details>
<summary>Model answer</summary>

They stay fast (so they run constantly) and deterministic (no flakiness), they fail only when a rule is wrong, and they allow cheap coverage of every edge case. Needing a database to test a rule is also a design smell: the rule is tangled with persistence. Infrastructure tests belong in a thin layer at the adapters.

</details>

**3. Why should a refused command leave the aggregate's state and events unchanged, and how do you test that?**

<details>
<summary>Model answer</summary>

Because a partly applied change leaves the aggregate in an invalid or surprising state, and a published event for a refused command would announce something that didn't happen. Check all conditions before mutating, and test by calling the method with an invalid input, asserting `Err`, and then asserting that the status is the same and `take_events()` returns an empty list.

</details>

**4. Why is it a bad idea to read the system clock inside an aggregate?**

<details>
<summary>Model answer</summary>

Tests become non-deterministic and can't set up "28 days later" cases, and the aggregate gains a hidden dependency on the outside world. Pass the time in (an argument or a `Clock` trait) so tests supply a fixed value.

</details>

**5. When would you choose a property-based test over a table?**

<details>
<summary>Model answer</summary>

When the rule is a general property over a large input space, such as "allocating an amount never loses or invents a minor unit". A generator explores far more inputs than a hand-written table, including edge cases you wouldn't think of. Use tables for the named business cases and properties for the arithmetic.

</details>

---

## Go deeper

- The Rust Book, chapter 11 ("Writing Automated Tests"). *Why:* the official explanation of `#[test]`, `assert!`, `#[should_panic]` and test organization.
- [LDDD] Chapter 6 and Chapter 7 (modeling time, event-sourced aggregates). *Why:* how rich models are structured for testability, and the event-based given-when-then you'll use in Module 9.
- [MF] "Test Pyramid" and "Unit Test" (bliki). *Optional:* the many-fast-few-slow shape, and the "solitary vs sociable" distinction.
- *Optional:* the `proptest` and `rstest` crate docs on docs.rs, if you want property-based or parametrized tests.
