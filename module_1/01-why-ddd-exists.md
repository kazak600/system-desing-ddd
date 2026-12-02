# 1.1 Why DDD exists

> Module 1 · 40 min · Next: [1.2 Domain, subdomains, problem vs solution space](02-domain-subdomains-problem-solution-space.md)

## Done when you can

- Explain the difference between a domain model and a database schema.
- Distinguish essential from accidental complexity with an example from your own work.
- Explain why "one model for the whole company" breaks down as a system grows.

---

## The problem DDD was invented for

Eric Evans' 2003 book is called *Domain-Driven Design: Tackling Complexity in the Heart of Software*. The "heart" is not the framework, the database or the deployment pipeline. It is the **domain**: the business rules, decisions and vocabulary the software exists to serve.

Evans' observation, which matches ten years of anyone's experience: business software rarely fails because the team picked the wrong web framework. It fails because:

- the software's picture of the business is wrong, vague or out of date;
- that picture is smeared across controllers, SQL, cron jobs and spreadsheets, so nobody can see it whole;
- one picture is forced on groups who mean different things by the same words, and every change becomes a negotiation.

DDD is a set of thinking tools and patterns for those three problems. **Strategic DDD** (this module) decides *where* the boundaries go and *where* to invest. **Tactical DDD** (Module 2) shapes the code *inside* one boundary. Most of the value is in the strategic part. Teams that adopt only the tactical patterns (entities, repositories, value objects) inside an unbounded codebase get what Vaughn Vernon calls "DDD-Lite": nicer classes in the same mud.

---

## Essential vs accidental complexity

The distinction comes from Fred Brooks' essay *No Silver Bullet* (1986).

- **Essential complexity** belongs to the problem itself. It would exist even if your tools were perfect. If the business ran on paper, it would still be there.
- **Accidental complexity** comes from the way we chose to solve the problem: tools, architecture, history, workarounds. A better approach could remove it.

Kestrel examples:

| Complexity | Essential or accidental? | Why |
|---|---|---|
| Kestrel overbooks: it sells 110 reservations for 100 Compacts because ~10% don't show up, and must decide what to do when everyone shows up. | Essential | A paper-based rental company faces the same decision. |
| A one-way rental's price depends on the cost of bringing the car back. | Essential | Moving cars costs money no matter what software you use. |
| A damage found at return may have been there at pickup; liability must be decided. | Essential | It's a dispute between people, not a software artifact. |
| A reservation must be in `status = 7` before the nightly batch can create an invoice. | Accidental | Nobody in the business thinks in status 7. A 2013 batch job does. |
| Reservations are copied into three databases by four sync jobs, and they sometimes disagree. | Accidental | Caused by how systems were integrated, not by renting cars. |
| Every new feature needs a 40-field DTO mapped through five layers. | Accidental | Caused by architecture and framework choices. |

**Three questions that separate the two:**

1. *Would this exist if the business ran on paper?* If not, it's probably accidental.
2. *Would a competitor with a perfect tech stack face it too?* If yes, it's essential.
3. *Did a domain expert ask for it, or did a system force it?* "The business requires status 7" usually means "our legacy system requires status 7".

The third question matters most in practice. **Accidental complexity loves to dress up as essential.** Years after a workaround was introduced, people describe it as a business rule. Part of your job as an architect is to dig until you find which rules are real.

**What you can do with each:**

- You can **remove** accidental complexity, or at least stop creating more.
- You can only **manage** essential complexity: model it explicitly, concentrate it in one place instead of spreading it across the codebase, and put your best people on the parts that matter most.

DDD's bet is simple. Spend most of your design energy on the essential complexity of the parts that make the business win. Stop accidental complexity from growing at the seams between models.

---

## What a domain model is

Evans' *DDD Reference* defines a model as:

> "A system of abstractions that describes selected aspects of a domain and can be used to solve problems related to that domain."

