# 1.8 Bounded contexts

> Module 1 · 50 min · Previous: [1.7](07-big-picture-eventstorming.md) · Next: [1.9 Context mapping patterns](09-context-mapping.md)

## Done when you can

- Explain the difference between a subdomain and a bounded context in your own words.
- Name four heuristics for finding a boundary and apply them to the capstone.
- Explain why the same real-world thing (for example, a "Product") is modeled differently in Catalog, Inventory and Billing.

---

## The definition, and what it implies

Evans' *DDD Reference*:

> "A description of a boundary (typically a subsystem, or the work of a particular team) within which a particular model is defined and applicable."

In plain words: **a bounded context is the boundary inside which one model and one language are consistent.** Inside it, "Car" means exactly one thing, the rules about it are exactly one set, and the code expresses that one model. Outside it, other models are free to mean something else.

Khononov adds two practical dimensions:

- **A bounded context is a physical boundary.** It's implemented as its own unit: a module with a strict interface, a service, or a set of services. It doesn't share its code internals or its database tables with other contexts.
- **A bounded context is an ownership boundary.** **One team owns it.** A team may own several contexts, but a context shouldn't be owned by several teams. Shared ownership of one model brings back the coordination costs from 1.1.

### What's inside a bounded context

- one **model** (concepts, rules, behavior);
- one **ubiquitous language** with its glossary (1.5);
- the **code** that implements the model;
- its **own data**: a schema or database that other contexts don't read or write directly;
- its **tests**, its **public interface** (API, events) and **one owning team**.

---

## Subdomain vs bounded context (the short version)

From 1.2: **subdomains are discovered, bounded contexts are designed.**

- A **subdomain** is a part of the *business*. It would exist on paper.
- A **bounded context** is a *design decision* about where one software model stops being consistent.

They often align 1:1, which is a good default. But Kestrel's Pricing subdomain has two contexts (Rate Management and Quoting), and its Rental Operations context covers two subdomains (counter work and turnaround). A subdomain is a fact about the business; a bounded context is your answer to it.

---

## The same thing, modeled differently

This is the third "Done when you can" line, and the heart of the idea.

### Kestrel's "car" in seven contexts

| Context | What "car" is here | What it knows | What it doesn't care about |
|---|---|---|---|
| **Quoting** | A **car class** with a price | Class code, base rate, demand multiplier, branch, dates | Plates, fuel, damage, purchase price |
| **Reservations** | A **car class** promised to a customer, "or similar" | Class code, sell limit per branch and day, the reservation's class | Which specific car the customer will get |
| **Fleet Planning** | **Capacity**: the number of cars per class per branch per day | Counts, forecasts, repositioning moves, planned purchases and sales | Individual cars' condition, customers |
| **Rental Operations** | One **specific car** | Plate, fuel level, odometer, damage marks, lot position, ready/grounded | Price, depreciation, demand |
| **Fleetman (maintenance)** | A **vehicle** with a service history | VIN, service intervals, repairs, recalls, workshop visits | Reservations, price |
| **Billing** | **Line items** on an invoice | Class rented, km driven, fuel shortfall, extras, rates applied | Plates, damage photos |
| **Finance (in the ERP)** | An **asset** | Purchase price, depreciation schedule, disposal value | Everything operational |

Seven contexts, seven useful models. No context is "the right one". **What connects them is an identifier, not a shared object:** the class code (`CDMR`) links Quoting, Reservations and Fleet Planning; the plate number or VIN links Rental Operations, Fleetman and Finance. When data crosses a boundary, it's **translated** into the receiving model (1.9).

Now imagine the shared alternative: one `Car` with all those attributes. Every context depends on fields it doesn't need, every change needs everyone's agreement, and "car" quietly means a class in one query and a vehicle in the next. That's Fleetman's `cars` table from 1.1.

### The same pattern for "Product" in e-commerce

A product in an online store shows the same shape:

- In a **catalog**, a product is something to *sell*: name, description, images, attributes, categories, search keywords.
- In **inventory**, a product is a *stock-keeping unit*: quantities per warehouse, reservations, reorder points. No description or images.
- In **billing**, a product is a *line item*: identifier, price at the moment of purchase, tax category, quantity.

They differ because **each context asks different questions, enforces different rules and changes at a different pace**. Marketing rewrites product descriptions weekly; tax categories change yearly; stock changes every second. One model would force all three onto the same schema, release cycle and team.

---

## Heuristics for drawing boundaries

This is the second "Done when you can" line. There's no algorithm. These are signals: the more of them point to the same line, the more confident you can be.

### 1. Language changes meaning

When a word means something different, or the same thing gets a different word, you're crossing a boundary (1.5).
**Kestrel:** "available" means sellable capacity in Reservations and physically ready in Rental Operations. "Car" means a class before pickup and a specific vehicle after. → Boundary between **Reservations** and **Rental Operations**.

### 2. Rules differ

When different rules apply to "the same" data, the models differ.
**Kestrel:** Reservations' rules are about capacity: sell limits, overbooking, cancellation fees. Rental Operations' rules are about the physical car: inspections, upgrades, grace periods. Neither team should need to understand the other's rules to make a change. → Same boundary, confirmed.

