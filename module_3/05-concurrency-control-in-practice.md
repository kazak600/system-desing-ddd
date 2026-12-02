# 3.5 Concurrency control in practice

> Module 3 · 45 min · Previous: [3.4 Isolation levels and anomalies](04-isolation-levels-and-anomalies.md) · Next: [3.6 Zero-downtime schema changes](06-zero-downtime-schema-changes.md)

## Done when you can

- Implement inventory reservation that never oversells, in two different ways, and compare them under high contention.
- Explain when optimistic locking performs badly.
- Explain how a deadlock happens and two ways to avoid it.

---

## The problem, stated once

3.4 showed that the default level lets a read-modify-write cycle lose updates, and that snapshot isolation lets two correct decisions combine into a wrong one. This chapter gives you the **tools you actually use** to protect a rule, and when each one fits. There are four, ordered from the one you should reach for first:

1. **An atomic statement**: let the database do the read, check and write in one SQL statement.
2. **Optimistic locking**: read freely, write only if nobody changed the row since (a version column).
3. **Pessimistic locking**: take a lock before you read (`SELECT … FOR UPDATE`).
4. **Higher isolation** (Serializable, 3.4) with a retry loop, or a **constraint**.

Throughout, the worked example is Kestrel's **sell limit**: for each `(branch, car_class, day)`, Reservations may sell at most `fleet × 1.10` ([2.5](../module_2/05-designing-aggregates-size.md)). It's one row with a counter and a cap.

```sql
create table sell_limit (
  branch_id  int, car_class text, day date,
  sold       int not null, cap int not null,
  version    int not null default 0,
  primary key (branch_id, car_class, day),
  check (sold >= 0 and sold <= cap)
);
```

> **How this relates to your Capstone 3.** The mechanisms below are the general toolkit, shown on Kestrel's counter. Your capstone asks you to apply them to *your* core context's stock-like resource, to make the **same code correct under 100 concurrent tasks**, to compare two strategies with numbers, and to record the decision in an ADR. The chapter shows the shape of each mechanism; wiring it into a Rust repository, writing the test harness and judging the trade-off are your job.

---

## 1. The atomic update: let one statement do it all

```sql
update sell_limit
   set sold = sold + 1
 where branch_id = 7 and car_class = 'CDMR' and day = '2026-12-01'
   and sold < cap;
-- rows affected = 1  → reserved
-- rows affected = 0  → limit reached (or no such row)
```

Why it is correct under **Read Committed**, the default: the `UPDATE` takes a **row lock**; a concurrent `UPDATE` on the same row waits; when the first commits, the second **re-evaluates its `WHERE` clause against the new row version** and applies its `SET` to the *new* value (the PostgreSQL docs describe this in the Read Committed section). I ran it with `sold = 10`, `cap = 11`: one session's update succeeded and held its transaction open, the other's identical statement waited and then returned `UPDATE 0`. No oversell, no error, no retry, and no isolation level above the default.

This is the **preferred technique** whenever the rule is a condition on **one row** you're updating anyway: counters with a cap, balances that can't go negative (`where balance >= :amount`), stock (`where stock >= :n`), state transitions (`where status = 'Reserved'`). The check and the change are one atomic step, and **nothing from the application is carried across**.

Limits:

- **One row, one statement.** A rule over several rows ("at least 2 ready cars left") can't be written as a single-row condition.
- **The caller learns only "1 row" or "0 rows".** You must decide what `0` means: limit reached, or the row doesn't exist, or the status was wrong. Be explicit; a second query to find out *why* is allowed, since it's only for the message.
- **The row lock is held until the transaction ends**, not until the statement ends. Which brings the single most important operational rule: **keep the transaction around the update tiny.** Anything slow after the `UPDATE` extends the lock for every other writer to that row.

### How much does that matter? A measurement

I used `pgbench` against one hot row: 20 concurrent clients, 8 seconds, PostgreSQL 15 on a laptop. The absolute numbers depend on the machine; the ratios are the lesson.

| Strategy | Transactions per second on one row |
|---|---|
| Atomic update, autocommit (one statement) | ≈ 18,700 |
| `BEGIN; SELECT … FOR UPDATE; UPDATE; COMMIT;` | ≈ 10,100 |
| The same, with 5 ms of "work" inside the lock | ≈ 160 |

Two consequences. First: all strategies **serialize** on a single hot row, because the row is the unit of contention; throughput is bounded by `1 / (time the lock is held)`. With 5 ms inside the lock, the ceiling is `1 / 0.005 s = 200` per second, and I measured ≈160. Second: **the same rule costs 100× more throughput if you hold the lock while doing other work.** An HTTP call to a payment provider inside the transaction would be far worse than 5 ms.

