# 3.4 Isolation levels and anomalies

> Module 3 · 60 min · Previous: [3.3 Transactions and ACID](03-transactions-and-acid.md) · Next: [3.5 Concurrency control in practice](05-concurrency-control-in-practice.md)

## Done when you can

- Describe each anomaly with a concrete example.
- Explain write skew with the "doctors on call" example and why snapshot isolation does not prevent it.
- Say which isolation level your production database at work uses and what that means for your code.

---

## Why this is the most important chapter of the module

Most application developers know "transactions are ACID" and stop there. Then production produces a bug that appears once a week, only under load, that nobody can reproduce, and that corrupts a number. A large share of such bugs are **isolation anomalies**: two transactions, each correct alone, interleaved in a way the developer never imagined.

This chapter has four parts: the anomalies (with an example each); the isolation levels and how real databases implement them (MVCC); the two anomalies that fool people (lost update and write skew); and a decision guide. Every demonstration below was run on PostgreSQL 15.19 with two `psql` sessions, so the outputs are real.

---

## The anomalies

An **anomaly** is a result that couldn't happen if transactions ran one at a time. The names come from the SQL standard and from the literature; Kleppmann's chapter in [DDIA] is the most readable catalogue. The first line of "Done when you can" asks you to describe each with a concrete example: the ones below use Kestrel.

### 1. Dirty read

Transaction T1 reads data that T2 **has written but not committed**. If T2 then rolls back, T1 acted on data that never existed.

> A counter agent's screen shows "reservation R-77 confirmed" because another process wrote the status, did not yet commit, and then failed the deposit check and rolled back. The agent hands over keys for a reservation that doesn't exist.

Almost no mainstream database allows dirty reads in practice. PostgreSQL does not allow them at any level: its Read Uncommitted mode behaves like Read Committed (the PostgreSQL docs say so).

A close relative is the **dirty write**: T2 overwrites a value T1 has written but not committed. Every database prevents it with row locks, so it only matters in the sense that it's the reason writes to the same row wait for each other.

### 2. Non-repeatable read (read skew)

T1 reads the same row twice and gets **different values**, because T2 committed a change in between.

> Final-invoice generation reads the rental's `total_cents` to compute tax, and 40 ms later reads it again to print the total. In between, a damage claim adds a charge. The tax is computed on the old total and the invoice prints the new one. Invoice says 118.20, lines add up to 123.70.

The bigger form, **read skew**: T1 reads **two different rows** that are consistent *together*, but sees one before T2's commit and the other after. A classic example is a backup or analytics query running over several minutes that sees half of a transfer. Long reads (reports, backups, exports) need a **consistent snapshot**.

### 3. Phantom read

T1 runs a query with a condition ("rows matching X"), T2 **inserts or deletes a row that matches**, T1 runs the query again and sees a different set of rows.

> The agent checks "how many rentals are open for car AB-123-CD?" and gets 0. Meanwhile another counter inserts a new open rental for that car. The first agent then inserts its own, believing the car was free. Two open rentals for one car.

The difference from a non-repeatable read: not a row that changed, but **rows that appear or disappear from a result set**. This also reveals why you cannot fix it by locking the rows you read: **the row that matters doesn't exist yet**, so there is nothing to lock (3.5).

### 4. Lost update

Two transactions read the same value, each computes a new one, and the second write **overwrites the first without incorporating it**.

> The sell limit for Lyon Airport / Compact / 1 December has `sold = 10`, `cap = 11`. Two web requests each read 10, each add one, each write 11. Two customers hold a reservation; the counter says one was sold. The limit is exceeded by one *and* the data lies about it.

I ran this on PostgreSQL with the default Read Committed. The first session read `sold`, slept one second, wrote `sold + 1`; the second session read and wrote in between:

```
sold after two sales (started at 10): 11        -- should be 12. One sale vanished.
```

This is the **read-modify-write cycle** done in the application: `let sold = load(); save(sold + 1)`. It is the single most common concurrency bug in business applications.

### 5. Write skew

