# Module 3 — Data fundamentals

Phase 1 · 7 chapters · ~5.5 h of study · plus Capstone 3 (5–7 h) and Kata 3 (2–3 h)

**Module goal.** Module 2 gave you a domain model that is correct in memory. This module makes it correct **when stored, shared and changed by many people at once**. You can pick a data model from the access patterns, read a query plan, say precisely what a transaction does and does not promise, name the anomalies your isolation level allows, protect a business rule under heavy contention with the right mechanism, change a schema under a running service, and choose a database with arguments instead of taste.

The module's main habit: **for every business rule, know which mechanism protects it when two requests arrive at the same time: a constraint, an atomic statement, a version check, a lock, or a higher isolation level. "The framework handles it" is not an answer.**

---

## How to use this handbook

1. **One chapter = one session.** Reading takes 15–25 minutes. Use the rest for the "Try it" exercise and a short note in your own words (5–10 sentences).
2. **Each chapter opens with "Done when you can" and ends with a self-test.** Answer before you open a model answer. Items marked *Practice* are exercises with a checklist of what a good answer contains.
3. **Run things.** Unlike Modules 1–2, this module is about behavior you only believe after seeing it. Almost every claim about locks, anomalies and plans was run on a real PostgreSQL while writing the chapters, and you should reproduce at least the isolation experiments in 3.4 and 3.5 with two `psql` windows. Setup is below.
4. **Code is SQL and Rust.** Rust snippets are short and illustrate one design point (3.1 enums for document versions, 3.2 an index as a sorted map, 3.3 a transaction that rolls back on drop, 3.5 a bounded retry, 3.6 reading during a migration). Each was compiled in a scratch crate with tests, using only the standard library. Items that ask you to *implement* something give requirements, tests to pass, hints and typical bugs, never the full solution.
5. **"Go deeper"** lists the original sources. They are optional.
6. **"Apply it at work"** prompts connect each chapter to your own system. Do at least one per chapter. In this module they are especially valuable: most teams have never looked at their isolation level or their indexes with this much care.

Model answers sit in collapsible `<details>` blocks. They render as collapsible sections on GitHub and in VS Code preview.

---

## Chapters

| # | Chapter | Time | The one idea to keep |
|---|---|---|---|
| 3.1 | [Data models and their trade-offs](01-data-models-and-trade-offs.md) | 50 min | Start from the access patterns: the model decides which questions are cheap and where a relationship lives. |
| 3.2 | [How indexes work](02-how-indexes-work.md) | 50 min | An index is a sorted copy that helps queries matching its order, and taxes every write. |
| 3.3 | [Transactions and ACID](03-transactions-and-acid.md) | 45 min | Atomicity is about aborting safely, not about concurrency; consistency is your job. |
| 3.4 | [Isolation levels and anomalies](04-isolation-levels-and-anomalies.md) | 60 min | Know what your isolation level allows: snapshot isolation does not stop write skew. |
| 3.5 | [Concurrency control in practice](05-concurrency-control-in-practice.md) | 45 min | Make the check and the write one atomic step; contention decides between waiting and retrying. |
| 3.6 | [Zero-downtime schema changes](06-zero-downtime-schema-changes.md) | 40 min | Never change schema and code in one step: old and new versions must both work. |
| 3.7 | [Choosing a database](07-choosing-a-database.md) | 40 min | Default to PostgreSQL; deviate only when a ranked criterion fails, with a number. |
| — | [Capstone 3 — Real persistence](capstone-3-real-persistence.md) | 5–7 h | Replace in-memory repositories with PostgreSQL and prove no overselling under 100 concurrent tasks. |
| — | [Kata 3 — Ticket sales for a popular concert](kata-3-concert-ticket-sales.md) | 2–3 h | Design the database side of 50,000 buyers for 5,000 seats, with numbers. |

**Suggested order:**