---

## 2. Optimistic locking: detect, don't prevent

Add a `version` column. Read the row with its version, make the decision in the application, and write **only if the version is unchanged**:

```sql
update rentals
   set status = 'PickedUp', car_id = $1, version = version + 1
 where id = $2 and version = $3;       -- $3 is the version we loaded
-- rows affected = 1 → success
-- rows affected = 0 → someone else changed it: conflict; reload and retry or report
```

This is **compare-and-set (CAS)** at the database level, the same mechanism as the repository version check in [2.8](../module_2/08-repositories-persistence-ignorance.md): `RepositoryError::Conflict` is what `rows affected = 0` becomes in Rust.

Why it works at any isolation level: the check is in the `WHERE` of an atomic statement. If two writers loaded version 4, the first `UPDATE` matches and bumps the version to 5, the second finds `version = 5` and matches nothing.

Properties:

- **No lock is held while the user or your code thinks.** Excellent for interactive flows ("agent opened the rental screen, went for coffee") and for protecting *whole aggregates* that your domain code modifies in memory, where a single SQL expression can't express the rule.
- **It protects the aggregate, not the world.** Rules involving other rows or other aggregates need other tools.
- **Conflicts are normal outcomes**, not errors to hide. Decide per use case: retry automatically (message handlers, idempotent commands) or tell the caller (interactive).

A Rust sketch of a bounded retry, the helper that goes around the "load → decide → save" cycle. It compiled with tests: one test that it gives up after the limit, one that it succeeds when the conflict clears.

```rust
#[derive(Debug, PartialEq)]
pub enum SaveError { Conflict, Other }

pub fn retry_on_conflict<T>(
    max_attempts: u32,
    mut attempt: impl FnMut() -> Result<T, SaveError>,
) -> Result<T, SaveError> {
    let mut n = 0;
    loop {
        n += 1;
        match attempt() {
            Err(SaveError::Conflict) if n < max_attempts => continue,
            other => return other,
        }
    }
}
```

*Rust notes:* `impl FnMut() -> …` accepts any closure that can be called repeatedly and may change captured variables. `Err(SaveError::Conflict) if n < max_attempts` is a **match guard**: the arm applies only while attempts remain. `other` binds everything else (success, other errors, the final conflict) and returns it. This is a **sketch**: a production version adds a jittered sleep between attempts and must reload the aggregate inside `attempt` (retrying with the old in-memory copy is the lost update again).

### When optimistic locking performs badly

This answers the second "Done when you can" line. Optimistic locking **assumes conflicts are rare.** It degrades when they aren't:

1. **High contention on one row or aggregate.** If *k* transactions read the same version at the same moment, one wins and the other *k − 1* must retry. If each round has one winner, *n* writers need `1 + 2 + … + n = n(n+1)/2` attempts in total: 20 writers → 210 attempts ([2.5](../module_2/05-designing-aggregates-size.md)), 100 writers → 5,050. Work grows **quadratically** while useful progress stays linear. Each failed attempt wasted a read, the application's computation and a failed write.
2. **Expensive work before the write.** If the "decide" step takes 200 ms (pricing a quote, calling a service) and conflicts are common, you redo 200 ms of work on each retry. Pessimistic locking would have made the others wait *once*.
3. **Retry storms.** All losers retry immediately, collide again, and the system spends its capacity on failed attempts. Without **jitter** (random delay) and a **bounded attempt count**, a hot spot turns into an outage, and the failures cascade upstream (Module 10.1).
4. **Starvation.** Some unlucky request can lose every round.
5. **Side effects before the write.** If the decide step has side effects (sending an email) they repeat on every retry.
6. **A last-unit race.** With 100 requests for the last 10 units of stock, 90 are going to be told "no" anyway; letting 100 transactions race and 90 fail on `version` conflicts, retry, and then fail on the *business* rule, wastes the retries, when an atomic `stock >= n` update would have refused them cheaply.

The cure for a hot row is rarely "more retries". It is a **different strategy for that row** (atomic update, a lock held briefly), **smaller aggregates** ([2.5](../module_2/05-designing-aggregates-size.md)), or splitting the counter (several sub-counters per branch, summed on read: a known technique for extreme counter contention, at the cost of a harder cap check).

---

## 3. Pessimistic locking: lock first, then read

```sql
begin;
select * from sell_limit
 where branch_id = 7 and car_class = 'CDMR' and day = '2026-12-01'
 for update;                       -- row lock: others wait here
-- decide in the application, using the row you hold
update sell_limit set sold = sold + 1 where ...;
commit;                            -- lock released
```

