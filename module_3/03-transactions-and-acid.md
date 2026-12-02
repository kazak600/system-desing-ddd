# 3.3 Transactions and ACID

> Module 3 · 45 min · Previous: [3.2 How indexes work](02-how-indexes-work.md) · Next: [3.4 Isolation levels and anomalies](04-isolation-levels-and-anomalies.md)

## Done when you can

- Explain each ACID property precisely, including what it does *not* guarantee.
- Explain why atomicity is about aborting safely, not about concurrency.

---

## What a transaction is for

A **transaction** groups several reads and writes into one logical unit that the database treats specially. It is a **programming-model promise**: "from your code's point of view, either all of this happened or none of it did, and other users don't see a half-done state". Without it, every error path in your application would have to repair partial writes by hand, and concurrent users would see inconsistent snapshots.

The acronym ACID (Härder and Reuter, 1983) bundles four properties. They are not equally well defined, and they are implemented differently by different databases. Kleppmann in [DDIA] makes the point sharply: in practice "ACID" has become partly a marketing term, and one database's ACID is not another's. When a database says "we support ACID", ask which of the four, with what settings, and what the failure behavior is. This chapter gives you the precise meaning of each letter so you can ask.

A running Kestrel example. At **pickup**, a counter agent triggers these changes in Rental Operations' database:

```sql
begin;
  update rentals set status = 'PickedUp', car_id = 'AB-123-CD', picked_up_at = now()
   where id = 5001 and status = 'Reserved';
  insert into inspections (rental_id, kind, fuel_level, mileage_km) values (5001, 'CheckOut', 100, 41250);
  update cars set status = 'OnRental' where plate = 'AB-123-CD' and status = 'Ready';
commit;
```

Three writes, one business fact: "this car is now on this rental". If the second fails and the first succeeded, you have a rental in state `PickedUp` with no inspection, and the first damage dispute is unwinnable. A transaction makes that outcome impossible.

---

## A: Atomicity

### What it guarantees

**Atomicity** means a transaction's writes are applied **all or nothing**. If the transaction **aborts** (an error, a constraint violation, an explicit `ROLLBACK`, a crash before `COMMIT`), the database undoes every change it made, and nobody ever sees a partial result. The application can **safely retry**.

The better name, which Kleppmann proposes, is **abortability**: the property is "if something goes wrong halfway, you can abort and be left with a clean state".

I ran this on PostgreSQL to show it. The table has a unique partial index "a car has at most one open rental" and a `CHECK (sold <= cap)`:

```sql
begin;
insert into r3 values (1, 'AB-123', 'PickedUp');   -- OK
insert into r3 values (2, 'AB-123', 'Reserved');   -- ERROR: duplicate key value violates unique constraint "one_open_rental_per_car"
rollback;
select count(*) from r3;                           -- 0: the first insert is gone too
```

And in a transaction, after *any* error PostgreSQL marks the transaction as aborted: later statements are refused, and even a `COMMIT` is answered with a `ROLLBACK`:

```sql
begin;
update sl3 set sold = sold + 1;   -- OK (sold = 11, cap = 11)
update sl3 set sold = sold + 1;   -- ERROR: violates check constraint
commit;                            -- reports ROLLBACK; sold is still 10
```

### What it does *not* guarantee: it is not about concurrency

This is the second "Done when you can" line, and it's the most common confusion. In everyday programming, "atomic" often means "indivisible with respect to other threads": an atomic counter, an atomic compare-and-swap. In ACID, **atomicity has nothing to do with concurrent access**. It says what happens when a transaction *fails*; it says nothing about what *other transactions see while it runs*. That is **isolation**, the "I" (3.4).

A test of understanding: two transactions run at the same time, both read `sold = 10`, both write `sold = 11`. Did atomicity fail? **No.** Each transaction was individually all-or-nothing. The lost update was an *isolation* failure (3.4). Atomicity is silent on it.

What atomicity covers:

- A crash in the middle of the transaction (power loss after the second write): on restart, the database uses its **write-ahead log** to undo the partial work.
- An application exception, a dropped connection, a constraint violation: the transaction is aborted and rolled back.
- A `ROLLBACK` you issue deliberately after deciding the business rule fails.

