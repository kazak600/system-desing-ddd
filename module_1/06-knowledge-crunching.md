# 1.6 Knowledge crunching: learning a domain from experts

> Module 1 · 40 min · Previous: [1.5](05-ubiquitous-language.md) · Next: [1.7 Big Picture EventStorming](07-big-picture-eventstorming.md)

## Done when you can

- List five questions that reveal hidden business rules.
- Explain why concrete scenarios beat abstract requirement lists.
- Prepare a 30-minute interview plan for a domain expert in an area of your company you know poorly.

---

## What knowledge crunching is

Evans opens his book with a chapter called "Crunching Knowledge". He describes learning the domain of printed circuit board design from engineers who used words he didn't understand and couldn't explain their own rules in the abstract. What worked was neither a requirements document nor a long interview. It was **many short cycles**:

1. listen to experts describe real work;
2. sketch a model (a diagram or a few concepts) in front of them;
3. let them correct it ("no, a net isn't that…");
4. try it against a concrete scenario;
5. repeat, and discard what doesn't survive.

That's knowledge crunching: **developers and domain experts learning together until the model captures what matters**, with the noise squeezed out. It differs from requirements gathering in three ways:

| Requirements gathering | Knowledge crunching |
|---|---|
| Experts say what they want; developers write it down | Experts and developers build a model together |
| Happens once, before development | Continuous, alongside development |
| Output: a list of features | Output: concepts, rules and language, then code that matches |

### Who the domain experts are

They're not necessarily managers or the people who write tickets. **Domain experts are the people who do the work and know the rules, including the unwritten ones.** At Kestrel these are counter agents, fleet planners, claims handlers, pricing analysts and the person in Finance who reconciles deposits by hand every Monday.

Requirements documents are **second-hand knowledge**: an analyst's translation of an expert's explanation. As 1.5 showed, every translation loses information. Get as close to the source as you can.

---

## Why concrete scenarios beat abstract requirement lists

This is the second "Done when you can" line.

Compare the two ways of asking.

**Abstract:** "What are the requirements for one-way rentals?"
**Answer:** "The system must support one-way rentals with a one-way fee."

**Concrete:** "Tell me about the last one-way rental that caused trouble."
**Answer:** "Last Tuesday a family picked up a minivan in Lyon and returned it in Geneva. It's across the border, so the fee is much higher, and the car has French plates, so it has to come back within 30 days or we pay import duty. Geneva didn't want it because they had too many minivans already, so the planner had to book a truck. And the customer disputed the fee because the website showed the domestic fee…"

The second answer contains **five rules nobody would have written in a requirements list**: cross-border fees, the 30-day import limit, branch capacity, repositioning by truck, and fee display per route.

Why concrete works better:

1. **Experts store knowledge as experiences, not rules.** Much of what they know is tacit: they apply it without being able to state it. A story pulls it out; "list the rules" doesn't.
2. **Abstractions invite agreement without understanding.** "We support upgrades" — yes, everyone agrees, and everyone pictures something different. A scenario with real classes and real numbers makes disagreement visible.
3. **Examples are checkable.** "Booked CDMR, no CDMR ready, IDMR ready, so a free upgrade is allowed?" An expert can answer yes or no. Nobody can say yes or no to "the system handles upgrades appropriately".
4. **Edge cases live in stories.** Things go wrong in specific ways, on specific days. Lists describe the happy path.
5. **Examples become tests.** A concrete scenario translates almost directly into a test case. This is the idea behind *Specification by Example*.

---

## Questions that reveal hidden business rules

This is the first "Done when you can" line. Memorize five; know the rest exist.

| Question | What it uncovers |
|---|---|
| **"Walk me through the last time this happened."** | The real flow, not the official one. Use it to start every topic. |
| **"What happens if… it's late / cancelled / fails / done twice?"** | Exception paths, compensations, timeouts and duplicates. Most business rules live here. |
| **"Is there ever an exception to that?"** | Hidden conditions. "Never" usually turns out to be "never, except for corporate customers". |
| **"Who decides? Who can override it?"** | Authority, approvals and roles. These often become separate concepts or contexts. |
| **"What do you do today when the system can't handle it?"** | Workarounds: spreadsheets, sticky notes, phone calls, email. **Every workaround is an unmodeled rule.** |
| **"What exactly does *X* mean? Give me an example."** | Vague terms, synonyms and homonyms (1.5). Never accept "handle", "manage" or "process". |
| **"How do you know it's done?"** | Completion criteria and states that are hidden in practice. |
| **"What's the most expensive mistake you've seen here?"** | The rules that really matter, and the invariants (Module 2) the business can't afford to break. |
| **"When did this rule last change, and why?"** | Volatility (core vs supporting, 1.3) and where future change will come from. |
| **"What happens at the edges: midnight, month end, time zones, borders, currencies?"** | Temporal and regional rules developers almost always miss. |
| **"Who else needs to know when this happens?"** | Downstream consumers, which become domain events and integrations (1.7, 1.9). |
| **"What would happen if we just didn't do this?"** | Separates real rules from habits. Sometimes the answer is "nothing", and that's valuable too. |

