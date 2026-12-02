# Capstone 3 — Real persistence

> Module 3 practice · 5–7 hours, in three sessions · Rust + PostgreSQL · Do it after chapters 3.1–3.5 (3.6 helps with Step 1)

## The task (from the roadmap)

Replace the in-memory repositories in the core context with PostgreSQL. Implement optimistic concurrency with a version column. Write a concurrency test: 100 concurrent tasks or threads try to reserve the last 10 units of stock; prove there is no overselling. Write an ADR for your locking strategy.

---

## What this builds on and what comes next

**Depends on Capstone 2.** You need from the skeleton:

- the **repository trait(s)** of the core context, defined on the inside, with domain-level errors including `Conflict { loaded, stored }` ([2.8](../module_2/08-repositories-persistence-ignorance.md));
- a **`version: u64`** on the aggregate root, set only by the repository;
- the **in-memory adapter and its tests**, which become the *contract* for the Postgres adapter;
- the **application services** that load, call the domain, save and publish;
- the Cargo workspace with its dependency check (`cargo tree` script) and **ADR 0001** (module structure, with "one schema per context" already stated as intent).

If the in-memory tests assert behavior through the trait only, you can reuse them nearly unchanged. If they poke at internals, that's your first refactoring.

**What later capstones need from this one:**

| Later step | What it needs from your persistence layer |
|---|---|
| Capstone 4 (HTTP API) | A connection pool created once in the composition root; use cases callable from handlers; storage errors mapped to typed errors that become status codes (409 for `Conflict`, 503 for pool timeouts) |
| Capstone 5 (extract a service) | One schema per context, no cross-schema foreign keys or joins, so a context's schema can move to its own database |
| Capstone 9 (outbox, sagas, idempotency) | An **explicit transaction boundary** the application service controls, so that "save aggregate + write outbox row" can be one atomic commit; a unique constraint pattern for idempotency keys |
| Capstone 10 (production readiness) | Timeouts on every database call; pool metrics; migrations that follow expand–contract |

---

## Rules of the exercise

- **You write the code; Claude reviews it.** Ask for review, not for the solution. A prompt is at the end.
- **The domain crate does not change.** `cargo tree -p <core>_domain` must look exactly as it did after Capstone 2: no database driver, no `sqlx` types, no serialization derives. Persistence is an adapter ([2.8](../module_2/08-repositories-persistence-ignorance.md), [2.9](../module_2/09-architecture-styles.md)). If you feel the urge to add a derive to a domain type "for the driver", write a record struct in the adapter instead.
- **Database access library: your choice.** Typical options in Rust are `sqlx` (async, plain SQL, optional compile-time query checking that needs a database or an offline cache at build time) and `tokio-postgres` with a pool crate. Another is an ORM, which is allowed but hides the SQL this module wants you to see; if you pick one, explain in the ADR how you still control the exact statements and the transaction. Check each crate's current documentation; APIs change between versions.
- **PostgreSQL runs locally** (a container is the easiest way). **Tests that touch the database are real tests against a real PostgreSQL**, not mocks.
- **No `unwrap()`/`expect()` in non-test code.** Storage failures are typed errors.
- **SQL is written by hand**, and every index is justified by a named query (3.2).
- Keep notes in `notes/` and ADRs in `docs/adr/`.

---

## Suggested layout

```
shopflow/
  Cargo.toml
  docker-compose.yml               ← PostgreSQL for local dev and tests
  docs/adr/
    0001-module-structure.md       ← Capstone 2
    0002-locking-strategy.md       ← this capstone
    0003-database-choice.md        ← optional, short (3.7)
  crates/
    <core>_domain/                 ← unchanged
    <core>_app/                    ← ports (repository traits), use cases; unchanged unless the transaction boundary needs a port
    <core>_memory/                 ← in-memory adapter, kept: it's the fast test double and the contract reference
    <core>_postgres/               ← NEW: Postgres adapter; depends on <core>_app, <core>_domain and the DB library
      migrations/                  ← versioned SQL files
    repository_contract/           ← NEW (or a test module): the shared contract tests, generic over the repository
    app/                           ← composition root: creates the pool, runs migrations, wires adapters
  notes/
```

Whether the contract tests live in their own crate, in `<core>_app`'s test support, or in a `dev-dependency` crate is your call. Write the reason in your notes: it has to be usable from both adapter crates without pulling a database driver into the domain.

---

## Steps

### Step 0 — Decisions before code (30 min)

Write in `notes/`:

