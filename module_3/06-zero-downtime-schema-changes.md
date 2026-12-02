# 3.6 Zero-downtime schema changes

> Module 3 · 40 min · Previous: [3.5 Concurrency control in practice](05-concurrency-control-in-practice.md) · Next: [3.7 Choosing a database](07-choosing-a-database.md)

## Done when you can

- Plan the steps to rename a column used by a running service without downtime.
- Explain why old and new application versions must both work with the schema during deployment.

---

## The problem: code and schema deploy at different moments

In a classroom, a rename is one statement: `ALTER TABLE reservations RENAME COLUMN car_group TO car_class`. In production at Kestrel, the Reservations service runs as six instances behind a load balancer. A deployment replaces them **one or two at a time** (a rolling deployment, Module 10.8), and takes minutes. For that window, **both the old and the new version of the code are serving traffic against the same database**.

Run the rename *before* the deployment: the six old instances, which still select `car_group`, start failing the moment the statement commits. Run it *after*: the new instances, which select `car_class`, fail until the migration finishes. There is **no moment** at which a single rename is correct for both. Stopping the service for the migration "works", but it costs downtime, which for Kestrel means no reservations from the website, the app or brokers during the window, and it is not an option for a service that others call.

Two more reasons old code and new schema must coexist:

1. **Rollbacks.** If the new version has a bug, you roll back the *code* in minutes. The database is not rolled back (you can't un-write data), so **the old code must still run on the schema as the new version left it.**
2. **Other readers you don't control.** Other instances, a nightly batch job on an older release, an analytics export, a reporting tool, a legacy system that reads your tables directly. Kestrel's Fleetman is one big database shared by everything built on it ([1.1](../module_1/01-why-ddd-exists.md)); in a database like that, "just rename it" ignores readers nobody remembers. Module 2.10's rule that each module owns its data and exposes an API is what makes this list *knowable*.

The principle that follows, and the second "Done when you can" line: **every schema state during a deployment must be compatible with both the previous and the next version of the application.** You never change schema and code in a single step. You change them in a sequence of steps, each of which is safe by itself and can be rolled back.

---

## The pattern: expand and contract (parallel change)

The article "Parallel Change" on Martin Fowler's bliki (written by Danilo Sato) describes it, also under the name **expand and contract**, as three phases: *expand*, *migrate* and *contract*. It is a pattern for backward-incompatible changes to an interface. The article says the technique was first documented as a refactoring strategy by Joshua Kerievsky, and works through a code example. A database schema is an interface shared between versions of your code, so the pattern applies directly.

- **Expand**: add the new structure *alongside* the old. Nothing existing breaks.
- **Migrate**: move the writers and then the readers from the old structure to the new, incrementally. Backfill existing data.
- **Contract**: when nothing uses the old structure any more, remove it.

For databases, "migrate" has several sub-steps, which is why people expand the phases into the list in the roadmap: *add the new structure, write to both, backfill, switch reads, remove the old one.*

---

## Worked example: rename `car_group` to `car_class`

Reservations' table was created with the name from Fleetman, `car_group`. Kestrel's ubiquitous language settled on **Car Class** ([1.5](../module_1/05-ubiquitous-language.md)), and the code now says `CarClass` everywhere except in the column. The team decides to align the column. Here is the plan, with each step as a separate deployment or migration. I ran the SQL on a PostgreSQL 15 test database; any failure messages are real.

```
step  | schema                           | code version
------+----------------------------------+------------------------------------------
 0    | car_group                        | v1: reads/writes car_group
 1    | + car_class (nullable)           | v1
 2    | car_group, car_class (synced)    | v2: writes both, reads car_group
 3    | backfill old rows                | v2
 4    | verify, NOT NULL on car_class    | v2
 5    | same                             | v3: reads car_class, still writes both
 6    | same                             | v4: reads and writes car_class only
 7    | − car_group                      | v4
```

### Step 1 — Expand: add the new column

```sql
alter table reservations add column car_class text;
```

A nullable column with no default is a catalog-only change in PostgreSQL: it completed in about a millisecond even on a 1.2-million-row table in my test. Old code never mentions the new column and doesn't notice.

### Step 2 — Write to both

Deploy **v2**, which writes `car_group` *and* `car_class` on every insert and update, but still **reads `car_group`**. Rolling back to v1 is safe: v1 ignores `car_class`.

There are two ways to keep the columns in sync during the transition:

- **In the application (dual write).** Every code path that writes a reservation writes both. Simple, but any writer you forgot, including the old instances during the rollout, writes only `car_group`.
- **In the database (a trigger).** A `BEFORE INSERT OR UPDATE` trigger copies whichever column is set into the other, so **old and new code both end up with both columns filled**. Robust against forgotten writers; at the price of hidden logic, which you must remember to remove.

```sql
create function sync_car_class() returns trigger language plpgsql as $$
begin
  if new.car_class is null then new.car_class := new.car_group; end if;
  if new.car_group is null then new.car_group := new.car_class; end if;
  return new;
end $$;

alter table reservations alter column car_group drop not null;   -- new code won't set it in step 6
create trigger trg_sync before insert or update on reservations
  for each row execute function sync_car_class();
```

This is a sketch of the idea (it doesn't handle every update pattern, for instance an update that changes one column while the other holds a stale value). I tested it for inserts and the backfill below. In a real change you'd decide which column wins on conflict and test updates from both versions.

### Step 3 — Backfill existing rows, in batches

Rows written before step 2 have `car_class` NULL. Fill them in **small batches**, not one giant `UPDATE`:

```sql
with b as (select id from reservations where car_class is null order by id limit 10000)
update reservations r set car_class = r.car_group from b where r.id = b.id;
-- repeat until 0 rows updated; each batch is its own transaction; sleep between batches
```

Why batches:

- **One transaction = one set of locks and one WAL stream.** A single `UPDATE` of 6 million rows holds row locks until it finishes, generates a very large WAL volume that makes replicas lag (Module 6.2), and, if it fails at 95%, rolls everything back.
- **PostgreSQL writes a new row version for every updated row.** A full-table `UPDATE` doubles the table on disk until vacuum catches up (bloat).
- **Throttle**: sleep between batches or watch replica lag, so the backfill doesn't take the service down from the side.
- **Make it resumable and idempotent**: the `where car_class is null` condition does that. Track progress; be able to stop and restart.

### Step 4 — Verify, then enforce

Before anything depends on the new column, **check the data**:

```sql
select count(*) filter (where car_class is null) as missing,
       count(*) filter (where car_class is distinct from car_group) as mismatched
  from reservations;
```

In my test, this query returned `missing = 20000, mismatched = 20000` after I had deliberately backfilled only 30,000 of 50,000 rows, which is what you want a check to catch. Once it reads `0, 0`, you may want the database to guarantee the column is non-null. A plain `SET NOT NULL` scans the whole table under an exclusive lock. The pattern that avoids that:

```sql
alter table reservations add constraint car_class_nn check (car_class is not null) not valid;  -- instant; enforced for new writes
alter table reservations validate constraint car_class_nn;      -- scans the table, but only takes a weaker lock
alter table reservations alter column car_class set not null;   -- can use the validated CHECK and skip the scan
alter table reservations drop constraint car_class_nn;
```

`VALIDATE CONSTRAINT` takes a `SHARE UPDATE EXCLUSIVE` lock (it doesn't block normal reads and writes); `SET NOT NULL` skips its own scan when a valid `CHECK` constraint proves there are no NULLs (both per the `ALTER TABLE` documentation; the skip is in recent versions, so check yours). In my run, `VALIDATE` *refused* while rows were still missing, and `SET NOT NULL` also refused with `column "car_class" contains null values`: another safety net.

### Steps 5–6 — Switch reads, then stop writing the old column

Deploy **v3**: it reads `car_class`. It still writes both, so a rollback to v2 is safe. Watch for a while. Then deploy **v4**: it reads and writes only `car_class`; the trigger (or v3's dual write) is what protects any straggling old instance.

Where do you find stragglers? Before dropping anything, check who still reads or writes the old column: the database's query statistics (`pg_stat_statements`), logs, and a grep across **all repositories, not just yours**. For a shared database like Fleetman's, ask other teams. Dropping a column that some forgotten nightly export still selects turns a clean migration into a 03:00 incident.

### Step 7 — Contract: drop the old structure

```sql
drop trigger trg_sync on reservations;
alter table reservations drop column car_group;
```

`DROP COLUMN` in PostgreSQL does not rewrite the table: it marks the column invisible. It needs a brief exclusive lock. The disk space returns only gradually, through later row rewrites. **Do this in a separate, later deployment**, after at least one full release cycle with no readers of the old column. Some teams wait weeks.

The whole sequence is **seven small safe steps instead of one dangerous one**, and any of them can be paused, observed and reversed. It takes more calendar time than a rename and less than one incident.

---

## Risky operations, and why

The expand-contract plan is the *design*. The other half is knowing which individual statements are dangerous on a big table. In PostgreSQL, most `ALTER TABLE` forms take an **`ACCESS EXCLUSIVE` lock**, the only lock that blocks even plain `SELECT`s (per the explicit-locking docs). Whether that lock is held for a millisecond or an hour depends on whether the statement must **rewrite or scan the table**.

| Operation | What happens | Safer approach |
|---|---|---|
| `ADD COLUMN` (nullable, or with a non-volatile `DEFAULT`) | Catalog-only change in current PostgreSQL (since version 11 for defaults): ≈1 ms in my test on 1.2M rows | Fine |
| `ADD COLUMN … DEFAULT random()` (volatile default) | **Rewrites the whole table**: 2.3 s on 1.2M rows in my test, hours on a billion | Add nullable, backfill in batches |
| `ALTER COLUMN … TYPE` (e.g. `integer → bigint`) | Usually **rewrites the table and its indexes** under an exclusive lock: 1.5 s here for 1.2M rows. At 600M rows it's minutes to hours with the table unavailable | Add a new column of the new type, dual write, backfill, swap (expand–contract) |
| `SET NOT NULL` | Scans the whole table under an exclusive lock | `CHECK … NOT VALID` → `VALIDATE` → `SET NOT NULL` |
| `ADD FOREIGN KEY` | Validates every row, with locks on both tables (`SHARE ROW EXCLUSIVE`) | `ADD … NOT VALID`, then `VALIDATE CONSTRAINT` separately |
| `CREATE INDEX` | Blocks writes to the table for the entire build | `CREATE INDEX CONCURRENTLY`: two table scans, doesn't block writes, can't run inside a transaction, and if it fails it leaves an **invalid index** you must drop |
| `ADD UNIQUE`/`PRIMARY KEY` | Builds an index under a lock | Create a unique index `CONCURRENTLY` first, then add the constraint `USING INDEX` |
| `RENAME COLUMN` / `RENAME TABLE` | Instant, but **breaks every old reader** and takes a brief exclusive lock | Expand–contract, as above |
| `DROP COLUMN` | Marks invisible; no rewrite; breaks anything still using it | Only after confirming no users |

(The version- and lock-specific facts come from the PostgreSQL `ALTER TABLE` and `CREATE INDEX` documentation. Behavior differs by version and by database: MySQL has its own online-DDL rules and community tools for online schema changes. Read the docs for the **exact version you run** before every migration on a large table.)

### The lock queue: why even a "fast" `ALTER` can take the site down

This is the failure that surprises people the most. An `ALTER TABLE` that takes `ACCESS EXCLUSIVE` first has to **wait** for every transaction already using the table to finish. While it waits, **it sits in the lock queue, and every later query on that table queues behind it**, even ordinary `SELECT`s, because they can't jump ahead of a waiting exclusive request.

I reproduced it. A session ran a transaction that read `rentals` and stayed open for 3 seconds (think: a slow report). Then I ran `ALTER TABLE rentals ADD COLUMN x int` (a metadata-only change, which takes about a millisecond once it gets the lock). Then an application-style query:

```
[app] ERROR:  canceling statement due to lock timeout
[app] Time: 1004.180 ms
```

The `SELECT` was blocked behind the waiting `ALTER`, which in turn was blocked behind the slow reader. The `ALTER` itself would have been instant; its *waiting* froze every reader of the table. On a busy table, one long transaction plus one "harmless" migration is a full outage.

Mitigations:

- **Set `lock_timeout` for migrations** (for example `set lock_timeout = '2s'`), so the DDL gives up quickly instead of building a queue, and **retry** the migration later. A failed migration attempt is cheap; a frozen table isn't.
- **Find and avoid long transactions** (reports, `idle in transaction` sessions) before running DDL.
- **Keep each migration to one small, fast change.** Migrations that combine five statements are five lock acquisitions in one transaction, holding the earlier ones.
- **Run in a low-traffic window if you must**, but don't rely on it: the design should be safe at any time.

### How migrations are run

- **Migrations are code**: versioned files in the repository, applied in order by a tool in your pipeline (in Rust, tools such as sqlx's migrator or refinery exist: verify current options when you choose). Never edit a migration that has already been applied anywhere; add a new one.
- **Schema changes and code changes are separate deployments**, as in the table of steps above.
- **Test migrations against production-sized data.** A migration that takes 40 ms on your laptop's 1,000 rows may take an hour on 600 million. Rehearse on a copy, and measure lock waits and replica lag (Module 6.2).
- **Be careful with "backward-compatible" claims.** An added `NOT NULL` column without a default breaks every old writer on its next insert.

A small Rust illustration of the compatibility rule: during steps 3–5 some rows have only the old column and some only the new one, so the reading code has to cope with both. `Option` and `or` make the fallback explicit. The snippet compiled and its test passed.

```rust
pub struct ReservationRow {
    pub car_group: Option<String>, // old column
    pub car_class: Option<String>, // new column, backfilled gradually
}

pub fn car_class_of(row: &ReservationRow) -> Option<&str> {
    row.car_class.as_deref().or(row.car_group.as_deref())
}
```

*Rust notes:* `Option<String>` is "a string or nothing". `as_deref()` turns `&Option<String>` into `Option<&str>` (borrowing, no copy). `.or(...)` returns the first if present, else the second. In a real service, a `None` from both would be a data error to report, not to ignore.

---

## Documents and schema-on-read

A document store avoids `ALTER TABLE`, but not the problem. Old documents keep their old shape; new code must read both ([3.1](01-data-models-and-trade-offs.md)). The expand–contract steps are the same, done in code: write the new field, read with fallback, migrate old documents lazily (on read) or in a background job, then delete the fallback. The work doesn't disappear; it moves from the database to your service, and the compiler or the database no longer helps you find the forgotten readers.

---

## How schema changes fail in production

- **The one-step rename** during a rolling deploy: half the fleet errors.
- **The lock queue** behind a long transaction (above).
- **A table rewrite in a "simple" type change** that holds an exclusive lock for 40 minutes.
- **The unbounded backfill** that saturates I/O, bloats the table and lags the replicas, so reads from replicas return stale data.
- **A rollback that can't roll back**: the migration dropped or changed something the old code needs.
- **Contracting too early**: the old column is dropped while a forgotten job still reads it.
- **`CREATE INDEX` without `CONCURRENTLY`** on a hot table; or a failed `CONCURRENTLY` build that leaves an invalid index still costing write time.
- **Migrations run by every pod at startup**: ten instances race to apply the same migration.
- **No rehearsal at production size.**
- **Shared database with unknown readers.**

---

## Common misconceptions

- **"A rename is a cheap, safe operation."** It's instant for the database and breaks every client still using the old name.
- **"We'll just schedule downtime."** It is sometimes right (small internal tool), but it doesn't scale to a service with callers, and it makes migrations big, rare and scary. Small routine safe changes are the goal.
- **"Backward compatible means the code can read the new schema."** It must work **both ways**: the new code on the old schema (during the migration window) and the old code on the new schema (during a rollback).
- **"Adding a column is always safe."** A `NOT NULL` column without a default breaks old writers; a volatile default rewrites the table.
- **"Rolling back is just redeploying the old version."** Only if the schema still supports the old version.

---

## Try it (10 min)

Kestrel's `rentals.total_cents` is `integer` (maximum about 2.1 billion). Finance asks to store totals in thousandths of a cent, for exact currency conversion, and that overflows `integer`. Assume a larger Kestrel than in the demo: the table has 600 million rows and takes 900 writes a second.

1. Why is `ALTER TABLE rentals ALTER COLUMN total_cents TYPE bigint` dangerous here? Estimate its duration from my result (1.5 s for 1.2M rows) assuming linear scaling.
2. Write the seven-step expand–contract plan for it: the new column, how it stays in sync, how you backfill (batch size, pacing), how you verify, when you switch reads, and when you drop the old column.
3. What would you set before running each DDL step, and what would you check first?
4. Which step needs an *application* change, and which don't?

---

## Apply it at work

- Find the last schema change your team made. Was the code deployed before, after or together with it? What would have happened to old instances during the rollout?
- List the *other* readers and writers of your most important table: other services, jobs, reports, people with SQL access. How would you find them if you didn't know?
- Does your migration tool set a lock timeout? What happens if a migration waits 10 minutes for a lock on a busy table?

---

## Self-test

**1. *Practice:* Plan the steps to rename a column used by a running service without downtime.**

<details>
<summary>What a good answer contains</summary>

- Expand: add the new column (nullable, no default); no code change needed.
- Deploy code that **writes both** columns (or add a trigger), still reading the old one.
- Backfill existing rows in **small, resumable batches**, throttled, and verify with a query that counts missing and mismatched rows.
- Optionally enforce `NOT NULL` through `CHECK … NOT VALID` → `VALIDATE` → `SET NOT NULL`.
- Deploy code that **reads the new column**, still writing both (rollback safe); then code that uses only the new column.
- Check for any other readers of the old column; wait a release cycle; **contract**: drop the old column and any trigger.
- Each step is a separate deployment, each compatible with the previous and the next code version; a rollback plan for each step.
- Operational safeguards: `lock_timeout` for the DDL, checks for long-running transactions, rehearsal on production-sized data.

</details>

**2. Why must old and new application versions both work with the schema during a deployment?**

<details>
<summary>Model answer</summary>

Because during a rolling deployment both versions run at the same time against one database, for minutes or hours, and because a rollback puts the old code back on a schema the new version already changed. Any schema state in the sequence must therefore be compatible with the previous *and* the next code version. Other readers and writers (jobs, other services, reports) also run on their own release schedule. That's why changes are split into expand, migrate and contract steps instead of one atomic switch.

</details>

**3. Why can an `ALTER TABLE` that takes one millisecond still cause an outage?**

<details>
<summary>Model answer</summary>

It needs an `ACCESS EXCLUSIVE` lock, which has to wait for all running transactions on the table. While it waits, all new queries on the table queue behind it. A single long-running transaction can therefore make the table unavailable, even though the DDL itself is instant once it gets the lock. Setting `lock_timeout` on migrations makes the DDL give up quickly so it can be retried, and checking for long transactions beforehand avoids the situation.

</details>

**4. Why backfill in batches instead of one `UPDATE`?**

<details>
<summary>Model answer</summary>

One statement over millions of rows holds locks for its entire duration, creates a huge WAL volume that lags replicas, bloats the table with new row versions, and loses all progress if it fails. Batches are short transactions, can be throttled, are resumable (the `WHERE new_column IS NULL` condition makes them idempotent) and let you observe the effect on the system as you go.

</details>

---

## Go deeper

- [MF] martinfowler.com, "Parallel Change" (bliki). *Why:* short, exact description of the expand → migrate → contract phases and where the pattern comes from. It uses a code example rather than a database one; the mapping is yours to make.
- PostgreSQL documentation, `ALTER TABLE` (especially the Notes section on rewrites and locks), `CREATE INDEX` (the `CONCURRENTLY` section) and the `lock_timeout` setting. *Why:* the primary source for which operations lock or rewrite; **re-check for your version**.
- Engineering blog posts on online migrations. For example, Stripe's "Online migrations at scale" is widely cited. *Optional:* real-world dual-write and backfill stories. I haven't fetched it for this chapter; check the current version before relying on details.
- [DDIA] Kleppmann, the chapter on encoding and evolution (compatibility between code versions; rolling upgrades). *Optional:* the general theory behind "old and new must both work".