Two transactions **read the same set of rows**, each then **writes a different row** based on what it read, and together they violate an invariant that neither alone would. It is a generalization of the lost update: the writes don't collide, but the *decisions* do. It gets its own section below.

### 6. Serialization anomaly (the umbrella)

The PostgreSQL documentation defines it as: the result of successfully committing a group of transactions is inconsistent with all possible orderings of running those transactions one at a time. Write skew and phantoms involving writes are examples. A level that prevents all of them is **serializable**.

---

## Isolation levels

The SQL standard defines four levels by which of three anomalies (dirty read, non-repeatable read, phantom) they permit. Berenson et al. ("A Critique of ANSI SQL Isolation Levels", 1995) showed that this definition is incomplete and ambiguous, and that real systems offer **snapshot isolation**, which the standard's table doesn't describe. The practical lesson: **the names on the label don't tell you the guarantees; the vendor's documentation does**.

The standard's table, with PostgreSQL's actual behavior (from the PostgreSQL docs, Table "Transaction Isolation Levels"), plus the two anomalies the standard forgot:

| Level | Dirty read | Non-repeatable read | Phantom read | Lost update (read-modify-write in app) | Write skew |
|---|---|---|---|---|---|
| Read Uncommitted | not in PG (acts as RC) | possible | possible | possible | possible |
| **Read Committed** (PG default) | no | possible | possible | **possible** | possible |
| **Repeatable Read** (PG: snapshot isolation) | no | no | **no in PG** (standard allows) | **detected, transaction aborts** | **possible** |
| **Serializable** (PG: SSI) | no | no | no | detected | **detected, transaction aborts** |

(The last two columns are from the experiments below, not from the standard.)

### How it's implemented: MVCC

Most modern databases (PostgreSQL, MySQL/InnoDB and Oracle among them) use **multi-version concurrency control**. A write doesn't overwrite a row. It creates a **new version**; old versions stay until no running transaction needs them. Each transaction reads from a **snapshot**: the versions that were committed at a certain moment. The key slogan: **readers don't block writers and writers don't block readers.** A long report doesn't stop pickups.

What differs between the levels is **when the snapshot is taken**:

- **Read Committed**: a new snapshot **for every statement**. Each statement sees everything committed before *it* started. Within one transaction, two statements can see different data.
- **Repeatable Read** (snapshot isolation): one snapshot **for the whole transaction**, taken at its first statement. Everything it reads is as of that moment. Phantoms and non-repeatable reads cannot occur for plain reads.
- **Serializable**: snapshot isolation plus extra tracking that **detects dangerous patterns** and aborts one of the transactions.

### Read Committed in detail

This is what you run with in PostgreSQL unless you say otherwise.

- Each statement sees committed data as of its start. No dirty reads.
- **Write behavior**: an `UPDATE` or `SELECT … FOR UPDATE` that finds its target row **being modified by another transaction waits**. If the other commits, the waiting statement **re-evaluates its `WHERE` condition against the new version** and proceeds if it still matches (the PostgreSQL docs, section on Read Committed). This re-check is what makes `UPDATE sell_limit SET sold = sold + 1 WHERE sold < cap` safe (3.5). I ran it with `cap = 11`, `sold = 10`: session 1 incremented and held its transaction open; session 2's identical `UPDATE` waited, then, after commit, found `sold < cap` false and printed `UPDATE 0`. No oversell, no lost update, and no error.
- **But anything you computed in the application from an earlier `SELECT` is stale.** The re-check only applies to the SQL statement's own `WHERE`. That is the lost-update demo above.

### Repeatable Read (snapshot isolation) in detail

- One snapshot per transaction; stable reads; no phantoms in PostgreSQL's implementation.
- **First-updater-wins**: if the transaction tries to update a row that another transaction **changed and committed after our snapshot**, PostgreSQL aborts with:

```
ERROR:  could not serialize access due to concurrent update       (SQLSTATE 40001)
```

