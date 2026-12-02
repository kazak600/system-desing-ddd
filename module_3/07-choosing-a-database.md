# 3.7 Choosing a database

> Module 3 · 40 min · Previous: [3.6 Zero-downtime schema changes](06-zero-downtime-schema-changes.md) · Next: [Capstone 3 — Real persistence](capstone-3-real-persistence.md)

## Done when you can

- Name five criteria for choosing a database and rank them for the capstone.
- Explain two situations where a relational database is the wrong choice.

---

## The decision, and why it is usually made badly

Teams choose databases in three bad ways: by **fashion** ("everyone is using it"), by **résumé** ("I want to learn it"), and by **vendor story** ("it scales infinitely"). The result is a database that fits a conference talk and not the workload, operated by people who've never run it.

A database choice is expensive to reverse. Migrating live data between engines means dual writes, backfills, a verification period and a cutover (the techniques of 3.6, at scale). Teams that have done it describe it as one of the hardest projects they've run. So the decision deserves an hour of structured thought and a written record, not a debate on taste.

This chapter gives you a framework, a strong default, the conditions under which the default fails, and a template for recording the decision.

---

## The criteria

The roadmap lists six: data model fit, consistency needs, query patterns, scale, operational maturity and team experience. Here they are with the questions that make each concrete. Name them in your own words for the "Done when you can" line.

### 1. Data model fit and query patterns

The subject of 3.1. *Which operations dominate: lookup by key, range scans, joins, ad-hoc analytics, traversals, full-text search?* How **predictable** are the questions? Unpredictable questions favor relational; fixed, narrow ones allow specialized stores.

The two (model and queries) are really one criterion seen from two sides: what the data looks like, and what you ask of it.

### 2. Consistency and transaction needs

*What must be atomic together? What happens if a reader sees stale data, and for how long is that acceptable?* The answers sort the options:

- **Multi-row, multi-table transactions with strong isolation** (invariants across records: 3.3–3.5): relational, or a distributed SQL system, or a document store whose transactions you've verified are good enough.
- **Single-record atomicity** is enough when the aggregate is the transaction boundary ([2.5](../module_2/05-designing-aggregates-size.md)): document and key–value stores qualify.
- **Eventual consistency is acceptable** (a cache, a recommendation list, a search index): the field opens to leaderless and replicated systems (Module 6).

Most business-critical data has invariants (money, inventory, ownership), and a store that makes enforcing them awkward makes *every* feature slower to build and every bug more expensive.

### 3. Scale

*How much data, how fast does it grow, how many reads and writes per second, how bursty?* Do the arithmetic; Module 4.1 turns it into a skill. Two numbers matter most: **write throughput** (does one primary node suffice?) and **dataset size** (can you still back up and restore it within your recovery target, and does the hot working set fit in memory?).

Kestrel, concretely:

- Rentals: 1.2 million a year ≈ 3,300 a day, one every 26 seconds on average. Five years of history is 6 million rows. This is **tiny**: a laptop database serves it.
- Price searches: brokers and comparison sites search far more than they book. If we **assume** 500 searches per booking, that's 600 million searches a year, about 19 a second on average and perhaps 200 a second at the daily peak. A single PostgreSQL node, plus a cache in front, handles that.
- If Kestrel stored **telemetry** itself (25,000 cars each sending a position every 10 seconds): 2,500 writes a second sustained, 216 million rows a day, about 21 GB a day at 100 bytes a row, nearly 8 TB a year. This is the workload where the conversation changes: see "When relational is the wrong choice" below. (In Module 1, Telematics is an external product that Kestrel *buys*. This is exactly the kind of reasoning that makes buying sensible.)

**Scale is a number, not an adjective.** "We need a database that scales" means nothing. "We need to sustain 2,500 writes a second of append-only data with 90-day retention" is a requirement you can test candidates against.

### 4. Availability, durability and latency requirements

*What happens when the database is down for 5 minutes? For an hour? What is the maximum tolerable data loss (RPO) and recovery time (RTO)? What latency does the user need, from where?* A database with a single writer fails over in tens of seconds to minutes (Module 6.1); multi-region active-active writes are a different design (Module 12). These decide replication, topology and cost.

### 5. Operational maturity

The least glamorous and most important: **who will run this at 3 am?**

- Backups, and tested restores. Upgrades. Monitoring and the dashboards that tell you it is sick *before* it is down. Schema migrations (3.6). Failover. Capacity planning. Security patching. Cost.
- A **managed service** removes much of the toil, not the responsibility. You still own your schema, queries and capacity, and you accept the provider's limits and prices.
- Maturity of the **ecosystem**: drivers for your language (for Rust: check the quality and maintenance of the driver and migration tooling), ORMs or query builders, tools for inspecting and debugging.
- **Failure knowledge**: how does it fail, and is that documented? Systems with a track record have well-known failure modes. New ones surprise you in production. Jepsen analyses ([JEP]) show how often a database's claims and behavior under faults differ.