1. **Which aggregates persist now?** The core context's main aggregate and the stock-like resource that must not oversell (it may be the same aggregate or another; if your Capstone 1 model has no such resource, find the closest rule of the form "a limited quantity must not be exceeded").
2. **Data model per aggregate** ([3.1](01-data-models-and-trade-offs.md)): relational columns, child tables, or a `jsonb` column for a genuinely variable part. For each choice, one sentence and the query that decides it.
3. **The rule that must never break**, in "always true" form, and **which mechanism you expect to protect it** (constraint, atomic statement, version check, lock). You'll test this guess in Step 6.
4. **Schema and role layout:** one schema per context; a database role per context if you want the database to enforce ownership ([2.10](../module_2/10-modular-monolith.md)).
5. **Library choice** with two sentences of reasons.

### Step 1 — PostgreSQL and migrations (30–45 min)

- A `docker-compose.yml` (or equivalent) that starts PostgreSQL. A single command to bring it up and a single command to reset it.
- A migration tool wired in, with migrations as versioned SQL files in the repo.
- First migration: the schema (namespace) for the context. Rules from [3.6](06-zero-downtime-schema-changes.md): migrations are **additive** while a service is running; never edit an applied migration; no destructive change without an expand–contract plan.
- Check: the application can start against an empty database and bring it to the current schema; running it twice is harmless.

### Step 2 — Schema design (45–60 min)

For each persisted aggregate, in SQL:

- Table(s) for the root and its children. A primary key per table; **foreign keys only inside the context's schema**.
- A `version` column on the root, `NOT NULL`, starting at 0 or 1 (match your domain).
- **Constraints that mirror the invariants** that a constraint can express (3.3): `CHECK`, `UNIQUE`, partial unique indexes, `NOT NULL`. Write down which invariants a constraint *cannot* express and where they are enforced instead.
- **Indexes**: only those justified by a named query. For each, one line: the query, the column order and why ([3.2](02-how-indexes-work.md)). Include the **write cost** of any index you add to the busiest table.
- Run `EXPLAIN ANALYZE` on the three most important queries against **generated data** (at least 100,000 rows; a million is better). Save the plans in `notes/`. For one query, remove the index and record the difference.

### Step 3 — The Postgres repository adapter (90 min)

Implement the existing repository trait for PostgreSQL.

- **Mapping.** A record struct in the adapter for each table; conversion in both directions. Rehydration uses the narrow function from Capstone 2, **not** the public factory ([2.8](../module_2/08-repositories-persistence-ignorance.md)).
- **`get`**: loads the whole aggregate in a **fixed number of queries** (no query per child).
- **`save` of a new aggregate** and **`save` of an existing one** (decide whether the trait distinguishes them).
- **Version check in the same statement as the write**, so the compare and the set are atomic ([3.5](05-concurrency-control-in-practice.md)). Zero rows affected is `Conflict`. Decide how to tell "someone else changed it" from "it doesn't exist" (a second query is acceptable, because it only chooses the error).
- **Error translation.** Unique violations, serialization failures and deadlocks become domain-level errors; I/O failures become a typed storage error. The adapter never returns a driver error type through the trait. (Useful facts: PostgreSQL reports a unique violation as SQLSTATE `23505`, serialization failure as `40001` and deadlock as `40P01`.)
- **Children** are written inside the same transaction as the root, with the same version check covering the whole aggregate.

### Step 4 — Contract tests, shared by both adapters (45–60 min)

Turn the Capstone 2 repository tests into a **contract**: a set of test functions generic over the repository implementation, run once against the in-memory adapter and once against PostgreSQL. At minimum:

| Contract test | Asserts |
|---|---|
| save then load | the loaded aggregate equals the saved one, including children |
| unknown id | `NotFound` |
| stale writer | two loaded copies, both changed, saved in sequence: the second gets `Conflict { loaded, stored }` and the first change survives |
| version increments | saved version is exactly previous + 1 |
| creating the same id twice | a typed error, not a panic and not an overwrite |
| children round trip | order and content of child entities survive |
| refused command saves nothing | the stored aggregate is unchanged after a domain error |

Each database test must run **isolated**: its own schema or truncated tables, so tests can run in parallel without seeing each other's data. Decide how, and note it.

### Step 5 — The transaction boundary (45–60 min)

- Make the **unit of work explicit** ([3.3](03-transactions-and-acid.md), [2.8](../module_2/08-repositories-persistence-ignorance.md)): the application service begins the transaction, passes it to the repository (how you thread it through is a design decision: a generic parameter, a closure, a transaction object the repository methods accept), and commits. The trait must not hide a transaction inside `save`.
- Add a placeholder second write (an "audit" or "outbox" table row, which Capstone 9 will turn into the real outbox) in the *same* transaction as the aggregate save.
- Test **atomicity**: make the second write fail on purpose; assert the aggregate change was rolled back too.
- Make sure no external call (HTTP, publish) happens while a transaction is open.
- Keep the in-memory adapter working under the same use-case code, or document how it differs.

