# 1.7 Big Picture EventStorming

> Module 1 · 60 min · Previous: [1.6](06-knowledge-crunching.md) · Next: [1.8 Bounded contexts](08-bounded-contexts.md)

## Done when you can

- Explain each sticky-note type and why events are written in past tense.
- Run a solo EventStorming of the capstone domain (paper, Miro or Excalidraw) with at least 30 events.
- Identify pivotal events and use them to propose 4–6 candidate bounded contexts.

---

## What it is and why it works

EventStorming is a workshop format created by Alberto Brandolini. People who know different parts of a business stand in front of a very long modeling surface and build the business flow out of **domain events**, things that happened, on orange sticky notes along a timeline.

There are three common levels:

| Level | Question | Who | Output |
|---|---|---|---|
| **Big Picture** (this chapter) | How does the whole business work, and where does it hurt? | 10–30 people from many departments plus some developers | Shared understanding, problems, opportunities, candidate boundaries |
| **Process Level** | How exactly does *this* process work, with rules and decisions? | One area's experts and developers | Commands, policies, read models, a validated process |
| **Software / Design Level** | How do we structure the software for this process? | Mostly the dev team plus an expert | Aggregates, events and boundaries ready for code (Module 2) |

Why it works better than interviews or documents for the big picture:

- **Everyone sees the whole.** Each department knows its piece; nobody knows the flow end to end. The wall shows it all at once.
- **Conflicts surface.** Two teams put different stickies for the same moment, or the same word for different moments. That's information.
- **It's cheap and fast.** One day of sticky notes can replace weeks of interviews.
- **Events are a low-barrier notation.** Anyone can write "Car returned". No UML, no BPMN.

The DDD Crew glossary states the Big Picture goal: assess the health of an existing line of business or explore a new business model, and **build shared understanding of the domain**.

---

## The notation

Colors as in the DDD Crew EventStorming glossary. Big Picture uses the first group; the rest belong to Process and Design Level, and you'll meet them in Module 2.

| Sticky | Color / shape | Meaning | Kestrel example |
|---|---|---|---|
| **Domain Event** | Orange | Something that happened that matters to the business, in past tense | "Reservation confirmed", "Car returned" |
| **Hot Spot** | Neon pink (often stuck at 45°) | A problem, question, conflict, risk or unknown | "Who pays when damage is disputed?" |
| **Actor / Agent** | Small yellow | A person or role involved | Counter agent, Fleet planner, Broker |
| **System** | Wide pink | An external or internal system involved | Payment provider, Fleetman, Telematics vendor |
| **Opportunity** | Green | An improvement idea, the positive counterpart to a hot spot | "Auto-detect fuel level from telematics" |
| **Value** | Small red / green stickies | Where value is lost or created | Green: "upgrade sold"; red: "car idle 3 days" |
| *Command* | Blue | *(Process level)* an intention or request: "Confirm reservation" | |
| *Policy* | Lilac | *(Process level)* a reactive rule: "Whenever X, then Y" | |
| *Read model / Information* | Green | *(Process level)* the information someone needs to decide | |
| *Constraint (aggregate)* | Big pale yellow | *(Design level)* the thing that enforces rules | |

Also on the wall:

- **Pivotal events:** a few events marked as especially significant (often with tape or a vertical line). Details below.
- **Swimlanes:** horizontal lanes that separate parallel flows, for example by department.

### Why events are written in past tense

This is the first "Done when you can" line.

1. **A past-tense event is a fact.** "Car returned" either happened or it didn't. People from different departments can agree on facts far more easily than on processes, opinions or designs.
2. **It forces precision.** "Booking" is a noun that hides five things; "Reservation requested", "Reservation confirmed", "Reservation cancelled" are distinct moments with distinct consequences.
3. **It avoids premature design.** "Send email" or "Validate license" is already a solution step. "License verified" or "License rejected" describes the business outcome and leaves the how open.
4. **It places things on a timeline.** Facts have a moment when they happened, so ordering them builds the flow almost automatically.
5. **It's what the business cares about.** Business people react to outcomes ("the car came back damaged"), not to button clicks. Events capture state changes that matter.
6. **It maps directly to software later.** Domain events (Module 2.7) and integration events (Module 5.3) are past-tense facts too, so the workshop's output becomes design input.

**Good and bad events:**

