# Kata 3 — Ticket sales for a popular concert

> Module 3 practice · 2–3 hours · Paper, whiteboard or a text file · SQL on paper; optional 30-minute experiment in a local PostgreSQL · Do it after chapter 3.5

## The task (from the roadmap)

Design the **database part** of a ticketing system where **50,000 people try to buy 5,000 seats** when sales open. Cover the **schema**, the **locking strategy**, what happens to **held seats that are not paid**, and **which isolation level you need**. **Estimate the write load on the database.**

## Rules

- **No peeking** at existing solutions, articles, talks or code for "ticketing system design", "Ticketmaster architecture", "seat reservation locking" or "flash sale database" until you have finished. The kata trains your judgment under contention, and a looked-up answer skips it.
- **Timebox: 2–3 hours.** If you run out of time, stop and write up what you have. A decision with stated doubts is a good result.
- **State your assumptions.** Nobody will answer your questions, so every assumption you write down replaces a question you would have asked.
- **Stay in the database.** Queues, waiting rooms, caches and rate limiting belong to Module 4, and payment orchestration to Module 9. You may *mention* them as outside the scope, but the deliverable is what the **database** does: schema, locks, isolation, write load. If you catch yourself designing a load balancer, stop.
- This is a different problem from **Kata 2** (cinema seat booking), where you decided the *size of an aggregate*. Here the aggregate decision is given or yours to restate in one paragraph; the question is what happens when **50,000 requests hit the database in seconds**. Keep your Kata 2 model handy, if you did it, as input.

---

## Deliverables

1. **Assumptions and numbers:** the facts you assume (seat layout, tickets per purchase, hold duration, payment time, one event or many) and the load model.
2. **The schema:** DDL for the tables, keys, constraints and indexes, with a one-line reason for each constraint and each index.
3. **The locking strategy:** how a seat gets from "available" to "sold" without two buyers getting it. The exact statements or sequence for the critical path, and what each concurrent buyer experiences.
4. **Held seats:** what a hold is in the data, how it expires, what releases it, and what happens at the edges (late payment, double payment, failed payment, the process that expires holds crashing).
5. **The isolation level** you need, for which transactions, and the anomalies you've considered, with a reason.
6. **The write-load estimate:** a worked calculation, with a peak and a sustained number, for the first minutes of sales, and what it implies for the database.
7. **The three hardest decisions:** one page (template below).
8. *(Optional)* **A local experiment** (30 min): create your schema in PostgreSQL, load 5,000 seats, and run concurrent buyers with `pgbench` or a small script; compare what you predicted with what you measured.

---

## Suggested approach

| Time | Step | Chapter |
|---|---|---|
| 15 min | Assumptions, numbers, and the arrival pattern: how are the 50,000 spread over the first seconds and minutes? | 4.1 (preview), 3.7 |
| 25 min | Write the invariants in "always true" form. Mark each: enforceable by a constraint, by an atomic statement, or needing something stronger | 3.3 |
| 30 min | Draft the schema; justify every table and constraint | 3.1, 3.2 |
| 30 min | Write the critical path as concrete SQL, once with each of at least **two** different locking approaches; walk 3 concurrent buyers through each | 3.4, 3.5 |
| 25 min | Holds: states, expiry, edge cases, the failure walk-through below | 3.3, 3.5 |
| 20 min | The write-load estimate, with a table; sanity-check it against what one database node can do | 3.7, 4.1 |
| 15 min | Isolation: for each transaction type, which level and why; which anomalies could still occur | 3.4 |
| 20 min | The three hardest decisions write-up | — |
| 30 min | *(Optional)* experiment | 3.2, 3.5 |

---

## Questions to push your thinking

These are prompts, not hints toward one answer.

**Load and numbers**
- 50,000 people for 5,000 seats: what *is* a "write" here? Count every kind of statement a buyer causes, not just the final purchase.
- Do the 50,000 arrive in one second, over ten minutes, or in waves? What would change in your design if the arrival were 10× more concentrated?
- How many of the 50,000 will ever succeed? How much of the load is *failure*? Does the database work harder for a failure or for a success?
- What is the number you would have to be wrong about by 10× for your design to break?

**Contention**
- What exactly is contended: a seat, a section, the whole event, a counter? If everyone wants the front rows, does that change what is contended?
- If buyers choose their own seats, and if buyers accept "best available", what changes for the database?
- Several seats per purchase (a group of four): what must be true about the set? What if only three of the four are free?
- What does a buyer who loses the race experience, and how quickly do they find out?

**Locking and isolation**
- At the level your database uses by default, which interleaving of two buyers on one seat is possible? Write it as a timeline.
- What does each approach you considered do to the buyers *waiting* behind a slow one? What is the slowest thing that can happen while a lock is held?
- Where could two transactions each be correct alone and wrong together (think: group purchase, section limits, per-customer limits)?
- Which of your invariants would you rather the database enforce, even if the application also checks it? Why?
- What error does your approach produce under contention, and what does the application do with it?

**Holds and failure**
- What is a held seat, in your schema: a state on the seat, a separate row, a timestamp? What are the consequences of each for reads, writes and cleanup?
- Who makes a hold expire, and when? What if that mechanism is late by 30 seconds? By 5 minutes? What if it runs twice?
- The payment confirmation arrives after the hold expired and the seat was sold to someone else. What does your data model let you detect, and what is your answer to the first buyer?
- A buyer's browser pays twice (a double click). A buyer pays and the response is lost. What in your schema makes these safe or unsafe?
- A buyer's session crashes between taking the hold and telling anyone. What cleans up?