I ran the lost-update scenario at Repeatable Read: session 1 read `sold = 10`, slept; session 2 did `UPDATE … SET sold = sold + 1` and committed; session 1's later `UPDATE` got exactly that error, and the table ended at 11, consistent with exactly one successful sale. The database **detected the lost update and refused it**. Your code must catch SQLSTATE `40001` and **retry the whole transaction** (reload, re-decide).

- **MySQL InnoDB differs.** Its default level is Repeatable Read too (MySQL docs: "The default isolation level for InnoDB is REPEATABLE READ"), but the implementation is not the same as PostgreSQL's. Plain `SELECT`s read from the transaction's snapshot ("consistent read"), whereas `UPDATE`, `DELETE` and `SELECT … FOR UPDATE` see the **latest committed data** (a "current read"), and the MySQL manual warns against mixing the two kinds in one transaction. InnoDB uses **gap and next-key locks** on locking reads and writes over a range, to block inserts into the gap and prevent phantoms for those statements. The consequence that matters: a read-modify-write cycle done in application code (read `sold`, write `sold + 1`) is, to my understanding, **not detected as a conflict** by InnoDB, unlike in PostgreSQL's Repeatable Read, so the lost update from above can still occur. Verify on your version before relying on it. The practical rule: **never assume "Repeatable Read" means the same thing on two databases.**

### Serializable in detail

PostgreSQL's Serializable is **Serializable Snapshot Isolation (SSI)**. It runs like snapshot isolation but also tracks read-write dependencies between concurrent transactions. When it finds a cycle that could produce a non-serializable result, it **aborts one transaction** with:

```
ERROR:  could not serialize access due to read/write dependencies among transactions   (SQLSTATE 40001)
HINT:  The transaction might succeed if retried.
```