Two words in that sentence carry the weight: **selected** and **solve problems**.

A model is a map, not a photograph. A city has a subway map, a road map, a cadastral map for property boundaries and a flood-risk map. None of them is "the real city", and none is more correct than the others. Each leaves out almost everything so that it can answer one kind of question well. A subway map that tried to show streets, elevations and property lines would be useless for finding your train. As George Box put it: *all models are wrong, some are useful.*

Kestrel's "car" shows the same thing:

- **Pricing** needs a car *class* (Compact, SUV…), the demand for it at each branch and the cost of repositioning. It doesn't care about plate numbers.
- **The counter** needs one specific car: its plate, fuel level, mileage, damage marks and where it's parked. It doesn't care about demand forecasts.

Each is a good model *for its problem*. A "complete" Car with every attribute from both would be worse for both.

So a domain model is **not**:

- **a copy of reality.** More realistic is not better. More useful for the problem is better.
- **a diagram.** Diagrams, conversations, tests and code are all *expressions* of the model.
- **the data.** The model includes behavior and rules, not just the facts you store.

In DDD the code expresses the model directly. If the model says "a free upgrade is granted when the booked class is sold out", you should find exactly that idea in the code under that name.

### Domain model vs database schema

This distinction is the first "Done when you can" line, and the most common confusion among experienced developers. Many of us learned to design by drawing tables first.

| | Domain model | Database schema |
|---|---|---|
| Purpose | Solve business problems; make decisions; enforce rules | Store and retrieve data efficiently and safely |
| Contains | Concepts, relationships, **behavior, rules (invariants)**, language | Tables, columns, types, keys, indexes, some constraints |
| Optimized for | Expressing the business clearly and keeping rules in one place | Storage, query patterns, integrity of stored data |
| Changes when | The business understanding changes | Storage or access needs change, or the model changes |
| Can express "when is a free upgrade allowed?" | Yes: `reservation.GrantFreeUpgrade(...)` with the rule inside | No. At best a `upgraded_class_id` column and a trigger nobody can find |
| One per | Bounded context (see 1.8) | Data store; ideally owned by one context |

An example. Kestrel's rule: *a counter agent may grant a free upgrade only to the next class up, only when the booked class has no ready car at the branch, and the upgrade must be recorded with a reason code.*

- **Schema view:** `reservations(id, car_class_id, upgraded_class_id, upgrade_reason, status, ...)`. The rule lives nowhere, or in three places: a controller, a stored procedure and a front-end check. Each one is slightly different.
- **Model view:** a `Rental` concept with a `GrantFreeUpgrade(bookedClass, offeredClass, readyCars)` behavior that refuses illegal upgrades, using the business's words. The schema is how you *store* the result.

**The schema serves the model, not the other way round.** You could persist the same model in relational tables, in a document or as a sequence of events (Module 9). That doesn't make schema design unimportant: data outlives code, and Module 3 is all about it. But a well-designed schema is not a domain model, and starting from tables pushes you toward the following:

- **Anemic objects:** structs with getters and setters, and the rules living in "services".
- **Magic status fields:** `status` with 23 values whose meaning depends on who reads them.
- **One table, many masters:** every feature adds a column to `cars` because the table is already there.

---

## How systems decay into a Big Ball of Mud

Brian Foote and Joseph Yoder named the pattern in 1997:

> "A Big Ball of Mud is a haphazardly structured, sprawling, sloppy, duct-tape-and-baling-wire, spaghetti-code jungle."

Their point was uncomfortable: the Big Ball of Mud is the *most common* architecture in practice, and it isn't produced by stupid people. It grows from reasonable local decisions under time pressure.

**How it happened at Kestrel.** In 2013 Kestrel built Fleetman: one application, one database, one `cars` table, one `customers` table, one `bookings` table. It was fast to build and worked well for three years. Then:

