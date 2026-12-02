# 1.5 Ubiquitous language

> Module 1 · 40 min · Previous: [1.4](04-core-domain-chart.md) · Next: [1.6 Knowledge crunching](06-knowledge-crunching.md)

## Done when you can

- Explain why ubiquitous language is defined per bounded context, not per company.
- Spot synonyms and homonyms in a requirement text and decide which to merge and which signal a boundary.
- Write a 10-term glossary for one part of the capstone domain.

---

## What it is

Evans' *DDD Reference* defines it as:

> "A language structured around the domain model and used by all team members within a bounded context to connect all the activities of the team with the software."

Three parts of that definition matter:

- **Structured around the domain model.** It is not raw business jargon. It's the vocabulary of the *model*, refined jointly by experts and developers until every term is precise.
- **Used by all team members.** Developers, testers, product people and domain experts all say the same words, in meetings, tickets, tests, code, APIs, events, logs and UI.
- **Within a bounded context.** One language per boundary. That's the subject of the first "Done when you can" line.

"Ubiquitous" means the language is everywhere, not that it's universal. It's everywhere *inside one context*.

---

## Why it matters: the cost of translation

Picture the default situation in most companies:

```
Domain expert ──speaks──► Analyst ──writes──► Ticket ──read by──► Developer ──writes──► Code
  "the car is grounded"     "vehicle is         "set status to       `vehicle.status = BLOCKED_3`
                             blocked"            BLOCKED"
```

Every arrow is a **translation**, and every translation loses something. Khononov compares this to the children's "telephone game". Here is what got lost in Kestrel's case:

- A *grounded* car may **not be rented**, but it **may still be driven** to a workshop by staff.
- `BLOCKED_3` in the code doesn't capture that. So when the workshop shuttle feature was built, the developer prevented *all* movements of blocked cars, and the branches started writing paper forms to move cars to repair.

Translation causes three kinds of damage:

1. **Bugs in the gaps:** rules that live in the expert's words but not in the code's words.
2. **Slow conversations:** every discussion needs an interpreter, usually a senior dev who "knows what status 3 means".
3. **Model drift:** the code's concepts slowly diverge from the business's concepts, until nobody can tell whether a behavior is a rule or an accident (1.1).

With a ubiquitous language, the expert says "grounded", the ticket says "grounded", and the code says `car.Ground(reason)` and `ErrCarGrounded`. A test reads like a sentence an expert would agree with: *"a grounded car cannot be assigned to a rental."*

### Language and model change together

If an expert needs a new word to explain something, the **model** probably needs a new concept. If a term's meaning shifts, the **code** must be refactored to match. A ubiquitous language isn't a document you write once. It's a discipline: **when the language changes, the model changes, and the code changes.**

Listen for an expert saying "well, it's *kind of* a reservation, but…". That "but" is a missing concept.

---

## Why per bounded context, not per company

This is the first "Done when you can" line, and it follows directly from 1.1.

Words **legitimately** mean different things in different parts of a business. At Kestrel:

- **"Available"** in Reservations means *we can still sell this car class at this branch for these dates*. That's a capacity number which includes overbooking. In Rental Operations it means *this specific car is cleaned, fuelled, inspected and parked on the lot.* Both meanings are correct, and both are essential to their teams.
- **"Car"** in Quoting and Reservations is a *car class* ("Compact or similar"). At the counter it is a *specific vehicle* with a plate number.
- **"Customer"** in Reservations is the person who books. At the counter, what matters is the *driver*, who must hold a license. In Billing, it's the *payer*, who may be a company.

A company-wide language would have to either:

- **pick one meaning per word**, which makes it wrong for the other groups, who will keep using their meaning anyway, but now unofficially; or
- **invent qualified mega-terms** ("SalesAvailability", "OperationalAvailability", "BillingCustomer") that nobody actually speaks, which defeats the purpose.

That's the "one model for the whole company" failure from 1.1 again, applied to words. The solution is the same: **one precise language per bounded context, with explicit translation where contexts meet** (1.9).

A useful consequence: **where the language changes, a boundary probably belongs.** If you notice that a word changes meaning as a process moves from sales to the counter, you've found a seam between contexts (1.8). Language is one of the strongest boundary signals you have.

---

