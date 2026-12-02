# 1.4 Classifying in practice: Core Domain Chart and change over time

> Module 1 · 45 min · Previous: [1.3](03-core-supporting-generic-subdomains.md) · Next: [1.5 Ubiquitous language](05-ubiquitous-language.md)

## Done when you can

- Draw a Core Domain Chart for the capstone domain.
- Give one real-world example of a capability that moved from core to generic.
- Explain what goes wrong when a team treats every subdomain as core.

---

## Why a chart instead of a list

Chapter 1.3 gave each subdomain a label. Labels hide two things:

1. **Degree.** Pricing and Fleet Planning are both core, but are they equally differentiating? Is Damage & Claims "barely supporting" or "almost core"?
2. **Kind of complexity.** A generic subdomain that is very complex (Payments) calls for a different response than one that is trivial (Notifications). With Payments you *must* buy. With Notifications you could do either cheaply.

The **Core Domain Chart** from the DDD Crew places each subdomain on two axes, which shows both. Its README makes the real point clear: **the value is in the conversations it triggers**, especially between disciplines. Engineers can judge complexity; product managers and business stakeholders judge differentiation. Neither can draw the chart alone.

---

## Reading the chart

The DDD Crew template:

- **Horizontal axis: Business Differentiation**, from low to high. How much does excelling here set the company apart?
- **Vertical axis: Model Complexity**, from low to high. How hard is it to design and maintain a model for this?
- **Regions:**
  - **Generic:** a band on the far left (low differentiation), at *any* complexity.
  - **Supporting:** the middle band of differentiation, **plus** the bottom strip on the right (high differentiation but low complexity).
  - **Core:** high differentiation **and** meaningful complexity (top right).

The bottom-right strip is the subtle part. Something can be differentiating today but simple to build. It counts as supporting because **competitors can copy it quickly**. The DDD Crew calls this pattern a **First-to-Market Core**. It gives you an edge for a while, so ship it, but don't over-architect it, and start looking for the next core.

**Notation in the template** (optional, use what helps):

- a solid dot for the current position, a grey dot for the expected future position, and a dashed arrow for movement over time (with a time estimate, such as "2–4 years");
- different colors for **big-bet** subdomains (a strategic gamble on future differentiation), **platform** subdomains and **outsourced/purchased** subdomains;
- team size, and Team Topologies interaction modes on the dependencies (Module 13).

### Kestrel's chart

```
Model
complexity
  high ▲
       │ GENERIC    │ SUPPORTING                    │ CORE
       │            │                               │
       │ ● Payments │                               │   ● Fleet Planning
       │            │                               │        ● Pricing
       │ ● Telemat. │                               │  ◆ AI damage scan (big bet)
       │ ● Accounting                               │
       │            │   ● Damage & Claims           │
       │ ● Driver   │  ● Reservations               │
       │   Verif.   │   ● Corp. Accounts & Billing  │
       │            │  ● Rental Operations          │
       │            │  ● Distribution ○ ◄── ── ── ──│── ── ○ Online booking (2005)
       │ ● Notific. │  ● Loyalty                    ├────────────────────────────
       │            │                               │  SUPPORTING
       │            │                               │  ("First-to-Market Core")
   low └────────────┴───────────────────────────────┴────────────────────────────►
         low                    Business differentiation                     high

  ● current position   ○ past/future position   ◆ big bet   ──► movement over time
```

How to read it:

- **Payments, Telematics, Accounting** are complex but generic. **Buy them, integrate carefully, and don't argue about it.**
- **Notifications** is simple and generic. Buy it, or build something trivial. It hardly matters.
- **The supporting cluster** sits in the middle with low-to-moderate complexity. Simple patterns, reasonable quality, no gold-plating.
- **Pricing and Fleet Planning** are top right. They get the best people and the deepest modeling.
- **AI damage scan** is a big bet. Kestrel *might* compete on "no damage disputes" one day. It's an experiment with a fixed budget, not a reason to restructure the company.
- **Online booking** shows movement. In 2005 a smooth online booking flow set rental companies apart. Today every competitor has one, so it has drifted into supporting (today's Reservations and Distribution).

---

## How to judge the two axes

Placement is subjective, and that's fine. The DDD Crew README offers clues. Paraphrased:

**Differentiation:**

- How hard would it be for a **new entrant** to match or beat this capability? For an **existing competitor**?
- How much advantage do we get from it **now** (revenue, brand, engagement)? How much **could** we get?
- How much would **brand damage** from major or repeated failures here hurt?

**Complexity:**

- How hard is it to **design a conceptual model** and keep it working as software? This is essential domain complexity.
- Is the **current solution more complex** than it needs to be? This is accidental complexity, and it doesn't count toward the position.
- Are there complex **processes, calculations and decisions happening outside the software** (in spreadsheets, in experts' heads)? This operational complexity often hides future model complexity.
- Does it need **specialist expertise** that is hard to hire? How long does a newcomer take to become effective?
- What **scale** must it operate at? Even simple rules get complex at scale.

Watch out for two biases:

- **Engineers rate complexity by today's code.** A legacy mess looks complex even when the domain is simple. Rate the *domain*, not the codebase.
- **Teams rate their own subdomain as differentiating.** Nobody wants to work on "supporting". This feeds the trap described below.

---

## Drawing one: the procedure

Alone (as in Capstone 1) or in a group session of 60–90 minutes:

1. **List the subdomains** (from 1.2 or from EventStorming, 1.7). 8–15 is typical.
2. **Place them relatively, not absolutely.** Start with two you're sure about, one clearly core and one clearly generic, and place the rest relative to them.
3. **Argue about placements.** Every disagreement means someone holds information the others don't. Write down the reason for each contested dot.
4. **Add future positions and arrows.** Where will this be in 2–3 years if the market and strategy continue as they are?
5. **Mark big bets, outsourced and platform subdomains** if they exist.
6. **Record assumptions.** For example: "Pricing stays core as long as competitors don't adopt the same yield-management tools." This sentence tells you when to revisit the chart.
7. **Revisit** when strategy changes, or at least yearly.

In a solo exercise you have no business stakeholders, so you must **write down the business strategy you assume.** Without a strategy, "differentiation" has no meaning. This is why Capstone 1 starts with a business premise for ShopFlow.

---

## Classifications move

A classification is a snapshot of the market and the company's strategy. Both change.

### Core → generic (commoditization)

This is the most common direction, because successful ideas get copied and then productized.

- **Online payments.** In the early days of e-commerce, accepting cards online meant direct integrations with banks, homegrown fraud checks and in-house payment pages. A smooth, reliable payment experience set merchants apart. Today payment platforms sell all of it as a service, so for nearly every merchant payments are generic. They are still critical, but no longer a reason to build.
- **Music catalogs** (the DDD Crew's First-to-Market Core example). In early digital music, having every top artist was the key advantage. Within a few years every platform had the same catalog, and the core moved to **discovery**: recommendations that help people find music they like.
- **Online booking** for car rental, as in the chart above.

### Generic or supporting → core

This direction is rarer, and it is a strategic decision.

- **A company decides to compete on something.** A retailer decides to win on delivery speed, so logistics, which was a supporting function, becomes core. Amazon is the famous case.
- **Turning an internal capability into a business.** Amazon's internal infrastructure (generic for a retailer) became the core of a new business, AWS. For that business it's the main product.
- **Kestrel Pass** (the "Try it" from 1.3). A guaranteed-availability subscription would make Fleet Planning even more central and could pull Loyalty, today supporting, toward core, since it becomes the subscription engine.

### Why this matters for design

- If you **know** a core subdomain will commoditize, you might avoid over-engineering it, or plan to replace it with a product later.
- A subdomain moving **into** core needs a **rewrite budget**. The simple CRUD you built when it was supporting won't carry rich business rules. Expect a modeling effort, and possibly a new bounded context.
- **Wardley mapping** (Module 13.3) gives you a full theory of this movement: genesis → custom built → product → commodity. The Bounded Context Canvas (1.10) records each context's position on that scale.

---

## The "everything is core" trap

Ask five teams which subdomain is core and you'll often get five answers, each naming their own. Treat everything as core and the classification stops working.

**Symptoms:**

- Nothing is bought. The company has its own auth, its own email delivery, its own job scheduler and its own CMS.
- Every module gets the same heavy architecture: rich domain model, CQRS, event sourcing, hexagonal layers, even for a loyalty-points table.
- The best engineers are spread across a dozen areas, so no area has deep expertise.
- Delivery is slow everywhere, and the actual differentiator moves no faster than anything else.

**What goes wrong** (this is the third "Done when you can" line):

1. **Diluted investment.** Strategy is about choosing. If everything gets maximum effort, the real core gets *less* than it would with focus.
2. **You build what you should buy.** Engineers spend years rebuilding commodity capabilities that vendors already do better and maintain for you. That time doesn't go into the core.
3. **Over-engineering supporting work.** Complex patterns where CRUD would do raise the cost of every change and the learning curve for every hire.
4. **Lost direction.** The business can't see where its edge comes from, so it can't steer investment when strategy changes.

**Why it happens:** prestige ("core" sounds important), resume-driven development (interesting problems are more fun), no explicit business strategy to measure against, and engineers rating technical complexity instead of differentiation.

**Remedies:**

- **Forced ranking:** "If we could invest seriously in only two subdomains next year, which two?"
- **The vendor question:** "If a vendor offered this tomorrow, at a fair price, would we lose anything customers care about?"
- **Make the strategy explicit** and test every "core" claim against it in one sentence.
- **Separate importance from differentiation** out loud: "It's critical, *and* it's generic."

**The opposite trap, "nothing is core", also exists.** A company outsources everything, including its differentiator, to save money, and ends up with the same off-the-shelf capability as every competitor. If you outsource your core, your vendor owns your competitive advantage.

---

## Using the chart for decisions

- **Team allocation:** match your strongest stream-aligned teams to the top-right dots.
- **Build vs buy:** the left band is your buy list; the middle is "build cheap"; the top right is "build well".
- **Architecture migration:** the DDD Crew suggests relabeling the vertical axis to plan the *order* in which to move parts of a legacy system to a new architecture. Often you'd start with high-value, manageable-risk areas (Module 5.5).
- **Investment reviews:** compare the chart with where engineering hours actually go. The gap is the conversation to have with management.

---

## Common misconceptions

- **"The chart is a precise measurement."** It's a structured opinion. Its value is the argument it makes visible.
- **"Once classified, done."** Positions move with the market and with strategy, so revisit it.
- **"High complexity means core."** The top-left corner (complex and generic) is full of things you must buy.
- **"Differentiating means core, even if it's trivial."** The bottom-right strip is a First-to-Market Core. Its advantage will be copied.

---

## Try it (10 min)

Redraw Kestrel's chart for **three years from now**, assuming:

- a large competitor licenses a dynamic-pricing product from a vendor;
- Kestrel launches "Kestrel Pass" (guaranteed car within 2 hours);
- a vendor's AI damage scan becomes an industry standard.

Which dots move, in which direction, and which new subdomain would you add? Write one assumption that would make your new chart wrong.

---

## Apply it at work

- Draw a Core Domain Chart for your company's subdomains (from 1.3). Mark where your team's work sits.
- Compare it with reality: where do the strongest engineers work? Which "generic" things are built in-house, and why?
- Find one capability that moved from core to generic in your industry in the last ten years. What did your company do when it happened?

---

## Self-test

**1. _Practice:_ Draw a Core Domain Chart for the capstone domain (ShopFlow).**

<details>
<summary>What a good answer contains</summary>

- An explicit one-paragraph business premise first: what ShopFlow sells, to whom, and why customers choose it. Without it, differentiation can't be judged.
- 8–15 subdomains placed on the two correct axes: differentiation horizontal, complexity vertical.
- No more than two or three dots in the core region, each with a one-sentence reason tied to the premise.
- At least one complex generic subdomain (top left) that you'd buy.
- At least one arrow showing expected movement, with a time estimate.
- One written assumption that would change the chart if it turned out false.

</details>

**2. Give a real-world example of a capability that moved from core to generic, and explain why it moved.**

<details>
<summary>Model answer</summary>

Online card payments for e-commerce. Early on, merchants built their own integrations with banks and their own fraud checks, and a reliable checkout payment experience was a differentiator. As payment platforms productized all of this, it became available to every merchant through an API, so excelling at it no longer set anyone apart. It's now generic: critical, but bought. The general mechanism: a successful capability gets copied, then productized, then commoditized. (Music catalogs → discovery is another good example.)

</details>

**3. What goes wrong when a team treats every subdomain as core?**

<details>
<summary>Model answer</summary>

Investment gets diluted: the best people and the most design effort are spread everywhere, so the real differentiator gets less than it would with focus. The company builds what it should buy (auth, email, CMS), spending years on commodity capabilities. Supporting work gets over-engineered with patterns that slow every change. And the business loses sight of where its advantage comes from, so it can't redirect investment when strategy changes. Causes include prestige, resume-driven development and the lack of an explicit strategy. Fixes: forced ranking, the vendor question, and stating "important" separately from "differentiating".

</details>

**4. A subdomain is highly differentiating but technically simple. Where does it go on the chart, and what should you do about it?**

<details>
<summary>Model answer</summary>

In the bottom-right strip, which the template counts as supporting: a "First-to-Market Core". It gives an advantage now, but because it's simple, competitors will copy it soon. Ship it quickly, don't over-architect it, and invest in finding or building the next, harder-to-copy differentiator.

</details>

---

## Go deeper

- [CREW] github.com/ddd-crew/core-domain-charts: the README (axes, uses and the full list of clues for complexity and differentiation) and the `examples/` folder ("First-to-Market Core", "Pioneers Run Experiments").
- Nick Tune, "Core Domain Patterns" (Medium, *Nick Tune's Tech Strategy Blog*): named patterns of how subdomains sit and move on the chart. It's linked from the DDD Crew README.
- *Optional:* Simon Wardley, *Wardley Maps* (free online): the evolution axis (genesis → custom → product → commodity) behind "classifications move". You'll study it properly in 13.3.