- Revenue management added `demand_score` and `price_band` to `cars`.
- The branches added `fuel_level`, `lot_position` and `is_clean`.
- Finance added `purchase_price`, `depreciation_rate` and `disposal_date`.
- Maintenance added `next_service_km` and `grounded_reason`.
- `bookings.status` grew to 23 values. `AVAILABLE` means "can be sold for these dates" to sales and "washed and parked" to the branches. Each team's queries quietly assume their meaning.
- `customers` holds people who book, people who drive, companies that pay and people who complained once. Nobody can say what a "customer" is.

The result: a column rename breaks a nightly report nobody owns. Every change to `cars` needs three teams in a meeting. New developers need six months before they dare to touch pricing. Features that should take a week take a quarter.

**The general mechanism:**

1. **One shared model** serves groups with different needs and different meanings.
2. **No explicit boundaries:** any code can read or write any data, so dependencies grow in every direction.
3. **The shared database becomes the integration mechanism.** Every table is a public API that can never change.
4. **Language drifts unnoticed:** the same word acquires several meanings and nobody writes it down.
5. **Piecemeal growth under deadline pressure:** each local shortcut is reasonable; the sum is not.

---

## Why "one model for the whole company" breaks

It seems efficient to agree once on what a Car, a Customer or a Reservation is. Large companies have tried exactly this many times, under names like "enterprise data model" and "canonical data model". The usual outcome was a slow committee, a model nobody fully understood, and teams quietly working around it. Evans states the conclusion directly:

> "Total unification of the domain model for a large system will not be feasible or cost-effective."

Why it breaks as the system and organization grow:

1. **Different groups legitimately need different things.** Pricing's "car" and the counter's "car" have different attributes, rules and lifecycles. A union of both is wrong for each.
2. **Conflicting definitions need a winner.** When sales and branches disagree about what "available" means, someone must lose. Usually the meaning gets fuzzier instead, and the bugs move into the gaps.
3. **Coordination cost grows faster than the team.** Every change to the shared model needs agreement from everyone who uses it. With two teams that's a chat. With eight it's a governance process.
4. **Cognitive load.** Nobody can hold the whole model in their head, so people change parts they don't understand.
5. **Compromise fits nobody.** You get optional fields, nullable columns and status combinations that are "never supposed to happen".

DDD's answer is not "no model". It's **several models, each consistent inside an explicit boundary** (a *bounded context*, chapter 1.8), **with explicit, deliberate relationships between them** (a *context map*, chapter 1.9).

Keep the balance in mind: inside one boundary you want *exactly one* model, rigorously unified. The rule is **unity within a boundary, plurality across boundaries.**

---

## When DDD is (and isn't) worth it

- **Strategic thinking** (subdomains, boundaries, language, context maps) is cheap and pays off almost always, even for small systems. It's how you decide what *not* to build.
- **Tactical patterns** (aggregates, domain events, rich models) pay off where the business logic is complex and differentiating. For a CRUD admin panel or a thin integration, they are overhead. Chapter 1.3 tells you where they belong.
- **DDD is not:** microservices, a framework, layered architecture, or an excuse for a 6-month modeling phase. It works iteratively, alongside delivery.

---

## Common misconceptions

- **"DDD means entities, value objects and repositories."** Those are the tactical tools. Without strategic boundaries they just decorate the mud.
- **"The domain model is our ER diagram."** The ER diagram shows storage. The model includes rules, behavior and language.
- **"A good model is a realistic, complete model."** A good model is a *useful* one. Completeness is how Kestrel's `cars` table got 90 columns.
- **"DDD is only for huge enterprises."** Strategic DDD helps even a 5-person startup decide what to build vs buy and where to keep things separate.

---

## Try it (10 min)

Take Kestrel's rule: *"A rental can be extended by phone only if the car isn't reserved by someone else at the return branch before the new return date, and only if the deposit hold still covers the estimated total."*