## Synonyms and homonyms

- **Synonyms:** two or more words for one concept. Examples: *booking* and *reservation*; *client* and *customer*; *vehicle* and *car* (when both mean "a specific car").
- **Homonyms:** one word for two or more concepts. Examples: *available*, *return*, *customer*, *car*.

What to do depends on **where** you find them:

| Found | Inside one context | Across contexts |
|---|---|---|
| **Synonyms** | **Merge.** Pick one term, write it in the glossary, and list the other under "don't say". Rename the code. | Often fine. Each context keeps its own word. Translate at the integration point. |
| **Homonyms** | **Split.** Either qualify the term ("car class" vs "car"), or treat it as a sign that you have two contexts inside one. | **Expected.** This is what boundaries are for. Make the translation explicit when data crosses. |

Synonyms are mostly a **hygiene** problem: clean them up. Homonyms are a **design** signal: they tell you where models differ.

### Worked example: analyzing a requirement text

Here is a requirement from Kestrel's backlog:

> "When a **customer books** a **car** on the website, the system checks **availability** and creates a **booking**. Brokers send **reservations** through the API. At the counter, the agent looks up the **reservation**, assigns an **available vehicle** and opens the **rental**. If the **client's** licence is invalid, the **booking** is cancelled and the deposit is **returned**. When the **customer returns** the **car**, the agent records damage and fuel. Late returns are charged per hour. The **customer** receives the invoice by email; for corporate **customers** the invoice goes to the company and the driver gets a copy."

**Synonyms:**

| Words | Same concept? | Decision |
|---|---|---|
| book / booking / reservation | Yes: a promise to provide a car class | Merge into **Reservation** (Reservations context). "Booking" goes under "don't say". |
| car / vehicle (at the counter) | Yes: one specific car | Merge into **Car** (Rental Operations context). |
| customer / client | Partly; see homonyms | Drop "client" entirely. |

**Homonyms:**

| Word | Meanings found | What it signals | Decision |
|---|---|---|---|
| **available** | (1) sellable capacity for a class and dates; (2) a specific car ready on the lot | Two different models: Reservations vs Rental Operations | Reservations: "**sellable**" / "**sell limit**". Rental Operations: "**ready**". Never say "available" without a context. |
| **car** | (1) the class the customer booked ("books a car"); (2) the specific vehicle ("returns the car") | Same boundary as above | "**Car class**" in Reservations; "**Car**" (specific) in Rental Operations. |
| **return** | (1) the car comes back to a branch; (2) money comes back to the customer | Two contexts: Rental Operations vs Payments | "**Car return**" in Rental Operations; "**deposit hold released**" or "**refund**" in Payments. |
| **customer** | (1) person who reserves; (2) person who drives; (3) party who pays | Three roles, sometimes three different people | "**Customer**" (reserves) in Reservations; "**Driver**" in Rental Operations; "**Bill-to party**" in Billing. |

The rewritten requirement, now with explicit contexts, is longer but has no ambiguity. Several bugs became impossible to write, for example releasing a deposit when a *car* is returned while the *rental* still has open charges.

---

## Code names identical to business terms

If the experts say it, the code says it. If the code says it, an expert should recognize it.

**Before**, in typical "developer language":

```rust
struct BookingData {
    id: i64,
    status_code: i32,         // 1=new, 2=confirmed, 7=ready for invoice, ...
    vehicle_ref: Option<i64>, // Option = "may be absent"; Rust has no null
    flags: u32,               // bit 3 = free upgrade
}

impl BookingManager {
    fn update_status(&mut self, id: i64, status: i32) -> Result<(), Error> { /* ... */ }
}
```

**After**, in the Rental Operations context's language:

```rust
struct Rental { /* ... */ }

impl Rental {
    // &mut self: the method may change the rental. Result<(), RentalError>: it can refuse.
    fn assign_car(&mut self, car: &Car, booked_class: CarClass) -> Result<(), RentalError> { /* ... */ }
    fn grant_free_upgrade(&mut self, offered: CarClass, reason: UpgradeReason) -> Result<(), RentalError> { /* ... */ }
    fn record_return(&mut self, inspection: CheckInInspection) -> Result<(), RentalError> { /* ... */ }
}

enum RentalError {
    CarGrounded, // "car is grounded and cannot be rented"
    // ...
}
```