### Step 6 — Concurrency: the last 10 units (90–120 min)

This is the heart of the capstone.

1. **Write the test first, against a deliberately naive implementation** (read the stock, decide in Rust, write it back, no version check, no lock). **Make the test fail** on it. A concurrency test you have never seen fail proves nothing. Record how often it fails.
2. **Strategy A.** Implement reservation so that it never oversells, using one mechanism.
3. **Strategy B.** Implement it again with a *different* mechanism ([3.5](05-concurrency-control-in-practice.md) lists the options), behind the same function signature.
4. **The test**, for each strategy: stock of 10 units; **100 concurrent tasks** each try to reserve 1 unit, released at the same moment (a barrier) and each on its own connection from the pool. Assert, always:
   - exactly 10 succeed and exactly 90 fail with a *business* refusal ("insufficient stock"), not a technical error;
   - the stored quantity ends at exactly 0, never negative;
   - the sum of successful reservations equals 10 units;
   - no task panics, no deadlock error leaks out, no connection leaks (the pool is whole at the end).
5. **Repeat** the test at least 50 times in a loop (or 20 for each strategy) to catch rare interleavings.
6. **Vary the contention.** Run again with 10 tasks, with 1,000 tasks, and with 100 tasks over 100 *different* stock rows. Record the results in a table (template below).
7. **Add one multi-row case** if your domain has it (a reservation touching two stock rows): two tasks reserving the same two rows in opposite order must not deadlock ([3.5](05-concurrency-control-in-practice.md), deadlock section).

Throughout, think about the **pool**: 100 tasks and a pool of 20 connections is a different experiment from 100 tasks and 100 connections. State your pool size and why.

### Step 7 — Retry policy (30 min)

For whichever strategy reports a conflict instead of waiting:

- A bounded retry with jittered delay, wrapped around the whole use case (reload, decide again).
- Test: the attempt limit is respected; a persistent conflict surfaces as a typed error rather than looping.
- Record the number of **attempts per success** at 10 and at 100 tasks. Compare with the `n(n+1)/2` estimate from 3.5.

### Step 8 — ADR 0002: locking strategy (45 min)

Template:

```markdown
# ADR 0002: Concurrency control for <aggregate / resource>

Status: accepted · Date: YYYY-MM-DD

## Context
The rule that must never break; the contention you expect (writers per second on the hottest
row; how many tasks compete for the last units); the transaction length; the isolation level
the connection uses (stated, not assumed).

## Decision
Which mechanism protects which rule (aggregate version, atomic statement, row lock, constraint),
at which isolation level, with which retry policy.

## Evidence
The results table from Step 6, the failing naive test, the plans if relevant.

## Alternatives considered
At least two others, and why each was not chosen *for this rule* (not in general).

## Consequences
What this costs: lock hold time, retries, hot rows, behavior at 10× the load.

## Revisit when
A measurable trigger (contention level, aggregate size, latency target).
```

### Step 9 — *(Optional)* Migration rehearsal (45 min)

Fill a table with a million rows. Run a loop that inserts and reads continuously from a second process. Perform a rename with the expand–contract steps from 3.6, and then the "one-step" rename for comparison. Record errors seen by the loop, lock waits (`pg_stat_activity`, `pg_locks`) and time taken. Include it in `notes/`.

---

## Results table template (Step 6)

| Strategy | Tasks | Stock rows | Pool size | Successes | Wall time (total) | p50 / p99 per task | Attempts per success | Failures that were technical |
|---|---|---|---|---|---|---|---|---|
| naive (expected to fail) | 100 | 1 | | | | | | |
| A: … | 10 | 1 | | | | | | |
| A: … | 100 | 1 | | | | | | |
| A: … | 1,000 | 1 | | | | | | |
| A: … | 100 | 100 | | | | | | |
| B: … | (same rows) | | | | | | | |

A good ADR refers to this table.

---

## Test cases your code must pass (checklist)

- [ ] Contract tests pass against the in-memory and the Postgres adapter.
- [ ] Stale writer gets `Conflict`; first write survives.
- [ ] Failure of the second write in a unit of work rolls back the first.
- [ ] The naive implementation **fails** the 100-task test (show it).
- [ ] Both strategies pass the 100-task, 10-unit test 50 times in a row.
- [ ] No negative stock under any contention level tried.
- [ ] Retry limit respected; persistent conflict is a typed error.
- [ ] Opposite-order multi-row reservations do not deadlock (if applicable).
- [ ] `cargo tree -p <core>_domain` unchanged from Capstone 2.

---

## What good code contains

