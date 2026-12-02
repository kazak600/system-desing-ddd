# Module 1 — Strategic DDD: understanding the business

Phase 1 · 10 chapters · ~7.6 h of study · plus Capstone 1 and Kata 1 (2–4 h each)

**Module goal.** Before you write any code, you can describe a business in its own words. You can split it into parts that deserve different levels of investment, draw boundaries for the software models, and explain how those parts relate, both technically and as teams. Everything in Modules 2–15 builds on these boundaries, so a wrong boundary here costs a lot later.

---

## How to use this handbook

1. **One chapter = one session.** Reading takes 15–25 minutes. Use the rest of the slot for the "Try it" exercise and a short note in your own words (5–10 sentences).
2. **Each chapter opens with "Done when you can"** (the same lines as in the roadmap) **and ends with a self-test.** Answer out loud or on paper *before* you open a model answer. Recalling is what makes it stick; recognizing a good answer is not.
3. **Self-test items marked _Practice_** are exercises on your capstone or your workplace. They have no model answer, only a checklist of what a good answer contains.
4. **"Go deeper"** lists the original sources. They are optional. Use them when a chapter leaves you curious or unconvinced.
5. **"Apply it at work"** prompts are where this becomes useful in your job. Do at least one per chapter.

Model answers sit in collapsible `<details>` blocks. They render as collapsible sections on GitHub and in VS Code preview. Obsidian also collapses them but may show Markdown inside them as plain text.

---

## Chapters

| # | Chapter | Time | The one idea to keep |
|---|---|---|---|
| 1.1 | [Why DDD exists](01-why-ddd-exists.md) | 40 min | A model is a purposeful simplification; one model for everything turns into mud. |
| 1.2 | [Domain, subdomains, problem vs solution space](02-domain-subdomains-problem-solution-space.md) | 40 min | Subdomains are discovered, bounded contexts are designed. |
| 1.3 | [Core, supporting and generic subdomains](03-core-supporting-generic-subdomains.md) | 45 min | Classify by business differentiation, not by technical difficulty or importance. |
| 1.4 | [Core Domain Chart and change over time](04-core-domain-chart.md) | 45 min | Classifications move; if everything is core, nothing is. |
| 1.5 | [Ubiquitous language](05-ubiquitous-language.md) | 40 min | One precise language per bounded context, spoken in meetings and written in code. |
| 1.6 | [Knowledge crunching](06-knowledge-crunching.md) | 40 min | Ask for concrete stories and exceptions, never for "requirements". |
| 1.7 | [Big Picture EventStorming](07-big-picture-eventstorming.md) | 60 min | Past-tense events on a timeline expose the business flow and its seams. |
| 1.8 | [Bounded contexts](08-bounded-contexts.md) | 50 min | A boundary inside which one model and one language are consistent. |
| 1.9 | [Context mapping patterns](09-context-mapping.md) | 50 min | Every integration is also a power relationship between teams. |
| 1.10 | [The Bounded Context Canvas](10-bounded-context-canvas.md) | 45 min | Write a context down on one page and a bad boundary becomes visible. |
| — | [Capstone 1 — Strategic design of ShopFlow](capstone-1-strategic-design.md) | 2–4 h | Apply everything to your own capstone domain. |
| — | [Kata 1 — Food delivery company](kata-1-food-delivery.md) | 2–3 h | Same skills, unfamiliar domain, no peeking. |

**Suggested order:** 1.1 → 1.10 in sequence; each chapter assumes the previous ones. Do Kata 1 after 1.9 or 1.10. Do Capstone 1 last, because it uses every chapter.

---

## The running example: Kestrel Rentals

All chapters use one fictional company, so you can watch a single domain move from first interviews to a context map. It is deliberately *not* an online store (that's your capstone) and *not* food delivery (that's your kata): the handbook should teach you the moves without doing your practice for you.

**Kestrel Rentals** is a mid-size European car rental company:

- About 140 branches in 6 countries: airports, train stations, city centers. About 25,000 cars. About 1.2 million rentals a year.
- **Sales channels:** its own website and app, **brokers** (online travel agencies and price-comparison sites that resell rentals) and **corporate accounts** (companies whose employees rent at negotiated rates).
- **Strategy:** Kestrel is neither the biggest nor the cheapest. It wins on **utilization**, meaning it earns more revenue per car per day than competitors. It does this through **dynamic pricing** (prices follow forecast demand, like airline seats) and **smart fleet placement** (moving cars to where demand will be, and deciding how many cars to buy and when to sell them).
- **Engineering:** about 45 engineers in 6 teams. There is a 12-year-old back-office monolith called **Fleetman** with one big shared database, plus newer services built around it.

**The life of one rental:**

1. A customer (or a broker's site) asks for a price: car class, pickup branch, dates. Kestrel answers with a **quote**.
2. The customer **reserves** a *car class* ("Compact — VW Golf or similar"), not a specific car. Kestrel sells slightly more reservations than it has cars, because 10–15% of customers never show up (**overbooking**).
3. At **pickup**, a counter agent verifies the driver's license, **assigns** a specific car (by plate number), records its condition (**check-out inspection**), places a **deposit hold** on the card and opens the **rental agreement**.
4. The customer drives. Some rentals are **one-way**: the car comes back to a different branch.
5. At **return**, the agent records fuel, mileage and any new damage (**check-in inspection**). The rental is **closed**.
6. The customer gets the **final invoice**, the payment is captured and the deposit hold is released. New damage becomes a **damage claim**.
7. The car goes through **turnaround** (cleaning, refuelling) and becomes **ready** again, or is **grounded** for repair. After 6–12 months it is **defleeted** (sold).

Industry standards that appear in the examples:

- **ACRISS codes** are four-letter car class codes used across the rental industry (for example `CDMR`: compact, 4–5 doors, manual, air conditioning).
- **OpenTravel** messages are an XML standard that travel companies use to exchange availability and rates.

---

## Conventions

- **Domain events** are written in past tense. They are sentence case on sticky notes ("Reservation confirmed") and `PascalCase` in code (`ReservationConfirmed`).
- **Sources** are cited with the roadmap's abbreviations: [LDDD] Khononov, [IDDD] Vernon, [DDDR] Evans' *DDD Reference*, [CREW] github.com/ddd-crew, [ES] Brandolini, [MF] martinfowler.com.
- **Diagrams** use Mermaid where it helps. Mermaid renders on GitHub and in Obsidian, and in VS Code with a Mermaid preview extension. Everything else is plain text.
- **Rust snippets** are short illustrations of naming and boundaries, not code to copy. Real code starts in Module 2. Rust is the practice language of this course; where an idiom is not obvious, a one-line comment explains it.

---

## After the module

- [ ] Capstone 1 done, with artifacts in your capstone repo's `docs/`.
- [ ] Kata 1 done, with its one-page "three hardest decisions" write-up.
- [ ] One paragraph, "Where does this show up in the system I work on, and what would I change?", added to your notes.