- **3.1 → 3.7 in sequence.** 3.3 → 3.4 → 3.5 is one arc (guarantee → anomalies → tools) and the heart of the module: give it your best hours. 3.2 stands apart and can be done earlier. 3.7 pulls everything together; it can wait until after the capstone if you prefer to do it with real experience.
- **Kata 3 after 3.5.** It needs locking and isolation. Do it *before* you look at any solutions, and before the capstone if you can, so the kata is a fresh attempt rather than a rerun of what you just built.
- **Capstone 3 last**, after 3.5 at the earliest. 3.6 helps with its migration step. Capstone 3 depends on **Capstone 2** (repository traits, version field, in-memory tests, workspace); the chapter-by-chapter list is in the capstone file.
- A suggested week at 5 hours: 3.1, 3.2 and 3.3 in the first week; 3.4 and 3.5 in the second; 3.6 and 3.7 plus Kata 3 in the third; Capstone 3 in the fourth.

---

## Setting up a PostgreSQL to experiment on

Any recent PostgreSQL works. The outputs in the chapters came from **PostgreSQL 15.19**; newer versions may print slightly different plans and may have changed behaviors that the chapters flag (for example, skip scans for composite indexes). Start one, for example in a container:

```bash
docker run --name kestrel-pg -e POSTGRES_PASSWORD=dev -p 5432:5432 -d postgres:17
psql "postgresql://postgres:dev@localhost:5432/postgres" -c "create database kestrel"
```

The demo table used in 3.2 and 3.6 (one year of Kestrel rentals, 1.2 million rows; loading takes a few seconds):

```sql
create table rentals (
  id bigint generated always as identity primary key,
  customer_id int not null,
  branch_id int not null,
  status text not null,
  created_at timestamptz not null,
  total_cents int not null
);
insert into rentals (customer_id, branch_id, status, created_at, total_cents)
select (random()*300000)::int, (random()*139)::int+1,
       (array['Reserved','PickedUp','Returned','Closed','Cancelled'])[(random()*4)::int+1],
       now() - make_interval(secs => random()*730*86400), (random()*90000)::int
from generate_series(1,1200000);
analyze rentals;
```

For the two-session experiments (3.4, 3.5) open two terminals with `psql`, and use `select pg_sleep(1);` inside a transaction to hold the interleaving open while you switch windows.

---

## The running example: Kestrel Rentals, continued

