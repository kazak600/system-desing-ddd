# 1.2 Domain, subdomains, problem space vs solution space

> Module 1 · 40 min · Previous: [1.1](01-why-ddd-exists.md) · Next: [1.3 Core, supporting and generic subdomains](03-core-supporting-generic-subdomains.md)

## Done when you can

- Define domain, subdomain, bounded context and model, and say which belong to the problem space and which to the solution space.
- Explain why one subdomain can be implemented by several bounded contexts, and why one context can occasionally span more than one subdomain.
- Correct someone who says "a subdomain is a microservice."

---

## Two spaces

Keep two questions apart:

- **Problem space: how does the business work?** What does it do, how does it make money, what must it decide, what constraints does it live with? The problem space exists **whether or not software exists**. Kestrel rented cars on paper contracts in 1985, and it already had pricing, fleet planning, damage claims and accounting.
- **Solution space: how do we divide and build the software?** Which models do we create, where do the boundaries go, which services, modules, schemas and teams do we have? Each of these is **a design decision**, and you could make it differently.

Most DDD confusion comes from mixing the two, usually by treating a design choice (a service, a context) as if it were a fact about the business (a subdomain), or the other way round.

Vlad Khononov summarizes it in one line worth memorizing:

> **Subdomains are discovered. Bounded contexts are designed.**

---

## The four terms

| Term | Definition | Space | Discovered or designed? | Kestrel example |
|---|---|---|---|---|
| **Domain** | The business area the organization works in; in Evans' words, "a sphere of knowledge, influence, or activity." | Problem | Given | Car rental |
| **Subdomain** | A part of the domain: a coherent area of business activity with its own goals, experts and rules. | Problem | Discovered | Pricing, Fleet Planning, Rental Operations, Damage & Claims, Payments |
| **Model** | A system of abstractions that describes selected aspects of the domain and solves problems related to it (see 1.1). | Solution | Designed | The Quoting model with Quote, Base Rate, Demand Multiplier |
| **Bounded context** | The boundary inside which one model and one language are defined and consistent. Evans: "a description of a boundary (typically a subsystem, or the work of a particular team) within which a particular model is defined and applicable." | Solution | Designed | The *Quoting* context; the *Rental Operations* context |

Two related terms you'll meet constantly:

- **Ubiquitous language** (1.5): the language of one model, used by everyone inside one bounded context. It belongs with the model, in the solution space, although its words come from the business.
- **Core / supporting / generic** (1.3) classify **subdomains**, which makes them a problem-space classification. The classification then drives solution-space decisions about where to invest.

### Finding subdomains

A practical way in: **start from the organization's departments, then split further.** Kestrel's departments are Sales, Revenue Management, Fleet, Branch Operations, Finance, Customer Service and Marketing. Departments are too coarse. "Finance" contains Billing, Payments, Accounting and damage-cost recovery, which are very different activities.

Keep splitting while the pieces still differ in **goals, experts, rules or strategic value**. Khononov's rule of thumb: a subdomain is a coherent set of closely related use cases, involving the same actors and the same business concepts. Stop when further splitting stops changing any decision. You'll split differentiating areas (1.3) finely and leave commodity areas coarse.

Kestrel's subdomains:

```
Car rental (domain)
├── Pricing                       — rate plans, dynamic prices, one-way fees
├── Fleet Planning                — demand forecasts, allocation to branches, repositioning, overbooking limits
├── Reservations                  — taking and managing reservations from all channels
├── Distribution                  — selling through brokers
├── Rental Operations             — pickup, return, inspections, rental agreements
├── Vehicle Turnaround            — cleaning, refuelling, making cars ready
├── Maintenance                   — servicing, repairs, recalls
├── Fleet Asset Management        — buying, registering, depreciating, selling cars
├── Damage & Claims               — assessing damage, liability, recovering costs
├── Corporate Accounts & Billing  — invoices, negotiated rates, monthly statements
├── Loyalty                       — points, tiers, member benefits
├── Payments                      — card authorization, deposit holds, captures, refunds
├── Driver Verification           — license and identity checks
├── Accounting                    — general ledger, tax, reporting
├── Notifications                 — email, SMS, push
├── Telematics                    — GPS position, fuel and mileage readings from cars
└── Identity & Access             — customer and staff logins, permissions
```