| Bad | Problem | Better |
|---|---|---|
| "Customer books car" | Present tense, an action | "Reservation confirmed" |
| "Send confirmation email" | A command or technical step | "Confirmation sent" (or leave it out if it isn't business-relevant) |
| "Reservation" | A noun, not an event | "Reservation cancelled", "Reservation modified" |
| "Car status updated" | CRUD-speak: says nothing | "Car grounded", "Car ready for rental" |
| "Button 'Pay' clicked" | UI detail | "Prepayment captured" |
| "Process damage" | Vague verb | "Damage claim opened", "Liability decided", "Claim settled" |

---

## The flow of a Big Picture session

### Preparation

- **People:** the ones with the knowledge (experts from every department involved) and the curious ones (developers, product). A facilitator who knows the format. 10–30 people is typical.
- **Space:** an "unlimited modeling surface", usually a paper roll 8–10 m long on a wall, or an online whiteboard. Plenty of stickies and markers for everyone. **No chairs and no table in the middle.** People sitting down stop contributing.
- **Legend:** the color key visible on the wall from the start.
- **Time:** half a day to a full day.

### Phase 1 — Chaotic exploration

Everyone writes the domain events they know, in silence, at the same time, and places them roughly where they think they go in time. **Duplicates and disorder are fine, even desirable.** The facilitator pushes for volume and keeps people from organizing too early.

What you get: a messy wall with 100–300 events and many overlaps. That mess is the raw knowledge of the room.

### Phase 2 — Enforcing the timeline

The group makes the timeline consistent: sorting, merging duplicates, finding gaps. This is where the important conversations happen, because people discover they mean different things by the same sticky.

Several structuring techniques come in here:

- **Pivotal events:** the few events where the business changes phase, usually where responsibility moves to other people and the language changes. The DDD Crew's e-commerce example names "Order Placed" and "Order Shipped". At Kestrel: **"Reservation confirmed"**, **"Car picked up"**, **"Car returned"**, **"Final invoice issued"**. Mark them visibly. They split the wall into chapters.
- **Swimlanes:** horizontal lanes for parallel flows. The DDD Crew glossary notes they're tempting because they improve readability, and they come most naturally to people with a process-modeling background. Don't let them turn the wall into a BPMN diagram.
- **Hot spots** go up wherever there's disagreement or confusion. Don't stop to resolve them; mark them and move on.

### Phase 3 — People and systems

Add **actors** (who does or triggers this?) and **systems** (which software is involved?) next to the events. Hand-offs between people and systems often reveal integration pain.

### Phase 4 — Explicit walkthrough

Someone narrates the whole timeline from left to right as a story, and others interrupt when the story doesn't match the wall. Missing events appear.

A **reverse narrative**, walking from the end backwards and asking "what must have happened before this?", finds missing preconditions. It is especially good at exposing implicit steps.

### Phase 5 — Problems and opportunities

Everyone adds **hot spots** (problems, risks, questions) and **opportunities** (green). Then **arrow voting**: each person gets a couple of votes (arrows) for the problems or opportunities they think matter most. The result is a prioritized list, often the most valuable output of the day.

### After the session

Photograph everything. Write up the pivotal events, the candidate boundaries, the top-voted problems and the open hot spots.

---

## How candidate bounded contexts emerge

This is the third "Done when you can" line. The DDD Crew glossary calls these **emerging bounded contexts**: early indicators, drawn from the big picture, of where to start deep-diving. Signals on the wall:

1. **Pivotal events split chapters.** The events between two pivotal events often belong together: one phase of the business, owned by a group of people with a shared language. Boundaries frequently sit *at* pivotal events.
2. **Actors change.** When the people involved change (sales staff → counter agents → claims handlers), you're probably crossing a boundary.
3. **Language changes.** The same thing gets a different name, or the same name means something else ("available" before and after pickup). That's a boundary signal (1.5).
4. **Swimlanes.** A lane with its own internal flow and only a few connections to other lanes is a candidate context.
5. **Hot spot clusters.** Many hot spots where two areas meet often mean a missing or wrongly placed boundary, or a poor integration.
6. **Systems.** An external system with its own model (payment provider, telematics) usually sits behind its own boundary.

These are **candidates**, not decisions. Chapter 1.8 gives you the heuristics to test them.

---

## Worked example: Kestrel's Big Picture

This is a condensed solo version: about 45 events in timeline order. ★ marks a pivotal event, ⚠ a hot spot, 👤 an actor, 🖥 a system.

```
LANE: FLEET & PRICING ────────────────────────────────────────────────────────────
  Car purchased · Car registered · Car added to fleet
  Season rate plan published (👤 Pricing analyst)
  Demand forecast updated (🖥 forecasting)
  Fleet allocation planned · Overbooking limit set (👤 Fleet planner)
  Repositioning ordered · Car shuttled to branch
  ⚠ "Brokers show prices that are 2 hours old"

══ CHAPTER: SELLING ══════════════════════════════════════════════════════════════
  Quote issued · Quote expired
  Reservation requested (👤 Customer / 🖥 Broker)
  Prepayment captured (🖥 Payment provider)
  ★ Reservation confirmed
  Reservation modified · Reservation cancelled
  Class sold out at branch · Sell limit reached
  ⚠ "Prepaid customer rejected at counter: is the refund full or partial?"

══ CHAPTER: PICKUP ═══════════════════════════════════════════════════════════════
  Driver arrived at counter (👤 Counter agent)
  Driver license verified · Driver license rejected (🖥 License verification vendor)
  Car assigned · Free upgrade granted
  Deposit hold placed (🖥 Payment provider)
  Check-out inspection completed
  Rental agreement signed
  ★ Car picked up
  No-show recorded
  ⚠ "No ready car of the booked class and no upgrade possible: what now?"

══ CHAPTER: ON RENT ══════════════════════════════════════════════════════════════
  Rental extended · Breakdown reported · Replacement car provided
  Service due reached (🖥 Telematics vendor)

══ CHAPTER: RETURN ═══════════════════════════════════════════════════════════════
  ★ Car returned (possibly at another branch)
  Check-in inspection completed
  Fuel shortfall recorded · New damage recorded
  Rental closed
  ⚠ "Was this damage already there at pickup? Photos missing."

══ CHAPTER: MONEY ════════════════════════════════════════════════════════════════
  ★ Final invoice issued
  Payment captured · Deposit hold released
  Damage claim opened · Liability decided · Repair cost estimated
  Customer charged for damage · Claim settled
  Chargeback received
  ⚠ "Chargebacks arrive 60 days later, after the deposit was released"

LANE: TURNAROUND & FLEET (parallel) ─────────────────────────────────────────────
  Car cleaned · Car refuelled · Car ready for rental
  Car grounded · Car repaired · Car defleeted
  ⚠ "Two systems disagree whether a car is ready"
  💚 Opportunity: "Read fuel level from telematics at return"
```

**Pivotal events:** Reservation confirmed → Car picked up → Car returned → Final invoice issued.

**Candidate bounded contexts that emerge:**

| Candidate | Evidence on the wall |
|---|---|
| **Pricing** (rate plans, quotes) | Own actors (pricing analysts), own language (rate plan, quote, validity), a phase *before* Reservation confirmed |
| **Fleet Planning** | Own lane, own actors (fleet planners), forecast/allocation/repositioning language, few connections into the counter flow |
| **Reservations** | The chapter between "Quote issued" and "Car picked up"; language of car *classes*, sell limits, cancellations |
| **Rental Operations** | Between "Car picked up" and "Rental closed", plus the turnaround lane; counter agents and lot staff; language of specific *cars*, inspections, ready, grounded |
| **Billing & Payments** | After "Rental closed": invoice, capture, deposit release; Finance actors; an external payment system |
| **Damage Claims** | A branch off "New damage recorded": its own actors (claims handlers), its own long-running flow (weeks), and a hot spot cluster at its boundary with Rental Operations |

That's six candidates. Chapter 1.8 tests them with heuristics and refines them, for example splitting Pricing into Rate Management and Quoting.

---

## Running a solo EventStorming (for Capstone 1)

You don't have 20 experts, so simulate the diversity:

1. **Set up.** Excalidraw, Miro or a long sheet of paper. Draw the legend first. Timebox: 90 minutes.
2. **Gather proxies for experts.** Read the public pages of real online stores: FAQ, shipping and returns policies, terms and conditions, seller help pages. They're full of business rules and edge cases.
3. **Play roles, one at a time.** Spend 5–10 minutes each as the customer, the warehouse worker, the finance person, the support agent and the marketing manager. Write only events that role would notice.
4. **Chaotic exploration (20 min).** At least 30 events, aim for 50. Don't sort yet.
5. **Enforce the timeline (20 min).** Sort, merge, fill gaps. Pick 3–5 pivotal events.
6. **Reverse narrative (10 min).** Walk backwards from the last event: "what must have happened before this?"
7. **Hot spots (10 min).** At least 5. Every "it depends" or "I don't know how this works" is a hot spot.
8. **Candidate contexts (15 min).** Draw boundaries using the six signals above. 4–6 candidates.
9. **Export.** Save an image and write half a page of notes: pivotal events, candidates and why, top hot spots.

---

## Pitfalls

- **Turning it into a process diagram.** Gateways, decision diamonds and arrows everywhere. Big Picture is about events and conversations, not executable flowcharts.
- **Commands instead of events.** "Validate payment" is not an event. Ask "what happened?"
- **CRUD events.** "Order updated" says nothing. Ask "updated how, and why does the business care?"
- **UI events.** "Button clicked." Go up a level to the business outcome.
- **Developers dominating.** They tend to model the current system. The point is to model the business.
- **Resolving hot spots during exploration.** Mark them and keep going. Resolving them is a separate, later activity.
- **Perfectionism.** The wall will be messy. Its value is the conversation, not the artifact.
- **Jumping to microservices.** Candidate boundaries are not services (1.2, 1.8).

---

## Apply it at work

- Run a 45-minute mini-EventStorming of one process you know well (for example, how a feature gets from idea to production, or one business flow in your product). Use only orange stickies and hot spots.
- Mark 2–3 pivotal events. Do the boundaries they suggest match your current team or service boundaries? If not, which one is wrong?

---

## Self-test

**1. Name the Big Picture sticky-note types and what each represents.**

<details>
<summary>Model answer</summary>

- **Domain event** (orange): something business-relevant that happened, in past tense.
- **Hot spot** (neon pink): a problem, question, conflict or risk.
- **Actor** (small yellow): a person or role involved.
- **System** (wide pink): an external or internal system involved.
- **Opportunity** (green): an improvement idea.
- **Value** (small red/green): value lost or created.

Pivotal events and swimlanes structure the timeline. Commands (blue), policies (lilac), read models (green) and constraints (pale yellow) belong to process and design level.

</details>

**2. Why are domain events written in past tense?**

<details>
<summary>Model answer</summary>

A past-tense event is a fact, and people from different departments agree on facts more easily than on processes or designs. It forces precision: "booking" becomes "Reservation requested / confirmed / cancelled". It avoids premature solution design, since commands and technical steps are excluded. Facts have a moment in time, so they naturally form a timeline. Outcomes are what the business cares about. And past-tense facts map directly onto domain and integration events in the software.

</details>

**3. What is a pivotal event, and how do pivotal events help find bounded contexts?**

<details>
<summary>Model answer</summary>

A pivotal event marks a significant change of phase in the business, often where responsibility passes to different people and the language changes. Examples: "Reservation confirmed", "Car picked up". The events between two pivotal events often form a coherent chapter with its own actors, language and rules, which is a strong candidate for a bounded context. Boundaries frequently sit at pivotal events. They're candidates to test with other heuristics, not final decisions.

</details>

**4. Name four other signals on the wall, besides pivotal events, that suggest a boundary.**

<details>
<summary>Model answer</summary>

Changing actors; changing language (a homonym or a new name for the same thing); swimlanes with mostly internal flow; hot spot clusters where two areas meet; external systems with their own model.

</details>

**5. _Practice:_ Run a solo EventStorming of the capstone domain with at least 30 events and propose 4–6 candidate bounded contexts.**

<details>
<summary>What a good answer contains</summary>

- 30+ events, all in past tense, business-level (no UI clicks, no CRUD "updated").
- A sorted timeline with 3–5 pivotal events clearly marked.
- At least 5 hot spots, including at least one about money and one about something going wrong (returns, failures, cancellations).
- Actors and external systems added.
- 4–6 candidate contexts, each with a one-line justification citing the evidence (pivotal events, actors, language, lanes).
- A photo or export, plus half a page of notes.

</details>

---

## Go deeper

- [ES] Alberto Brandolini, *Introducing EventStorming* (Leanpub): the Big Picture chapters. It covers the workshop flow, pivotal events, walkthrough, reverse narrative and arrow voting in the author's own words.
- [CREW] github.com/ddd-crew/eventstorming-glossary-cheat-sheet: the glossary and color legend used in this chapter.
- [LDDD] Chapter 12 ("EventStorming"): a compact, practical description of a session.
- A recorded talk: search YouTube for Alberto Brandolini's EventStorming talks, for example "50,000 Orange Stickies Later". Watch one as your "video" source for this topic.