`SELECT … FOR UPDATE` locks the matched rows until the transaction ends. Anyone else who wants to update, delete or `FOR UPDATE` them waits. Plain reads are not blocked (MVCC).

When it fits:

- The decision needs **several rows or complex application logic**, and you want to be sure nothing changes underneath. Locking the rows that your decision depends on **solves write skew** for those rows (3.4).
- **Contention is high and the work is short**: waiting once is cheaper than retrying.
- You need an **ordered queue of waiters** rather than a race.

Lock strength in PostgreSQL (from the explicit-locking chapter): `FOR UPDATE` blocks everything that writes or locks the row; `FOR NO KEY UPDATE` is weaker and does not block `FOR KEY SHARE` (the lock foreign-key checks take), so it's the one to use when you're not changing key columns, and it lets inserts referencing the row proceed; `FOR SHARE` / `FOR KEY SHARE` allow multiple readers while blocking writers. Default to `FOR UPDATE` when learning; reach for `FOR NO KEY UPDATE` when foreign-key contention shows up.

### Useful variants

- **`NOWAIT`**: fail immediately if the row is locked, instead of waiting. Good when waiting is worse than refusing.
- **`SKIP LOCKED`**: skip rows locked by someone else. The PostgreSQL docs say it provides an *inconsistent view* of the data and isn't for general-purpose work, but is useful for **queue-like tables** with several consumers. Kestrel's example: at pickup, assign *any* ready car of the booked class. I ran two sessions with `… where status = 'Ready' order by plate limit 1 for update skip locked`; session 1 got car A and held it, session 2 got car B at once instead of waiting for A. The pick is "give me a free one", not "give me *this* one".
- **Lock timeout**: `set lock_timeout = '2s'` aborts a statement that waits too long for any lock (default: disabled). Without it, a stuck transaction can hold a queue of waiters indefinitely.

### Costs and failure modes of locking

- **Waiting is invisible latency.** A request that waits on a lock looks slow in your metrics and is idle on the server; a pile-up exhausts the connection pool (each waiter holds a connection) and then *everything* fails.
- **Locks held across slow work**: the 160 tps row in the table above.
- **Forgotten commits / `idle in transaction`** hold locks until timeout.
- **Cannot lock what doesn't exist.** `SELECT … FOR UPDATE` on "open rentals of this car" when there are none locks nothing; two transactions both see no rows and both insert (a phantom, 3.4). Use a unique constraint, lock a parent row that exists (the car), or Serializable.
- **Deadlocks**, next.

---

## Deadlocks

This section answers the third "Done when you can" line.

### How a deadlock happens

A deadlock needs two transactions, two resources and **opposite order**:

```
T1: UPDATE cars SET status='Grounded' WHERE plate='A';   -- T1 holds A
T2: UPDATE cars SET status='Ready2'   WHERE plate='B';   -- T2 holds B
T1: UPDATE cars SET status='Grounded' WHERE plate='B';   -- T1 waits for T2
T2: UPDATE cars SET status='Ready2'   WHERE plate='A';   -- T2 waits for T1 → cycle
```

Each waits for a lock the other holds; neither can proceed. I ran exactly this, and PostgreSQL's detector aborted one transaction:

```
ERROR:  deadlock detected
DETAIL:  Process 67057 waits for ShareLock on transaction 803; blocked by process 67061.
         Process 67061 waits for ShareLock on transaction 802; blocked by process 67057.
```

The database does not prevent deadlocks; it **detects** them (after waiting `deadlock_timeout`, one second by default) and aborts one transaction as the victim. The other proceeds. The victim receives an error (SQLSTATE `40P01`) and **its entire transaction is rolled back**.

Real-world shapes: two workers processing batches of rentals touching the same cars in different orders; a handler that updates the rental then the car, while another updates the car then the rental; two foreign-key related tables updated in opposite order; `UPDATE` statements that lock rows in whatever order the scan produces (`UPDATE … WHERE id IN (…)` locks in an unspecified order).

### Two ways to avoid them (and a few more)