### 3. Rate of change differs

Parts that change at very different speeds, or for different reasons, shouldn't share a model or a release cycle.
**Kestrel:** pricing analysts change rate plans and pricing rules weekly and run experiments. Invoices change format maybe once a year when tax law changes. → Pricing and Billing are separate.

### 4. Different team or owner

Different teams, or different domain experts you'd ask, are a strong signal (Conway's law, Module 13).
**Kestrel:** the claims handlers, not branch staff, are the experts on liability and recovery, and the Branch team doesn't want to own a weeks-long legal process. → **Damage Claims** is separate from **Rental Operations**, even though it starts from a damage mark recorded at the counter.

### 5. Different lifecycle phase (pivotal events)

Boundaries often sit at pivotal events (1.7), where responsibility and language change.
**Kestrel:** "Car picked up" and "Final invoice issued" bracket the counter's world, and the money world begins after "Rental closed".

### 6. Different non-functional needs

Very different scale, latency, availability or compliance needs are a reason to separate.
**Kestrel:** Quoting serves millions of requests a day with tight latency budgets and must stay up when everything else is slow. Rate Management serves a few dozen analysts and must be auditable. → Pricing becomes **Rate Management** + **Quoting**. Payments touches card data and PCI compliance scope, so keep it small and separate.

### 7. Different subdomain type

Don't mix core with generic or supporting in one model (1.2, 1.3): the investment levels conflict.
**Kestrel:** core Fleet Planning stays separate from the legacy Fleetman (maintenance and asset records), even though both talk about "the fleet".

### 8. Consistency needs

Things that must change together atomically, in one transaction, belong together. Things that can be eventually consistent can be separated. This becomes precise in Module 2 (aggregates).
**Kestrel:** a car's assignment and its check-out inspection must be consistent together, so both stay in Rental Operations. The invoice can be produced seconds or minutes after the rental closes, so it can sit in Billing.

### Anti-heuristics: lines that look like boundaries but aren't

- **One context per entity** ("Car Service", "Customer Service", "Reservation Service"). Rules span entities, so every business change touches several of these "entity services", and they end up chatty and tightly coupled.
- **Technical layers** ("API context", "database context"). A layer isn't a model.
- **CRUD verbs** ("Reservation Creation" vs "Reservation Update"). These split one model in half.
- **Today's org chart, uncritically.** It's a strong signal (heuristic 4), but org charts change, and some team splits are themselves mistakes.

---

## How big should a context be?

- **Too big:** several languages inside one boundary, homonyms in its own glossary, several teams changing it, constant merge conflicts. Symptom: "it depends which part of the code you're in."
- **Too small:** every business change touches two or three contexts at once; contexts call each other synchronously all the time; you need transactions across them; neither context makes sense without the other. Symptom: "these two always deploy together."

Khononov's practical advice: **when the domain is still unclear (typically early in a core subdomain), start with wider boundaries and split later**, once the model stabilizes and the language differences are proven. Splitting a module inside a monolith is cheap. Merging two microservices with two databases is expensive. A wrong narrow boundary costs far more than a slightly too wide one.

---

## A bounded context is not automatically a microservice

The same correction as in 1.2, one level down:

- A bounded context can be a **module in a modular monolith** (Module 2.10): its own package tree, a strict public interface, its own database schema, deployed together with others.
- It can be **one service**.
- It can be **several services**. For example, Quoting might run a separate price-cache service for brokers, still with one model and one language.

Khononov's formulation: **all microservices are bounded contexts, but not all bounded contexts are microservices.** Deployment is a separate decision (Modules 5.5–5.6), made for reasons such as independent scaling, independent deployment and team autonomy. Get the boundary right first; deciding how to deploy it is easier and cheaper to change later.

A preview of what a context looks like in a Rust modular monolith (Module 2.10 goes deeper):

```
kestrel/
  Cargo.toml            ← workspace: lists the crates below
  crates/
    quoting/            ← one bounded context = one crate
      Cargo.toml        ← its dependencies, declared explicitly
      src/
        lib.rs          ← the public interface: only what is marked `pub` here is visible outside
        domain/         ← model: Quote, BaseRate, DemandMultiplier
        app/            ← use cases
        adapters/       ← HTTP handlers, DB repository, event consumers
    reservations/       ← another crate; may use quoting's public API only
    rental_ops/
```

Rust makes the boundary real in two ways. Items are private to their module unless marked `pub`, and `pub(crate)` limits an item to its own crate. A crate can only use another crate that it lists in its `Cargo.toml`, so an unwanted dependency is a visible one-line change that a reviewer can reject. Each context gets its own database schema.

---

## Kestrel's bounded contexts (the result of this module so far)

