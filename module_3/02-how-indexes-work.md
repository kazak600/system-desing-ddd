# 3.2 How indexes work

> Module 3 · 50 min · Previous: [3.1 Data models and their trade-offs](01-data-models-and-trade-offs.md) · Next: [3.3 Transactions and ACID](03-transactions-and-acid.md)

## Done when you can

- Explain why an index on `(customer_id, created_at)` helps one query and not another.
- Read a PostgreSQL `EXPLAIN ANALYZE` output and point out a sequential scan and its cause.
- Explain why adding indexes slows down writes.

---

## What an index is

An **index** is a separate, redundant data structure that keeps a copy of some columns **in sorted order**, each entry pointing back to the row in the table. The table itself is not sorted (in PostgreSQL it is a "heap" of rows in insertion order, roughly). The index exists so that the database can find rows **without reading all of them**.

The mental model: a table is a book, an index is the alphabetical index at the back. The index costs paper (storage), must be rewritten whenever the book changes (write cost), and is useless if you look for something it isn't sorted by.

Three consequences to keep in mind for the whole chapter:

1. **An index is a trade**: faster reads of some queries, in exchange for storage and slower writes (third "Done when you can" line).
2. **An index only helps queries that match its sort order.** That is the first line.
3. **The database chooses whether to use it**, based on estimated cost. Your job is to give it a good option and then *check the plan*.

---

## The B-tree, at the level you need

The default index type in PostgreSQL, MySQL/InnoDB and most relational databases is a **B-tree** (strictly a B+tree variant). Internals are Module 11; the shape you need now:

```
                      [ root: 1 page ]
                     /       |        \
          [ internal pages: ~hundreds of children each ]
          /            |             \
   [leaf]<->[leaf]<->[leaf]<->[leaf]<->[leaf]     leaves are linked in sorted order
   (key, row pointer) entries, sorted
```

- Data is stored in **pages** (PostgreSQL: 8 KB). A page holds hundreds of entries, so the tree is **shallow and wide**. An index over 1.2 million rows is typically 3 levels deep; over a billion, 4 or 5. A lookup reads one page per level: **3–4 page reads** instead of scanning the table's thousands of pages.
- Entries are **sorted**, so the database can jump to the first matching entry (descend the tree) and then **walk the linked leaves** to read a whole range in order. That gives you equality lookups, range scans (`BETWEEN`, `>`), and `ORDER BY` for free.
- Lookup is logarithmic (O(log n)) in the number of rows with a very large base, so it barely grows as the table grows. A sequential scan is linear (O(n)).

Other index types exist (hash, GIN for JSONB and full-text, GiST, BRIN for huge naturally ordered tables). B-tree answers 90% of questions; start there.

