# 1.9 Context mapping patterns

> Module 1 · 50 min · Previous: [1.8](08-bounded-contexts.md) · Next: [1.10 The Bounded Context Canvas](10-bounded-context-canvas.md)

## Done when you can

- Explain each pattern with one example and say which side carries the cost.
- Explain when an Anti-Corruption Layer is worth its cost.
- Draw a context map for the capstone with a pattern on every relationship.

---

## What a context map is

Once you have several bounded contexts, they need to work together. A **context map** shows **which contexts exist and how each pair relates**, along two dimensions at once:

- **Technical:** how models are shared, translated or kept apart at the integration point.
- **Organizational:** how the teams depend on each other, who adapts to whom, and who has the power.

Every pattern in this chapter describes *both*. That's the key insight. **An integration is also a relationship between teams**, and you can't fix one without considering the other. A technically beautiful ACL won't help if the upstream team changes its API every week without telling anyone.

Evans' advice for drawing the first map: **map the existing terrain.** Draw what *is*, not what you wish. A map of how things should be is a plan, and plans built on an idealized picture of today fail. Draw both if you like, but separately.

---

## Upstream and downstream

- **Upstream:** the context whose decisions and changes **affect** the other.
- **Downstream:** the context that is **affected**, and must adapt.

The DDD Crew definition: *"actions of an upstream team will have an effect on the downstream team."* The analogy is a river: pollution upstream reaches downstream, not the other way round.

**Upstream/downstream is about influence, not about the direction of data flow.** This is a common confusion.

- Rental Operations calls Payments' API to *place a deposit hold*. Data flows *from* Rental Operations *to* Payments. But Payments is **upstream**: if Payments changes its API or its model, Rental Operations must adapt. Rental Operations is **downstream**.
- Billing subscribes to Rental Operations' `RentalClosed` events. Data flows from Rental Operations to Billing, and Rental Operations is upstream. Here the two directions happen to match.

**Ask: "If they change their model, who has to change their code?"** That's the downstream side.

### Three kinds of team relationship

The DDD Crew groups relationships into three kinds:

| Relationship | Meaning | Patterns |
|---|---|---|
| **Mutually dependent** | The two contexts "need to be delivered together to be successful". | Partnership, Shared Kernel |
| **Upstream / downstream** | One side's actions affect the other. | Customer–Supplier, Conformist, Anti-Corruption Layer, Open Host Service, Published Language |
| **Free** | Changes in other contexts don't influence its success or failure. | Separate Ways |

---

## The patterns

### Partnership

> "Forge a partnership between the teams in charge of the two contexts."

- **What it is:** two teams succeed or fail together, so they coordinate closely: joint planning, synchronized releases, shared integration tests, frequent communication. Neither dictates to the other.
- **Who carries the cost:** **both**, in coordination overhead: meetings, aligned schedules, negotiation.
- **When it fits:** two core contexts that evolve together; teams that are close (same office or time zone, good relations).
- **Risks:** it doesn't scale to many teams or distant teams. It can decay into "we have to ask them for everything".
- **Kestrel:** **Fleet Planning ↔ Quoting (Revenue team).** Prices depend on the fleet forecast; repositioning decisions depend on price elasticity. Both are core, and they plan their quarters together.

### Shared Kernel

> "Designate with an explicit boundary some subset of the domain model that the teams agree to share."

- **What it is:** a small piece of model (code, schema or library) that two contexts share and change only by joint agreement.
- **Who carries the cost:** **both.** Every change to the kernel needs agreement, and both sides must keep their tests passing. The coupling is real and permanent.
- **When it fits:** a small, stable, truly shared concept, where duplicating it and keeping copies in sync would cost more than coordinating.
- **Risks:** kernels **grow**. "Just add this one field" turns a 50-line kernel into a shared model, and you're back to 1.1. Keep it tiny, versioned and explicitly owned by both teams.
- **Kestrel:** **Quoting ↔ Reservations share the car class catalog**: a small Rust crate `carclass` with Kestrel's class codes, their ACRISS mapping and the upgrade order ("next class up"). Both must agree on what a class is and which class is above which.

### Customer–Supplier

> "Establish a clear customer/supplier relationship between the two teams."