**"Domain" and "subdomain" are relative.** For Kestrel, car rental is the domain. For a mobility group that owns Kestrel, a car-sharing app and a taxi company, car rental is one subdomain of "mobility". Zoom in, and Pricing can be seen as a domain with its own subdomains. Pick the zoom level that matches the decisions you're making.

---

## Mapping problem space to solution space

The default worth aiming for is **one subdomain ↔ one bounded context**. It's simple and keeps models focused. But it's a default, not a law, and the exceptions teach the most.

```mermaid
flowchart LR
  subgraph PS["Problem space: subdomains"]
    S1[Pricing]
    S2[Rental Operations]
    S3[Vehicle Turnaround]
    S4[Maintenance]
    S5[Fleet Asset Management]
  end
  subgraph SS["Solution space: bounded contexts"]
    C1[Rate Management]
    C2[Quoting]
    C3[Rental Operations]
    C4[(Fleetman — legacy)]
  end
  S1 --> C1
  S1 --> C2
  S2 --> C3
  S3 --> C3
  S4 --> C4
  S5 --> C4
```

### One subdomain → several bounded contexts

Kestrel's **Pricing** subdomain is implemented by two contexts:

- **Rate Management:** pricing analysts design rate plans: seasons, base rates per class and branch, floors, ceilings, discount rules. Its language is "rate plan", "season", "fence", "publish". It sees a few hundred edits a day, and correctness and auditability matter most.
- **Quoting:** computes a price for every search from every channel, millions a day. Its language is "quote", "validity window", "price guarantee". Latency and availability matter most.

Same subdomain, but **two different models solving two different problems**: authoring rules vs applying them at scale. Forcing them into one model would mix an authoring workflow with a high-throughput calculator.

General reasons one subdomain ends up in several contexts:

1. **Different problems need different models**, as with authoring vs executing, or recording vs analyzing.
2. **Different language** inside the subdomain: the same words start meaning different things.
3. **Different non-functional needs:** scale, latency, security or compliance scope.
4. **Team size:** the subdomain is too big for one team to own.
5. **Migration:** during a rewrite, a legacy context and a new context implement the same subdomain side by side (Module 5.5).

### One bounded context spans several subdomains

Kestrel's **Rental Operations** context covers two subdomains, *Rental Operations* (counter work) and *Vehicle Turnaround* (cleaning and refuelling). It's acceptable here because:

- the same branch staff do both, with the same tablet app;
- the language is shared ("lot", "ready", "grounded", "keys");
- both are supporting subdomains, so they get the same level of investment;
- it's small enough for one team.

The legacy **Fleetman** monolith also spans Maintenance and Fleet Asset Management, and much more. That one is not a design choice but history.

When spanning is acceptable: the subdomains are **small, of the same type (1.3), owned by the same people and share a language**. It's risky when it **mixes a core subdomain with a generic or supporting one**. Then either the core gets the low investment of the commodity part, or the commodity part gets expensive, over-engineered treatment. Bought products often span subdomains too: an ERP covers accounting, invoicing and procurement in one model, and you accept its boundaries.

---

## "A subdomain is a microservice" — how to correct it

This sentence mixes up three different things:

| | What it is | Space | Question it answers |
|---|---|---|---|
| Subdomain | An area of business activity | Problem | "What does the business do?" |
| Bounded context | A model and language boundary | Solution | "Where does one model stop being consistent?" |
| Microservice | An independently deployable unit | Solution (deployment) | "How do we ship and run it?" |

A correction you can actually say in a meeting:

> "A subdomain is part of the business. It exists even if we write no software. A microservice is one way to deploy software. In between sits the bounded context, the boundary of one model. A subdomain can be implemented by one or several bounded contexts. Each context can be a module in a monolith, one service, or several services. A generic subdomain might be a SaaS product with no service of ours at all. So the list of subdomains is input to our design, not the list of services."

Why this matters beyond pedantry. If you equate subdomains with services:

- you turn the org chart's departments into services and inherit their politics;
- you can't explain why Pricing has two models, or why Rental Operations is fine as one;
- you build services for generic subdomains you should have bought (Payments, Notifications);
- you split too early, paying for network calls and distributed failures (Modules 5–10) before the boundaries are proven.

