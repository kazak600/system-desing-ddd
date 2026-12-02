# 3.1 Data models and their trade-offs

> Module 3 · 50 min · Previous: [Module 3 README](README.md) · Next: [3.2 How indexes work](02-how-indexes-work.md)

## Done when you can

- Explain where document databases shine and where joins make relational models better.
- Choose a data model for three different capstone contexts and justify each.

---

## Why this chapter comes first

Module 2 taught you to model behavior: aggregates, invariants, events. A model has to be *stored* somewhere, and the shape of the storage decides which questions are cheap, which are expensive, and which are impossible. A data model is three things at once:

1. **A way to structure data** (tables, documents, key–value pairs, edges).
2. **A set of operations** you can run on it (joins, key lookups, range scans, traversals).
3. **A set of guarantees** it can cheaply give (uniqueness, atomic updates of one unit, referential integrity).

Most "database wars" are really arguments about which operations and guarantees the speaker's workload needs. This chapter gives you the vocabulary to have that argument with numbers instead of taste. Chapter 3.7 turns it into a decision framework.

The stance of this chapter, in one sentence: **start from the access patterns (what you read, what you write, how often, with what consistency), then pick the model that makes those cheap.** Starting from "which database is fashionable" gets it backwards.

---

## The five models

### Relational

Data lives in **tables** of rows with typed columns. Relationships are expressed by **foreign keys** and recombined at query time with **joins**. You declare the schema first (**schema-on-write**): the database rejects rows that don't fit.

What it gives you:

- **Joins and ad-hoc queries.** You don't need to know every question in advance. A new report is a new `SELECT`, often without any schema change.
- **Normalization.** Each fact is stored once. A car's class name lives in one row; renaming it is one `UPDATE`.
- **Integrity tools.** Primary keys, unique constraints, foreign keys, `CHECK` constraints (3.3).
- **Mature transactions** across many rows and tables (3.3–3.5).

What it costs you:

- **The impedance mismatch** between a tree-shaped aggregate in code and several flat tables. A `Rental` with inspections and damage marks is one object in Rust and three tables in SQL, so you write mapping code (see [2.8](../module_2/08-repositories-persistence-ignorance.md)).
- **Schema changes are deliberate.** That is a feature (the schema documents the data) and a cost (3.6).
- **Scaling writes beyond one primary node is hard** (Module 7).

### Document

Data lives in self-contained **documents** (JSON, BSON). Related data is usually **nested inside** the document instead of joined: a rate card holds its seasonal price bands, a quote holds its line items. Schema is typically enforced when you *read* (**schema-on-read**), not when you write.

What it gives you:

- **Data locality.** If you almost always load the whole thing, one read returns everything, with no joins. Rental Operations loads a rental with its check-out inspection and damage marks every time it handles a pickup.
- **Flexible shape.** Different documents can have different fields: useful for heterogeneous data such as raw broker messages in different dialects.
- **A natural fit for aggregates.** A DDD aggregate is a unit that is loaded and saved whole ([2.4](../module_2/04-aggregates-consistency-boundaries.md)). In most document databases a write to one document is atomic, which maps neatly onto "one aggregate = one transaction". Treat that as a property to verify in the database you pick, not a law.

What it costs you:

- **Many-to-many relationships and joins are awkward.** Nesting works for "one rental has many damage marks". It fails for "a customer has many rentals and a car has many rentals": whichever side you nest into, the other side is now duplicated or referenced by id and joined *in your code*.
- **Duplication.** Denormalized copies drift. The branch name embedded in 400,000 rental documents is a problem the day a branch is renamed.
- **Whole-document read and rewrite.** Updating one field of a 200 KB document typically means reading and rewriting much more than the field.
- **Schema-on-read moves the migration problem into your application code** (see below).

### Key–value

A key maps to an opaque value. The only fast operations are `get(key)`, `put(key, value)`, `delete(key)` (and in some stores, atomic counters or expiry).

What it gives you: **very high throughput and very low latency** for the one access pattern it supports, and trivially simple horizontal scaling (partition by key, Module 7). Examples: Redis, DynamoDB used in its simplest form, a cache.

What it costs you: **no queries on the value**. "All quotes for branch 7" is a full scan unless you maintain that index yourself. You design the keys around the access patterns, and you accept that a new access pattern may mean a new data structure.

