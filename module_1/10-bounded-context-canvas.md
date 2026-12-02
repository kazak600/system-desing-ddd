# 1.10 Designing a context: the Bounded Context Canvas

> Module 1 · 45 min · Previous: [1.9](09-context-mapping.md) · Next: [Capstone 1](capstone-1-strategic-design.md)

## Done when you can

- Fill in a canvas for the most important capstone context.
- Explain how the canvas exposes a badly drawn boundary (for example, too many inbound dependencies or a vague purpose).

---

## Why a canvas

By now you can find contexts (1.7, 1.8) and relate them (1.9). But a context described as a box with a name on a diagram hides almost everything that makes it good or bad. **What is it for? Which decisions does it make? What does it need from others, and what do others need from it?**

The **Bounded Context Canvas** (DDD Crew, currently **version 5**) is a one-page template that forces you to write those answers down. It's useful because:

- **Writing exposes vagueness.** A purpose you can't write in two sentences isn't a purpose.
- **It's reviewable.** Others can challenge a page; they can't challenge your mental model.
- **It's cheap.** Thirty minutes on a canvas can save months of building the wrong boundary.
- **It's a design tool, not documentation.** The DDD Crew suggests trying to move an element to another context and seeing how the design changes. The canvas is for *experimenting* with boundaries.

---

## The sections

In the order of the v5 canvas:

### 1. Name

A name the team agrees on. Naming is designing: "Quoting" and "Pricing Engine" suggest different responsibilities. Use the business's language.

### 2. Purpose

**A few sentences, in business language, on why this context exists.** No technology. You can name the main actors it serves.
Test: would a domain expert nod?

### 3. Strategic classification

Three sub-fields:

- **Domain:** core, supporting or generic (1.3).
- **Business model role:**
  - *revenue generator:* people pay directly for this;
  - *engagement creator:* users like it but don't pay for it;
  - *compliance enforcer:* protects the business's reputation and existence.
- **Evolution** (Wardley stages, Module 13.3):
  - *genesis:* a new, unexplored domain;
  - *custom built:* companies build their own versions;
  - *product:* off-the-shelf versions exist with differentiation;
  - *commodity:* highly standardized versions exist.

### 4. Domain roles

**How does this context behave?** The DDD Crew's examples are an *analysis context*, which takes in large volumes of data and turns them into insights, and an *execution context*, which enforces a workflow. Naming roles helps avoid **coupling unrelated responsibilities** in one context.

The DDD Crew's "model traits" worksheet (the former name for domain roles) lists community-generated roles:

| Role | Heuristic |
|---|---|
| Specification / Draft | Produces a document describing a job that needs to be performed |
| Execution | Performs or tracks a job |
| Analysis / Audit | Monitors the execution |
| Approver | Receives requests and decides whether they progress |
| Enforcer | Ensures other contexts carry out certain operations (e.g. GDPR deletion) |
| Octopus Enforcer | Ensures many or all contexts comply with a standard rule |
| Interchanger | Translates between several ubiquitous languages |
| Gateway | Sits at the system's edge and manages inbound or outbound communication |
| Gateway Interchange | A gateway combined with an interchanger |
| Dogfood | Simulates the customer experience of using the core contexts |
| Bubble | Sits in front of legacy contexts with a new, cleaner model during replacement |
| Autonomous Bubble | A bubble with its own data store, syncing asynchronously with legacy |
| Brain *(likely anti-pattern)* | Contains many important rules, and many contexts depend on it |
| Funnel | Receives documents from many upstreams and passes them to one downstream in a standard format |
| Engagement | Provides features that keep users coming back |

Kestrel examples: **Rate Management** is a *Specification* context (analysts author rate plans), **Quoting** an *Execution* context (applies them). **Broker Gateway** is a *Gateway Interchange*. **Payments** is an *Interchanger* between Kestrel's language and the provider's.

### 5. Inbound communication

What others ask of this context, or tell it. For each message, record:

- the **message type**: *command* (a request to do something), *query* (a request for information) or *event* (a notification that something happened);
- the **collaborator** sending it: another context, a frontend, or "direct user interaction" if this context owns the UI;
- the **relationship type** with that collaborator (the 1.9 patterns).

Optionally, group collaborators into swimlanes by the messages they send.

### 6. Outbound communication

The same notation for messages this context sends or requests.

### 7. Ubiquitous language

The key terms of this context and their meanings (1.5). On the canvas, list the most important 5–10; the full glossary lives elsewhere.