---

## Common misconceptions

- **"Subdomains and bounded contexts are the same thing with different names."** One is discovered in the business, the other is designed in software. They often align 1:1, but not by definition.
- **"Every subdomain needs a team, a service and a database."** Some subdomains get a vendor (Payments), some share a context (Turnaround), some get no software at all.
- **"We'll design the contexts first and find the subdomains later."** Without knowing the subdomains and their strategic value, you can't judge whether a boundary is in the right place, or where to invest.

---

## Try it (10 min)

Kestrel's management decides to **outsource damage claims handling to an insurance partner**. The partner will assess damage, decide liability and recover costs from customers.

1. What changes in the **problem space**? Does the Damage & Claims subdomain disappear?
2. What changes in the **solution space**? What happens to the Damage Claims bounded context, and what new integration appears?

(Answer in the self-test, question 4.)

---

## Apply it at work

- Write your company's domain in one sentence, then list 8–15 subdomains, starting from departments and splitting further.
- Pick one subdomain and find which code implements it. Is it one module, several services, part of a monolith, or a vendor? Did anyone *decide* that mapping, or did it just happen?

---

## Self-test

**1. Define domain, subdomain, bounded context and model. Which belong to the problem space and which to the solution space?**

<details>
<summary>Model answer</summary>

- **Domain:** the business area the organization operates in. Problem space.
- **Subdomain:** a coherent part of that business, with its own goals, experts and rules. Problem space; discovered, not designed.
- **Model:** a system of abstractions describing selected aspects of the domain to solve specific problems. Solution space.
- **Bounded context:** the boundary within which one model and its language are consistent and applicable. Solution space; designed.

Subdomains describe the business as it is; models and bounded contexts are our choices about how to build software for it.

</details>

**2. Why can one subdomain be implemented by several bounded contexts, and one context occasionally span more than one subdomain?**

<details>
<summary>Model answer</summary>

Several contexts per subdomain: inside one business area there can be different problems needing different models, such as authoring pricing rules vs computing quotes at scale. There can also be different language, different non-functional requirements, more work than one team can own, or a legacy and a new implementation coexisting during migration.

One context spanning subdomains: when the subdomains are small, of the same strategic type, worked on by the same people with a shared language, one model can serve both with less overhead. Kestrel's Rental Operations covers counter work and vehicle turnaround this way. Bought products and legacy systems also span subdomains. It becomes risky when a core subdomain is mixed with a generic or supporting one, because the investment levels conflict.

</details>

**3. Someone says "a subdomain is a microservice." Correct them.**

<details>
<summary>Model answer</summary>

A subdomain is part of the business and exists without any software. A microservice is a deployment decision. Between them is the bounded context, the boundary of one model. A subdomain may map to one or several bounded contexts. Each context may be deployed as a module in a monolith, one service, or several services. A generic subdomain may be a bought product with no service of ours at all. The subdomain list is input to design, not a list of services.

</details>

**4. Kestrel outsources damage claims to an insurance partner. What changes in each space?**

<details>
<summary>Model answer</summary>

Problem space: the Damage & Claims subdomain still exists. Damage still happens and costs still need recovering, and the business still cares about liability rules and recovery rates. What may change is its classification and how it's done, since it's now delegated to a partner. Solution space: Kestrel's own Damage Claims bounded context shrinks or disappears, replaced by an integration with the partner's system. Rental Operations still records damage marks, and something must translate Kestrel's inspection data into the partner's model and bring settlements back into Billing. That translation point is a candidate for an Anti-Corruption Layer (1.9).

</details>

---

## Go deeper

- [LDDD] Chapter 1 ("Analyzing Business Domains"): subdomains and how to identify them. Chapter 3 ("Managing Domain Complexity"): the subdomain vs bounded context discussion.
- [DDDR] Evans, *Domain-Driven Design Reference* (free PDF at domainlanguage.com): the definitions of Domain, Model, Bounded Context and Context in the glossary at the front.
- *Optional:* [IDDD] Vernon, *Implementing Domain-Driven Design*, Chapter 2 ("Domains, Subdomains, and Bounded Contexts"). It has longer discussions of problem vs solution space and argues for 1:1 alignment as the goal.