Kestrel's Quoting context keeps a **price cache**: key = `(branch, car_class, pickup_date, duration)`, value = a computed price. That is a pure key–value problem, and a cache loss is recoverable (Module 4.5).

### Wide-column

Rows are identified by a **partition key**, and within a partition the data is stored **sorted by clustering columns**. You read a partition, or a sorted slice of it, efficiently. Examples: Cassandra, Bigtable, HBase. The model usually has no joins and you design one table per query.

> **A common confusion.** "Wide-column" (Cassandra-style) is *not* the same as "column-oriented" (analytical storage such as Parquet or ClickHouse, which stores each column contiguously to scan a few columns across billions of rows). They share a word, not a design.

What it gives you: very high **write** throughput and predictable reads for queries that match the partition design, with horizontal scale built in.

What it costs you: **you must know your queries up front.** A query that doesn't fit the partition and clustering design is slow or forbidden. Cross-partition transactions and joins are generally unavailable or limited.

A Kestrel example: a daily demand forecast per `(branch, car_class)` with one row per future day: `partition = (branch, car_class)`, `clustering = forecast_date`. "Next 60 days of Compact demand at Lyon Airport" is one contiguous slice.

### Graph

Data is **nodes and edges**, both with properties. The strength is **variable-depth traversal**: "friends of friends of friends", "every supplier that transitively depends on this part".

What it gives you: queries that would need a recursive self-join, or an unknown number of joins, in SQL become one pattern.

What it costs you: a less common operational skill set, weaker support for ordinary aggregate reporting, and a *much smaller set of problems that really need it than the marketing suggests*. Kestrel's one-way network (which branches can receive a car from which others, within a driver-relocation limit) is a graph of 140 nodes. A recursive query in PostgreSQL handles it without a new database. A graph database starts to pay off when the traversals are deep, the graph is large (millions or billions of edges) and the traversal *is* the product.

---

## Relational vs document: the real trade

This section answers the first "Done when you can" line.

Kleppmann's framing in [DDIA] is the useful one: the models differ in **where the relationship lives**.

| | Relational | Document |
|---|---|---|
| Relationship | Foreign key, resolved by **join at read time** | **Nested** inside the document, or an id resolved by your code |
| One-to-many (a rental has many damage marks) | Child table with `rental_id` | Nested array. **Document wins**: one read, natural unit |
| Many-to-one (a rental refers to a branch) | Foreign key + join. **Relational wins**: branch stored once | Embed (duplicate) or reference (join in code) |
| Many-to-many (customers ↔ corporate accounts) | Join table. **Relational wins** | Arrays of ids on both sides, kept in sync by you |
| Schema | Enforced on write | Enforced on read |
| Ad-hoc query on any field | Natural | Needs an index on that field, and a join needs your code |
| Atomicity | Across rows and tables | Usually within one document |

### Where document databases shine

A document model fits when most of these are true:

1. **The data is a self-contained tree**, loaded and changed as one unit (an aggregate with true internal children).
2. **You rarely need to relate documents to each other** in queries.
3. **The shape varies** between records (different dialects, optional sections), or evolves fast.
4. **The access pattern is "fetch by id, and a few indexed fields."**

Kestrel examples where this holds: an **inspection** (check-out or check-in) with its damage marks, photos metadata and fuel and mileage readings is read and written as a whole, belongs to one rental, and is never joined across rentals in the transactional path. **Raw broker messages** in Broker Gateway (OpenTravel XML and JSON from different brokers) are stored for audit as received, with no common schema.

### Where joins make relational better

Relational wins when **the relationships are the queries**:

- Billing: "all unpaid invoices of corporate account X for rentals closed last month, with the agreed discount rate". That's invoice ↔ rental ↔ account ↔ rate agreement: four entities, joined, filtered, aggregated.
- Anything shaped as **reporting** or **cross-entity constraints**: "no two open rentals for the same car".
- Data with **many-to-many** links that must stay consistent.