| Bounded context | Subdomain(s) | Type | Owning team |
|---|---|---|---|
| Rate Management | Pricing | Core | Revenue |
| Quoting | Pricing | Core | Revenue |
| Fleet Planning | Fleet Planning | Core | Fleet Planning |
| Reservations | Reservations | Supporting | Booking |
| Broker Gateway | Distribution | Supporting | Booking |
| Rental Operations | Rental Operations + Vehicle Turnaround | Supporting | Branch |
| Damage Claims | Damage & Claims | Supporting | Branch |
| Billing | Corporate Accounts & Billing | Supporting | Finance Systems |
| Payments | Payments (thin, on top of a payment provider) | Generic | Finance Systems |
| Customer Profile | Customers & drivers; uses a vendor for driver verification | Supporting / generic | Platform |
| *Fleetman (legacy)* | Maintenance, Fleet Asset Management, and more | Supporting (a Big Ball of Mud) | Platform |

Also: external products for Accounting (ERP), Notifications, Telematics and Identity & Access. Loyalty is planned, not built.

Compare this with the six candidates from EventStorming (1.7). Pricing split in two (heuristic 6); Billing & Payments split (heuristics 6 and 7); Broker Gateway and Customer Profile appeared once integrations were considered. **Candidates become contexts by surviving the heuristics.**

---

## Common misconceptions

- **"A bounded context is a subdomain."** One is designed, the other discovered. They often align, but not by definition.
- **"A bounded context is a microservice."** It can be a module, one service or several services.
- **"Contexts should be as small as possible."** Too small is worse than too big: chatty, coupled and distributed for no reason.
- **"The same entity should have one canonical model everywhere."** That's the one-model-for-everything failure from 1.1.
- **"Two contexts can share tables as long as they're careful."** Shared tables are a shared model with extra steps. Own your data.

---

## Try it (10 min)

Kestrel's product manager proposes a **"Vehicle Service"** that owns "everything about cars": details, location, fuel, damage, maintenance, depreciation and class. Every other team would call it.

Use at least four heuristics to argue for or against it. What would you propose instead?

---

## Apply it at work

- Pick one important concept in your system (user, order, game, payment…). List how many different meanings or uses it has across your codebase. Are they separated by a boundary, or shared in one table or struct?
- For one service or module you own, check the heuristics: does its language change meaning inside it? Do other teams change its code? Does it share tables with anyone?

---

## Self-test

**1. In your own words: what's the difference between a subdomain and a bounded context?**

<details>
<summary>Model answer</summary>

A subdomain is part of the business, a coherent area of activity that exists whether or not software does. It's discovered. A bounded context is a software design decision: the boundary within which one model and one language are consistent, typically owned by one team and implemented as its own unit with its own data. It's designed. One subdomain may be served by several contexts, and occasionally one context spans several small subdomains of the same type.

</details>

**2. Name four heuristics for finding a boundary.**

<details>
<summary>Model answer</summary>

Any four, ideally with an example each:

- language changes meaning (homonyms, different names);
- business rules differ;
- the rate or reason of change differs;
- a different team owns it, or different experts know it;
- the lifecycle phase changes (pivotal events);
- non-functional needs differ (scale, latency, compliance);
- the subdomain type differs (core vs generic);
- consistency needs: what must change atomically together.

</details>

**3. Why is the same real-world thing (for example, a "Product") modeled differently in Catalog, Inventory and Billing?**

<details>
<summary>Model answer</summary>

Each context solves a different problem, so it needs different attributes and rules, and it changes at a different pace. A catalog product is for selling (descriptions, images, categories, frequent marketing edits). An inventory product is a stock-keeping unit (quantities per warehouse, reservations, reorder points, constant updates). A billing product is a line item (price at the time of purchase, tax category, legal immutability). A single shared model would carry every attribute, couple three teams and release cycles, and blur meanings. Separate models linked by an identifier, with translation at the boundaries, keep each model simple and independently changeable.

</details>

**4. What's wrong with "one context per entity" (Car Service, Customer Service, Reservation Service)?**

<details>
<summary>Model answer</summary>

Business rules and workflows span entities, so every change touches several "entity services" at once. They call each other synchronously all the time and can't make decisions alone. You get the costs of distribution with none of the autonomy, plus anemic CRUD models with the business logic scattered across callers. Boundaries should follow models and language, not nouns.

</details>

**5. _Practice:_ Apply four heuristics to the capstone (ShopFlow) and propose its bounded contexts.**

<details>
<summary>What a good answer contains</summary>

- A list of contexts with, for each one: its purpose in one sentence, its subdomain(s), its type, and the heuristics that justify its boundaries.
- At least one homonym you found that justifies a boundary.
- At least one place where you deliberately chose **not** to split (with a reason), and one place where one subdomain has two contexts or one context covers two subdomains (or a reason why none does).
- No "entity services".
- A note on which boundary you're least sure about. You'll revisit it with the canvas (1.10).

</details>

---

## Go deeper

- [LDDD] Chapter 3 ("Managing Domain Complexity"): bounded contexts, physical and ownership boundaries, subdomains vs contexts. Also Chapter 10 ("Design Heuristics") on boundary width.
- [MF] Martin Fowler, "BoundedContext" (bliki): short, with a good diagram of one concept in two contexts.
- [DDDR] Evans: the "Bounded Context" pattern.
- [CREW] github.com/ddd-crew/ddd-starter-modelling-process: where boundary design fits in an end-to-end DDD process, with links to heuristics.