**Isolation**
- For each transaction type in your design, what is the weakest isolation level that is still correct, and what *makes* it correct (isolation itself, a constraint, a lock, a statement)?
- If you chose a higher level than the default, what happens to your retry rate under this load?
- If you chose the default, which anomaly have you consciously accepted or prevented by other means?

**Estimation**
- How many database round trips does one buyer's critical path need? Can you reduce it without weakening correctness?
- What is the *hottest* row or index page in your design? How many writes per second hit it?
- How would you know in production, within seconds, that the database is the bottleneck?

---

## Estimation template

Fill it with your own assumptions and arithmetic. The point is to show the work, not to match a "right" number.

```markdown
## Write-load estimate

**Assumptions** (each one a number with a unit; mark each as measured / reasoned / guessed)
- Buyers arriving: ...      Arrival pattern in the first 10 s / 60 s / 10 min: ...
- Seats: ...                Tickets per purchase (distribution): ...
- Hold duration: ...        Payment completion rate / time: ...
- Requests per buyer before success or giving up: ...

**Statements per buyer** (list each kind and whether it writes)
| Step | Statement | Reads/Writes | Per buyer | Notes |
|---|---|---|---|---|

**Peak** (first N seconds)
- Total statements/s = buyers/s × statements per buyer = ...
- Of which writes/s = ...      Of which on the hottest row/page = ...

**Sustained** (minutes 1–10)
- ...

**Implications**
- Does one primary node handle the peak? What is your reference number for a node, and where did it come from?
- Which resource saturates first: CPU, I/O, lock wait, connections? Why?
- What would you measure first?
```

---

## Write-up template: the three hardest decisions

```markdown
## Three hardest decisions

### 1. <Decision in one line>
**The question:** (what had to be decided, and why it was hard)
**Options I considered:** (at least two, each with what it gets right and where it breaks under contention)
**What I chose and why:** (refer to the invariants, the numbers and the failure walk-through)
**What I am giving up:**
**What would change my mind:** (a number or a fact that, if different, flips the choice)

### 2. ...
### 3. ...

## Assumptions these decisions depend on
(list; mark the ones I'd verify first)
```

---

## Failure walk-through

Before you finish, walk each of these through your design, in writing, one paragraph each:

1. Two buyers select the same seat in the same millisecond.
2. A buyer holds a seat and abandons the browser.
3. The hold-expiry mechanism stops for 10 minutes, and then restarts.
4. A buyer pays after the hold expired, and the seat was re-held by someone else.
5. The database primary fails over in the middle of the sales peak. What did the buyers who got "success" in the last second lose, if anything? (Think durability, [3.3](03-transactions-and-acid.md).)
6. A group of four wants adjacent seats, and two other groups want overlapping seats.
7. Sales for a second event open on the same database while the first is at its peak.

---

## Self-review rubric

Score each 0–2 (0 = missing, 1 = present but weak, 2 = solid).

| Criterion | 0–2 |
|---|---|
| Assumptions and numbers are explicit, with a stated arrival pattern | |
| Invariants are written precisely; the ones a constraint can enforce are enforced by one | |
| The schema has a reason for every table, constraint and index | |
| The critical path is shown as concrete statements, and a concurrent timeline is walked through | |
| At least two locking approaches are compared with their failure modes under contention | |
| The cost of waiting, retrying and aborting is discussed in numbers, not adjectives | |
| Held seats: expiry, late payment, double payment and cleanup failure are handled in the data model | |
| The isolation level is chosen per transaction, with the protecting mechanism named | |
| The write-load estimate counts all statements (not just purchases) and identifies the hottest row | |
| The three hardest decisions include what each gives up and what would change them | |

**16–20:** strong. **10–15:** good; strengthen the weakest rows. **Below 10:** redo the contention and holds sections after rereading 3.4–3.5.

---

## The optional experiment

If you have 30 minutes, test one prediction:

- Create your schema in a local PostgreSQL and load 5,000 seats.
- Write the critical-path statements as a `pgbench` script (or a short Rust program with 50–100 tasks) so that many clients try to buy overlapping seats.
- Predict first, in writing: throughput, the number of successes, how many failures and of which kind. Then run, and compare.
- Run it again with the default isolation level and with a different one. What changed in the *error mix*?

If the numbers differ from your prediction by more than 2×, find the reason. That gap is the most useful learning in the kata.

---

## After you finish

1. **Get a review.** Use the feedback prompt from [Capstone 3](capstone-3-real-persistence.md#getting-feedback), replacing the code description with your write-up. Ask for challenge, not a redesign.
2. **Now you may look at others' work.** Compare with published ticketing and flash-sale designs. Write 3–5 sentences: what did others handle that you missed, which of your decisions differ, and why?
3. **Carry it forward.** Module 4 adds what this kata deliberately excluded: queues and waiting rooms (4.8), rate limiting (4.10) and caching (4.5), which change the load your database sees. Module 9's sagas and idempotency deal with the payment side. Keep your estimate: you'll redo it in Module 4 with those pieces in front of the database.
