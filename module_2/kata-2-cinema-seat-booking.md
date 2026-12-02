# Kata 2 — Model a cinema seat booking

> Module 2 practice · 2–3 hours · Paper, whiteboard or a text file · Optional 30-minute Rust sketch · Do it after chapter 2.5 or 2.8

## The task (from the roadmap)

Model the domain of a cinema ticket booking system: **screenings, seats, reservations with time limits, payments.** Identify the aggregates and their invariants. Decide whether **"a seat can only be sold once"** belongs inside one aggregate, and justify the size you chose.

## Rules

- **No peeking** at existing solutions, articles or code for "cinema booking DDD", "seat reservation aggregate" or ticketing systems until you have finished. The kata trains the judgment of choosing a boundary under uncertainty.
- **Timebox: 2–3 hours.** If you run out of time, stop and write up what you have. A decision with stated doubts is a good result.
- **State your assumptions.** You have no domain expert, so each assumption you write down replaces a question you would have asked.
- **Stay in the domain model.** Database design, locking strategy and load numbers belong to Kata 3 (ticket sales for a popular concert). Here, ask what the *business* needs to be consistent, and how big the consistency boundary should be.
- This kata deliberately differs from the sell-limit example in [2.5](05-designing-aggregates-size.md): there the resource was a *counter with a tolerance*. Here, the resource is a **uniquely identified seat**. Decide on its own merits.

---

## Deliverables

1. **Assumptions and glossary:** at least 10 terms with meanings and "not to be confused with" notes ([1.5](../module_1/05-ubiquitous-language.md)). Include homonyms you find.
2. **Events:** a quick timeline of 20 or more domain events in past tense ([1.7](../module_1/07-big-picture-eventstorming.md)), with 3 hot spots.
3. **Aggregates:** for each, a name, its root, its children and values, the **invariants** it protects, and what it references by id.
4. **The seat decision:** one page on whether "a seat can only be sold once" lives inside one aggregate, which one and how large, with options considered and trade-offs.
5. **State machines** for the objects with lifecycles (at least the reservation or hold, and the payment), with transition tables and ✗ cells.
6. **Eventual-consistency map:** for every rule that crosses aggregates, the business question you'd ask, your assumed answer and the mechanism (event, process, compensation).
7. *(Optional)* A Rust sketch of the main aggregate with tests for the "sold once" rule (30 min), to check that your design is testable without infrastructure.

---

## Suggested approach

| Time | Step | Chapter |
|---|---|---|
| 10 min | Write assumptions: how many seats, how many screenings per day, one cinema or a chain, numbered seats only or also general admission, online and counter sales | — |
| 25 min | Timeline of events and glossary; find homonyms (what does "reserved" mean? "booking"? "ticket"?) | 1.5, 1.7 |
| 30 min | List invariants first, in "always true" form; mark each one as *true invariant* or *policy that could be eventual* | 2.4 |
| 30 min | Draw aggregate candidates by cutting along the invariants; list what each references by id | 2.4, 2.5 |
| 30 min | State machines and transition tables | 2.3 |
| 30 min | The seat decision, with at least three options compared | 2.5 |
| 15 min | The eventual-consistency map and the failure walk-through below | 2.5, 2.7 |
| 30 min | *(Optional)* Rust sketch and tests | 2.2–2.8, 2.11 |

---

## Questions to push your thinking

These are prompts, not hints toward one answer.

**Domain**
- What exactly is a "reservation": a temporary hold, a promise to pay, a purchase? Does the word mean the same to the customer, the cashier and the finance team?
- What happens to a seat while someone is choosing it? While they are paying? What if the payment takes longer than the hold?
- Can a customer buy several seats at once? Must adjacent seats be taken together or not at all?
- Who can change a booking: the customer, the cashier, a manager? After the screening starts?
- What do refunds, exchanges and cancelled screenings do to seats?
- What is the difference between a *seat*, a *seat in a screening* and a *ticket*? Which of these has an identity and a lifecycle?

