# 1.3 Core, supporting and generic subdomains

> Module 1 · 45 min · Previous: [1.2](02-domain-subdomains-problem-solution-space.md) · Next: [1.4 Core Domain Chart](04-core-domain-chart.md)

## Done when you can

- Explain why a technically hard component can still be supporting or generic.
- State the investment strategy for each type: who works on it, build vs buy, how much design effort.
- Classify five subdomains of your current company and justify each choice in one sentence.

---

## Why classify at all

Every company has a limited budget of **attention**: senior engineers, design time, money and management focus. If you spread it evenly, the parts that make the company win get the same care as the parts that just need to work. The subdomain classification is a tool for **spending that budget on purpose**.

The classification answers one question about each subdomain: **does being better at this make customers choose us over competitors?**

---

## The three types

### Core subdomain

**What the company does differently from competitors, and what gives it an edge.** Evans calls it the Core Domain: "the distinctive part of the model, central to the user's goals, that differentiates the application and makes it valuable."

Kestrel's core subdomains are **Pricing** and **Fleet Planning**. Kestrel's whole strategy ([module README](README.md#the-running-example-kestrel-rentals)) is earning more per car per day. A 2% better price or a better-placed fleet goes straight to the margin, and competitors can't buy Kestrel's pricing logic off the shelf.

Typical traits (from [LDDD]):

- **Complex business logic.** If it were simple, competitors would copy it quickly and the advantage would be short-lived.
- **Volatile.** The business keeps experimenting with it, because that's where it competes. Expect frequent changes.
- **Built in-house.** If you could buy it, so could your competitors.

### Generic subdomain

**A problem every company in the space has, already solved well by others.** Being better at it does not win customers. Being bad at it can still lose them.

Kestrel's generic subdomains are **Payments, Driver Verification, Accounting, Notifications, Telematics, Identity & Access** (logins).

Typical traits:

- **Can be complex**, often very complex (card processing, fraud, encryption, tax rules), but the complexity is *solved*.
- **Low volatility** from your company's point of view.
- **Buy it, use open source, or use a SaaS.** Your effort goes into integrating it well.

### Supporting subdomain

**Needed to run the business, specific to it, but not a source of advantage.** Usually there's no product that fits exactly, so you build it, but simply.

Kestrel's supporting subdomains are **Reservations, Distribution, Rental Operations, Vehicle Turnaround, Maintenance, Fleet Asset Management, Damage & Claims, Corporate Accounts & Billing, Loyalty**.

Typical traits:

- **Simple business logic:** mostly data entry, workflows and CRUD.
- **Low volatility.**
- **Build cheaply:** in-house with simple patterns, outsourced, or with low-code tools.

### Side-by-side

| | Core | Supporting | Generic |
|---|---|---|---|
| Competitive advantage | Yes | No | No |
| Business logic complexity | High | Low | High, but solved by others |
| Volatility | High | Low | Low |
| Implementation | Build in-house | Build cheaply, in-house or outsourced | Buy, adopt, integrate |
| Typical Kestrel example | Pricing | Rental Operations | Payments |

---

## The key test for each subdomain

Ask these, in order:

1. **"Do customers choose us because we're better at this?"** If yes → candidate core.
2. **"Could we buy this tomorrow and lose nothing that matters?"** If yes → generic.
3. **"If a competitor copied our version exactly, would they catch up with us?"** If yes, it's core. If they'd gain nothing, it's not.
4. **"Is there a product on the market that does this well?"** If yes and it's not core → generic. If no and it's not core → supporting.

A helpful outside view: **what would an investor or competitor want to copy?** Nobody copies Kestrel's invoice templates.

### Worked example: classifying Kestrel in one sentence each

The third "Done when you can" line asks you to do this for your company. Here is the format, using Kestrel:

| Subdomain | Type | One-sentence justification |
|---|---|---|
| Pricing | Core | Kestrel's margin advantage comes from pricing each class per branch per day better than competitors, and no vendor sells our strategy. |
| Fleet Planning | Core | Having the right cars at the right branch is the other half of utilization, and our forecasts and repositioning rules are our own. |
| Rental Operations | Supporting | Customers expect a smooth counter but don't pick Kestrel for it, and no product fits our inspection and upgrade rules exactly. |
| Payments | Generic | Card authorization and deposit holds are critical, but providers do them better than we ever would and customers can't tell the difference. |
| Damage & Claims | Supporting | It recovers real money, but the process is standard across the industry and doesn't influence why customers book with us. |

Notice what the justifications mention: **customers, competitors, margin, products on the market.** None of them mentions technology.

---

## Technically hard ≠ core

This is the first "Done when you can" line and the most common misjudgment by engineers. We find hard problems interesting, so we want them to be core.

Two different kinds of complexity hide behind the word "hard":

- **Business logic complexity:** many rules, exceptions, decisions and trade-offs that experts argue about. This is what core subdomains have.
- **Technical complexity:** scale, latency, distributed data, algorithms, protocols. Any subdomain can have this, including generic ones.

Kestrel examples:

- **Telematics.** Ingesting GPS and fuel readings from 25,000 cars over flaky mobile networks, with clock-skewed devices and duplicate messages, is genuinely hard engineering. But customers don't book Kestrel because of its telemetry pipeline, and vendors sell exactly this. **Generic.** Buy it and put an Anti-Corruption Layer (1.9) in front of it.
- **AI damage detection from photos.** Computer vision is hard. Several vendors sell it. Unless Kestrel decides to *compete* on "no damage disputes, ever", it's **generic, or a big bet at most** (1.4).
- **Payments.** Fraud rules, PCI compliance and multi-currency settlement are extremely hard. **Generic**, because the entire payments industry exists so that you don't have to do it.

The reverse is also true: **core can look technically simple.** Kestrel's pricing formula is arithmetic. What makes it core is the business: which signals to use, how aggressively to react to demand, how to treat brokers vs direct customers, and the constant experiments. A junior engineer could write the math. Choosing it is the competitive advantage.

### Important ≠ core

A close cousin of the same mistake. Payments are **critical**: without them Kestrel earns nothing. But critical is not differentiating. Classification measures **differentiation**, not importance or risk.

This has a practical consequence. A generic subdomain still needs to be **reliable**. You get reliability by *buying* a proven solution and integrating it carefully, not by designing your own model. "Generic" never means "low quality is fine". It means "don't spend your design energy here".

---

## Investment strategy per type

This is the second "Done when you can" line.

| | Core | Supporting | Generic |
|---|---|---|---|
| **Build vs buy** | Build in-house. Never outsource the thing that makes you win. | Build cheaply; outsourcing or low-code is fine. Buy if a product fits. | Buy, adopt open source or use SaaS. |
| **Who works on it** | Your most experienced engineers, in a long-lived stream-aligned team (Module 13), close to domain experts. | Mid-level engineers, a good place for new hires to learn the business, or an outsourced partner. | A small integration effort, often by a platform team. |
| **Design effort** | High: deep modeling with experts, EventStorming at process and design level, careful boundaries. | Low to moderate: get it working, keep it maintainable. | Minimal on the model; real effort on the integration boundary. |
| **Modeling approach (Module 2.1)** | Rich domain model; possibly event sourcing where history matters. | Transaction script, active record or plain CRUD. | The vendor's model, behind an adapter or ACL. |
| **Testing focus** | Business rules, invariants, edge cases. | Main flows. | Contract and integration tests at the boundary. |
| **Change expectation** | Frequent; design for change. | Rare. | Rare; vendor upgrades. |

Two consequences people often miss:

- **Over-investing in supporting subdomains is waste.** An event-sourced, hexagonal Loyalty module at Kestrel is beautiful and pointless. Loyalty points don't move the margin.
- **Under-investing in core is a strategic risk.** If Kestrel's pricing is a tangle of stored procedures that only one person understands, the company can't run the pricing experiments its strategy depends on.

---

## Common misconceptions

- **"Core is where most of our code is."** Often the opposite. Big codebases accumulate around supporting work (admin screens, reports), and the core may be small and sharp.
- **"Core is the most important part."** Important ≠ differentiating. See Payments.
- **"Core is the hardest technical part."** See Telematics.
- **"Everything customer-facing is core."** The website's checkout page is customer-facing, but at Kestrel it's supporting. Customers expect it to work; they don't choose Kestrel because of it.
- **"Generic means we can do it badly."** Generic means *don't design it yourself*. It still needs to be reliable.
- **"The classification is fixed."** It changes with the market and the strategy. That's the subject of 1.4.

---

## Try it (10 min)

Kestrel's board considers a new strategy: **"Kestrel Pass", a monthly subscription** that guarantees a car within 2 hours at any city branch.

1. Which current subdomains would change type, and why?
2. Would any new subdomain appear?
3. Which subdomain would you be most worried about under-investing in?

Hint: a guarantee is a promise about *availability*. Which subdomain decides availability, and which one makes subscriptions possible?

---

## Apply it at work

This *is* the third "Done when you can" line. Take 15 minutes:

1. List 5 subdomains of your company: at least one you think is core, one supporting, one generic.
2. Classify each with a one-sentence justification that mentions customers, competitors, money or the market, not technology.
3. Check: where does your company actually invest its best engineers today? Does that match your classification?
4. If you can, show the list to a product manager or someone from the business. Their disagreements are the most useful output.

---

## Self-test

**1. Why can a technically hard component still be supporting or generic? Give an example.**

<details>
<summary>Model answer</summary>

Classification is about business differentiation, not technical difficulty. "Hard" can mean hard business logic (rules, decisions, exceptions) or hard engineering (scale, algorithms, protocols). Generic subdomains are often technically very hard, but that complexity is already solved by vendors and doesn't make customers choose you. Example: telemetry ingestion from thousands of vehicles is hard engineering but generic for a rental company, so buy it. Payments are both hard and critical, and still generic. Conversely, a core subdomain's logic can be simple arithmetic; its value lies in the business decisions it encodes.

</details>

**2. State the investment strategy for core, supporting and generic subdomains: who works on it, build vs buy, design effort.**

<details>
<summary>Model answer</summary>

- **Core:** build in-house and never outsource; the most experienced engineers in a long-lived team close to domain experts; high design effort, with deep modeling, rich domain models and design for frequent change.
- **Supporting:** build cheaply (in-house with simple patterns, outsourced or low-code), or buy if something fits; mid-level engineers or a good learning area for new hires; low-to-moderate design effort, using transaction script, active record or CRUD.
- **Generic:** buy, use SaaS or adopt open source; a small integration effort, often by a platform team; minimal modeling effort, but careful integration (an adapter or ACL) and reliability.

</details>

**3. _Practice:_ Classify five subdomains of your current company, each with a one-sentence justification.**

<details>
<summary>What a good answer contains</summary>

- At least one of each type, or a clear argument for why a type is missing.
- Justifications that mention customers, competitors, margin or available products, never "it's complex" or "it's a lot of code".
- At least one subdomain where the honest answer surprised you (something you work on that is *not* core, or something neglected that *is*).
- A note on where the company's best engineers actually work, and whether that matches.

</details>

**4. Kestrel's payments are critical: if they fail, no money comes in. Why is Payments still generic?**

<details>
<summary>Model answer</summary>

Because classification measures differentiation, not importance. No customer chooses Kestrel because its card authorization is better than a competitor's; every competitor uses similar providers. Payments must be reliable, and Kestrel gets reliability by buying a proven provider and integrating it carefully, not by designing its own payments model.

</details>

**5. Why do core subdomains tend to have complex business logic? What would it mean if your "core" were simple?**

<details>
<summary>Model answer</summary>

If the logic that makes you win were simple, competitors could copy it quickly, and the advantage would disappear. Durable advantage tends to sit in complex, hard-to-copy rules and decisions. A simple "core" is either a short-lived advantage (it will soon be commoditized, see "First-to-Market Core" in 1.4) or a sign that the real differentiator lies somewhere else: brand, contracts, operations or data.

</details>

---

## Go deeper

- [LDDD] Chapter 1 ("Analyzing Business Domains"): the three subdomain types, their properties (competitive advantage, complexity, volatility) and the comparison table this chapter is based on.
- [DDDR] Evans: the "Core Domain" and "Generic Subdomains" patterns in the Distillation section.
- [CREW] github.com/ddd-crew/core-domain-charts: the README's list of questions for judging differentiation and complexity. You'll use it fully in 1.4.