1. Write which tables and columns a schema-first design would add.
2. Write the names of the concepts and behaviors a model would have (two to four names).
3. Mark which parts of the rule are essential complexity, and invent one plausible piece of accidental complexity that could grow around it.

---

## Apply it at work

- List three sources of complexity in your system and label each essential or accidental. For each accidental one, write what created it: a tool, a past decision or an integration.
- Find the widest table or collection in your system. Count how many features or teams read or write it. Is it becoming Kestrel's `cars` table?
- Find one word that means different things in different parts of your codebase. Keep it for chapter 1.5.

---

## Self-test

**1. What is the difference between a domain model and a database schema?**

<details>
<summary>Model answer</summary>

A domain model is a purposeful set of concepts, relationships, rules and language used to solve specific business problems. It includes behavior: it decides what is allowed. A database schema is a storage structure optimized for persisting and querying data. It can enforce some integrity constraints, but it cannot express most business rules ("a free upgrade only to the next class, only when no ready car exists"), and it has no notion of language or purpose. The schema is one possible persistence of the model; the same model could be stored as tables, documents or events. Designing schema-first tends to produce anemic objects, scattered rules and shared tables with many masters.

</details>

**2. _Practice:_ Distinguish essential from accidental complexity with an example from your own work.**

<details>
<summary>What a good answer contains</summary>

- One essential example that passes the "would it exist on paper?" test, phrased in business terms, with no system names.
- One accidental example that names its cause (a tool, an integration, a legacy decision) and states what a better design would remove.
- Ideally one item that *looks* essential but is accidental: a "business rule" that turns out to be a system constraint. This shows the most important skill: being suspicious of "the business requires it".

</details>

**3. Why does "one model for the whole company" break down as a system grows?**

<details>
<summary>Model answer</summary>

Different parts of the business legitimately need different attributes, rules and meanings for the "same" concept: pricing's car is a class with demand, the counter's car is a specific vehicle with fuel and damage. A single model must either pick one meaning, which is wrong for the others, or merge them into a bloated compromise that fits nobody. Every change needs agreement from every user, so coordination cost grows faster than the organization, and nobody can understand the whole. Over time meanings blur, bugs hide in the gaps, and the shared database becomes an unchangeable public API: a Big Ball of Mud. The fix is several models, each consistent inside an explicit boundary, with explicit translation between them.

</details>

**4. Is a more realistic model a better model? Why or why not?**

<details>
<summary>Model answer</summary>

No. A model is judged by how well it solves the problems of its context, not by how faithfully it copies reality. Adding attributes and behavior that one context doesn't need adds coupling and cognitive load, and invites other groups to depend on it. Like maps, good models leave out almost everything on purpose.

</details>

**5. Which kind of complexity can DDD help remove, and which can it only help manage?**

<details>
<summary>Model answer</summary>

It helps remove (or avoid creating) accidental complexity, especially the kind caused by shared models, missing boundaries and translation between mismatched vocabularies. It can only manage essential complexity: by modeling it explicitly, concentrating it inside the right boundary, and investing the most skill where it creates competitive advantage.

</details>

---

## Go deeper

- [LDDD] Khononov, *Learning Domain-Driven Design*: Preface/Introduction and Chapter 1 ("Analyzing Business Domains").
- [MF] Martin Fowler, "DomainDrivenDesign" (bliki): a short overview of what DDD is and why strategic design matters.
- Brian Foote and Joseph Yoder, "Big Ball of Mud" (1997): the original paper, at laputan.org/mud. Read the sections on *Piecemeal Growth* and *Keep It Working*.
- Fred Brooks, "No Silver Bullet: Essence and Accident in Software Engineering" (1986): the origin of essential vs accidental complexity. Short and still sharp.
- *Optional:* Eric Evans, *Domain-Driven Design* (2003), Chapter 1 "Crunching Knowledge" and the introduction to Part IV "Strategic Design".