What atomicity does **not** cover:

- **Anything outside the database.** An HTTP call to the payment provider made inside your transaction cannot be rolled back. If you call the provider, then the commit fails, the card was charged but your database says nothing happened. This failure mode is the root of Modules 5 and 9: outbox, sagas, idempotency.
- **The ambiguity of `COMMIT`.** If the connection drops *after* your application sent `COMMIT` and before it got the reply, **you do not know** whether the transaction committed. Retrying blindly may apply it twice. The fix is idempotency (9.3): design the operation so that a repeat is harmless, for example by checking a unique business key.
- **Application memory.** The database rolls back the rows; your in-memory aggregate still holds the changed state. After an aborted transaction, discard the aggregate and reload it.

### How atomicity is implemented, briefly

Most engines write changes to a **write-ahead log (WAL)** *before* applying them to data pages, and record commit as a marker in the log. After a crash, recovery replays committed work and ignores or undoes uncommitted work. Module 11.2 covers it in depth. PostgreSQL's MVCC (3.4) gives it a convenient trick: a row written by an aborted transaction is simply never visible, so rollback is nearly free.

### A Rust illustration: ownership makes "commit or roll back" hard to forget

Rust's ownership rules can encode the transaction lifecycle. The toy below is an in-memory store, not a database. The pattern is the point: `commit` takes `self` **by value**, so after committing you cannot use the transaction again, and `Drop` rolls everything back if the transaction goes out of scope without `commit`, including on early `return`, the `?` operator or a panic. This snippet compiled and its test passed.

```rust
pub struct Tx<'a> {
    db: &'a mut Db,
    undo: Vec<(&'static str, Option<i64>)>, // key and its previous value
    done: bool,
}

impl Tx<'_> {
    pub fn put(&mut self, k: &'static str, v: i64) {
        self.undo.push((k, self.db.rows.get(k).copied()));
        self.db.rows.insert(k, v);
    }
    // `self` by value: after commit the transaction no longer exists.
    pub fn commit(mut self) { self.done = true; }
}

impl Drop for Tx<'_> {
    // Dropped without commit (early return, `?`, panic): undo everything.
    fn drop(&mut self) {
        if self.done { return; }
        while let Some((k, old)) = self.undo.pop() {
            match old {
                Some(v) => { self.db.rows.insert(k, v); }
                None => { self.db.rows.remove(k); }
            }
        }
    }
}
```

*Rust notes:* `Drop` is a trait whose `drop` method runs automatically when a value goes out of scope (like a destructor). `'a` is a lifetime: the transaction borrows the database and cannot outlive it, and `&'a mut Db` means only one open transaction at a time. `Option<i64>` records "there was no previous value" as `None`. `Db` (a `HashMap`) and its constructor are left out. Real Rust database libraries use the same shape: a transaction value that rolls back on drop unless you commit it.

---

## C: Consistency

### The letter that doesn't belong

The "C" is the odd one out. **Atomicity, isolation and durability are properties of the database. Consistency is a property of your application's data**: the "invariants" you want to always hold. The database cannot know that "a car has at most one open rental" or "sold ≤ fleet size × 1.10" unless you tell it, and the transaction mechanism only helps you preserve those invariants if you write the transaction correctly.

Kleppmann's summary, which you should remember: **the application defines what "consistent" means, the database provides atomicity and isolation as tools to preserve it, and "consistency" in ACID is the application's responsibility.** Kleppmann suspects the letter was added mostly to make the acronym work.