### Listening techniques

- **Play it back:** "So if I understand correctly, a grounded car can't be rented but can be driven to a workshop by staff — right?" Experts correct paraphrases eagerly.
- **Draw while they talk.** A timeline or a few boxes on a whiteboard. People correct pictures faster than sentences.
- **Use their words, not yours.** If they say "grounded", don't say "blocked". Write their words down exactly.
- **Ask for numbers.** "How many?", "how often?", "how long?". Volume and frequency change design decisions (Module 4).
- **Follow the surprise.** When something sounds odd, stop and dig. That's usually where the essential complexity is.

---

## Techniques beyond interviews

- **Observation / shadowing.** Spend two hours at the counter. You'll see the sticky note on the monitor that says "NEVER give Geneva cars to one-way Lyon rentals in August". No interview would have surfaced it.
- **EventStorming** (1.7). A group workshop for the big picture across many departments.
- **Domain Storytelling** (below). Structured storytelling, good for one process with a few experts.
- **Example Mapping.** Matt Wynne's technique for one user story: cards for the **story**, its **rules**, **examples** for each rule and open **questions**. It runs 25 minutes per story and quickly shows whether a story is understood.
- **Modeling in front of experts.** Draw your candidate model and ask, "Where is this wrong?"
- **Throwaway prototypes.** A clickable mockup gets reactions that a description never will.

### Domain Storytelling, a short introduction

Domain Storytelling (Stefan Hofer and Henning Schwentner, book 2021, domainstorytelling.org) captures a process as **numbered sentences told by an expert and drawn with a simple pictographic language**:

- **Actors:** people, groups or software systems (drawn as icons);
- **Work objects:** the things they work with (documents, cars, payments);
- **Activities:** arrows labeled with verbs, connecting actors to work objects;
- **Sequence numbers** that turn the picture into a story.

Each sentence has the form *actor → activity → work object (→ to actor)*. Kestrel's pickup, told by a counter agent:

1. The **driver** shows the **driver's license** to the **counter agent**.
2. The **counter agent** checks the **license** in the **verification tool**.
3. The **counter agent** looks up the **reservation** in the **branch app**.
4. The **counter agent** picks a **ready car** from the **lot list**.
5. The **counter agent** and the **driver** walk around the **car** and record **damage marks** on the **inspection form**.
6. The **counter agent** places a **deposit hold** on the driver's **card** via the **payment terminal**.
7. The **driver** signs the **rental agreement**.
8. The **counter agent** hands the **keys** to the **driver**.

Each story is drawn with a deliberate **scope**:

- **Granularity:** coarse-grained (the whole rental in 8 steps) or fine-grained (just the inspection in 15).
- **Point in time:** *as-is* (how it works today) or *to-be* (how it should work).
- **Domain purity:** *pure* (no software, the business as it is) or *digitalized* (including the systems involved).

**Domain Storytelling or EventStorming?**

| | Domain Storytelling | Big Picture EventStorming |
|---|---|---|
| Best for | One process, a few experts, who does what with what | The whole business across departments |
| Focus | Actors, work objects, activities (a narrative) | Events on a timeline (what happens) |
| Group size | 1–5 experts plus a moderator who draws | 10–30 people |
| Good at revealing | Hand-offs, roles, work objects, as-is vs to-be | Pivotal events, conflicts, hot spots, boundaries |

They complement each other. Use EventStorming for the map and Domain Storytelling to zoom into one area.

---

## Pitfalls

- **Asking "what do you want the system to do?"** You'll get a description of today's system with small tweaks. Ask what they *do*, not what they *want*.
- **Leading questions:** "So you'd want a button for that?" You've designed the solution before understanding the problem.
- **Solution talk too early:** "So we need a table for that." Stay in the problem space (1.2) during discovery.
- **Accepting vague verbs:** "We *handle* the deposit." How, exactly? Who? When?
- **Talking only to managers.** They know the official process. The people doing the work know the real one.
- **A single expert.** Each expert sees part of the picture. Disagreements between experts are gold, because they often point to context boundaries.
- **Not writing it down within the hour.** Memory rewrites conversations fast.

---

## A 30-minute interview plan

This is the third "Done when you can" line. Here is a reusable template, followed by a filled example.

### Template

| Minutes | Block | What you do |
|---|---|---|
| 0–3 | **Frame** | Explain why you're here ("to understand how X really works, not to design a system"). Ask permission to take notes and draw. |
| 3–10 | **Last real case** | "Walk me through the last time [core activity] happened." Draw a timeline as they talk. Don't interrupt except to play back. |
| 10–18 | **Exceptions and failures** | "What if it's late / cancelled / twice / disputed?" "Is there ever an exception?" "Who can override?" |
| 18–23 | **Words** | Take 3–5 words they used. "What exactly does *X* mean? Is *X* the same as *Y*?" Note synonyms and homonyms. |
| 23–27 | **Workarounds and pain** | "What do you do when the system can't handle it?" "What's the most expensive mistake you've seen?" |
| 27–30 | **Close** | "What did I not ask that I should have?" "Who else should I talk to?" Thank them; offer to share your notes. |

