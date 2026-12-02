# 2.2 Value objects

> Module 2 · 40 min · Previous: [2.1](01-choosing-a-modeling-approach.md) · Next: [2.3 Entities, identity and lifecycle](03-entities-identity-lifecycle.md)

## Done when you can

- Explain why `Money` should be a value object and what goes wrong with `float64` amounts.
- Implement `Money` in Rust with currency, validation and safe arithmetic, and explain your design choices (private fields, constructor, no setters).
- Name three value objects in the capstone that you would otherwise model as primitives.

---

## What a value object is

A **value object** describes something by *what it is*, not by *which one it is*. It has no identity. Two value objects with the same values are interchangeable: any €10.00 is as good as any other €10.00. In Fowler's words, value objects are equal by their property values, unlike entities and other reference objects, which are equal by identity ([MF] "ValueObject").

Khononov and Evans give the same characteristics:

1. **Immutable.** Once created, it never changes. "Changing" it means creating a new one. This removes a whole class of aliasing bugs: if two parts of the program share one value and one edits it, the other sees the edit. Fowler's example is a shared date object where changing one party date silently moved another.
2. **Equality by value.** Two values are equal if all their parts are equal.
3. **Self-validating.** It is impossible to construct an invalid one. Every function that receives it can trust it.
4. **Side-effect-free behavior.** Its methods compute and return new values. They don't touch the outside world.
5. **Replaceable.** You can swap one for another with equal value, with no one noticing.

The deeper idea is **a value object is a small type that carries a business concept and its rules**, so that rules are not scattered across every place that uses a raw `String` or `i64`.

---

## Primitive obsession

**Primitive obsession** is modeling business concepts with language primitives: `String` for email, plate number and ACRISS code; `i64` for money, odometer and rate; `f64` for percentages and fuel level; `(String, String)` for two dates.

Costs, with Kestrel examples:

- **The compiler can't tell them apart.** `fn assign_car(rental: i64, car: i64, branch: i64)` accepts its arguments in any order. Swapping `car` and `branch` compiles and corrupts data.
- **Validation is scattered.** Where is "a plate number is 2–10 uppercase letters, digits or dashes" enforced? In the form, in the API, in the importer, maybe in none of them. Each place has a slightly different regex.
- **Rules have no home.** "Adding two amounts in different currencies is an error" has to be remembered by every caller.
- **The code doesn't speak the language.** `fn price(a: f64, b: f64, c: f64)` says nothing a domain expert can recognize ([1.5](../module_1/05-ubiquitous-language.md)).
- **Invalid states are representable.** A `String` can be empty, huge or in the wrong format. A `PlateNumber` cannot.

The principle behind the cure is often phrased as **"make invalid states unrepresentable"**, or "parse, don't validate": convert untrusted input into a validated type once, at the edge, and let every other function accept only that type.

---

## Why `Money` should be a value object

This is the first "Done when you can" line.

### What goes wrong with floating point

```rust
assert_ne!(0.1_f64 + 0.2_f64, 0.3_f64); // 0.30000000000000004
```

`f64` stores binary fractions. Most decimal amounts (0.10, 0.20) have no exact binary representation, so every operation can introduce a tiny error. Consequences at Kestrel's scale:

- Three extra-day fees of €0.10 each sum to `0.30000000000000004`, not `0.3`. The error is invisible until you **compare** totals or **sum** many lines, and then the final invoice can disagree by a cent with the payment provider's capture. Across 1.2 million rentals a year, reconciliation breaks regularly.
- Equality checks (`total == paid`) become unreliable.
- Rounding rules (banker's rounding vs half-up) are applied implicitly by formatting, not by your code, so they differ between the screen, the PDF and the ERP export.

**The fix is to store integer minor units**: `amount_minor: i64` = cents. €12.34 is `1234`. Integer arithmetic is exact.

### Why a bare `i64` is still not enough

`let total: i64 = a + b;` compiles even when `a` is in euros and `b` in Polish zloty. A bare integer also has no rule for what to do on overflow, nor for how to split €1.00 among three payers. `Money` as a value object puts amount, currency and the rules together:

- **Currency travels with the amount.** You can't add EUR to CHF by accident.
- **Operations are defined once:** add, subtract, multiply by a rate, allocate, compare.
- **Rounding is an explicit decision**, stated in code and in the glossary.
- **Currency decides precision.** Most currencies have 2 decimal digits, some 0 (JPY) and some 3 (KWD). The *minor unit* belongs to the currency, not to the caller.

---

## Designing `Money` in Rust

A sketch that compiles (the exercise below asks you to write your own and extend it):

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum Currency { Eur, Chf, Pln }

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct Money {
    amount_minor: i64, // no `pub`: code outside this module cannot touch it
    currency: Currency,
}

#[derive(Debug, PartialEq, Eq)]
pub enum MoneyError { CurrencyMismatch, Overflow }

impl Money {
    pub fn new(amount_minor: i64, currency: Currency) -> Self {
        Money { amount_minor, currency }
    }
    pub fn amount_minor(&self) -> i64 { self.amount_minor }
    pub fn currency(&self) -> Currency { self.currency }

    // Takes `self` by value and returns a *new* Money: nothing is mutated.
    pub fn checked_add(self, other: Money) -> Result<Money, MoneyError> {
        if self.currency != other.currency {
            return Err(MoneyError::CurrencyMismatch);
        }
        let sum = self.amount_minor.checked_add(other.amount_minor).ok_or(MoneyError::Overflow)?;
        Ok(Money { amount_minor: sum, currency: self.currency })
    }
}
```

Each line is a design decision. Here is the reasoning, which is also the answer to "explain your design choices":

**Private fields (`amount_minor` has no `pub`).** Rust's privacy works **per module**: a private field is visible in the module where the struct is defined and in that module's child modules, and nowhere else (Rust Reference, "Visibility and privacy"). If `Money` lives in its own module (`money.rs`), no other module can create `Money { amount_minor: -5, .. }` or modify a field, so they must go through the constructor and the methods. **Corollary: put each value object in its own module**, or the rest of that module can bypass its rules. This is the closest Rust equivalent to "unexported fields" in other languages, and it is stricter because privacy is checked by the compiler.

**A constructor (`new`) as the only way in.** All validation lives there. In the sketch it accepts any `i64`. A richer `Money` might forbid negative amounts, or allow them for refunds. That's a *business decision* to make, with an expert (the glossary should say "a refund is a negative `Money`" or "a refund is a `Refund` type holding a positive `Money`"). When construction can fail, return `Result<Self, Error>` rather than panic (see "Validation and parsing" below).

**No setters, no `&mut self` methods.** `checked_add` takes `self` by value and returns a new `Money`. Because the type derives `Copy`, passing it around is cheap and never aliases mutable state. Immutability here is the default Rust gives you: a value is immutable unless you declare it `mut` and provide `&mut self` methods.

**Arithmetic that can fail returns `Result`.** Adding different currencies is a *business error* (`CurrencyMismatch`). Overflow is a *technical* error. `i64::checked_add` returns `None` on overflow instead of wrapping around. Keep in mind how plain `+` behaves in Rust: it panics on overflow in debug builds and **wraps silently in release builds** unless overflow checks are enabled. For money, never rely on plain `+`.

**Derived equality (`PartialEq, Eq`).** The compiler-generated equality compares all fields, which is exactly value equality: `Money::new(1000, Eur) == Money::new(1000, Eur)`. `Hash` lets you use it as a map key. `Copy` marks it as small and trivially duplicable. Don't derive `Copy` on large value objects.

**`#[derive(Debug)]`** gives you readable test failures. Be careful with `Debug`/`Display` on types holding personal data, because they end up in logs.

### Things the sketch leaves out (your exercise)

- **Subtraction, and multiplication by a rate** (`Money × Decimal` for `Base Rate × Demand Multiplier`). Multiplication forces you to choose a **rounding mode** and say where rounding happens: per line or on the total. Pick one, document it, and test it. Money rounding is a business rule, not an implementation detail.
- **Allocation.** Splitting €1.00 into three parts must not lose or invent a cent: the result is `34, 33, 33`, and the sum is always the original. The standard design (Fowler's "Money" pattern) distributes the remainder one minor unit at a time.
- **Currency-dependent precision:** a `Currency::minor_unit_digits()` method (2 for EUR, CHF and PLN; 0 for JPY).
- **Formatting and parsing** at the edge (`"12.34 EUR"` ↔ `Money`), kept out of the core type or in a separate module.
- **Comparison.** `Ord` across currencies is meaningless. Provide a `partial_cmp` that returns `None` for different currencies, or a method returning `Result`.

---

## Validation and parsing: values that cannot be invalid

For concepts that can be *invalid*, the constructor returns `Result`:

```rust
// sketch
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct PlateNumber(String); // tuple struct with a private field: the "newtype" pattern

#[derive(Debug, PartialEq, Eq)]
pub struct InvalidPlate;

impl PlateNumber {
    pub fn parse(raw: &str) -> Result<Self, InvalidPlate> {
        let s = raw.trim().to_uppercase();
        let ok = (2..=10).contains(&s.len())
            && s.chars().all(|c| c.is_ascii_alphanumeric() || c == '-');
        if ok { Ok(PlateNumber(s)) } else { Err(InvalidPlate) }
    }
    pub fn as_str(&self) -> &str { &self.0 }
}
```

The **newtype pattern** (a one-field tuple struct) costs nothing at runtime and creates a distinct type. A `PlateNumber` can no longer be confused with an `OdometerKm`, even though both wrap simple values. Since `PlateNumber(String)`'s field is private, `PlateNumber::parse` is the only entry point, and **every `PlateNumber` in the program has passed validation**. Functions can then accept `&PlateNumber` and never validate again.

For conversions from untrusted input, Rust's standard `TryFrom<&str>` trait is the idiomatic spelling of the same idea.

### Value objects with several fields

`DateRange { start, end }` enforces `start <= end` in its constructor. `Quote { class, branch, range, price }` may enforce "price within the floor and ceiling". Rules involving several fields at once are the strongest argument for a value object: the invariant lives in the one place where all the fields are visible.

```rust
// sketch: days as plain numbers to avoid a date library in the example
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct DateRange { start_day: u32, end_day: u32 }

impl DateRange {
    pub fn new(start_day: u32, end_day: u32) -> Result<Self, &'static str> {
        if end_day < start_day { return Err("return before pickup"); }
        Ok(DateRange { start_day, end_day })
    }
    pub fn days(&self) -> u32 { self.end_day - self.start_day }
    pub fn overlaps(&self, other: &DateRange) -> bool {
        self.start_day <= other.end_day && other.start_day <= self.end_day
    }
}
```

---

## When *not* to make a value object

- **A concept with identity and a lifecycle** is an entity ([2.3](03-entities-identity-lifecycle.md)): a specific car, a rental.
- **Pure transport data** (a JSON request body, a database row struct) belongs in the adapters. Don't force domain rules onto it.
- **Over-wrapping:** a `Description(String)` with no rule gives you a type and nothing else. Wrap a primitive when it has a **rule, a unit, a risk of confusion or a name the experts use**.
- **Mutable-by-nature things**, like a counter that increments, are better as part of an entity.

A useful heuristic: if two instances with the same values could be swapped without anyone noticing, it's a value object. If swapping them would matter (two cars with the same class and color are *not* the same car), it's an entity.

---

## Value objects in the wider design

- **Aggregates** are built from value objects and entities ([2.4](04-aggregates-consistency-boundaries.md)). Prefer value objects as children when you can: they're simpler to copy, compare and persist.
- **Persistence:** a value object is stored inside its owner's row (columns `amount_minor`, `currency`) or as a JSON column. It usually has no table or id of its own.
- **Integration events** carry primitives and standard formats, not your internal types ([2.7](07-domain-events.md)).
- **Different contexts, different value objects:** "Money" in Billing may carry a tax rate and rounding rules that Quoting doesn't need ([1.8](../module_1/08-bounded-contexts.md)). Don't share one `Money` crate across contexts without thinking: a shared type is a Shared Kernel ([1.9](../module_1/09-context-mapping.md)).

---

## Implementing `Money`: requirements, tests, hints (your exercise)

You write it and ask for a review. A good implementation satisfies the following.

**Requirements**

1. `Currency` is an enum with at least EUR, CHF and PLN, and exposes its number of minor-unit digits.
2. `Money` has private fields and a constructor. Decide and document whether negative amounts are allowed.
3. `add` and `sub` return `Result`, refusing currency mismatch and overflow.
4. `multiply` by a rate or percentage with an explicit rounding mode (choose one and write down why).
5. `allocate(n)` splits an amount into `n` parts that sum exactly to the original, distributing the remainder by minor unit.
6. Value equality; usable as a `HashMap` key.
7. The type lives in its own module so privacy is real.

**Tests that must pass** (write them first)

- 10 + 20 cents = 30 cents; 0.1 + 0.2 as `f64` is not 0.3 (document why you don't use floats).
- Different currencies: add returns `CurrencyMismatch`.
- `i64::MAX + 1` returns `Overflow`, not wraparound.
- `allocate`: €1.00 / 3 = `[34, 33, 33]`; €0.02 / 3 = `[1, 1, 0]`; sums always match; `allocate(0)` doesn't panic.
- Rounding: your documented half-case, e.g. €0.05 × 10% .
- A test that tries `Money { amount_minor: 1, currency: .. }` from *another module* does not compile (try it by hand and keep the error message in your notes).

**Hints**

- `i64::checked_add`, `checked_sub`, `checked_mul`. Remainder: `amount.div_euclid(n)` and `amount.rem_euclid(n)`.
- Represent a rate as an integer (basis points: 1% = 100) to stay out of floating point entirely.
- Think about negative amounts before `allocate`.

**What good code contains**

- [ ] No `f32`/`f64` for amounts.
- [ ] No `pub` fields; the module boundary does the enforcing.
- [ ] No `unwrap()`/`expect()` outside tests; failures are `Result`.
- [ ] No plain `+`, `-`, `*` on amounts.
- [ ] A comment on the rounding rule, because that is the one non-obvious business decision.

**Typical bugs**

- Integer division on negatives rounding toward zero, so the allocated parts don't sum to the total.
- Forgetting overflow in multiplication, which grows fastest.
- Making `Currency` a `String`, which re-introduces invalid states ("EUR " with a space).
- Deriving `Default`, which gives a zero amount in an arbitrary currency.
- Adding `pub fn set_amount` "for convenience".

---

## Common misconceptions

- **"A value object is just a struct."** It's a struct *plus* validated construction, immutability and behavior.
- **"Immutability is slow."** Small value objects are cheap to copy; the bugs that mutation causes are not.
- **"Money is a number with a currency label."** It also carries rounding, precision and allocation rules.
- **"Wrap everything."** Wrap what has a rule, a unit or a risk of confusion.
- **"Value objects need an id for the database."** They are stored inside the owner and have no id of their own.

---

## Try it (10 min)

Kestrel's Quoting has `fn quote(class: &str, branch: &str, start: &str, end: &str, base_rate: f64, multiplier: f64, floor: f64, ceiling: f64) -> f64`.

1. List the value objects you would extract, with one rule for each.
2. Rewrite the signature using them.
3. Which of the rules from your list could never be violated after your change?

---

## Apply it at work

- Find the function in your codebase with the most `String` or `i64` parameters. Which are the same kind of thing in disguise (ids, amounts, units)?
- Find an amount, a duration or a percentage stored as a float or a bare number. What unit is it in, and where is that written down?
- Pick one validation rule that exists in three places. Which type would own it?

---

## Self-test

**1. Why should `Money` be a value object, and what goes wrong with `float64` amounts?**

<details>
<summary>Model answer</summary>

`Money` has no identity: any €10.00 is interchangeable with any other, so it's defined by amount and currency. As a value object it carries its rules in one place: same-currency arithmetic, rounding, allocation and precision. Floating-point amounts cannot represent most decimals exactly (0.1 + 0.2 ≠ 0.3), so sums drift by tiny errors, equality checks become unreliable, and invoices stop reconciling with the payment provider by a cent. Integer minor units are exact, and the type carries the currency so that EUR and CHF are never added by accident.

</details>

**2. *Practice:* Implement `Money` in Rust with currency, validation and safe arithmetic, and explain your design choices.**

<details>
<summary>What a good answer contains</summary>

- The requirements and tests listed above all pass, and `cargo clippy` is quiet.
- Private fields in a module of their own, one constructor, no setters, and an explanation of why Rust's per-module privacy makes that real.
- `Result` for currency mismatch and overflow, with the reason plain `+` is avoided (silent wrap in release builds).
- A written, tested rounding rule and an `allocate` whose parts always sum to the total.
- You can say what you'd change if negative amounts, taxes or a third decimal digit were needed.

</details>

**3. *Practice:* Name three value objects in the capstone that you would otherwise model as primitives.**

<details>
<summary>What a good answer contains</summary>

- Three concepts from *your* ShopFlow glossary (not copied from Kestrel), each with a rule, a unit or a confusion risk (for example a quantity that must be positive, a SKU format, a postal address, a percentage discount).
- For each: the primitive you would have used, the rule the type enforces, and where in the code that rule would otherwise be repeated.
- At least one that has several fields with a cross-field rule.

</details>

**4. Why does `Money` take `self` by value in `checked_add` instead of `&mut self`?**

<details>
<summary>Model answer</summary>

Because a value object is immutable: "adding" produces a new value and leaves the operands unchanged. `&mut self` would mutate shared state and re-introduce the aliasing problems immutability prevents. Taking `self` by value is cheap because `Money` is small and `Copy`.

</details>

**5. Why must each value object live in its own module in Rust?**

<details>
<summary>Model answer</summary>

Rust privacy is per module: a private field can be used anywhere in the module that defines the struct, and in its child modules. If other code lives in that module, it can construct the struct directly and bypass the constructor's validation. Putting the type in its own module makes the constructor the only way in, so the invariant holds for every instance.

</details>

---

## Go deeper

- [LDDD] Chapter 6 ("Tackling Complex Business Logic"), the value object section. *Why:* the concise rule set and the discussion of when to choose one.
- [IDDD] Vernon, "Value Objects" (in the chapter on entities and value objects). *Why:* the long argument for preferring value objects wherever possible.
- [MF] Martin Fowler, "ValueObject" (bliki). *Why:* the aliasing example for immutability.
- Rust Reference, "Visibility and privacy". *Why:* the exact rule for what private fields can see, which the design in this chapter depends on.
- *Optional:* Alexis King, "Parse, don't validate" (blog post). *Why:* the clearest statement of the principle behind validated types.