**Invariants**
- Write "a seat can only be sold once" precisely. Sold once *per what*? Per screening? Per hall and time?
- Which rules are really about one seat, which about one customer's order, and which about the whole screening?
- Is there any rule that involves *all* seats of a screening at once (for example a capacity limit, wheelchair spaces, social distancing)? What would it take to keep that rule true?
- Which rule would the business be happy to see broken briefly and repaired later? Which never?

**Aggregate size**
- What if the screening is one aggregate with all its seats inside? What operations conflict? Are those conflicts real or false?
- What if each seat-in-a-screening is its own aggregate? What becomes hard? (Think: three adjacent seats.)
- Where could a *reservation* aggregate reference seats, and what exactly guarantees that two reservations don't both get seat F7?
- How would you describe what two simultaneous customers see when they pick the same seat?

**Time and failure**
- Who releases an expired hold, and when? What if the release runs after a late payment?
- What if the payment provider times out and you don't know whether the customer was charged?
- What if the same "pay" request is sent twice?
- What if the hall changes after seats were sold?

---

## Write-up template for the seat decision

```markdown
## The seat decision

**The question:** Where does "a seat can only be sold once" live, and how big is that aggregate?

**The invariant, precisely:** (one sentence: per what, and what exactly may never be true)

**Options considered:**
1. (Name, boundary, what's inside, what's referenced by id)
2. ...
3. ...

| | Option 1 | Option 2 | Option 3 |
|---|---|---|---|
| Is the invariant atomic? | | | |
| Where do conflicts happen, and are they real or false? | | | |
| Multi-seat purchase | | | |
| Loading cost | | | |
| Fits eventual consistency for ... | | | |

**What I chose and why:** (refer to invariants, the business questions and the trade-offs)
**What I'm giving up:**
**What would change my mind:** (a fact or number that, if different, would flip the choice)
**Assumptions this depends on:**
```

---

## Self-review rubric

Score each 0–2 (0 = missing, 1 = present but weak, 2 = solid).

| Criterion | 0–2 |
|---|---|
| The glossary resolves at least two homonyms (e.g. "reservation", "booking", "ticket") | |
| Invariants are written as precise "always true" sentences, each tied to one aggregate | |
| Each invariant is marked as true invariant vs possibly eventual, with the business question asked | |
| Aggregates are small and justified by invariants, not by "these things are related" | |
| References between aggregates are by id | |
| The seat decision compares at least three options with real trade-offs | |
| It says what the decision costs and what would change it | |
| State machines have written transition tables with ✗ cells | |
| Expired holds, late payments and duplicate pay requests are handled in the model | |
| Assumptions are listed explicitly | |

**16–20:** strong. **10–15:** good; strengthen the weakest rows. **Below 10:** redo the invariant and aggregate steps after rereading 2.4–2.5.

---

## The optional Rust sketch

If you have 30 minutes, test the boundary you chose by writing it down in code:

- the aggregate that enforces "sold once", with a method like `try_hold(seat, until)` and `confirm(...)`, returning `Result`;
- tests for: holding a free seat; refusing a held seat; refusing a sold seat; holding again after the hold expired (time passed in as an argument, no system clock); two seats at once either both succeed or neither;
- a one-paragraph note: does the test setup feel natural? If it needs a lot of unrelated data, the aggregate may be too big.

You write it and ask for a review. Don't expect a full solution from the reviewer.

---

## After you finish

1. **Get a review.** Use the feedback prompt from [Capstone 2](capstone-2-modular-monolith-skeleton.md#getting-feedback), replacing the code description with your write-up. Ask for challenge, not a redesign.
2. **Now you may look at others' work.** Compare with published approaches to seat reservation and ticketing. Write 3–5 sentences: what did they find that you missed, and which of your decisions differ, and why?
3. **Carry it forward.** Kata 3 (ticket sales for a popular concert) takes this model and asks how the database copes with 50,000 people competing for 5,000 seats. Keep your aggregate decision handy, because the number of conflicting writers is what makes a boundary expensive.