1. **Acquire locks in a consistent global order.** The PostgreSQL docs' stated best defense: all applications that lock several objects must do it in the same order. Sort the ids you are about to touch and lock them in ascending order: `select … from cars where plate = any($1) order by plate for update`. With one global order a cycle cannot form.
2. **Keep transactions short and touch fewer rows**: the shorter the lock hold time and the smaller the set, the lower the chance of an overlap. Don't hold locks while calling other services.
3. **Lock everything you need up front**, in one statement, instead of discovering rows one at a time.
4. **Take the strongest lock first.** If you read with `FOR SHARE` then upgrade to `FOR UPDATE`, two transactions both holding the share lock deadlock on the upgrade. Take `FOR UPDATE` immediately.
5. **Use `NOWAIT` or `lock_timeout`** so that a wait turns into an error you handle rather than a long stall.
6. **Retry on `40P01`.** Deadlocks are rare but legitimate; the transaction is safe to re-run from the start (because rollback undid everything, 3.3). Combine this with 1: ordering removes the common cause, retry handles the leftovers.

**A false belief to drop**: "deadlocks mean a bug in the database". They are a normal consequence of locking; they mean your code acquires locks in inconsistent order or holds them too long.

---

## Putting it together: choosing a strategy

| Rule shape | First choice | Why | Watch out for |
|---|---|---|---|
| A condition on one row you're updating (counter ≤ cap, balance ≥ 0, status = X) | **Atomic update** | One step, no carried state, cheapest | Row lock held to commit: keep the transaction tiny |
| Whole aggregate modified in domain code; conflicts rare; user think time | **Optimistic (version)** | No locks, scales with small aggregates | Retries under contention; bounded retries with jitter |
| Decision over several rows; short work; high contention | **`FOR UPDATE` in a short transaction**, consistent order | Waiting once beats retrying | Deadlocks, pool exhaustion, lock held across slow calls |
| "Give me any free X" from a pool | **`FOR UPDATE SKIP LOCKED`** | No convoy on one row | Inconsistent view; not a general query tool |
| Rule over rows that don't exist yet (uniqueness, no overlap) | **Constraint** (unique, exclusion) | Only the database can see all writers | Express the rule as a constraint, then handle the violation error |
| Complex invariant, low contention | **Serializable + retry** | Correct by construction | Aborts and retries; must handle `40001` |

For two reservations strategies to compare in your capstone, the pairing that teaches the most is usually **atomic update** against **optimistic version check** (or `FOR UPDATE`): they put the check in different places and fail under contention in different ways. Measure latency percentiles and *total attempts per success*, not just throughput.

### On other databases

If your production database is a document store, the same menu exists in different words: **single-document atomic operators** (an update with a filter on the quantity and an atomic decrement is the atomic update above), a **version field with a conditional update** (optimistic locking), and **multi-document transactions** where supported, whose cost and conflict behavior you should read about for your version. The decision table above still applies; the syntax doesn't.

---

## How concurrency control fails in production

- **Read-modify-write in the application at Read Committed**: lost updates, with no error and no log line.
- **Check-then-insert uniqueness** without a constraint.
- **Optimistic locking with unbounded or immediate retries**: a retry storm at the worst moment (a sale, a morning peak).
- **Pessimistic lock + remote call**: every writer to that row now waits on a payment provider's latency.
- **Inconsistent lock order across code paths**, found only in production under load.
- **Retrying the whole thing blindly**, including side effects: emails sent twice.
- **A hot row as a design choice nobody noticed**: a global counter, a "last order number" row, a singleton config row updated on every request.
- **Treating `rows affected = 0` as an unexpected error** (or ignoring it), when it is the business answer.
- **Connection pool exhaustion by waiters**: the lock queue becomes the outage.

---

## Common misconceptions

- **"Optimistic locking is always better because it doesn't lock."** It trades waiting for wasted work and fails badly under contention.
- **"Pessimistic locking is always safer."** It is correct but can deadlock, stall and exhaust the pool.
- **"`SELECT … FOR UPDATE` locks the table / locks the query result forever."** It locks the matched rows until the transaction ends; it doesn't block plain `SELECT`s.
- **"If I use `FOR UPDATE`, phantoms are impossible."** Only for rows that exist.
- **"Deadlocks mean the database is broken."** They mean inconsistent lock ordering; the database is doing its job by breaking the cycle.
- **"More retries fix conflicts."** They multiply the load that caused them.

---

## Try it (10 min)

Kestrel's **free upgrade** flow: when the booked class has no ready car at the branch, give the next class up. Two counter agents at Lyon Airport each handle a Compact reservation at the same time; one Compact is ready. Meanwhile a third agent grounds that same Compact for a repair.

1. Which rows does each transaction read, and which does it write?
2. Design the locking: which strategy for "assign a ready car", which for "ground a car"? Write the order in which each transaction locks the car rows.
3. Could this deadlock? Draw a timeline in which it does, then fix it with a lock order.
4. If you used optimistic locking on the car row instead, what would the *grounding* agent see when the reservation wins the race?