It is **optimistic**: nothing blocks (the PostgreSQL docs note that its predicate locks don't cause blocking and so cannot cause deadlocks), but some transactions fail and must be retried. The documentation says applications must be prepared to retry transactions due to serialization failures. Costs: extra memory and CPU for tracking, and a **false-positive** abort rate (aborts of transactions that would have been fine). MySQL's Serializable instead turns plain reads into locking reads, so it **blocks** where PostgreSQL aborts. Other approaches exist: **actual serial execution** (single-threaded engines such as Redis, VoltDB) and **two-phase locking** (the traditional pessimistic approach, with its deadlocks and blocking). [DDIA] compares all three.

**The rule for retrying (it's a contract)**: if you use Repeatable Read or Serializable, your code must wrap the transaction in a retry loop that handles `40001` (and, at any level, `40P01` deadlock). Without it, you've swapped silent data corruption for loud random errors. The retry must re-run the **entire transaction from the reads**, not just the failed statement. See the retry helper in 3.5.

---

## Write skew: the doctors on call

This section answers the second "Done when you can" line.

### The canonical example

A hospital requires **at least one doctor on call** at all times. Alice and Bob are both on call. Both feel unwell and click "go off call" at the same moment. Each transaction does:

```
1. count doctors on call            -- sees 2
2. if count >= 2: set me off call   -- safe, apparently
```

Under **snapshot isolation**, each transaction reads from its own snapshot, where both are on call. Each sees count = 2, each safely marks only **its own row**. The two writes touch **different rows**, so there is **no write–write conflict** for the database to detect. Both commit. Nobody is on call.

### Why snapshot isolation doesn't prevent it

Snapshot isolation (PostgreSQL Repeatable Read) prevents conflicts between **writes to the same row** (first-updater-wins). Write skew isn't that. The conflict is between a **read** (the count, which depends on both rows) and a **write** (the other doctor's update that invalidates the read). Plain snapshot isolation does not track what a transaction **read**, only what it wrote. Each transaction made a decision from a snapshot that was true at the start and became false before it committed. The invariant spans *several rows*, but the database only sees independent single-row updates.

### The same thing at Kestrel

Each Kestrel branch must keep **at least 2 ready cars per class** for walk-up customers. Two workshop technicians, in two browser tabs, ground (take out of service) two *different* Compact cars at Lyon Airport, which has exactly 3 ready:

```
T1: count ready Compacts at LYS           -- 3
T2: count ready Compacts at LYS           -- 3
T1: ground car AB-123  (3 > 2, OK)
T2: ground car CD-456  (3 > 2, OK)
commit, commit                            -- 1 ready Compact left; the rule says ≥ 2
```

And the exact doctors' version, which I ran with `shifts(branch_id, agent, on_duty)` and two agents, Ana and Ben, both on duty. One session read `count(*) … where on_duty`, paused for a second, and set its own row to false; the other session did the same read and write inside that second:

```
-- Repeatable Read (= snapshot isolation in PostgreSQL)
on duty at the end: 0                    -- invariant "at least one" broken, both commits succeeded

-- Serializable
[Ana] ERROR: could not serialize access due to read/write dependencies among transactions
[Ana] DETAIL: Reason code: Canceled on identification as a pivot, during write.
[Ana] HINT:  The transaction might succeed if retried.
on duty at the end: 1                    -- one transaction was aborted
```

### Ways to prevent it

1. **Serializable isolation** (as shown). Simplest to reason about, costs retries. Use it where the invariant is complex and contention is low.
2. **Lock the rows the decision depends on.** `SELECT … FOR UPDATE` on the rows you read makes the second transaction wait, then see the first's committed result (at Read Committed it re-reads the current state). I ran this: Ana locked both on-duty rows; Ben's `SELECT … FOR UPDATE` waited, and after Ana committed it returned only himself. He then saw the invariant would break and the application could refuse. The final state was one agent on duty. **Caveat:** `FOR UPDATE` cannot be combined with aggregates like `count(*)`: PostgreSQL answers `ERROR: FOR UPDATE is not allowed with aggregate functions`. Select the rows, then count them in the application.
3. **Materialize the conflict**: create a row that *represents* the constraint and make both transactions write it (for example one `branch_class_staffing` row per `(branch, class)` with a ready count). Now the two transactions write the **same** row, and ordinary row locking or first-updater-wins catches it. It works for phantom-style invariants where there's no row to lock, at the price of a hot row (3.5).
4. **A database constraint**, when the rule can be expressed. Unique and exclusion constraints cover "at most one" and "no overlap"; "at least N" generally cannot be expressed.
5. **Redesign so that the rule is eventually consistent**, and acceptable to repair afterwards, if the business agrees ([2.5](../module_2/05-designing-aggregates-size.md)).

**Which anomalies lead to write skew?** Any pattern **"read to check a condition → decide → write somewhere else that changes the truth of the condition"**: meeting-room booking, username claims, "only one active X", "balance must stay ≥ 0 across accounts", "total capacity not exceeded". Whenever you see a check followed by a write whose result affects the check, ask whether a concurrent copy of the same transaction can break it. This is **check-then-act**, and it is the shape of nearly every concurrency bug in business logic.

---

## Choosing a level (a decision guide)

| Situation | Practical choice |
|---|---|
| Simple CRUD where each statement is independently correct | Read Committed is fine |
| Read-modify-write on one row (counters, balances) | Don't rely on isolation: use an **atomic update** or a **version check** (3.5) |
| A report or export reading many rows and wanting consistency | Repeatable Read (a single snapshot), ideally on a read-only transaction or a replica |
| An invariant spanning several rows, with low contention | Serializable + retry loop, **or** explicit locks |
| High contention on the same rows | Avoid Serializable (retry storms); redesign the aggregate, or use targeted locks (3.5) |
| Cross-service operation | No isolation exists: you have sagas (Module 9) |

Higher isolation is a **trade of correctness for throughput and complexity**, not a "safety dial you should turn to max". Serializable with no retry loop is broken in a different way, and Serializable on a hot row can collapse throughput. The mature position: **know the level you run at, know which anomalies it allows, and for every business rule decide explicitly which mechanism protects it**: constraint, atomic statement, lock, version check, or higher isolation.

How to set it in PostgreSQL:

```sql
begin transaction isolation level repeatable read;
-- or: set transaction isolation level serializable;   (as the first statement in the transaction)
show transaction_isolation;                             -- what you actually have
```

In MySQL 8: `SELECT @@transaction_isolation;`. In an application, the level is usually set per connection pool or per transaction by your database library. Check that **your library doesn't silently use autocommit** for statements outside an explicit transaction.

---

## How isolation fails in production

- **"We use transactions, so it's safe."** At Read Committed, a read-then-write cycle loses updates. The code looks right in review.
- **No retry loop at higher levels.** Serializable or Repeatable Read raises `40001` under load and the user sees a 500.
- **Retries that re-apply stale state.** The retry must re-read; re-sending the old computed value reintroduces the lost update.
- **Long-running transactions at Repeatable Read** hold old snapshots: vacuum can't clean up, tables bloat, and replicas may conflict.
- **Mixing a snapshot read with a current read** (InnoDB): "the rows I read" and "the rows I locked" aren't the same set.
- **Uniqueness checked in code.** `if !exists(name) { insert(name) }` is a phantom race; only a unique constraint closes it.
- **Test environments with no concurrency.** All of the above passes every test and fails on a busy Friday. You need tests that actually run in parallel (Capstone 3).
- **Believing that the ORM hides it.** It doesn't; it generates the same read-then-write.

---

## Common misconceptions

- **"Snapshot isolation (Repeatable Read) is serializable."** It prevents many anomalies but allows write skew.
- **"Repeatable Read means the same on every database."** PostgreSQL's is snapshot isolation with aborts on write conflicts; InnoDB's mixes snapshot reads and current reads with gap locks.
- **"Serializable means transactions run one at a time."** It means the result is *as if* they did. Engines achieve it with locks, with serial execution or with optimistic detection (SSI).
- **"Locking the rows I read fixes phantoms."** Rows that don't exist can't be locked. You need a constraint, predicate/range locking (InnoDB gap locks), a materialized row, or Serializable.
- **"Read Committed protects me from lost updates."** Only for the statement's own `WHERE`/`SET` expression (`sold = sold + 1`), not for values you carried in application variables.
- **"A higher level is always safer, so always use the highest."** It also means aborts and retries, and sometimes collapsed throughput.

---

## Try it (10 min)

Kestrel's Billing context applies **payments to invoices**. Table `invoices(id, total_cents, paid_cents)`, constraint `paid_cents <= total_cents`. Two payment messages for the same invoice (a card capture and a bank transfer) are processed by two workers, each doing: `SELECT paid_cents`, compute `paid + amount`, check `<= total`, `UPDATE invoices SET paid_cents = ?`.

1. Total is 100.00 and the two payments are 60.00 each. At Read Committed, construct a timeline in which both messages pass the `<= total` check. What does `paid_cents` end up as, and which anomaly is this?
2. Does Repeatable Read (PostgreSQL) fix it? What does the second worker see?
3. Write the version with **one** SQL statement that cannot lose an update. Does it need a higher isolation level?
4. A different rule: "total paid across all invoices of one corporate account must stay ≤ the account's credit limit". Two workers pay *different* invoices of the same account. Is the single-statement fix enough? Name the anomaly and two fixes.

---

## Apply it at work

- Find out what isolation level your production database really runs at (the command is in this chapter; for a document store, find the read concern, write concern and whether you use multi-document transactions, and what the driver does by default). Write it down. What does it allow?
- Find one `read → compute → write` cycle in your code that isn't protected by an atomic update, a lock or a version check. Construct the interleaving that breaks it.
- Find a "check then insert" for uniqueness. Is there a unique index behind it?

---

## Self-test

**1. Describe each anomaly with a concrete example: dirty read, non-repeatable read, phantom, lost update, write skew.**

<details>
<summary>Model answer</summary>

*Dirty read:* reading another transaction's uncommitted write (a reservation shown as confirmed, then rolled back). *Non-repeatable read:* reading the same row twice in one transaction and getting different values because another transaction committed in between (an invoice's total changes between computing tax and printing it). *Phantom:* repeating a query with a condition and seeing rows appear or vanish (counting open rentals of a car as zero, then another transaction inserts one, so both insert). *Lost update:* two read-modify-write cycles on the same value, where the second write overwrites the first (two sales each read `sold = 10` and write 11). *Write skew:* two transactions read overlapping data, write different rows, and together violate an invariant (two cars grounded from a pool that must keep two ready). Your own examples are fine if each states the two interleaved transactions and the broken outcome.