**Prepare beforehand:** 2–3 opening questions specific to their area; a list of terms you've already heard; a blank timeline page.

**Within an hour afterwards,** write up:

- a timeline of events (past tense, ready for EventStorming, 1.7);
- glossary candidates with their meanings (1.5);
- rules you heard, each with one concrete example;
- open questions and hot spots;
- names of people to talk to next.

### Example: interviewing a Kestrel claims handler

The developer works on Reservations and knows nothing about damage claims.

| Minutes | Block | Prepared questions |
|---|---|---|
| 0–3 | Frame | "I work on reservations and want to understand what happens after a car comes back damaged. I'm not designing anything today." |
| 3–10 | Last real case | "Tell me about the last claim you closed, from the moment you first heard about it." |
| 10–18 | Exceptions | "What if the damage was there before pickup? What if the customer disputes it? What if their insurance covers it? What if we can't reach them? Who can waive a charge, and up to what amount?" |
| 18–23 | Words | "You said *claim*, *case* and *incident*: same thing? What's the difference between *damage* and a *damage mark*? When is a claim *closed* vs *settled*?" |
| 23–27 | Workarounds | "Where do you keep repair estimates today? What do you do when the photos from the branch are missing?" "What was the most expensive claim mistake?" |
| 27–30 | Close | "What should I have asked? Who in Finance sees the money side?" |

Likely findings, the kind you'd want: claims have a **liability decision** separate from the **repair cost**; a **dispute** pauses collection; branch photos are the key evidence, and **missing photos make most claims unwinnable**; Finance and Fleet see the same damage in different ways (cost recovery vs repair). Each of these is either a rule, a concept or a boundary.

---

## Apply it at work

This is the third "Done when you can" line, applied:

1. Pick an area of your company you know poorly. Find someone who does the work there.
2. Fill in the 30-minute template with 2–3 questions specific to their area.
3. If you can, run the interview. Write it up within the hour using the list above.
4. Count the rules you heard that are not written down anywhere in your systems or docs.

---

## Self-test

**1. List five questions that reveal hidden business rules, and what each one uncovers.**

<details>
<summary>Model answer</summary>

Any five of these, each with its purpose:

- "Walk me through the last time this happened": the real flow.
- "What happens if it's late / cancelled / fails / done twice?": exception paths.
- "Is there ever an exception?": hidden conditions.
- "Who decides, and who can override?": authority and roles.
- "What do you do when the system can't handle it?": workarounds, which are unmodeled rules.
- "What exactly does X mean? Give an example": vague terms and homonyms.
- "What's the most expensive mistake you've seen?": the invariants that matter.
- "What happens at midnight, at month end, across borders?": temporal and regional rules.
- "Who else needs to know when this happens?": events and integrations.

</details>

**2. Why do concrete scenarios beat abstract requirement lists?**

<details>
<summary>Model answer</summary>

Experts hold knowledge as experiences, often tacitly, so stories pull out rules they can't list on demand. Abstract statements invite agreement without shared understanding, while concrete examples with real values make disagreements visible and can be answered yes or no. Edge cases and failures live in specific stories, not in happy-path lists. And concrete examples translate directly into tests (Specification by Example).

</details>

**3. What's the difference between knowledge crunching and requirements gathering?**

<details>
<summary>Model answer</summary>

Requirements gathering is a one-off hand-off: experts state wishes, analysts write them down, developers implement the translation. Knowledge crunching is continuous joint learning. Developers and experts iterate on a model together, test it against scenarios, discard what doesn't fit, and evolve the language and the code as understanding deepens.

</details>

**4. When would you use Domain Storytelling instead of EventStorming?**

<details>
<summary>Model answer</summary>

For a single process with a few experts, when you care about who does what with which work objects: hand-offs, roles, as-is vs to-be. EventStorming fits better for the big picture across many departments, finding pivotal events, conflicts and boundaries with a large group. They complement each other: EventStorming for the map, Domain Storytelling to zoom in.

</details>

**5. _Practice:_ Prepare a 30-minute interview plan for an expert in an area of your company you know poorly.**

<details>
<summary>What a good answer contains</summary>

- A named area and role, such as "the person in support who handles payout disputes", not a generic "business user".
- The six timed blocks, or your own variant: frame, last real case, exceptions, words, workarounds, close.
- 2–3 questions specific to that area, including at least one "what if…" and one "what does X mean".
- A list of terms you've already heard and want defined.
- A write-up plan: timeline, glossary candidates, rules with examples, open questions.

</details>

---

## Go deeper

- [LDDD] Chapter 2 ("Discovering Domain Knowledge"): business problems, knowledge discovery and the ubiquitous language.
- Evans, *Domain-Driven Design*, Chapter 1 ("Crunching Knowledge"): the original circuit-board story, a short read.
- Domain Storytelling: domainstorytelling.org (overview, examples, the free modeling tool Egon.io), and Hofer & Schwentner, *Domain Storytelling* (2021). Overview chapters only for now.
- Matt Wynne, "Introducing Example Mapping" (Cucumber blog, 2015). A 10-minute read with a technique you can use in your next refinement meeting.