**What happens when you force joins into a document store** is a failure mode worth knowing: the join moves into application code. You load the invoices, collect the rental ids, query the rentals with an `$in`-style lookup, collect account ids, and so on. This works, and it is exactly how you'd do it if the database offered no join at all. But now **you** own: the N+1 pattern risk, the consistency of what you read across several queries (there is no single snapshot unless you use a transaction), the ordering and pagination logic, and the join performance. An application-side join over ids in one batch query is an honest technique. What fails is *pretending* it is free, or writing it as a loop of single-id lookups.

Conversely, forcing a deep tree into relational tables is not a disaster: you pay mapping code and extra joins. That asymmetry is why relational is the default: its failure mode is usually mild and visible, while the document model's failure mode (a many-to-many relationship you didn't expect) appears late and is expensive.

### A numeric feel for the trade

Take Kestrel's rental history: 1.2 million rentals a year, about 6 million over five years.

- **As documents, one per rental, with inspections nested.** Loading one rental by id is one read. Suppose a document averages 8 KB: reading "this customer's last 5 rentals" is 5 documents (40 KB), fetched via a secondary index on `customer_id`.
- **As relational tables.** The same query joins `rentals` with `inspections` and `damage_marks`, or loads them in a fixed small number of queries. With the right index (3.2) it reads a handful of pages per table.

Both are fast. The difference appears when the business asks a question you did not design for: "average repair cost per car class for rentals with a damage mark on the rear bumper". In SQL that is a query. In a document store it is an aggregation over millions of documents that may need a new index, a pipeline, or an export to an analytical system. **The more unpredictable your questions, the more the relational model earns.**

---

## Schema-on-write vs schema-on-read

*Schema-on-write* (relational): the database checks every write against a declared schema. *Schema-on-read* (typical document): the database stores whatever you give it, and **the code that reads it** assumes a structure.

Kleppmann's analogy: it is like **static vs dynamic typing**. Neither is "schemaless". There is *always* an implicit schema, the one your code assumes. The question is **who enforces it, and when**.

Consequences:

- **Schema-on-read is cheap when the shape changes**: add a field, write new documents with it, and old documents lack it. No migration, no lock, no downtime.
- **But the old documents never go away.** Your code must handle every version that ever existed, forever, or you must migrate them in the background anyway (the same expand–contract work as 3.6, now in application code and without the database's help).
- **Schema-on-write is cheap when the shape is stable**: invalid data cannot enter, and every reader can trust the structure.

In Rust, an enum makes the "every version must be handled" rule visible. This snippet compiles; the `match` must cover every variant, so adding `V3` produces a compiler error in every place that reads the document and forgot it:

```rust
#[derive(Debug, PartialEq)]
pub enum RateCardDoc {
    V1 { daily_cents: u32 },
    V2 { daily_cents: u32, weekend_cents: u32 },
}

pub fn weekend_rate(doc: &RateCardDoc) -> u32 {
    match doc {
        RateCardDoc::V1 { daily_cents } => *daily_cents,
        RateCardDoc::V2 { weekend_cents, .. } => *weekend_cents,
    }
}
```

*Rust notes:* `enum` variants can carry named fields (an "enum with data"); `match` must be exhaustive; `..` ignores the remaining fields; `*daily_cents` dereferences the borrowed `&u32`.

A rule of thumb that survives contact with reality: **use schema-on-read for data you don't control (external messages, user-defined attributes) and schema-on-write for data you own and reason about** (money, rentals, reservations). Your domain's invariants are guarded in the domain model ([2.4](../module_2/04-aggregates-consistency-boundaries.md)), but the database is the **last line of defense**, and constraints cost almost nothing.

---

## Access patterns should drive the choice

Write down, before choosing anything:

| Question | Why it matters |
|---|---|
| What are the 5–10 most frequent reads, by shape? (by id, by range, by filter, by join) | Decides keys, indexes, partitioning |
| What are the writes, and how often? | Write rate decides if one node is enough |
| What is the unit of change? (one aggregate, a batch, an append) | Decides the atomicity you need |
| What must be consistent together? | Decides transaction scope (3.3–3.5) |
| How predictable are future queries? | Predictable → key–value or wide-column can win. Unpredictable → relational |
| What is the read/write ratio and latency target? | Decides caching and replicas (Modules 4, 6) |
| How long does the data live, and what shape does history take? | Decides retention, partitioning, archiving |

An example, applying the table to Kestrel's **Reservations** context:

- Reads: by reservation id (counter, customer app), by customer (history), by `(branch, class, day)` (sell-limit checks), by broker reference (idempotency, 5.x later).
- Writes: 1.2 million rentals a year is about 3,300 a day, one new rental every 26 seconds on average. Even with modifications, cancellations and a 10× peak, that stays far below one write per second.
- Unit of change: one reservation (small aggregate).
- Consistency: the sell limit per `(branch, class, day)` must never be exceeded (3.5).
- Predictability: finance and operations ask new questions constantly.

Every row says "relational". Nothing here needs a different model, so Reservations should use PostgreSQL, and picking anything exotic would be a cost without a benefit.

Now **Fleet Planning's forecast store**: written once a day for every `(branch, class, day-ahead)` combination; read by "branch + class + range of days"; the query set is fixed; old forecasts are kept to measure accuracy. With 140 branches × roughly 12 classes × a 365-day horizon, one run is about 613,000 rows, so about 224 million rows a year if you keep every daily run. (The 12 classes and 365-day horizon are assumptions for this example.) That is still within reach of a partitioned PostgreSQL table (Module 7) or time-series extensions, but it is the first place in Kestrel where a wide-column or columnar store becomes a sensible conversation. The model fits because the *access pattern is narrow and fixed*.

---

## Polyglot persistence and the model convergence

Real systems use several stores: a relational primary, a key–value cache, a search index, a warehouse. This is called **polyglot persistence**. Be honest about its price: each additional store is another system to operate, secure, back up, upgrade and learn, and data that lives in two stores must be kept in sync, which means **dual writes** (a failure mode with a name in Module 9.4).

Models also **converge**: PostgreSQL has a `jsonb` column type with indexing, so a relational table can hold a flexible document column; document databases added join-like aggregation operators and multi-document transactions. So the question is rarely "relational or document" in the abstract. It is "**what is the shape of this data, and which operations dominate?**" A hybrid is often the best answer: a relational table for the stable core, plus one `jsonb` column for the part that really is variable. A hybrid also gives up some of the guarantees of each pure model, so use it deliberately, not as a way to avoid deciding.

---

## How data-model choices fail in production

- **Choosing a document store, then discovering many-to-many.** Six months in, the "customer ↔ corporate account ↔ rental" queries are everywhere, and every one is an application-side join with its own bugs.
- **Choosing relational for an unbounded append stream** (clickstream, telemetry) and discovering at 2,000 inserts a second, 170 million rows a day, that the table, its indexes, vacuum and backups are the problem (3.7).
- **Normalizing a read path to death.** Eight joins for a screen that is read 5,000 times a minute. The fix is a read model or a cache ([2.8](../module_2/08-repositories-persistence-ignorance.md), Module 9.8), not abandoning relational.
- **Duplicated data that drifts.** The embedded `branch_name` in old documents shows the pre-rename name forever.
- **Schema-on-read without versioning.** Two years later nobody knows which of the 7 shapes of a document exist in production.
- **Letting the ORM's default decide.** An ORM generating a table per class hierarchy gives you a model you never chose.
- **Treating the model as a technology choice instead of a design choice.** The choice follows the access patterns, the invariants and the team's ability to operate it.

---

## Common misconceptions

- **"NoSQL scales, SQL doesn't."** Both can scale; they scale differently. Many NoSQL stores scale *writes* horizontally by giving up joins and multi-key transactions. A single PostgreSQL primary comfortably serves a large share of real systems (3.7).
- **"Document databases have no schema."** They have an implicit schema, enforced by your code. Missing a field in an old document is a production bug, not a database error.
- **"Relational databases can't store JSON."** PostgreSQL's `jsonb` is a first-class type with indexes. The question is whether the data *should* be unstructured.
- **"Graph databases are for any data with relationships."** Every business has relationships; foreign keys are relationships. Graphs pay off when **traversal depth is variable and central**.
- **"Normalization is always right" and "denormalization is always faster."** Normalization optimizes writes and consistency, denormalization optimizes a specific read. You choose per access pattern, and you pay the update cost of duplication.

---

## Try it (10 min)

Kestrel's **Damage Claims** context handles a claim for a rental: the claim has a status history, links to the check-out and check-in inspections, a set of repair estimates from three workshops, photos (stored elsewhere, referenced by URL), and an insurer's correspondence.

1. List the five most frequent reads and the three most frequent writes you'd expect.
2. Draw the data as a tree: which parts are always loaded together?
3. Which relationships point *outside* the claim (to the rental, the customer, the car)? Are they by id?
4. Choose a model. Write one sentence on what would make you change your mind (a specific new query or number).

---

## Apply it at work

- Pick your system's most-read entity. Write down the five queries that read it. Which one would be painful if your database had no joins, and how do you do it today?
- Find a place where you copy data from one record into another (a name, a price, an address) "for speed". What keeps the copies in sync? What happens when it fails?
- If your production database is a document store: list your application-side joins (loops of lookups, or `$in` batches). Which are batched and which run one query per id? What does that cost at peak?

---

## Self-test

**1. Explain where document databases shine and where joins make relational models better.**

<details>
<summary>Model answer</summary>

Documents shine when the data is a self-contained tree that's loaded and changed as a unit (an aggregate with children), when relationships between documents are rare in queries, when the shape varies, and when single-document atomicity is all the transactionality you need. Locality means one read returns everything with no joins. Relational wins when relationships are the queries: many-to-one and many-to-many links, ad-hoc reporting across entities, cross-entity constraints and multi-row transactions. In a document store those joins move into application code, where you own batching, consistency across several reads and performance. The asymmetry: forcing a tree into tables costs mapping code, while forcing a graph of relationships into documents costs correctness and effort that show up late.

</details>

**2. *Practice:* Choose a data model for three different capstone contexts and justify each.**

<details>
<summary>What a good answer contains</summary>

- Three contexts from *your* Capstone 1, with deliberately different workloads (not three variations of "orders").
- For each context: the main reads and writes, the unit of change, the consistency it needs, and how predictable future queries are, *before* naming a model.
- A named model per context with at least one trade-off you accept (what you give up) and a numeric or concrete trigger that would make you reconsider.
- At least one context where the answer is "relational, because the questions are unpredictable", and an honest check of whether any context really needs something else.
- A sentence on whether any context mixes models (for example a `jsonb` column) and why.
- No technology chosen for fashion; "PostgreSQL for all three" is acceptable if each justification is real.

</details>

**3. What does "schema-on-read" actually mean, and why isn't "schemaless" accurate?**

<details>
<summary>Model answer</summary>

Schema-on-read means the database does not validate structure at write time. The code that reads a document assumes a structure and handles variation. There is always a schema, the implicit one in the reading code, so "schemaless" is wrong. The practical effect is that changes are cheap to introduce (no migration) but old shapes stay forever, so every reader must handle every historic version or you must run a background migration yourself.

</details>

**4. A colleague proposes storing each rental as one document with the customer's name, branch name and car details embedded. What goes wrong, and what would you keep embedded?**

<details>
<summary>Model answer</summary>

Embedding facts that belong to other entities duplicates them: when a customer changes name or a branch is renamed, millions of old documents hold stale copies, and you must decide per field whether a copy is a historical snapshot (the car's plate at the time of rental, which should *not* change) or a reference that should follow the source. Keep embedded what is part of the rental itself and what is deliberately a snapshot (inspection, damage marks, agreed price); reference by id what has its own lifecycle (customer, branch, car).

</details>

---

## Go deeper

- [DDIA] Kleppmann, the chapter *Data Models and Query Languages* (relational vs document, the impedance mismatch, schema-on-read vs schema-on-write, graph models). *Why:* the clearest comparison of the models, and the source of the "where does the relationship live" framing. Check the table of contents of your edition for the chapter number; it differs between editions.
- [DDIA] Kleppmann, the introduction chapter on reliability, scalability and maintainability. *Optional:* it frames why data model choice is also an operability choice, and you will use it in 3.7.
- [MF] martinfowler.com on polyglot persistence and aggregate-oriented databases. *Optional:* Fowler's argument that aggregates map to key–value and document stores. I have not fetched the current pages; search the site for the titles.
- PostgreSQL documentation, the chapter on JSON types. *Optional:* what `jsonb` and its indexes offer, useful for the hybrid design.