(The word "consistency" has at least four unrelated meanings in this course: ACID consistency here; **replica consistency** and "eventual consistency" (Module 6); **consistent hashing** (Module 7); and the **CAP theorem's** "C", which is really linearizability (6.6). Whenever you read the word, ask which one.)

### What the database *can* enforce for you

The database enforces **declared constraints** on every write, inside the transaction:

| Constraint | Example at Kestrel |
|---|---|
| `NOT NULL`, types | `total_cents integer not null` |
| `UNIQUE` / primary key | one rental per rental id |
| **Partial unique index** | `create unique index one_open_rental_per_car on rentals (car_id) where status in ('Reserved','PickedUp')`: "a car has at most one open rental", enforced even if two requests race |
| `CHECK` | `check (sold <= cap)` on the sell-limit row |
| `FOREIGN KEY` | an inspection references a rental (inside one context's schema; across schemas, see [2.10](../module_2/10-modular-monolith.md)) |
| Exclusion constraints (PostgreSQL) | "no two reservations of one car with overlapping date ranges" |

These are the strongest guarantees you have, because they hold for **every** writer: the Rust service, a migration script, a person with a SQL console. A rule that lives only in application code is true only until someone writes around the application. For rules a constraint can express, **use one as the last line of defense**, even though the domain model also checks it ([2.4](../module_2/04-aggregates-consistency-boundaries.md)). The domain check gives a good error message; the constraint gives the guarantee.

### What the database *cannot* enforce

Anything that needs knowledge or logic it doesn't have: "the free upgrade goes to the next class up only when the booked class has no ready car" (a business rule over several rows), "the total of the invoice lines equals the invoice total" (possible with triggers, but usually application code), "the deposit hold was placed with the payment provider" (an external fact). For those, **your transaction must read what it depends on and write the result atomically**, and you must pick an isolation level or locking strategy that makes that read-then-write safe (3.4, 3.5). A transaction that checks a rule against stale data and then writes is atomic and *inconsistent*.

**Common misreading:** "my database is ACID, so my data is always consistent." No: it is consistent *with respect to the invariants you encoded as constraints or protected with the right isolation*, and no further.

---

## I: Isolation

**Isolation** means concurrently running transactions don't interfere with each other: ideally each behaves as if it ran alone. The textbook ideal is **serializability**: the result is the same as if the transactions had run one at a time in some order.

In practice almost no production database runs everything serializably by default, because it is expensive. They offer **weaker isolation levels** that allow some anomalies (dirty reads, lost updates, write skew) in exchange for speed. "ACID" does not tell you which level you get. PostgreSQL's default is Read Committed and MySQL InnoDB's is Repeatable Read; neither is serializable (3.4).

Hold this for now: **isolation is a spectrum, atomicity is not.** Chapter 3.4 is entirely about the spectrum.

---

## D: Durability

**Durability** means that once a transaction has been reported as committed, its data **survives a crash**. Mechanically: before `COMMIT` returns, the database forces the commit record (and the changes it depends on) to **non-volatile storage** (an `fsync` of the WAL) so that a restart recovers it.

What durability does not mean:

- **It is not "can never be lost".** It's "survives the failures the system was designed for". A single-node database survives a process crash and power loss. It does **not** survive the loss of the disk or the machine. For that you need **replication** to another machine (Module 6), and then you must ask: durable *where*, and *when did the replica acknowledge*? A commit acknowledged by the primary but not yet shipped to a follower is lost if the primary is destroyed, and the follower is promoted.
- **It can be traded away on purpose.** PostgreSQL's `synchronous_commit = off` returns success before the WAL reaches disk. A crash can lose the most recent commits (a fraction of a second of them), but cannot corrupt the database. This is a legitimate tuning for data you can regenerate, such as a price cache or telemetry samples. It is a catastrophe for payments.
- **Hardware and software lie.** Disks and file systems that acknowledge an `fsync` that didn't happen, misconfigured storage, and bugs have all lost "durable" data. [DDIA] collects such stories.
- **A backup is not durability.** Durability protects committed data from crashes in running time; backups protect against human error and corruption. You need both.

**Cost model.** Each durable commit waits for a disk flush: milliseconds on a network disk, well under a millisecond on a good local NVMe. That latency bounds the number of sequential commits per second on one connection. Databases use **group commit** (several transactions share one flush) to recover throughput. It's one reason "fewer, larger transactions" is faster per row, and one reason a 10,000-row import done as 10,000 commits is slow.

---

## ACID in other worlds

- **Many NoSQL databases** guarantee atomicity only **within a single document or row**, and some give no multi-record transaction at all. That is enough when the unit of change is one aggregate (compare [2.5](../module_2/05-designing-aggregates-size.md): "an aggregate is the transaction boundary"), and not enough when a business operation spans several records. Check the specific database: some have added multi-document transactions since, with cost and limits.
- **"BASE"** (basically available, soft state, eventually consistent) was coined as a deliberate pun on ACID and isn't a precise specification. Don't use it as if it were.
- **Across services**, there is no ACID transaction. You get sagas and compensation (Module 9) or two-phase commit (8.9), each with its own failure modes. This is why Module 2 insisted that **one transaction changes one aggregate** and that you never share a database transaction across two modules ([2.10](../module_2/10-modular-monolith.md)).

---

## Transactions and your domain model

Three design rules that connect this chapter to Module 2:

1. **One transaction per aggregate change.** The aggregate boundary is the consistency boundary ([2.4](../module_2/04-aggregates-consistency-boundaries.md)); the transaction is its mechanism. Reaching for a transaction over several aggregates is usually a sign that the boundary is wrong or that the rule can be eventually consistent.
2. **Make the transaction boundary explicit.** [2.8](../module_2/08-repositories-persistence-ignorance.md) warned against a `save` that opens its own transaction: then a use case can't make "save aggregate + write outbox row" atomic. The application service owns the unit of work: begin, load, call domain, save, write outbox, commit. Capstone 3 has you design this.
3. **Keep transactions short.** A transaction holds locks and a snapshot until it ends. Never wait on a network call or a human inside one.

---

## How transactions fail in production

- **The long transaction.** A job opens a transaction, reads 2 million rows over 20 minutes, and writes at the end. It holds a snapshot that prevents vacuum from cleaning dead rows (the table bloats), keeps locks (other writers queue) and has a big rollback if it fails.
- **`idle in transaction`.** The application begins a transaction, does an HTTP call, and the connection sits idle holding locks. A single stuck request can freeze a hot row for everyone. PostgreSQL has `idle_in_transaction_session_timeout` for this.
- **Side effects inside the transaction.** Sending an email, publishing to a broker, calling a provider. The database rolls back; the world doesn't.
- **ORM implicit transactions and autocommit.** Without an explicit transaction, each statement commits alone, and your three-step pickup is three transactions. A failure after the second leaves a half-done business operation, with no error in sight.
- **Catching the error and carrying on.** In PostgreSQL, after a failed statement the transaction is aborted: you must roll back (or use a savepoint). Code that swallows the exception and continues gets "current transaction is aborted" errors, or worse, in other databases, a commit of partial work.
- **Assuming `COMMIT` succeeded.** On a network error at commit time, the outcome is unknown. Without idempotency, a retry double-applies.
- **Treating the default isolation level as "safe".** See 3.4.
- **Huge batch transactions.** One transaction for a 50-million-row update: locks, WAL volume and replication lag. Split into batches (3.6).

---

## Common misconceptions

- **"Atomicity means no one else can interfere."** It means all-or-nothing on failure. Interference is isolation.
- **"ACID databases keep my data consistent."** They enforce the constraints you declare and give you tools; the invariants are yours.
- **"Durable means it can't be lost."** It means it survives the failures the system is built for; losing a single machine's disk is not among them without replication.
- **"A transaction can include an API call to the payment provider."** The call is outside the database's control and can't be rolled back. Use the patterns of Module 9.
- **"Higher isolation always costs more, so use the lowest."** It costs more *on average*, but the cost of a wrong-data bug is not in the benchmark. Choose per use case (3.4).

---

## Try it (10 min)

Kestrel's **return** flow: the agent records the check-in inspection (rows in `inspections` and `damage_marks`), sets the rental to `Returned`, sets the car to `Returned` (awaiting turnaround), and Payments is asked to capture the final amount and release the deposit hold.

1. Which of these steps belong in **one database transaction**, and which can't? Why?
2. If the payment capture call times out and you don't know whether it succeeded, what does that say about atomicity? What does it say about what you should do next (hint: *idempotency*)?
3. Write down two invariants of the return flow and say, for each, whether a **database constraint** could enforce it.
4. The agent's connection drops after `COMMIT` is sent. List the states the world could be in and how the application should find out which one it is.

---

## Apply it at work

- Find a business operation in your system that touches several records or several tables. Is it one transaction? Prove it: where does `begin` and `commit` happen? What if the process dies after the second write?
- Find a place where your code calls something external (HTTP, a broker, email) while a transaction is open or between two writes. What happens on rollback?
- List three invariants of your most important data. For each: is there a constraint in the database, or is it only checked in code? What would a direct SQL fix by a support engineer do to it?

---

## Self-test

**1. Explain each ACID property precisely, including what it does *not* guarantee.**

<details>
<summary>Model answer</summary>

**Atomicity:** a transaction's writes are all applied or none are; on failure or crash they are rolled back and the transaction can be safely retried. It does not mean anything about concurrent access, and it does not undo effects outside the database. **Consistency:** the application's invariants hold before and after the transaction; the database provides constraints and the other three properties as tools, but defining and preserving the invariants is the application's job. **Isolation:** concurrent transactions don't interfere; the ideal is serializability, but most databases default to weaker levels that allow some anomalies. **Durability:** once commit is acknowledged, the data survives a crash of the system (via the write-ahead log flushed to disk). It does not protect against loss of the machine or disk without replication, can be configured away (`synchronous_commit = off`), and is not a backup.

</details>

**2. Why is atomicity about aborting safely, not about concurrency?**

<details>
<summary>Model answer</summary>

In ACID, atomicity describes what happens if a transaction fails partway: the database undoes its partial writes so the state is as if the transaction never ran, which makes retrying safe. What other transactions can see while it runs, and whether two transactions can overwrite each other, is the job of isolation. Two transactions that both read `sold = 10` and both write 11 are each atomic and still lose an update; that's an isolation failure. The word "atomic" in multithreaded programming (indivisible with respect to other threads) is a different concept.

</details>

**3. Why can't the database guarantee "consistency" on its own?**

<details>
<summary>Model answer</summary>

Because consistency means the application's business rules hold, and the database only knows the rules it was told about through constraints (unique, not null, check, foreign key, exclusion). Rules that need domain logic or external facts aren't expressible, and even for expressible ones, a transaction that checks a rule against data that changes concurrently can break it unless isolation or locking protects the check. The database gives tools (atomicity, isolation, constraints); the application must use them correctly.

</details>

**4. A service calls the payment provider, then writes the result to its database inside a transaction; the commit fails. What's wrong, and what's the general lesson?**

<details>
<summary>Model answer</summary>

The provider call is a side effect outside the transaction. The database rolls back but the charge stays, so money moved and the system has no record. The general lesson is that atomicity only covers the database; operations spanning external systems need idempotency keys, an outbox, or a saga with compensation (Module 9). Order the steps so that a failure leaves a recoverable state, and make each step safely repeatable.

</details>

**5. *Practice:* Pick one business operation in your capstone and list the writes it performs. Draw a line around what must be in one transaction, name the invariants it preserves, and mark which can be database constraints.**

<details>
<summary>What a good answer contains</summary>

- A concrete operation (a command of the core context), with every write listed, including any event or outbox row.
- A transaction boundary that matches *one aggregate*, with a reason for anything that goes beyond it.
- At least three invariants in "always true" form, each marked: enforced by constraint / enforced by domain code under a chosen isolation or lock / eventually consistent by choice.
- At least one `UNIQUE`, partial unique or `CHECK` constraint written out in SQL.
- Any external call identified, placed outside the transaction, with its failure handling noted.

</details>

---

## Go deeper

- [DDIA] Kleppmann, the chapter on transactions, the opening section on "The Slippery Concept of a Transaction" and the sections on the meaning of ACID and single- vs multi-object operations. *Why:* the best dissection of what each letter promises, and the "abortability" argument. Look up the chapter number in your edition's table of contents.
- PostgreSQL documentation, *Transactions* (tutorial) and *Reliability and the Write-Ahead Log*. *Why:* what `COMMIT` does on disk and what `synchronous_commit` changes.
- [DBI] Petrov, the chapter on transaction processing and recovery. *Optional (Module 11.2):* how WAL and recovery implement A and D.
- Härder and Reuter, "Principles of Transaction-Oriented Database Recovery" (1983). *Optional:* where the acronym comes from; I haven't re-read it for this chapter.