---

## Apply it at work

- Find a counter, balance or stock-like field in your system. How is it updated: atomic statement, locked read, or read-then-write in code?
- Look at your logs or monitoring for deadlock errors (or serialization failures). If you find none, is that because there are none, or because nobody looks?
- Find a hot row: something updated on every request. What would break if its transaction held a lock for 50 ms?

---

## Self-test

**1. *Practice:* Implement inventory reservation that never oversells, in two different ways, and compare them under high contention.**

<details>
<summary>What a good answer contains</summary>

- Two genuinely different strategies (for example an atomic conditional `UPDATE` and an optimistic version check, or `FOR UPDATE`), each behind the same repository or function signature so the same test runs on both.
- A concurrency test with at least 100 concurrent tasks or threads against fewer units (for example 10), asserting: exactly as many successes as units, final stock exactly zero, no negative or oversold value, every failure a *business* refusal rather than a technical error.
- A measurement for each: throughput, p50 and p99 latency, and attempts per success (retries for the optimistic version).
- A bounded retry with jitter for the optimistic version, and a test that shows what happens when the attempt limit is too low.
- A written comparison naming the contention level at which the ranking flips and why (wasted work vs waiting), and the transaction-length sensitivity of the locking version.
- Deadlock considered: if a reservation touches several stock rows, locks are taken in a fixed order.

</details>

**2. Explain when optimistic locking performs badly.**

<details>
<summary>Model answer</summary>

When conflicts are frequent: many writers on one hot row or aggregate. Each round has one winner and the rest retry, so *n* writers cause about *n(n+1)/2* attempts, wasted reads and computations. It is also bad when the work before the write is expensive (it is redone on each retry), when retries are unbounded or lack jitter (retry storms), when decision steps have side effects, and when most requests will lose on the business rule anyway (the last units of stock). The remedy is a different strategy for the hot row (atomic update or a short lock), smaller aggregates, or sharded counters.

</details>

**3. Explain how a deadlock happens and two ways to avoid it.**

<details>
<summary>Model answer</summary>

Two transactions each hold a lock and request the one the other holds, creating a cycle (T1 holds A and wants B; T2 holds B and wants A). The database detects the cycle after `deadlock_timeout` and aborts one transaction. Avoid by acquiring locks in a consistent global order (sort the ids, lock in ascending order), and by keeping transactions short and touching fewer rows. Further measures: lock everything needed up front, take the strongest lock first, use `NOWAIT` or `lock_timeout`, and retry the victim transaction on SQLSTATE 40P01.

</details>

**4. Why is `UPDATE sell_limit SET sold = sold + 1 WHERE … AND sold < cap` safe at Read Committed while `SELECT sold` followed by `UPDATE … SET sold = <value computed in code>` is not?**

<details>
<summary>Model answer</summary>

The first is a single statement: it takes the row lock, and if it had to wait for another writer it re-evaluates its `WHERE` against the newly committed version and applies the increment to the new value. The check and the change are atomic and no value is carried from an earlier read. In the second, the value computed in code comes from a read that other transactions may invalidate before the write, and nothing makes the database notice, so one update overwrites the other.

</details>

**5. Why can `SELECT … FOR UPDATE` not protect a uniqueness rule such as "one open rental per car" when no open rental exists yet?**

<details>
<summary>Model answer</summary>

It locks rows that match the query; if there are none, there is nothing to lock, so two transactions both see "no open rental" and both insert. The fix is a unique (partial) index, which the database enforces across all writers, or locking an existing parent row (the car) so the two transactions serialize, or Serializable isolation with retries.

</details>

---

## Go deeper

- PostgreSQL documentation, *Explicit Locking* (the Concurrency Control chapter): row-level lock modes, the deadlock section and the advice to lock in a consistent order. *Why:* authoritative, short, and exactly the tool list used above. Also the `SELECT` reference's locking clause for `NOWAIT` and `SKIP LOCKED`.
- [DDIA] Kleppmann, the transactions chapter: preventing lost updates (atomic write operations, explicit locking, automatic detection, compare-and-set) and write skew with materializing conflicts. *Why:* the same menu with the reasoning about when each works.
- [MBB] Marc Brooker's blog on optimistic concurrency and contention. *Optional:* he writes about the cost of retries under contention; search the blog for the topic, I haven't picked a specific post.
- [ABL] Amazon Builders' Library, "Timeouts, retries and backoff with jitter". *Optional (Module 10.1):* why unbounded, un-jittered retries cause retry storms. I haven't re-read the current page for this chapter.