- The version compare and the version increment are **in the same SQL statement** as the data change.
- `rows_affected` is checked on every write, and each zero is turned into a deliberate outcome.
- The aggregate is loaded and saved whole, with a **fixed number of queries**.
- Transactions are **short** and begin/commit in one place; no await on slow external work while one is open.
- Locks, if any, are taken in a **documented order**.
- Retries wrap the whole use case, **reload** the aggregate each time, are bounded and jittered.
- SQL lives in one module of the adapter; no SQL strings in the application or domain crates.
- Errors from the driver never cross the trait boundary.
- Tests use real PostgreSQL, are isolated from each other and clean up after themselves.
- Indexes are few, and each has a name-able query.

## Typical bugs to avoid

- **Read-modify-write in Rust** (`let q = load(); save(q - 1)`) with a version check missing or checked in a separate statement.
- **Check then write** in two statements under Read Committed, with no lock.
- **Forgetting to bump the version** on one code path (children changed, root version not).
- **Treating zero rows as success** (or as a crash).
- **Pool-induced deadlock:** tasks each hold a connection while waiting to acquire another from the same pool; when all connections are taken, nothing progresses. Keep one connection per unit of work.
- **A test that can't fail:** all tasks run sequentially because the runtime has one thread or the pool has one connection. Use a multi-threaded runtime and enough connections, and check that tasks overlap.
- **Shared database state between tests**, producing flaky results that look like concurrency bugs.
- **Swallowing `40001` or `40P01`** into a generic error.
- **A transaction left open on an early return**, holding locks. (Make the transaction a value that rolls back on drop, as in the 3.3 sketch.)
- **Non-deterministic lock order** (`UPDATE … WHERE id IN (…)` with unordered ids).
- **A migration that rewrites a big table** while you're "just adding a column" (check each statement against the 3.6 table).
- **Optimistic retry without jitter**, so the retries collide again in lockstep.

---

## Self-review checklist

**Domain boundary**
- [ ] The domain crate has no new dependencies and no storage-shaped types.
- [ ] Repository trait signatures are unchanged, or changes are in domain terms and justified.

**Schema**
- [ ] Constraints mirror every invariant a constraint can express; the others are listed with their enforcement point.
- [ ] Every index has a named query and a recorded plan.
- [ ] Foreign keys stay inside one schema.

**Adapter**
- [ ] Atomic version check in the write statement; `Conflict` carries both versions or an equivalent.
- [ ] Error translation covers `23505`, `40001`, `40P01`, not-found and I/O.
- [ ] Whole-aggregate load in a fixed number of queries.

**Transactions**
- [ ] The application service owns the boundary; `save` doesn't open a hidden transaction.
- [ ] An atomicity test exists and fails if the second write is moved outside the transaction.

**Concurrency**
- [ ] The naive version fails the test; both real strategies pass it repeatedly.
- [ ] The results table is filled with measured numbers.
- [ ] The pool size and runtime flavor are stated.

**ADR**
- [ ] The decision refers to evidence, names alternatives per rule, and has a "revisit when" trigger.

---

## Common mistakes

- **Writing the implementation, then a test that happens to pass.** Write the failing test first.
- **Testing with 2 tasks** and calling it concurrency.
- **Declaring victory after one green run** of a randomized interleaving.
- **Measuring only throughput.** Record latency percentiles and attempts per success.
- **Putting the retry loop inside the repository.** The retry must re-run the *decision*, which lives in the application service.
- **Letting the ORM or query macros leak** records into the application crate.
- **Using Serializable "to be safe"** without a retry loop and without noting its cost.
- **Skipping the ADR evidence section**, so it reads as an opinion.
- **Over-indexing** the first schema "just in case".

---

## Getting feedback

> "I'm learning data fundamentals in Rust and PostgreSQL. Below are my migrations, my schema and constraints, my Postgres repository adapter, my contract tests, my unit-of-work code, my two reservation strategies, the 100-task test with the results table, and ADR 0002. Act as a demanding reviewer. Don't rewrite my code. Challenge: any place where a check and a write are not atomic, any invariant enforced only in application code that a constraint could enforce, any missing handling of zero rows, serialization failures or deadlocks, any transaction that can stay open across slow work, indexes without a named query, tests that cannot fail or that share state, retry logic that doesn't reload or has no jitter, and ADR claims without evidence. Ask me questions where my reasoning is missing, and mark each finding as bug, design smell or style."

Paste the real code and the real numbers. Then fix the findings and add a short "Revisions" section to ADR 0002.

---

## Done when

- `cargo test` passes with a local PostgreSQL, including the 100-task test repeated, and the in-memory-only tests still run without a database.
- You can explain, for each protected rule, which mechanism protects it and what happens at 10× the contention.
- You can show a failing run of the naive implementation.
- ADR 0002 is written with evidence.
- You can walk through one use case from handler to commit: where the transaction begins, which statements run, where the version is checked, and what each error becomes.