</details>

**2. Explain write skew with the doctors-on-call example, and why snapshot isolation doesn't prevent it.**

<details>
<summary>Model answer</summary>

Two on-call doctors each check "at least two on call?", both see yes in their snapshots, and each takes *themselves* off call. The transactions write different rows, so there is no write–write conflict, and both commit, leaving nobody on call. Snapshot isolation only detects conflicting writes to the same row (first-updater-wins) and does not track that a transaction's *reads* were invalidated by someone else's write. The invariant spans several rows, but the database sees two independent single-row updates. Prevent it with Serializable isolation plus retry, with `FOR UPDATE` on the rows read, with a materialized conflict row, or with a constraint if the rule allows.

</details>

**3. *Practice:* Say which isolation level your production database at work uses and what that means for your code.**

<details>
<summary>What a good answer contains</summary>

- The exact level and where you got it (a query or configuration, not memory).
- A statement of the default versus any per-transaction override in your codebase.
- The anomalies this level allows, as bullets, in the terms of *this* database's implementation (not the textbook table).
- One concrete code path that is exposed to one of those anomalies, with the interleaving that triggers it.
- What protects (or should protect) that path: constraint, atomic statement, lock, version check, retry loop.
- Whether you retry on serialization failures and deadlocks, and where.

</details>