### 8. Business decisions

**The key business rules and policies this context enforces.** This is the most revealing section: it's what the context *does*, as opposed to what it stores.

### 9. Assumptions

Design rarely starts with full knowledge. Write down what you assume, so you can test it and know what would invalidate the design.

### 10. Verification metrics

Metrics that will tell you whether the boundary was right, taken from CI/CD, ticket tools or production. For example: how often a change here requires a change elsewhere, or how many message types the interface has.

### 11. Open questions

Unanswered questions. **Many open questions mean high uncertainty**, which (1.8) is a reason to keep the boundary wide and logical, as a module rather than a service, until they're answered.

---

## Worked example: Kestrel's Quoting context

```
┌──────────────────────────────────────────────────────────────────────────────────────────────┐
│ NAME: Quoting                                                                                  │
├──────────────────────────────────────────────────────────────────────────────────────────────┤
│ PURPOSE                                                                                        │
│ Give every sales channel (website, app, brokers, counter) a price for a car class at a branch  │
│ for given dates, fast and consistently, applying Kestrel's dynamic pricing so that each car    │
│ earns as much as possible over its life. Honour a quoted price for a short guaranteed window.  │
├──────────────────────────────┬───────────────────────────────────────────────────────────────┤
│ STRATEGIC CLASSIFICATION     │ DOMAIN ROLES                                                    │
│ Domain: core                 │ Execution: applies rate plans authored in Rate Management       │
│ Business model: revenue      │ (which is the Specification context). Not an Analysis context:  │
│   generator                  │ price-elasticity analysis lives in Rate Management / data team. │
│ Evolution: custom built      │                                                                 │
├──────────────────────────────┴───────────────────────────────────────────────────────────────┤
│ INBOUND COMMUNICATION                                                                          │
│  Collaborator           Message                          Type     Relationship                │
│  Reservations           GetQuote / ConfirmQuotedPrice    query/cmd OHS, Customer–Supplier     │
│  Broker Gateway         GetQuotes (batch)                query    OHS, Customer–Supplier      │
│  Website / app backend  GetQuote                         query    OHS                         │
│  Rate Management        RatePlanPublished                event    same team                   │
│  Fleet Planning         DemandForecastUpdated            event    Partnership                 │
│  Fleet Planning         RepositioningCostsUpdated        event    Partnership                 │
│  Reservations           ReservationConfirmed / Cancelled event    Customer–Supplier           │
├──────────────────────────────────────────────────────────────────────────────────────────────┤
│ OUTBOUND COMMUNICATION                                                                         │
│  QuoteIssued (event) → data platform, Rate Management (for analysis)                           │
│  No outbound queries at quote time: all inputs arrive as events and are kept locally, so a     │
│  slow neighbour can never slow down a quote.                                                   │
├──────────────────────────────────────────────────────────────────────────────────────────────┤
│ UBIQUITOUS LANGUAGE                                                                            │
│  Quote · Base Rate · Demand Multiplier · Price Floor / Ceiling · Rate Plan (read-only here) ·  │
│  Length-of-Rent Band · Channel · One-way Fee · Validity Window · Price Guarantee               │
├──────────────────────────────────────────────────────────────────────────────────────────────┤
│ BUSINESS DECISIONS                                                                             │
│  1. Price = Base Rate(class, branch, season, length-of-rent band) × Demand Multiplier          │
│     (from forecast utilization), clamped to the rate plan's floor and ceiling.                 │
│  2. A quote is valid for 30 minutes; Reservations may confirm at the quoted price within it.   │
│  3. One-way fee = estimated repositioning cost for the route; waived when the route moves a    │
│     car to where Fleet Planning wants it ("balancing route").                                  │
│  4. The direct website price is never higher than the lowest broker price for the same quote. │
│  5. Corporate negotiated rates bypass dynamic pricing (see open question 1).                   │
├──────────────────────────────────────────────────────────────────────────────────────────────┤
│ ASSUMPTIONS                                                                                    │
│  - Hourly forecast updates are fresh enough for pricing.                                       │
│  - Brokers accept prices that change every 15 minutes.                                         │
│  - One quoting model fits all channels; only markups differ per channel.                       │
├──────────────────────────────────────────────────────────────────────────────────────────────┤
│ VERIFICATION METRICS                                                                           │
│  - Share of Quoting changes that also need a Rate Management change: < 20% (co-change rate).   │
│  - Distinct inbound message types: ≤ 8. More means the interface is growing a second job.      │
│  - p99 quote latency < 150 ms, with no dependence on other contexts' availability.             │
│  - Customer complaints "price changed between search and booking" per 10,000 reservations.     │
├──────────────────────────────────────────────────────────────────────────────────────────────┤
│ OPEN QUESTIONS                                                                                 │
│  1. Who owns corporate negotiated rates: Quoting or Billing (Corporate Accounts)?              │
│  2. Do promotions and coupons (Marketing) belong here or in a separate context?                │
│  3. Should counter agents be able to override a price, and who approves it?                   │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

What the canvas made visible:

- **Purpose** is two sentences, in business language, with a clear "why" (revenue per car).
- **Business decisions** are real rules. The context *does* something, so it isn't a data store with an API.
- **No outbound queries at quote time** is a deliberate design choice, written down where people will see it and challenge it.
- **The open questions** point at the two fuzziest edges: corporate rates (Billing?) and promotions (Marketing?). If they're answered wrongly, Quoting will start absorbing other contexts' rules.

---

## How the canvas exposes a badly drawn boundary

This is the second "Done when you can" line. Here is a proposal that came up at Kestrel, using the same canvas:

```
NAME: Vehicle Management
PURPOSE: Manages all vehicle data and vehicle-related operations for all departments.
CLASSIFICATION: core? supporting? ("it's central to everything")
DOMAIN ROLES: Specification + Execution + Analysis + Brain
INBOUND (from 8 collaborators, 14 message types):
  GetCarDetails, GetCarsByClass, UpdateFuelLevel, AssignCar, ReleaseCar, GroundCar,
  RecordDamage, ScheduleService, GetServiceHistory, GetDepreciation, UpdateLotPosition,
  GetAvailableCars, SetCarClass, DefleetCar