Rules of thumb:

- **Verbs from the business:** `confirm`, `ground`, `assign_car`, `release_deposit_hold`, not `update_status`, `set_flag` or `process`. (Rust style: snake_case for functions, PascalCase for types.)
- **Ban technical filler words** from the domain layer: *Manager, Processor, Handler, Data, Info, Helper, Util*. They signal that a concept hasn't been named yet.
- **Be suspicious of `status`** fields with many values. Each status transition is usually a business event with a name ("Car grounded", "Rental closed"). Module 2 models these explicitly.
- **Events use the language in the past tense:** `RentalClosed`, not `BookingStatusChanged` (1.7, 2.7).
- **Tests read like rules:** `grounded_car_cannot_be_assigned`, `free_upgrade_only_to_next_class_up`.
- **Don't import another context's words.** If the Quoting code contains `PlateNumber`, a Rental Operations concept has leaked in.

---

## The glossary

The ubiquitous language lives in conversations and in code. A glossary is the **written record** that helps keep it consistent: one per bounded context, stored next to that context's code (for example `docs/glossary/rental-operations.md`).

A good format:

| Term | Meaning in this context | Example | Don't say / not to be confused with | In code |
|---|---|---|---|---|

### Worked example: Rental Operations glossary (Kestrel)

| Term | Meaning in Rental Operations | Example | Don't say / not to be confused with | In code |
|---|---|---|---|---|
| **Rental** | The period during which a driver has a specific car under a signed rental agreement; starts at pickup, ends when closed. | Rental R-4821, Lyon Airport, 3–7 June | "Booking"; not a *Reservation* (a sales promise for a car class, owned by Reservations) | `Rental` |
| **Car** | One specific vehicle, identified by plate number. | GE-512-KT, VW Golf, white | "Vehicle"; not a *Car Class* | `Car`, `PlateNumber` |
| **Car Class** | The ACRISS category on the reservation; used here only to check that the assigned car matches or is an upgrade. | CDMR | Not a car | `CarClass` |
| **Pickup** | The moment the driver receives the keys after the check-out inspection; the rental starts. | 3 June 09:14 | "Check-out" (that's the inspection) | `Pickup`, `RentalStarted` |
| **Check-out / Check-in Inspection** | Recorded condition at pickup / at return: fuel level, odometer, damage marks, photos. | Fuel 8/8, 12,430 km, 2 marks | Not a *damage claim* | `CheckOutInspection`, `CheckInInspection` |
| **Damage Mark** | A visible defect recorded on the car diagram with a photo; marked *existing* (known before pickup) or *new*. | Scratch, rear left door, new | Not a *Damage Claim* (owned by Damage Claims) | `DamageMark` |
| **Free Upgrade** | Assigning a car of the next class up at no charge because no ready car of the booked class exists. Requires a reason code. | Booked CDMR, got IDMR | Not a *paid upgrade* (customer request, charged) | `GrantFreeUpgrade` |
| **Ready** | Car is cleaned, fuelled, inspected and parked on the lot, so it can be assigned. | 14 cars ready at Lyon Airport | **Never "available"**: that means sellable capacity in Reservations | `Car.IsReady()` |
| **Grounded** | Car must not be rented (safety or repair). Staff may still move it to a workshop. | Grounded: brake warning | "Blocked", "unavailable" | `Car.Ground(reason)` |
| **Car Return** | The car is handed back at a branch and the check-in inspection begins. | Returned at Lyon Part-Dieu | Not a refund or deposit release (Payments) | `RecordReturn` |
| **One-way Rental** | A rental returned to a different branch than its pickup branch. | Pickup Lyon, return Geneva | — | `Rental.IsOneWay()` |
| **Grace Period** | 29 minutes after the agreed return time during which no late fee applies. | Due 10:00, returned 10:25, no fee | Not an *extension* (agreed change of return time) | `GracePeriod` |

Notice that the glossary records **what each term is *not***. Most misunderstandings come from neighboring meanings, so this column often matters more than the definition.

### Keeping it alive

- Store the glossary next to the code and **review changes to it in pull requests**, like code.
- When a term changes, **rename it in the code in the same change**.
- Use glossary terms in **ticket titles and acceptance criteria**.
- When you hear a new word in a conversation with experts, write it down that day (1.6).

---

## Common misconceptions

- **"Ubiquitous language = the glossary document."** The glossary is a record. The language lives in conversations and code. A glossary nobody speaks is dead.
- **"Ubiquitous language = whatever words the business uses."** Business jargon is the raw material. It's often ambiguous. The language is refined *together*, and sometimes experts adopt a sharper word the team proposed.
- **"We need one glossary for the whole company."** That's one model for the whole company, and it fails for the same reasons (1.1).
- **"Naming is cosmetic; we'll fix it later."** Names shape what people think the code does. A wrong name is a wrong model.

---

## Try it (10 min)

Find the synonyms and homonyms in this text and decide what to do with each:

> "A **damage** recorded at return is sent to Claims. Claims opens a **damage** and estimates the repair **cost**. If the customer's insurance covers it, we **close** the case; otherwise we **charge** the customer. The **cost** of the repair goes to Fleet; the **charge** goes to Billing. When the **rental is closed**, Billing sends the invoice."

Hint: count the meanings of *damage*, *cost* and *close*.

---

## Apply it at work

- Take the word you found in 1.1 that means different things in your codebase. Write down each meaning and where it's used. Is it a homonym inside one context (fix it) or across contexts (make the translation explicit)?
- Grep your domain code for `Manager`, `Processor`, `Data` and `Status`. Pick one hit and propose a business name for it.
- Ask a domain expert to read three of your test names. Do they understand them without help?

---

## Self-test

**1. Why is ubiquitous language defined per bounded context, not per company?**

<details>
<summary>Model answer</summary>

Because words legitimately mean different things in different parts of a business: "available" means sellable capacity in sales and a ready car on the lot in branch operations. A company-wide language would have to pick one meaning, which is wrong for everyone else, or invent artificial qualified terms nobody speaks. That is the "one model for the whole company" problem again. One precise language per context keeps each model consistent, and translation happens explicitly at the boundaries. A change in a word's meaning is also a strong signal of where a context boundary belongs.

</details>

**2. What's the difference between a synonym and a homonym, and what do you do with each?**

<details>
<summary>Model answer</summary>

A synonym is several words for one concept; a homonym is one word for several concepts. Synonyms inside one context: merge them into one term, record the others as "don't say", and rename the code. Synonyms across contexts are often fine. Homonyms inside one context: split them with qualified terms, or recognize that you have two contexts. Homonyms across contexts are expected; that's what boundaries are for, and you translate at integration. Synonyms are hygiene; homonyms are a design signal.

</details>

**3. In the requirement "the agent assigns an available vehicle", why is "available" dangerous, and what would you do?**

<details>
<summary>Model answer</summary>

"Available" has two meanings at Kestrel. In Reservations it means sellable capacity for a car class (including overbooking). In Rental Operations it means a specific car that is cleaned, fuelled and on the lot. Using it unqualified invites bugs, such as assigning a car that counts as sellable but isn't physically ready. Use "ready" in Rental Operations and "sellable" or "sell limit" in Reservations, record both in the glossaries with "never say available", and treat the homonym as evidence of a boundary between the two contexts.

</details>

**4. _Practice:_ Write a 10-term glossary for one part of the capstone domain (ShopFlow).**

<details>
<summary>What a good answer contains</summary>

- The context it belongs to is named at the top: one glossary per context.
- 10+ terms, each with: meaning in this context, a concrete example, "don't say / not to be confused with", and the code name.
- At least two "not to be confused with" entries that point to a neighboring context's meaning of a similar word.
- At least one homonym you discovered, with a note on which other context uses the word differently.
- Terms are business words an expert would recognize, not table or class names you invented.

</details>

---

## Go deeper

- [DDDR] Evans: the "Ubiquitous Language" pattern. Two pages, worth reading in the original.
- [MF] Martin Fowler, "UbiquitousLanguage" (bliki): short, with the key point that the language evolves with the model.
- [LDDD] Chapter 2 ("Discovering Domain Knowledge"): ubiquitous language, the "telephone game", and keeping a glossary.
- *Optional:* Evans, *Domain-Driven Design*, Chapter 2 ("Communication and the Use of Language"), the longer original argument with examples.