*InnoDB note (Fleetman runs on MySQL in this module's running example):* InnoDB stores the table itself as a B-tree ordered by the primary key (a "clustered index"), and every secondary index entry stores the **primary key value** instead of a row pointer. So a wide primary key makes every secondary index bigger, and a lookup through a secondary index does a second tree descent through the primary key. PostgreSQL's heap table is separate from all indexes. Same idea, different cost profile.

---

## Why `(customer_id, created_at)` helps one query and not another

This section answers the first "Done when you can" line.

A composite (multi-column) index is sorted by the **first column**, and within equal first-column values by the **second**, and so on, like a phone book sorted by last name, then first name. Use Use The Index, Luke's analogy: you can find all the "Novak"s, and all "Novak, Anna"s, but you cannot find all the "Anna"s without reading the whole book.

Kestrel's `rentals` table. I created it with 1.2 million rows (one year of Kestrel rentals) in a PostgreSQL 15 test database, and ran everything below.

```sql
create index idx_cust_created on rentals (customer_id, created_at);
```

**Query A: the customer's latest five rentals** (the "my rentals" screen):

```sql
select * from rentals where customer_id = 4242 order by created_at desc limit 5;
```

**Query B: everything created in the last day** (an ops dashboard):

```sql
select * from rentals where created_at > now() - interval '1 day';
```

Results (real output, trimmed):

```
-- Query A, before the index
 Limit  (cost=18162.03..18162.50 rows=4 width=36) (actual time=13.114..14.018 rows=5 loops=1)
   ->  Gather Merge ...
         ->  Sort  (...)  Sort Key: created_at DESC
               ->  Parallel Seq Scan on rentals  (cost=0.00..17162.00 rows=2 width=36)
                                                 (actual time=4.454..11.919 rows=2 loops=3)
                     Filter: (customer_id = 4242)
                     Rows Removed by Filter: 399998
 Execution Time: 14.035 ms

-- Query A, after the index
 Limit  (cost=0.43..24.51 rows=5 width=36) (actual time=0.009..0.013 rows=5 loops=1)
   ->  Index Scan Backward using idx_cust_created on rentals
         Index Cond: (customer_id = 4242)
 Execution Time: 0.018 ms

-- Query B, with the same index in place
 Gather  (cost=1000.00..20818.80 rows=1568 ...) (actual time=0.129..47.072 rows=1621 loops=1)
   ->  Parallel Seq Scan on rentals  (...)
         Filter: (created_at > (now() - '1 day'::interval))
         Rows Removed by Filter: 399460
 Execution Time: 47.101 ms
```

Why:

- **Query A uses the index three ways.** (1) `customer_id = 4242` is an equality on the **leading** column, so the database descends straight to the first entry for customer 4242. (2) All entries for that customer are adjacent and **already sorted by `created_at`**, so `ORDER BY created_at DESC` needs no sort step (the plan has `Index Scan Backward`, not `Sort`). (3) `LIMIT 5` lets it stop after reading five entries. That is 3–4 page reads for the descent plus a few leaf entries, then 5 heap fetches: 0.018 ms instead of 14 ms.
- **Query B filters on the second column only.** In the index, `created_at` values are sorted *within* each customer, not globally. The entries that match are scattered across the whole index, so the index cannot narrow the search, and the planner falls back to a scan of the table. (Newer PostgreSQL versions can sometimes do a "skip scan" when the leading column has few distinct values. Check your version; with 300,000 distinct customers it would not help here.)

The general rules, which Use The Index, Luke and the PostgreSQL documentation on multicolumn indexes both support:

1. A multicolumn B-tree is most efficient with conditions on its **leading columns**. Equality on leading columns plus a range on the first column without an equality condition limits the portion of the index that is scanned.
2. **Order the columns: equality columns first, then the range or sort column.** `(customer_id, created_at)` supports `customer_id = ? AND created_at > ?` and `customer_id = ? ORDER BY created_at`. `(created_at, customer_id)` would support the range, but not the "customer's rentals" query efficiently.
3. The index also serves queries on a **prefix**: `WHERE customer_id = ?` alone works with this index. You don't need a separate single-column index on `customer_id`. This is a frequent waste: an index on `(a, b)` makes a separate index on `(a)` redundant.
4. If you need Query B, that is a **different index**: `(created_at)` (or a partial index, see below). Don't contort the first one.

A Rust illustration of the same idea. A `BTreeMap` keyed by the tuple `(customer_id, created_at)` behaves like the index: tuple comparison sorts by the first element, then the second.

```rust
use std::collections::BTreeMap;

pub type CustomerId = u32;
pub type CreatedAt = u64;

pub struct Index {
    entries: BTreeMap<(CustomerId, CreatedAt), u64>, // key -> rental id
}

impl Index {
    // One contiguous slice of the sorted keys: cheap, and already in order.
    pub fn latest_for_customer(&self, c: CustomerId, n: usize) -> Vec<u64> {
        self.entries.range((c, 0)..=(c, u64::MAX)).rev().take(n).map(|(_, r)| *r).collect()
    }

    // created_at is not the leading part of the key: every entry must be visited.
    pub fn created_after(&self, t: CreatedAt) -> Vec<u64> {
        self.entries.iter().filter(|((_, ts), _)| *ts > t).map(|(_, r)| *r).collect()
    }
}
```

*Rust notes:* the key is a tuple, and tuples compare lexicographically. `range(a..=b)` walks only the matching slice, `.rev()` iterates backward, and `take(n)` stops early, the same three tricks the database plan used. This snippet compiled and its test passed (the struct's `new` and `insert` are omitted).

---

## The other kinds of index tricks

### Selectivity

**Selectivity** is the fraction of rows a condition matches. An index pays off when the condition is **selective**: `customer_id = 4242` matches about 4 rows of 1.2 million (0.0003%). A condition on `status` matches 12–50% of the table.

I created an index on `status` (five values) and ran `count(*) where status = 'Reserved'`, which matches about 150,000 rows (12.5%). The planner used a **Bitmap Index Scan**, then visited about 4,765 heap pages. For a condition matching 40% of the table, it will ignore the index entirely and scan the table, and that is *correct*: reading 40% of the rows via an index means random page access that is worse than one sequential pass. **A "seq scan" is not automatically a bug.** The question is whether the query wanted a few rows or most of them.

Selectivity also explains why **low-cardinality columns** (booleans, status enums) make poor standalone indexes, and why they are useful as a *trailing* column in a composite index, or in a **partial index**:

```sql
-- Index only the rows the hot query needs. Small, cheap to maintain.
create index idx_open_rentals on rentals (car_id) where status in ('Reserved', 'PickedUp');
```

At Kestrel, assuming an average rental of 4 days, about 1.2M × 4 / 365 ≈ 13,000 rentals are open at any time, which is a fraction of a percent of a five-year table. "Which open rental has this car?" runs on every pickup and return. The partial index covers only those rows, and a **unique** partial index can also enforce a business rule: "a car has at most one open rental" (3.3).

### Covering indexes and index-only scans

If every column the query needs is **in the index**, the database never visits the table. PostgreSQL calls this an **index-only scan**. You can add non-key columns with `INCLUDE`:

```sql
create index idx_cov on rentals (customer_id, created_at) include (total_cents);
select created_at, total_cents from rentals where customer_id between 100 and 400;
```

Real output, after `VACUUM`:

```
 Index Only Scan using idx_cov on rentals (cost=0.43..47.85 rows=1171 width=12)
                                          (actual time=0.006..0.063 rows=1221 loops=1)
   Index Cond: ((customer_id >= 100) AND (customer_id <= 400))
   Heap Fetches: 0
   Buffers: shared hit=3 read=7
```

`Heap Fetches: 0` means no trip to the table. Two caveats the PostgreSQL docs state: the query may reference **only** indexed columns, and PostgreSQL needs the **visibility map** (a per-page bit saying "all rows here are visible to everyone") to skip the heap, so index-only scans work well only on tables that are vacuumed and mostly not churning. A wide `INCLUDE` list bloats the index.

### What breaks index use

Common reasons a perfectly good index is ignored:

| Cause | Example | Fix |
|---|---|---|
| Function on the column | `where date(created_at) = '2026-12-01'` | Rewrite as a range, or create an expression index |
| Type mismatch / implicit cast | comparing a `text` column to a number | Match the types |
| Leading wildcard | `where plate like '%123'` | A different index type (trigram), or a different design |
| Wrong column order | the query B case above | A second index shaped for it |
| Low selectivity | `where status = 'Reserved'` | Often correct to scan; or a partial index |
| Stale statistics | The table changed a lot and `ANALYZE` hasn't run | `ANALYZE` (autovacuum usually does this) |
| `OR` across different columns | `where a = 1 or b = 2` | Two indexes (bitmap OR), or `UNION` |
| Table too small | 200 rows | A seq scan really is faster; don't "fix" it |

---

## Reading an `EXPLAIN ANALYZE`

This section answers the second "Done when you can" line.

`EXPLAIN` shows the plan the planner *chose* with **estimates**. `EXPLAIN ANALYZE` also **executes the query** and adds **actual** numbers. Important: it really runs the statement. For an `UPDATE` or `DELETE`, wrap it in a transaction you roll back:

```sql
begin;
explain analyze update rentals set status = 'Closed' where id = 17;
rollback;
```

Read a plan **from the innermost, most-indented node outward**; each node passes rows to its parent. For each node:

```
Parallel Seq Scan on rentals  (cost=0.00..17162.00 rows=2 width=36) (actual time=4.454..11.919 rows=2 loops=3)
   Filter: (customer_id = 4242)
   Rows Removed by Filter: 399998
```

| Field | Meaning |
|---|---|
| `cost=a..b` | The planner's estimate in arbitrary units: `a` is the cost to produce the first row, `b` the cost to produce all rows. Not milliseconds. Use it only to compare plans for the same query |
| `rows=2` (estimated) | The planner's guess of rows this node emits |
| `actual time=a..b` | Real milliseconds: time to the first row, and to the last row. **Per loop** |
| `rows=2` (actual) | Real rows. **Compare to the estimate.** A gap of 100× means bad statistics and probably a bad plan |
| `loops=3` | How many times the node ran (here, three parallel participants). Multiply per-loop times and rows by `loops` for totals |
| `Rows Removed by Filter` | Rows read and thrown away. A big number next to a tiny `rows=` is the signature of **a scan that should have been an index lookup**: here about 400,000 rows read per participant to keep 2 |
| `Buffers: shared hit=… read=…` (with `EXPLAIN (ANALYZE, BUFFERS)`) | Pages found in cache (`hit`) and pages fetched from outside the cache (`read`). I/O is usually the real cost |
| `Execution Time` | Total, excluding planning (`Planning Time` is separate) |

**Pointing out a sequential scan and its cause**: look for `Seq Scan` (or `Parallel Seq Scan`) with a `Filter:` line and a large `Rows Removed by Filter`. Then ask which cause from the table above applies. In the Query A plan before the index, the cause is **no usable index**: nothing was sorted by `customer_id`. In the Query B plan the cause is **a wrong column order**: the index exists but can't narrow the search on its second column.

The shapes to recognize:

- **Seq Scan**: read the whole table, apply a filter. Fine for small tables or when most rows match.
- **Index Scan**: descend the index, fetch each matching row from the table. Good for few rows.
- **Index Only Scan**: all data from the index; look at `Heap Fetches`.
- **Bitmap Index Scan + Bitmap Heap Scan**: collect matching row locations from the index, sort them by physical position, and read the table pages in order. The middle ground for "too many rows for an Index Scan, too few for a Seq Scan".
- **Sort** (with `Sort Method: external merge Disk: …`): sorted outside the index. A `Sort` on a big input that spilled to disk is a frequent hidden cost.
- **Nested Loop / Hash Join / Merge Join**: join strategies. A Nested Loop with a large `loops=` count on the inner side can mean the inner lookup runs millions of times.

A habit: **look at the biggest `actual time` that isn't just a parent waiting on its children**, then at estimated-vs-actual rows below it.

---

## Why indexes slow down writes

This section answers the third "Done when you can" line.

Every index is a sorted structure that must stay sorted and consistent with the table. When you `INSERT` a row, the database writes the row **and one entry into every index** on that table. Each index insert means descending the tree, finding the right leaf page, possibly **splitting** a full page (writing two pages and updating the parent), and writing the change to the **write-ahead log** (3.3, Module 11.2) so a crash cannot corrupt the tree. An `UPDATE` that changes an indexed column removes and re-inserts entries in those indexes. A `DELETE` marks entries dead, to be cleaned up later by vacuum.

A bulk-insert experiment on the test database: copy all 1.2 million rows into an empty table with different numbers of indexes (my laptop; the absolute numbers don't matter, the ratios do):

| Indexes on the target table | Time to insert 1.2M rows |
|---|---|
| 0 | 1.3 s |
| 1 | 2.3 s |
| 3 | 5.2 s |
| 5 | 8.7 s |

Five indexes made the same insert about **6.7× slower**. Each index also costs disk and cache: the index on `(customer_id, created_at)` was **36 MB for an 85 MB table**, and the primary key index 26 MB, so two indexes were already about 70% of the table's size. Indexes compete with table data for memory; a table whose indexes don't fit in RAM turns each insert into random disk I/O.

Further write-side effects:

- **Updates**: PostgreSQL can do a cheap "HOT" (heap-only tuple) update when no indexed column changes and the page has space. Updating an indexed column forfeits that optimization and touches every affected index. A frequently updated column (`status`, a counter) therefore makes a bad index key.
- **Lock and latch contention**: many concurrent inserts hit the same right-most leaf page of an index on an ever-growing column (`created_at`, a serial id). This is a known hot spot at very high insert rates (Module 11).
- **Vacuum and bloat**: dead index entries must be cleaned; heavily churned indexes get bloated and slow.

**The decision rule:** an index is justified by a **query you can name, that runs often enough or must be fast enough** to repay its cost on every write. Indexes added "just in case", or one per column, are a tax on every write with no payoff. Audit them: PostgreSQL's `pg_stat_user_indexes.idx_scan` tells you which indexes have never been used since statistics were last reset.

---

## How indexes fail in production

- **The index added at 3 am, built without `CONCURRENTLY`.** A plain `CREATE INDEX` blocks writes to the table while it builds (3.6).
- **A new query ships without its index.** It passes tests on 1,000 rows and takes 40 seconds on 100 million.
- **Too many indexes**: writes slow down, disk fills, and memory is spent on indexes nobody reads.
- **Redundant indexes**: `(a)` and `(a, b)` both exist.
- **Planner changes its mind.** A plan that was an Index Scan becomes a Seq Scan after the data distribution shifts or statistics change. Without monitoring of query latency, the first signal is an outage.
- **Parameter-dependent plans.** One customer has 2 rentals, a corporate account has 400,000. The same query with different parameters wants different plans.
- **Indexes on a column that is ordered by insertion** (timestamps, UUIDv1) are friendly to the tree (appends at the right edge). Random UUIDs (v4) scatter inserts across the whole index, hurting cache locality: a reason to prefer time-ordered ids for big tables.
- **Trusting `EXPLAIN` without `ANALYZE`**: the estimate was off by 1000×, and you couldn't see it.

---

## Common misconceptions

- **"An index on every column I filter by makes everything fast."** Each is a separate structure. A query on two columns usually wants *one* composite index, in the right order.
- **"If there's an index and the planner ignores it, the planner is broken."** Usually the condition isn't selective, the order is wrong, a function wraps the column, or the table is small. Read the plan; don't force it.
- **"A sequential scan is always bad."** On a small table or a query touching most rows it is the fastest plan.
- **"Indexes only cost disk space."** The bigger cost is write time and cache pressure.
- **"Primary key = clustered everywhere."** In InnoDB the table *is* ordered by primary key. In PostgreSQL it isn't, and a primary key is just a unique index.
- **"Column order doesn't matter because the database is smart."** It matters more than almost anything else about a composite index.

---

## Try it (10 min)

Kestrel's `reservations` table has columns `(id, branch_id, car_class, pickup_date, status, customer_id, created_at)`. Three queries run all day:

- Q1: `where branch_id = ? and car_class = ? and pickup_date = ?` (sell-limit checks)
- Q2: `where customer_id = ? order by created_at desc limit 10`
- Q3: `where pickup_date = current_date and status = 'Confirmed'` (the morning pickup list for all branches)

1. Propose the smallest set of indexes that serves all three. Give the column order and the reason for it.
2. For Q3, would a partial index help? What would you put in its `WHERE`?
3. The reservations table gets 3,300 new rows a day and a lot of status updates. Which of your indexes is the most expensive to maintain, and why?
4. You run `EXPLAIN ANALYZE` on Q2 and see `Rows Removed by Filter: 5,000,000` on a `Seq Scan`. What are your two first hypotheses?

---

## Apply it at work

- Take your slowest endpoint. Find the query behind it and run `EXPLAIN (ANALYZE, BUFFERS)` (or your database's equivalent). Is there a scan that reads far more rows than it returns?
- List the indexes on your busiest write table. For each, name the query that needs it. Any with no name are candidates to drop (check usage statistics first).
- Find one composite index in your system. Write the three queries it serves and the one it does not.

---

## Self-test

**1. Why does an index on `(customer_id, created_at)` help the query `WHERE customer_id = ? ORDER BY created_at DESC LIMIT 5` but not `WHERE created_at > ?`?**

<details>
<summary>Model answer</summary>

The index is sorted by `customer_id` first and by `created_at` only within one customer. For the first query, equality on the leading column lets the database jump to the customer's entries, which are adjacent and already ordered by `created_at`, so no sort is needed and `LIMIT 5` stops after five entries. For the second query the matching `created_at` entries are scattered across every customer's section of the index, so the index cannot narrow the search and the planner scans the table (a different index on `created_at` is needed).

</details>

**2. Look at this plan fragment: `Seq Scan on rentals (cost=0.00..21662.00 rows=3 width=36) (actual time=0.1..95.2 rows=3 loops=1)`, `Filter: (customer_id = 4242)`, `Rows Removed by Filter: 1199997`. What is happening and what is the likely cause?**

<details>
<summary>Model answer</summary>

The database read the whole table, about 1.2 million rows, to return 3, so the filter is doing the work an index should do. The usual cause is that there is no index with `customer_id` as a leading column. Other possibilities to rule out: a function or cast on the column that makes an existing index unusable, a type mismatch, or stale statistics making the planner think the condition matches many rows (compare the estimated `rows=3` with the actual: here they agree, so statistics are fine and a missing or unusable index is most likely).

</details>

**3. Why does adding indexes slow down writes?**

<details>
<summary>Model answer</summary>

Every insert writes the row plus one entry in each index, each needing a tree descent, possible page splits and a write-ahead-log record. Updates to indexed columns remove and re-insert entries and prevent cheap heap-only updates. Deletes leave dead entries for vacuum. In a bulk-insert test, going from no indexes to five made inserts about 6.7× slower, and indexes also consume disk and cache that table data needs. An index should be justified by a specific query that repays this cost on every write.

</details>

**4. When is a sequential scan the right plan?**

<details>
<summary>Model answer</summary>

When the table is small, or the query needs a large fraction of the rows. Reading most of the table through an index means many random page accesses, which is slower than one sequential pass. The sign of a *wrong* sequential scan is a large `Rows Removed by Filter` next to a tiny number of returned rows.

</details>

**5. *Practice:* Create the `rentals`-like table in a local PostgreSQL with a million generated rows, and run Queries A and B from this chapter with and without your indexes. Record the plans and times in your notes.**

<details>
<summary>What a good answer contains</summary>

- The generated data's distribution is stated (how many distinct customers, how dates are spread), because plans depend on it.
- `ANALYZE` was run after loading and after creating indexes.
- For each query: the plan node types before and after, `Rows Removed by Filter`, execution time, and one sentence naming the cause of any seq scan.
- At least one experiment where the index is *ignored* and an explanation (selectivity, column order or a function on the column).
- A measured write cost: insert time with and without the index.

</details>

---

## Go deeper

- "Use The Index, Luke" (use-the-index-luke.com): the chapters *Anatomy of an Index* and *The Where Clause*, especially the part on concatenated indexes ("the right column order in multi-column indexes"). *Why:* the clearest free explanation of why order matters; the chapter *Insert, Delete and Update* covers the write cost. Examples are vendor-neutral with PostgreSQL notes.
- PostgreSQL documentation, *Using EXPLAIN* (performance tips chapter). *Why:* every field of the plan output explained with examples, including the `ANALYZE` caveat above.
- PostgreSQL documentation, *Multicolumn Indexes* and *Index-Only Scans and Covering Indexes*. *Why:* the precise rules for which conditions limit the scanned part of the index, and the visibility-map caveat.
- [DBI] Petrov, the chapters on B-trees. *Optional (Module 11 covers this properly):* page splits, the cost model behind "writes slow down".