Module 3 continues with **Kestrel Rentals**, the European car rental company from [Module 1](../module_1/README.md#the-running-example-kestrel-rentals) and [Module 2](../module_2/README.md#the-running-example-kestrel-rentals-continued). It fits: it has money, scarce physical resources, concurrent counter agents, a legacy shared database and a real need to change its schema while running. This module's capstone domain (ShopFlow) and its kata (concert ticket sales) **never appear as worked examples**, so the handbook doesn't do your practice for you.

**Established facts reused from Modules 1–2:** about 140 branches in 6 countries, about 25,000 cars, about 1.2 million rentals a year (so about 3,300 a day, one every 26 seconds on average), a 10–15% no-show rate and therefore overbooking; contexts Rate Management, **Quoting**, **Fleet Planning**, **Reservations**, Broker Gateway, **Rental Operations**, Damage Claims, **Billing**, **Payments**, Customer Profile and the legacy **Fleetman** (12 years old, one big shared database); teams Revenue, Fleet Planning, Booking, Branch, Finance Systems, Platform; the rental lifecycle `Reserved → PickedUp → Returned → Closed` with `Cancelled` and `NoShow`; the **sell limit** per *(branch, car class, day)* of `fleet × 1.10`; the glossary terms *Car Class*, *Pickup*, *Check-out / Check-in Inspection*, *Damage Mark*, *Ready*, *Grounded*; and the rule from [2.10](../module_2/10-modular-monolith.md) that each module owns its data, in **one PostgreSQL schema per module**, with no cross-schema joins or foreign keys.

**New facts introduced in this module** (invented for the examples; nothing earlier contradicts them):

- **Engines.** The newer contexts run on **PostgreSQL**; Quoting also has a **Redis price cache**. **Fleetman runs on MySQL (InnoDB)**: this is what lets 3.2 and 3.4 contrast PostgreSQL's behavior with InnoDB's.
- **Demo data.** The `rentals` table above (1.2 million rows = one year), `reservations` with a column `car_group` inherited from Fleetman that the team renames to `car_class` in 3.6, and the `sell_limit` table of 3.5 with columns `(branch_id, car_class, day, sold, cap, version)`.
- **Assumptions to treat as assumptions:** an average rental of 4 days (about 13,000 open rentals at any time); 12 car classes; a look-to-book ratio of 500 searches per booking for brokers (about 19 searches a second on average, about 200 at peak); and a *hypothetical* telemetry stream (25,000 cars, one position every 10 seconds) used in 3.7 to show where relational stops being the right tool. In Module 1, Telematics is an external product Kestrel buys.
- **Worked examples by chapter:** document vs relational for Damage Claims and Broker Gateway (3.1); "the customer's latest rentals" and the ops dashboard query (3.2); the pickup transaction and "one open rental per car" (3.3); invoices, the sell-limit counter and two technicians grounding cars from a pool that must keep two ready (3.4); atomic updates on the sell limit, version checks on rentals, assigning any ready car with `SKIP LOCKED`, and an opposite-order deadlock on cars (3.5); renaming `car_group` to `car_class` (3.6); Fleet Planning's forecast store and Billing's database choice (3.7).

The unique-seat-with-expiring-hold problem is the **kata's** subject, so no chapter works it through. The counter-with-a-cap and pool-assignment examples show the *mechanisms*; assembling them for your own domain, proving them under 100 concurrent tasks and judging the trade-offs is Capstone 3.

---

## Conventions

- **SQL** targets PostgreSQL unless a sentence says otherwise. Outputs shown as "real output" were produced on PostgreSQL 15.19 on a laptop; absolute timings are not portable, but ratios are. Plans are trimmed for length.
- **Rust snippets** use only the standard library. A snippet that is a full compiled excerpt says so; sketches say "sketch". No `unwrap()` appears in domain code. Naming: `PascalCase` types, `snake_case` functions, past-tense events.
- **Sources** use the roadmap's abbreviations: [DDIA] Kleppmann, [DBI] Petrov, [MF] martinfowler.com, [JEP] Jepsen, [MBB] Brooker, [ABL] Amazon Builders' Library. Chapter *titles* are given instead of chapter numbers, because the book's numbering depends on the edition.
- **What was verified and what wasn't.** PostgreSQL and MySQL documentation statements and Fowler's *Parallel Change* article were fetched while writing (the PostgreSQL pages were the current documentation, which is newer than the 15.19 used for experiments). I could **not** fetch the table of contents of [DDIA] (the publisher page refused automated access), so it is cited by chapter title. Some statements come from memory and are phrased as such: which PostgreSQL version introduced fast `ADD COLUMN … DEFAULT` and the `SET NOT NULL` scan skip, InnoDB's treatment of application-level read-modify-write at Repeatable Read (not tested here), and the notes about document databases. Sources named only by title (Stripe's online-migrations post, "Choose Boring Technology", Härder and Reuter) were not re-read.

---

## After the module

- [ ] Capstone 3 done: PostgreSQL adapter passes the shared contract tests, the 100-task test passes repeatedly (and the naive version provably fails it), and ADR 0002 is written with evidence.
- [ ] Kata 3 done, with the three hardest decisions written up and the write-load estimate worked out.
- [ ] You can state the isolation level of your production database and name one code path exposed to an anomaly that level allows.
- [ ] One paragraph, "Where in my system could two requests at the same moment break a rule, and which mechanism protects it?", added to your notes.
- [ ] Your busiest write table's indexes have each been matched to a query, and one unused index has been questioned.