**4. What happens when two transactions at Repeatable Read in PostgreSQL both try to update the same row?**

<details>
<summary>Model answer</summary>

The second one waits for the first. If the first commits, the second's update fails with "could not serialize access due to concurrent update" (SQLSTATE 40001), because the row changed after the second transaction's snapshot. If the first rolls back, the second proceeds. The application must catch the error and retry the whole transaction. This is how PostgreSQL turns a lost update into a detected failure at that level; it doesn't prevent write skew, where the rows written differ.

</details>

**5. Why must code that uses Serializable always have a retry loop?**

<details>
<summary>Model answer</summary>

Serializable in PostgreSQL is optimistic: it lets transactions run and aborts one when it detects a dependency pattern that could break serializability, including some false positives. The abort is a normal part of operation (SQLSTATE 40001, "might succeed if retried"). Without a retry loop the aborted business operation fails for the user for no business reason. The retry must re-run the whole transaction from the reads.

</details>

---

## Go deeper

- [DDIA] Kleppmann, the transactions chapter, the sections on weak isolation levels (read committed, snapshot isolation and repeatable read, preventing lost updates, write skew and phantoms) and on serializability (actual serial execution, two-phase locking, SSI). *Why:* the best single treatment; the doctors example is from there. Look up the page numbers in your edition's table of contents.
- PostgreSQL documentation, *Transaction Isolation* (chapter "Concurrency Control"). *Why:* the authoritative description of what each level does in PostgreSQL, including the anomaly table and the Read Committed re-check behavior I rely on above.
- MySQL Reference Manual, *Transaction Isolation Levels* and *InnoDB Locking*. *Why:* the actual behavior of InnoDB's Repeatable Read, gap locks and consistent versus locking reads. Read this if your production database is MySQL.
- Berenson, Bernstein, Gray, Melton, O'Neil, O'Neil, "A Critique of ANSI SQL Isolation Levels" (SIGMOD 1995). *Optional:* the paper that showed the standard's definitions were inadequate and discussed snapshot isolation.
- [JEP] jepsen.io, the consistency models map. *Optional (Module 6.5):* an overview of isolation and consistency models and where each system's claims actually land.