- **What it is:** the upstream team (supplier) serves the downstream team (customer). Downstream needs are **negotiated and included in upstream's planning**. Acceptance tests written by the downstream team can guard the interface.
- **Who carries the cost:** mostly **upstream**, which spends capacity on downstream needs. Downstream has a voice.
- **When it fits:** upstream and downstream are in the same organization, and upstream has a reason to care, such as shared goals or management alignment.
- **Risks:** if the supplier stops listening, it silently becomes Conformist (or ACL) on the downstream side. Watch for "we asked three months ago".
- **Kestrel:** **Quoting → Reservations** (Reservations needs a price guarantee window; Quoting plans it in). **Reservations → Rental Operations** (Operations needs `ReservationModified` events with specific fields; Booking adds them).

### Conformist

> *Evans:* eliminate the complexity of translation by adhering to the model of the upstream team.

- **What it is:** downstream **adopts upstream's model as-is**, with no translation. It's often not a choice; it happens when upstream has no reason to accommodate you.
- **Who carries the cost:** **downstream**. It accepts upstream's concepts, naming and quirks, and pays when upstream changes. In exchange it saves the cost of building and maintaining a translation.
- **When it fits:** upstream's model is good enough or an industry standard; downstream is supporting or generic, so model purity doesn't matter much; upstream is a big vendor who won't change for you anyway.
- **Risks:** the upstream model leaks into your code and language. Fine for supporting work, dangerous for core.
- **Kestrel:** **License verification vendor → Customer Profile** (a small integration, a decent vendor model, a generic subdomain). **ERP → Billing**: Billing produces journal entries in exactly the ERP's import format. **A large broker → Broker Gateway**: one big broker imposes its own proprietary API, and Kestrel has no leverage, so it conforms.

### Anti-Corruption Layer (ACL)

> "Create an isolating layer to provide your system with functionality of the upstream system."

- **What it is:** downstream builds a **translation layer** that converts upstream's model into its own language and concepts. The rest of the downstream context never sees upstream's model. It can be an adapter inside the context, or a separate component or service.
- **Who carries the cost:** **downstream**, which builds and maintains the translation. In exchange its model stays clean and it can absorb upstream changes in one place.
- **When it fits:** see "When is an ACL worth its cost?" below.
- **Risks:** translation bugs; the layer grows into its own product; extra latency if it's a separate service.
- **Kestrel:** **Payment provider → Payments.** The provider talks about "payment intents", "captures" and "authorizations"; Kestrel's language is *deposit hold placed* and *deposit hold released*. **Fleetman (legacy) → Fleet Planning:** core Fleet Planning must not be shaped by Fleetman's 90-column `cars` table. **Telematics vendor → Rental Operations:** the vendor's "devices", "trips" and "CAN readings" become *fuel level* and *odometer reading*.

### Open Host Service (OHS)

> "A protocol that gives access to your subsystem as a set of services."

- **What it is:** upstream offers a **well-defined, stable, public interface** (API and/or events) designed for many consumers, separate from its internal model. Internal changes don't break consumers. The interface is versioned.
- **Who carries the cost:** **upstream**, which designs, documents, versions and maintains a public protocol, sometimes several versions at once.
- **When it fits:** many consumers; upstream wants to stop negotiating one-off integrations; upstream's internal model changes often.
- **Risks:** a "public" interface that just exposes internal tables isn't an OHS. It's a leak.
- **Kestrel:** **Quoting** offers a Quote API to Reservations, Broker Gateway and the website. **Payments** offers deposit-hold and capture operations to Rental Operations, Billing and Damage Claims. **Customer Profile** offers driver and customer lookups.

### Published Language (PL)

> "Use a well-documented shared language that can express the necessary domain information."

- **What it is:** a **documented exchange format**, often an industry standard, used between contexts. Each side translates into and out of it. It usually comes with an OHS: the OHS is the *protocol*, the PL is the *language* it speaks.
- **Who carries the cost:** whoever defines and governs the language. With an industry standard, mostly the standards body, and each side pays for its own translation.
- **When it fits:** many parties, especially across organizations; a domain with established standards.
- **Examples in the wild:** iCalendar, ISO 20022 (payments), HL7/FHIR (healthcare), OpenTravel and ACRISS (travel and car rental).
- **Kestrel:** **Broker Gateway** publishes availability and rates to most brokers using **OpenTravel** messages with **ACRISS** car codes.

### Separate Ways

> "Declare a bounded context to have no connection to the others at all."

- **What it is:** **no integration.** The contexts solve their needs independently, accepting some duplication or manual work.
- **Who carries the cost:** **both, in duplication** (data entered twice, manual steps), but neither pays any integration or coordination cost.
- **When it fits:** the integration's value is lower than its cost, or the teams can't cooperate productively.
- **Kestrel:** **Branch staff rostering** (an HR tool) isn't integrated with Reservations. Managers look at a weekly reservation report and plan shifts by hand. An integration was considered and rejected: rostering is generic, the report is good enough, and it's not worth a project.