### 6. Team experience

A team that knows PostgreSQL well will build faster and operate it more safely than a team learning a "better" store. The learning cost is real and is paid in incidents. This isn't a reason to stay forever with what you know, but it is a **cost to put in the table**, in the same units as the others.

### Others worth a row

**Cost** (licenses, managed-service pricing, hardware, the people), **security and compliance** (encryption, audit, data residency: relevant for Kestrel, which operates in 6 countries and stores driver's licenses and payment references), **vendor lock-in** and **ecosystem direction** (who maintains it, under what license).

---

## Ranking is not scoring

A decision matrix with weights and a total feels objective and mostly launders taste. What helps instead is **ranking the criteria for this specific system**, because the ranking is where the argument happens:

Kestrel's **Billing** context: (1) consistency and transactions, because money and invoices; (2) query patterns, because finance asks new questions every month; (3) operational maturity, because it must survive audits; (4) team experience; (5) scale (tiny). That ranking, on its own, selects a mature relational database.

Kestrel's **price cache** in Quoting: (1) latency, (2) scale (peak read rate), (3) operational simplicity; consistency is *low* priority because a stale or lost entry is recomputed. That ranking selects an in-memory key–value store, and it's fine for it to be a different system from Billing's.

Notice what changed: not the technology fashion, but the **top of the ranking**. Different contexts of one system legitimately choose differently. This is why Module 2's bounded contexts own their data: each can choose, and change, its store ([2.10](../module_2/10-modular-monolith.md)). It is also why the number of different databases in a system should stay small: each costs operations and skills. **Choose a different database for a context only when its top-ranked criterion can't be met by the default.**

---

## The strong default: "just use PostgreSQL"

A good default for a new system's primary database is **PostgreSQL** (or an equivalent mature relational database; the argument is about the *class*). Why it is hard to beat as a starting point:

1. **It's a relational database with strong transactions and constraints** (3.3–3.5): the tools for protecting invariants, which most business systems need.
2. **One engine covers many needs.** `jsonb` for the flexible parts (3.1), full-text search, geospatial queries (PostGIS), `SKIP LOCKED` for job queues and assignment pools (3.5), partitioning, window functions for analytics, extensions. For Kestrel's early scale, you don't need a separate document store, search engine and queue.
3. **A single operational surface**: one thing to back up, monitor, secure, patch and learn. This is the biggest practical benefit: fewer moving parts means fewer 3 am pages.
4. **Transactions across all of it.** Data in one engine can be changed atomically; data in three engines needs dual writes and the machinery of Module 9 to stay consistent.
5. **Maturity and ecosystem**: decades of production use, well-understood failure modes, drivers and tools in every language, managed offerings everywhere.
6. **Reversibility.** You can usually extract a specialized store later, *driven by measured need*; going the other direction is rarer.

Numbers show how far the default goes. At Kestrel's scale (3,300 rentals a day; ~200 searches a second at peak), one primary plus a read replica and a cache is not merely sufficient but comfortable. A well-run single PostgreSQL primary can typically handle workloads of thousands to tens of thousands of simple transactions a second, depending on hardware and workload shape. (This is a rule-of-thumb range, not a measurement of yours: measure your own queries. The hot-row experiment in 3.5 reached about 10,000–19,000 tps on a laptop for the simplest case.)

The default is a **starting point and a burden of proof**: you may deviate, but you must say which criterion the default fails, with a number.

---

## When relational is the wrong choice

This is the second "Done when you can" line: two situations. Here are four, each with the criterion that fails.

### 1. A very high write rate of simple, append-only data

Telemetry, clickstreams, sensor readings, event logs: millions of writes a second *in aggregate*, rarely updated, queried by key and time range, retained in huge volume. Kestrel's hypothetical telemetry above: 216 million rows a day. A relational primary can ingest 2,500 inserts a second, but the *consequences* accumulate: every index is a write cost (3.2), the table and indexes grow by terabytes (backups, restores, vacuum), and you'll end up partitioning by time (Module 7) and archiving manually. A system built for this shape (an LSM-based wide-column or a time-series store, Module 11.3) handles the write path natively, compresses time-ordered data well and expires old data cheaply. **Failed criterion: scale (write volume and retention) combined with simple, fixed query patterns.**

### 2. Writes that must be accepted in many regions at low latency

If a customer in Warsaw and a customer in Lisbon must each write locally, with the system staying available when the link between regions is cut, a single-primary relational database forces cross-region latency or unavailability for one side. Multi-leader and leaderless systems (Modules 6.3–6.4) exist for this, at the price of conflict handling and weaker consistency. **Failed criterion: availability and latency under partition, combined with a tolerance for weaker consistency.** (For Kestrel, whose branches mostly serve local customers, the right answer is usually *partition the data by region*, not multi-leader: another reason to do the arithmetic first.)

### 3. Workloads dominated by something a relational engine does poorly

- **Relevance-ranked full-text search at scale** with fuzzy matching, facets and language analysis: a dedicated search engine does this better, as a *derived index* fed from the primary database, not as a source of truth.
- **Deep graph traversal over large graphs** (millions of nodes, unknown depth): a graph database's traversal beats repeated recursive joins.
- **Ad-hoc analytics over billions of rows**: a columnar analytical store scans selected columns an order of magnitude faster than a row store (3.1).
- **A pure cache or session store** with microsecond latency and expiry: an in-memory key–value store. Not a system of record; a derived copy.

Note the pattern: in these cases the specialized store is usually a **secondary, derived** system, fed from the relational source of truth. That avoids dual writes of two "primary" stores.

### 4. Data that doesn't fit one node, with predictable access by key

When the *dataset* exceeds what a single machine can hold, back up and restore in time, or when write throughput exceeds one primary, you must partition (Module 7). You can do that on top of a relational database (application-level sharding, or distributed SQL systems) or choose a store designed for it from day one, accepting its restrictions on queries and transactions. **Failed criterion: scale beyond one node.** Try to reach it *after* using the cheaper tricks: better indexes (3.2), read replicas (4.11), caching (4.5), archiving old data, partitioning one table.

### A fifth, subtler one: you don't know the model yet

The opposite error: choosing a rigid specialized store before the access patterns are known, then discovering you need ad-hoc queries it can't serve. Relational is the safest choice **when your questions are still unknown**, which is another way of saying "just use PostgreSQL".

---

## Polyglot persistence, and its true cost

You'll end up with more than one store. Treat each addition as a decision with a price:

| Cost of each additional database | Where it shows up |
|---|---|
| Operations (backups, upgrades, monitoring, on-call knowledge) | Staffing, incidents |
| Consistency between stores | Dual writes; the outbox (9.4), CDC (9.5), reconciliation jobs |
| Security and compliance surface | Audits, secrets, encryption, access |
| Skills | Hiring, onboarding, who can fix it |
| Cost | Infrastructure, licenses |

The rule that keeps polyglot sane: **one source of truth per fact**; other stores hold derived copies that can be rebuilt from it. When two stores both claim to be the truth, you have a distributed consistency problem that you created yourself.

---

## A decision record for databases

Every non-default or hard-to-reverse choice gets a short written record, an ADR (you started in Capstone 2; Capstone 3 adds the locking-strategy ADR). A template:

```markdown
# ADR NNNN: Database for <context>

Status: proposed | accepted · Date: YYYY-MM-DD

## Context
What the context does; the workload in numbers (reads/s, writes/s, data size and growth,
retention); the consistency and availability requirements; the team and its experience.

## Criteria, ranked
1. <criterion>: why it's first for this context
2. ...

## Decision
The store, the hosting model (managed or self-run), the data model, the isolation level/locking
approach, and what is deliberately *not* in this store.

## Alternatives considered
For each: what it does better, which criterion it fails, why rejected *now*.

## Consequences
What gets easier, what gets harder, what we must operate, what we have given up.

## Revisit when
A measurable trigger: "sustained writes > N/s", "table > X GB", "need queries of kind Y".
```

The last section is the most valuable: it converts "we chose this" into "we chose this for these reasons and know what would change our mind", which is also how you answer the interview question "when would you not use PostgreSQL?" without waving your hands.

---

## How database choices fail in production

- **Resume-driven selection**: a distributed database for a workload that fits on a laptop, operated by nobody who understands it.
- **Choosing for the scale you hope for**, not the scale you have. The cost of the complex choice is paid from day one; the benefit may never arrive.
- **Dual primary stores** with no defined source of truth, drifting apart.
- **The unplanned limit**: no one calculated the growth, and one day the table is too big to migrate, back up or alter.
- **Treating managed as maintenance-free.** The provider patches the engine; it does not fix your slow query, hot row or missing index.
- **Ignoring the exit.** No export path, proprietary query dialect everywhere, no way out except a rewrite.
- **No restore test.** The backups exist. Nobody has ever restored one.
- **Choosing by a benchmark you don't resemble**, with a different data shape, durability setting or concurrency.

---

## Common misconceptions

- **"NoSQL is for scale, SQL is for small."** Specialized stores trade away queries and transactions to scale writes; relational systems scale much further than usually assumed.
- **"PostgreSQL can't scale."** It scales vertically very far and horizontally with effort; most systems never need the effort.
- **"One database per service means one *kind* of database per service."** It means each service owns its data. The default engine for all of them may still be the same.
- **"A bigger decision matrix means a better decision."** The ranking of criteria and the numbers behind them are the decision.
- **"We can switch later if it doesn't work."** Switching is possible, but costs months. The reversibility of the choice is itself a criterion.

---

## Try it (10 min)

Kestrel's Fleet Planning context stores **demand forecasts**. A nightly job computes a forecast for every `(branch, car class, day)` for the next 365 days (140 branches × 12 classes), and keeps all past forecasts to measure how accurate they were. Planners query "forecast for branch X, class Y, next 60 days", and a monthly accuracy report scans a year of forecasts across all branches.

1. Compute the rows per nightly run, per year, and the storage at 80 bytes per row.
2. List the five criteria and rank them for this context in one line each.
3. Is "just PostgreSQL" enough? At what number would you reconsider? Write the "revisit when" line.
4. Which part of the workload (the planner query or the accuracy report) is the awkward one for a row store, and what *derived* store could serve it without becoming a second source of truth?

---

## Apply it at work

- Write the decision record for your system's primary database *retroactively*: criteria, ranking, alternatives. Does the ranking still hold? What would the "revisit when" line be, and are you near it?
- Find one place where you run two stores that hold the same facts. Which is the source of truth, and what repairs drift?
- When did you last test a restore from backup, and how long did it take? Does it fit your recovery target?

---

## Self-test

**1. Name five criteria for choosing a database and rank them for the capstone.**

<details>
<summary>What a good answer contains (Practice)</summary>

- Five criteria stated in your own words, such as data model fit and query patterns, consistency and transaction needs, scale, availability and latency, operational maturity and team experience (cost and compliance are acceptable extras).
- A ranking for *your* ShopFlow with a reason for the top two, tied to its actual invariants (for example money, stock, orders) and its actual numbers (an estimated order rate, data size), not generic statements.
- A conclusion (likely PostgreSQL for the transactional contexts) with a "revisit when" trigger expressed as a number.
- At least one context where you considered a different store (cache, search) and said whether it would be a source of truth or a derived copy.
- An honest statement about team experience (you're learning Rust and PostgreSQL tooling) as a cost.

</details>

**2. Explain two situations where a relational database is the wrong choice.**

<details>
<summary>Model answer</summary>

(a) A very high volume of simple, append-only writes with long retention and fixed query patterns, such as telemetry at millions of rows a day: index maintenance, table size, vacuum and backups become the problem, and a write-optimized wide-column or time-series store handles ingestion, compression and expiry natively. (b) Writes accepted in several regions with low latency and availability during partitions: a single-primary relational design forces cross-region latency or unavailability, and multi-leader or leaderless stores are designed for it, with weaker consistency as the price. Other valid answers: relevance-ranked search, deep graph traversal, analytical scans over billions of rows, or a dataset beyond one node. The best answers name which criterion fails and give a number.

</details>

**3. Why is "just use PostgreSQL" a strong default, and what does it assume?**

<details>
<summary>Model answer</summary>

It gives strong transactions and constraints for protecting business invariants; covers many needs in one engine (JSON, full text, queues, geospatial); has one operational surface to run and learn; allows atomic changes across all of the data; and has a mature ecosystem and well-known failure modes. It assumes the workload fits one primary node in write rate and size, the queries benefit from joins and ad-hoc access, and strong consistency is needed or at least affordable. When these fail, with a measured number, you add or switch stores deliberately.

</details>

**4. Why do different bounded contexts of the same system legitimately use different databases, and what limits that?**

<details>
<summary>Model answer</summary>

Because the ranking of criteria differs per context: billing ranks consistency and ad-hoc queries first, a price cache ranks latency first. Each context owns its data, so each may choose. The limit is the cost of every additional store (operations, skills, security, cross-store consistency), so you add one only when the top criterion of a context can't be met by the default, and you keep one source of truth per fact.

</details>

---

## Go deeper

- [DDIA] Kleppmann, the first chapter, on reliable, scalable and maintainable data systems. *Why:* defines the three concerns (reliability, scalability, maintainability) behind the criteria above, with the vocabulary for load, throughput and percentiles that Module 4 builds on.
- [DDIA] the "Part II: distributed data" and "Part III: derived data" introductions. *Optional:* why a system of record and derived stores (caches, search indexes) are different things.
- [JEP] jepsen.io analyses. *Optional (Module 6.5):* what happens to a database's claims under network partitions and crashes; useful when you evaluate a non-default store.
- "Choose Boring Technology" by Dan McKinley. *Optional:* the argument for a small budget of novel technology per team. I know the essay by name and haven't re-read it for this chapter.
- Engineering write-ups of database migrations (for example, companies describing a move from one store to another). *Optional:* they show how expensive reversal is. I haven't selected specific posts; search for recent ones and judge them by whether they show numbers.