OUTBOUND: queries to Reservations, Rental Operations and Billing "to validate operations"
UBIQUITOUS LANGUAGE: Vehicle, Car, Status (23 values), Available, Blocked, Asset
BUSINESS DECISIONS: "Validates vehicle data." "Keeps status consistent."
OPEN QUESTIONS: (none)
```

Smells, and what each one tells you:

| Smell on the canvas | What it means |
|---|---|
| **Vague purpose:** "manages", "all", "for all departments" | No single responsibility. If the purpose needs "and" several times, or names no business outcome, it's several contexts or none. |
| **Classification undecided or "everything"** | It mixes parts with different strategic value, such as core Fleet Planning data and generic asset accounting. |
| **Many domain roles at once** (Specification + Execution + Analysis) | Unrelated responsibilities are coupled, so split along roles. |
| **Brain role** | Many contexts depend on its rules. One team becomes everyone's bottleneck, and it changes for everyone's reasons. |
| **Too many inbound message types / collaborators** (14 from 8) | The interface is too big. The DDD Crew asks: "Is the interface too big (too many unique message types)?" It's a hub everyone depends on. |
| **Outbound queries needed to make its own decisions** | Its rules need data owned elsewhere. Either the boundary cuts through a rule, or the decisions belong in the other context. |
| **Business decisions are "validates data"** | It's an entity service: CRUD over a noun, with no real rules. The rules live in the callers. |
| **Homonyms inside its own language** ("Vehicle" and "Car"; "Available"; 23 statuses) | Several models live inside one boundary (1.5, 1.8). |
| **No open questions** | Not a strength. Either nobody thought hard, or nobody wanted to admit uncertainty. |

The fix follows the language and the rules: the car-on-the-lot parts go to **Rental Operations**, capacity goes to **Fleet Planning**, servicing to **Maintenance** (inside Fleetman for now), depreciation to **Finance/ERP**. "Vehicle Management" dissolves. That's often the right outcome for a context named after a noun.

**More checks from the DDD Crew's interface critique:**

- Do message names agree with each other and with the purpose?
- Is each message the right type? Should a command really be an event?
- Does the context expose too much of its internals?
- Do any messages belong in another context?

And from the map (1.9): **commands flowing both ways** between two contexts, or a cycle of dependencies, often means they're one context split in the wrong place.

---

## How to fill one in

1. **Pick the context.** The most important one is usually your core.
2. **Write the purpose first** (5 min). If it's hard, stop and go back to 1.8. That's the canvas doing its job.
3. **Classification and roles** (5 min).
4. **Inbound and outbound messages** (10 min). Use EventStorming output (1.7) and the context map (1.9). Name every message in the context's language.
5. **Language and business decisions** (10 min). Business decisions are the most important section; aim for 3–7 real rules.
6. **Assumptions, metrics, open questions** (5 min).
7. **Critique it** with the smells table above. Try moving one element to a neighboring context: does the design get better or worse?
8. **Revisit** after you build something. The verification metrics only mean something once there's real data.

---

## Common misconceptions

- **"The canvas is documentation, filled in after the design."** It's a design tool, filled in *before* building, to test the boundary.
- **"A complete canvas means a good context."** A complete canvas makes problems *visible*. You still have to read it critically.
- **"Every context needs a canvas."** Do it for core contexts and contested boundaries. Generic contexts behind a vendor rarely need one.

---

## Try it (10 min)

Fill in only **Purpose**, **Domain roles**, **Inbound communication** and **Business decisions** for Kestrel's **Damage Claims** context. Then answer: which of its rules need data owned by Rental Operations, and is that a problem or just an event subscription?

---

## Apply it at work

- Fill in a canvas for the service or module your team owns. Be honest in the "Business decisions" and "Open questions" sections.
- Count its inbound message types and collaborators. Which smells from the table apply?
- Show the canvas to a colleague from a neighboring team. Do they agree with the purpose and the relationships?

---

## Self-test

**1. List the sections of the Bounded Context Canvas (v5) and say in a few words what each captures.**

<details>
<summary>Model answer</summary>

1. **Name**, agreed by the team.
2. **Purpose:** why it exists, in business language.
3. **Strategic classification:** domain type, business model role (revenue, engagement, compliance) and evolution stage.
4. **Domain roles:** how it behaves (specification, execution, analysis, gateway…).
5. **Inbound communication:** commands, queries and events received, from whom, with which relationship.
6. **Outbound communication:** the same, for what it sends.
7. **Ubiquitous language:** its key terms.
8. **Business decisions:** its key rules and policies.
9. **Assumptions** made in the design.
10. **Verification metrics** that test the boundary.
11. **Open questions:** remaining uncertainty.

</details>

**2. How does the canvas expose a badly drawn boundary? Give at least four signals.**

<details>
<summary>Model answer</summary>

- A vague purpose ("manages all…") or one that needs several "and"s.
- An undecided or mixed classification.
- Many domain roles at once, or a Brain role.
- Too many inbound message types and collaborators: an interface that is too big, a hub.
- Outbound queries needed to make its own decisions: the rules need data owned elsewhere.
- Business decisions that are only "validates data", meaning an entity service.
- Homonyms or synonyms inside its own language.
- Commands flowing in both directions with a neighbor.
- No open questions at all, or very many.

</details>

**3. Why does the Quoting canvas say "no outbound queries at quote time", and what trade-off does that make?**

<details>
<summary>Model answer</summary>

So that Quoting can answer from its own local data, built from events (rate plans, forecasts, repositioning costs), without calling other contexts. A quote then never waits on, or fails because of, a slow or unavailable neighbor. That matters for a high-volume, latency-sensitive core service. The trade-off is that its data can be slightly stale (eventual consistency), and it must store copies of other contexts' data. The canvas records the freshness assumption ("hourly forecast updates are fresh enough") so it can be tested. Modules 5 and 9 go deeper into this trade-off.

</details>

**4. _Practice:_ Fill in a canvas for the most important capstone context.**

<details>
<summary>What a good answer contains</summary>

- A purpose of 2–3 sentences in business language, naming a business outcome.
- A classification consistent with your Core Domain Chart (1.4).
- At least one domain role, with a sentence on what this context is *not*.
- Inbound and outbound messages, each with a type (command, query or event), a collaborator and a relationship pattern consistent with your context map (1.9).
- 3–7 real business decisions with concrete values (thresholds, time limits, rules), not "validates data".
- At least two assumptions, two verification metrics and two open questions.
- A short self-critique using the smells table: which smell is closest to applying, and why it doesn't (or what you'll do).

</details>

---

## Go deeper

- [CREW] github.com/ddd-crew/bounded-context-canvas: the README explains each section, with v5 templates (Miro, Excalidraw, image) and examples. The `resources/model-traits-worksheet.md` file has the full domain-roles list.
- Nick Tune's blog posts on the Bounded Context Canvas, linked from the repo, cover how it was designed and how to run a canvas session.
- Alberto Brandolini's "Bounded Context Archetypes" and Rebecca Wirfs-Brock's "Object Role Stereotypes" (both linked from the canvas README) go deeper on domain roles. Optional.