### Big Ball of Mud

> "A (part of a) system which is a mess by having mixed models and inconsistent boundaries."

Not a pattern you choose, but a **marker on the map**: "the models here are mixed, so don't trust boundaries inside". The standard response is to **draw a boundary around the mess and protect new contexts from it with ACLs**, instead of trying to model through it.
- **Kestrel:** **Fleetman**.

---

## Summary: coupling and who pays

| Pattern | Relationship | Coupling | Who pays | Typical when |
|---|---|---|---|---|
| Partnership | Mutually dependent | High (coordination) | Both | Two contexts that must succeed together, close teams |
| Shared Kernel | Mutually dependent | High (shared code) | Both | Tiny, stable shared concept |
| Customer–Supplier | Upstream/downstream | Medium | Mostly upstream | Same organization, upstream willing to serve |
| Conformist | Upstream/downstream | High (to upstream's model) | Downstream (in model quality) | Upstream won't change; its model is acceptable; downstream not core |
| Anti-Corruption Layer | Upstream/downstream | Low (translated) | Downstream (translation) | Protect a valuable model from a foreign or messy one |
| Open Host Service | Upstream/downstream | Low (stable protocol) | Upstream (public API) | Many consumers |
| Published Language | Upstream/downstream | Low (standard format) | Definer / standards body; each side translates | Many parties, standards exist |
| Separate Ways | Free | None | Both, in duplication | Integration not worth it |

### A relationship has two ends

Patterns combine. The upstream end and the downstream end can each have their own pattern:

- **OHS + PL upstream, ACL downstream:** "we publish a standard; you translate it into your model." Kestrel's Broker Gateway with most brokers.
- **OHS upstream, Conformist downstream:** "we publish an API, and you use our model as-is." Most internal consumers of Payments.
- **No OHS upstream (a raw, internal-looking API), ACL downstream:** the downstream side protects itself from a poor interface. Fleet Planning reading from Fleetman.

The usual notation on a map writes `U` and `D` on the two ends of a line, with the pattern abbreviations next to each end: `OHS`, `PL` (upstream); `ACL`, `CF` for Conformist (downstream); `SK` for Shared Kernel, and "Partnership" or `P` on the line.

---

## When is an Anti-Corruption Layer worth its cost?

This is the second "Done when you can" line.

**Costs of an ACL:**

- code to write, test and maintain: mapping, error translation, sometimes caching;
- translation bugs, and duplicated concepts on both sides;
- each upstream change still needs an ACL change (although only there);
- extra latency and a new failure point if it's a separate service.

**Benefits:**

- your model stays in your language, and upstream concepts don't spread through your code;
- one place absorbs upstream changes;
- you can **swap or add providers**: a second payment provider, a new telematics vendor;
- you can **unify several upstreams** into one model;
- you can test your domain without the upstream.

**It's worth it when** several of these hold:

1. **Your context is core or complex.** Model purity is worth protecting (Fleet Planning).
2. **The upstream model is poor, legacy or foreign:** different concepts, ambiguous fields, status codes (Fleetman).
3. **The upstream changes often, or you may replace it** (payment providers, vendors).
4. **There are several upstreams for the same capability** (two telematics vendors after an acquisition).
5. **The upstream's language conflicts with yours.** Its words mean other things in your context.

**It's not worth it when:**

- your context is supporting or generic with simple needs, so Conformist is cheaper;
- the upstream model is good, or a **published standard**, so conform to the standard;
- the integration is small or short-lived.

A middle ground: a **thin translator** inside your adapter package. It's not a separate service, just a function that maps their structs to yours at the edge. Most ACLs should start like this (Module 5.2 goes deeper).

---

## Kestrel's context map

```mermaid
flowchart LR
  RM["Rate Management"]
  Q["Quoting"]
  FP["Fleet Planning"]
  RES["Reservations"]
  BG["Broker Gateway"]
  OPS["Rental Operations"]
  DC["Damage Claims"]
  BIL["Billing"]
  PAY["Payments"]
  CP["Customer Profile"]
  FM["Fleetman — legacy, Big Ball of Mud"]
  PSP(["Payment provider"])
  KYC(["License verification vendor"])
  TEL(["Telematics vendor"])
  ERP(["ERP accounting"])
  BRK(["Brokers"])
  BIGB(["Large broker with own API"])
  HR(["Rostering tool — Separate Ways"])

  FP <-->|Partnership| Q
  RM -->|same team| Q
  Q -.-|"Shared Kernel: car classes"| RES
  Q -->|"U OHS / D Customer–Supplier"| RES
  Q -->|"U OHS / D Customer–Supplier"| BG
  BG -->|"U OHS + PL: OpenTravel, ACRISS"| BRK
  BIGB -->|"U / D Conformist"| BG
  CP -->|"U OHS"| RES
  CP -->|"U OHS"| OPS
  KYC -->|"U / D Conformist"| CP
  RES -->|"U / D Customer–Supplier"| OPS
  OPS -->|"U / D Customer–Supplier"| BIL
  OPS -->|"U / D Customer–Supplier"| DC
  PAY -->|"U OHS"| OPS
  PAY -->|"U OHS"| BIL
  PAY -->|"U OHS"| DC
  PSP -->|"U / D ACL"| PAY
  ERP -->|"U / D Conformist"| BIL
  FM -->|"U / D ACL"| FP
  FM -->|"U / D Conformist"| OPS
  TEL -->|"U / D ACL"| OPS
```

Arrows point **from upstream to downstream**. The same relationships as a table, with the reasons:

| Upstream | Downstream | Pattern | Why |
|---|---|---|---|
| Fleet Planning ↔ Quoting | — | Partnership | Both core; prices and fleet decisions depend on each other; joint planning. |
| Quoting ↔ Reservations | — | Shared Kernel (car classes) | Tiny, stable, truly shared: class codes and upgrade order. |
| Quoting | Reservations, Broker Gateway | OHS / Customer–Supplier | One Quote API for many consumers; Booking's needs are planned in. |
| Broker Gateway | Brokers | OHS + Published Language | Industry standards (OpenTravel, ACRISS) for most brokers. |
| Large broker | Broker Gateway | Conformist | No leverage; the broker dictates its API. |
| Customer Profile | Reservations, Rental Ops | OHS | Driver and customer lookups for several consumers. |
| License vendor | Customer Profile | Conformist | Generic, small integration, decent model. |
| Reservations | Rental Operations | Customer–Supplier | Reservation events feed pickup planning. |
| Rental Operations | Billing, Damage Claims | Customer–Supplier | `RentalClosed`, `NewDamageRecorded` events. |
| Payments | Rental Ops, Billing, Damage Claims | OHS | Deposit holds, captures, refunds behind one stable API. |
| Payment provider | Payments | ACL | Provider's model kept out; a second provider is planned. |
| ERP | Billing | Conformist | The ERP's import format is fixed; Billing is supporting. |
| Fleetman | Fleet Planning | ACL | Protects the core from the legacy mud. |
| Fleetman | Rental Operations | Conformist | Accepted debt: supporting context, migration planned. |
| Telematics vendor | Rental Operations | ACL | The vendor's device/trip model becomes fuel and odometer readings. |
| Rostering tool | — | Separate Ways | Integration not worth it; a weekly report is enough. |

---

## How to draw a context map

1. **List the contexts**, including legacy systems and external systems that matter.
2. **For each pair that interacts,** ask: who is upstream? ("If they change, who must adapt?")
3. **Name the pattern on each end.** If you can't, that's information: the relationship is undefined, and that's a risk.
4. **Draw what is, not what you wish.** Mark undesired relationships (for example "Conformist by accident") for discussion.
5. **Annotate** the team owning each context. Optionally add sync/async and the main messages.
6. **Look for problems** (next section).

Tools: a whiteboard, Excalidraw, Miro, Mermaid. For a text-based, versionable map there's also **Context Mapper** (contextmapper.org), a DSL for context maps.

### Reading a map for problems

- **A downstream core context that conforms to anything.** Your differentiator is shaped by someone else's model. Consider an ACL.
- **"Customer–Supplier" where the supplier never listens.** That's really Conformist. Name it honestly, then decide.
- **A context that is downstream of everything:** high risk, since any upstream change breaks it.
- **A context that is upstream of everything without an OHS:** every consumer depends on its internals.
- **Partnerships across many teams or time zones:** coordination will collapse.
- **A growing Shared Kernel.** It's turning into a shared model.
- **Cycles:** A is upstream of B and B is upstream of A for different things. Maybe the boundary is wrong.

---

## Common misconceptions

- **"Upstream means the one who sends data."** Upstream means the one whose changes affect the other.
- **"Context maps are technical diagrams."** They're socio-technical. Every line is also a team relationship and a power balance.
- **"ACL everywhere is best practice."** It costs code and maintenance. Conforming to a good model is often the right call for supporting work.
- **"Shared Kernel is a good way to reuse code."** It's a deliberate, costly coupling for a tiny, stable concept, not a reuse strategy.
- **"Draw the ideal map."** Map the existing terrain first.

---

## Try it (10 min)

Kestrel acquires a small competitor, "Swift Cars", which has its own pricing system and its own payment provider. For the next two years both brands keep selling.

1. Draw the new relationships around Payments and Quoting.
2. Which side builds which translation, and which pattern do you put on each end?
3. Is there a case for Separate Ways anywhere?

---

## Apply it at work

- Draw a context map of your system, or the part around your team: 5–10 contexts, including external systems. Put a pattern on every line.
- Find one relationship where your team is downstream. Is it Conformist by choice or by accident? Would an ACL pay for itself?
- Find one place where your team is upstream for several consumers. Do you offer an OHS, or do they depend on your internals?

---

## Self-test

**1. What do "upstream" and "downstream" mean, and why are they not about the direction of data flow?**

<details>
<summary>Model answer</summary>

Upstream is the context whose changes affect the other; downstream is the one that must adapt. Data can flow either way. Rental Operations sends commands to Payments (data flows to Payments), but if Payments changes its API, Rental Operations must adapt, so Payments is upstream. The test: "If they change their model, who has to change their code?"

</details>

**2. Explain each pattern with one example and say which side carries the cost.**

<details>
<summary>Model answer</summary>

- **Partnership:** two teams succeed or fail together and plan jointly (Fleet Planning and Quoting). Both pay coordination costs.
- **Shared Kernel:** a small explicitly shared model (car class catalog). Both pay; changes need joint agreement.
- **Customer–Supplier:** upstream plans in downstream's needs (Quoting serving Reservations). Upstream pays mostly.
- **Conformist:** downstream adopts upstream's model as-is (Billing conforming to the ERP format). Downstream pays in model quality, but saves translation.
- **ACL:** downstream translates upstream's model into its own (Payments in front of the payment provider). Downstream pays for the translation.
- **OHS:** upstream offers a stable public protocol for many consumers (the Quote API). Upstream pays to design, version and maintain it.
- **Published Language:** a documented shared exchange format, often a standard (OpenTravel/ACRISS to brokers). The definer pays to govern it; each side pays its own translation.
- **Separate Ways:** no integration (the rostering tool). Both pay in duplication or manual work.
- **Big Ball of Mud:** a marker for mixed models (Fleetman). Protect others from it with ACLs.

</details>

**3. When is an Anti-Corruption Layer worth its cost, and when isn't it?**

<details>
<summary>Model answer</summary>

Worth it when the downstream model is valuable (core or complex), the upstream model is poor, legacy or foreign, the upstream changes often or may be replaced, several upstreams need unifying, or the languages conflict. The ACL keeps your model clean, absorbs changes in one place and enables swapping providers. Not worth it when the downstream context is supporting or generic with simple needs, when the upstream model is good or a published standard, or when the integration is small or short-lived; conforming is cheaper there. Start with a thin translator at the edge before building a separate service.

</details>

**4. What's the difference between an Open Host Service and a Published Language?**

<details>
<summary>Model answer</summary>

An OHS is the protocol or service interface an upstream context offers to many consumers, decoupled from its internal model. A Published Language is the documented format or vocabulary used to exchange information, often an industry standard. They usually come together: the OHS is *how* you access the context, the PL is *what language* the messages are in. A PL can also exist without an OHS, for example file exchanges in a standard format.

</details>

**5. _Practice:_ Draw a context map for the capstone with a pattern on every relationship.**

<details>
<summary>What a good answer contains</summary>

- All ShopFlow contexts from 1.8, plus external systems: payment provider, shipping carrier, email service and so on.
- Every line has an upstream and a downstream end and a named pattern; no unlabeled lines.
- At least one ACL, with a reason (very likely around the fake payment provider).
- At least one Conformist with a reason, showing you didn't ACL everything.
- At least one OHS where a context has several consumers.
- The owning team noted per context, even if it's "me" for now; imagine future teams.
- A short list of the riskiest relationships and why.

</details>

---

## Go deeper

- [LDDD] Chapter 4 ("Integrating Bounded Contexts"): the patterns grouped as cooperation, customer–supplier and separate ways, with the clearest explanations available.
- [CREW] github.com/ddd-crew/context-mapping: the cheat sheet with every pattern, the team relationship types and example maps.
- [DDDR] Evans: the "Context Mapping" section, where the patterns are defined in their original form.
- *Optional:* contextmapper.org, a DSL and tooling to write context maps as text.
