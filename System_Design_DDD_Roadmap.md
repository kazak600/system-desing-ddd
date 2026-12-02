# System Design & Domain-Driven Design — Learning Roadmap

For an experienced developer closing knowledge gaps in DDD, distributed systems and system design. Practice language: Rust.

**Structure:** 3 phases (Beginner → Intermediate → Expert) · 15 modules · 114 topics of 30–60 minutes · one capstone step and one design kata per module.

---

## How to use this plan

1. **One topic = one session of 30–60 minutes.** Read or watch the sources, then write a short note in your own words (5–10 sentences).
2. **Mark a topic done only when you can do everything under "Done when you can"** — without notes. Those lines are your self-test: answer them out loud or in writing.
3. **Practice is separate from topics.** Each module ends with a capstone step (code) and a kata (design on paper). Budget 2–4 hours for each. Don't skip them: the practice is where the knowledge becomes a skill.
4. **Suggested rhythm at about 5 hours a week:** 3–4 topics plus one practice session. At that pace, Phase 1 takes about 3 months, Phase 2 about 4 months, Phase 3 about 3–4 months. Going slower is fine; skipping practice is not.
5. **Skip what you already know.** If you can already answer every "Done when you can" line for a topic, test yourself honestly and mark it done.
6. **Track progress** by replacing `[ ]` with `[x]` in the tracker below. Most Markdown editors (Obsidian, VS Code, GitHub) render these as clickable checkboxes.

Topic estimates add up to about 86 hours of reading and learning, plus practice.

---

## Study method — suggestions

- **One primary source per topic.** The "Read" line often lists several; pick one and treat the others as optional.
- **Write to learn.** Keep a `notes/` folder in your capstone repo with one short note per topic. Writing exposes gaps that reading hides.
- **Weekly 15-minute review.** Pick 2–3 completed topics at random and answer their "Done when you can" lines again. Retrieval a few weeks later is what moves knowledge into long-term memory.
- **Connect to your job.** After each module, write one paragraph: "Where does this show up in the system I work on, and what would I change?" This is often the most valuable exercise in the plan.
- **Use AI as a tutor, not an answer machine.** Paste a topic and its "Done when you can" lines into Gemini or Claude and ask it to quiz you. Give it the source text when possible: it will make fewer factual mistakes. Ask it to review your designs and code, not to write them.
- **Keep ADRs in the capstone repo.** Every significant decision gets a short record (context, decision, alternatives, consequences). By the end you will have a portfolio of reasoned decisions.
- **Find a study partner or explain to colleagues.** Explaining a topic is the fastest way to find out whether you understand it.
- **Verify sources.** I've referred to books and sources by name and topic rather than chapter numbers, and I listed them from memory without checking current links. Look titles up before you buy or read, and use each book's table of contents to find the relevant section.

---

## The capstone project

One Rust codebase (a Cargo workspace) that grows through the whole plan: the backend of an **online store** (working name: *ShopFlow*). Typical contexts you will likely discover in Module 1: Catalog, Ordering, Inventory, Payments (with a fake external payment provider), Shipping, Notifications — but run the discovery yourself rather than copying this list.

- **Phase 1:** a modular monolith with PostgreSQL and Redis, a rich domain model in the core context, and an HTTP API.
- **Phase 2:** extracted services, Kafka (or an alternative), outbox, sagas, idempotency, resilience and tracing. Plus a separate Raft implementation.
- **Phase 3:** a separate mini key–value store, performance work, multi-region design, and professional architecture documentation.

---

## Source abbreviations

| Code | Source |
|---|---|
| [LDDD] | Vlad Khononov — *Learning Domain-Driven Design* |
| [IDDD] | Vaughn Vernon — *Implementing Domain-Driven Design* |
| [DDDR] | Eric Evans — *Domain-Driven Design Reference* (free PDF, domainlanguage.com) |
| [EAD] | Vaughn Vernon — "Effective Aggregate Design" (3-part essay series, free) |
| [CREW] | DDD Crew — github.com/ddd-crew (Core Domain Charts, Bounded Context Canvas, Context Mapping, EventStorming glossary) |
| [ES] | Alberto Brandolini — *Introducing EventStorming* (Leanpub) |
| [MF] | martinfowler.com (articles and bliki) |
| [DDIA] | Martin Kleppmann — *Designing Data-Intensive Applications* |
| [DBI] | Alex Petrov — *Database Internals* |
| [KL] | Martin Kleppmann — Cambridge "Distributed Systems" lecture series (free on YouTube, notes on his site) |
| [MIT] | MIT 6.5840 (formerly 6.824) Distributed Systems — lectures and labs, free online (the lab code and tests are written in Go) |
| [MSP] | Chris Richardson — *Microservices Patterns* |
| [MS] | microservices.io — Chris Richardson's pattern catalog |
| [HP] | Ford, Richards, Sadalage, Dehghani — *Software Architecture: The Hard Parts* |
| [FSA] | Richards & Ford — *Fundamentals of Software Architecture* |
| [BEDM] | Adam Bellemare — *Building Event-Driven Microservices* |
| [RI] | Michael Nygard — *Release It!* |
| [ABL] | Amazon Builders' Library — aws.amazon.com/builders-library |
| [MBB] | Marc Brooker's blog — brooker.co.za/blog |
| [JEP] | Jepsen analyses — jepsen.io |
| [SRE] | Google — *Site Reliability Engineering* (free at sre.google) |
| [SDI] | Alex Xu — *System Design Interview*, volumes 1 and 2 |
| [SDP] | The System Design Primer — github.com/donnemartin/system-design-primer |
| [TT] | Skelton & Pais — *Team Topologies* |
| [SP] | Brendan Gregg — *Systems Performance* |

If you buy only three books, start with [LDDD], [DDIA] and [MSP]. Many other sources are free.

---

## Phase 1 — Beginner: building blocks and boundaries

**Phase goal:** you can design a well-structured modular system with clear boundaries and justify each one, and you can sketch a standard web system (database, cache, queue, load balancer, API) with realistic numbers.

### Module 1 — Strategic DDD: understanding the business

#### 1.1 Why DDD exists · 40 min
**Learn:** Essential vs accidental complexity. What a domain model is: a purposeful simplification, not a copy of reality. How systems decay into a "Big Ball of Mud" when models are shared and boundaries are missing.
**Read:** [LDDD] introduction and the opening part on analyzing business domains; [MF] "Domain Driven Design" and "Big Ball of Mud" entries.
**Done when you can:**
- Explain the difference between a domain model and a database schema.
- Distinguish essential from accidental complexity with an example from your own work.
- Explain why "one model for the whole company" breaks down as a system grows.

#### 1.2 Domain, subdomains, problem space vs solution space · 40 min
**Learn:** The business domain is divided into subdomains (problem space: how the business works). Bounded contexts and models are your design choices (solution space: how the software is divided). Mixing these up is the most common DDD confusion.
**Read:** [LDDD] part on business domains and subdomains; [DDDR] definitions of domain, subdomain and bounded context.
**Done when you can:**
- Define domain, subdomain, bounded context and model, and say which belong to the problem space and which to the solution space.
- Explain why one subdomain can be implemented by several bounded contexts, and why one context can occasionally span more than one subdomain.
- Correct someone who says "a subdomain is a microservice."

#### 1.3 Core, supporting and generic subdomains · 45 min
**Learn:** Classification by business value: core (competitive advantage), supporting (needed, but not differentiating), generic (solved problem, buy it). Classification is about the business, not about technical difficulty.
**Read:** [LDDD] section on subdomain types; [CREW] Core Domain Charts overview.
**Done when you can:**
- Explain why a technically hard component can still be supporting or generic.
- State the investment strategy for each type: who works on it, build vs buy, how much design effort.
- Classify five subdomains of your current company and justify each choice in one sentence.

#### 1.4 Classifying in practice: Core Domain Chart and change over time · 45 min
**Learn:** Placing subdomains on two axes (business differentiation vs model complexity). How classifications move: core becomes generic when the market commoditizes it; generic can become core when a company decides to compete on it. The "everything is core" trap.
**Read:** [CREW] Core Domain Charts (GitHub repo with examples).
**Done when you can:**
- Draw a Core Domain Chart for the capstone domain.
- Give one real-world example of a capability that moved from core to generic.
- Explain what goes wrong when a team treats every subdomain as core.

#### 1.5 Ubiquitous language · 40 min
**Learn:** A shared, precise vocabulary between experts and developers, valid inside one boundary. Synonyms (two words, one concept) and homonyms (one word, several concepts). Keeping code names identical to business terms.
**Read:** [DDDR] Ubiquitous Language; [MF] "Ubiquitous Language".
**Done when you can:**
- Explain why ubiquitous language is defined per bounded context, not per company.
- Spot synonyms and homonyms in a requirement text and decide which to merge and which signal a boundary.
- Write a 10-term glossary for one part of the capstone domain.

#### 1.6 Knowledge crunching: learning a domain from experts · 40 min
**Learn:** How to extract domain knowledge: ask for concrete stories, edge cases and exceptions ("what happens when…?"), challenge vague terms, model together. Short intro to Domain Storytelling as an alternative to EventStorming.
**Read:** [LDDD] part on discovering domain knowledge; Domain Storytelling website or book by Hofer & Schwentner (overview only).
**Done when you can:**
- List five questions that reveal hidden business rules.
- Explain why concrete scenarios beat abstract requirement lists.
- Prepare a 30-minute interview plan for a domain expert in an area of your company you know poorly.

#### 1.7 Big Picture EventStorming · 60 min
**Learn:** The notation (domain events in past tense on a timeline, hot spots, actors, external systems), the flow of a session (chaotic exploration, enforcing the timeline, pivotal events, swimlanes), and how candidate boundaries emerge.
**Read:** [ES] overview and Big Picture chapters; [CREW] EventStorming glossary and cheat sheet; one recorded EventStorming talk on YouTube.
**Done when you can:**
- Explain each sticky-note type and why events are written in past tense.
- Run a solo EventStorming of the capstone domain (paper, Miro or Excalidraw) with at least 30 events.
- Identify pivotal events and use them to propose 4–6 candidate bounded contexts.

#### 1.8 Bounded contexts · 50 min
**Learn:** A bounded context is the boundary inside which one model and one language are consistent. Heuristics for drawing boundaries: language changes meaning, rules differ, rate of change differs, different team owns it. A bounded context is not automatically a microservice; it can be a module in a monolith.
**Read:** [LDDD] part on managing domain complexity; [MF] "Bounded Context"; [DDDR] Bounded Context.
**Done when you can:**
- Explain the difference between a subdomain and a bounded context in your own words.
- Name four heuristics for finding a boundary and apply them to the capstone.
- Explain why the same real-world thing (for example, a "Product") is modeled differently in Catalog, Inventory and Billing.

#### 1.9 Context mapping patterns · 50 min
**Learn:** Upstream/downstream relationships and the patterns: Partnership, Shared Kernel, Customer–Supplier, Conformist, Anti-Corruption Layer, Open Host Service, Published Language, Separate Ways. Each pattern describes both a technical integration and a team relationship.
**Read:** [LDDD] part on integrating bounded contexts; [CREW] Context Mapping cheat sheet.
**Done when you can:**
- Explain each pattern with one example and say which side carries the cost.
- Explain when an Anti-Corruption Layer is worth its cost.
- Draw a context map for the capstone with a pattern on every relationship.

#### 1.10 Designing a context: the Bounded Context Canvas · 45 min
**Learn:** Describing a context explicitly: purpose, strategic classification, domain roles, inbound and outbound communication, ubiquitous language, business decisions, assumptions and open questions.
**Read:** [CREW] Bounded Context Canvas (repo and examples).
**Done when you can:**
- Fill in a canvas for the most important capstone context.
- Explain how the canvas exposes a badly drawn boundary (for example, too many inbound dependencies or a vague purpose).

#### Capstone 1 — Strategic design of the capstone domain
Produce in your capstone repo (`/docs`): EventStorming result (photo or export), subdomain list with classification and Core Domain Chart, context map, one Bounded Context Canvas, glossary per context. No code yet.

#### Kata 1 — Strategic design of a food delivery company
Without looking at existing solutions: identify subdomains of a food delivery business (customers, restaurants, couriers, payments, support), classify them, propose bounded contexts and draw a context map. Write one page explaining your three hardest decisions.

### Module 2 — Tactical DDD: modeling business logic

#### 2.1 Choosing a modeling approach · 40 min
**Learn:** Transaction Script, Active Record and Domain Model, and when each fits. Supporting subdomains usually deserve the simpler options; rich domain models are for complex core logic.
**Read:** [LDDD] parts on implementing simple and complex business logic; Fowler's *Patterns of Enterprise Application Architecture* summaries on [MF].
**Done when you can:**
- Describe each approach and its failure mode when used in the wrong place.
- Pick an approach for each capstone context and justify it.

#### 2.2 Value objects · 40 min
**Learn:** Identity-less objects defined by their values: immutability, self-validation, equality by value, side-effect-free behavior. Avoiding primitive obsession (`string email`, `int64 cents`).
**Read:** [LDDD] section on value objects; [IDDD] Value Objects; [MF] "Value Object".
**Done when you can:**
- Explain why `Money` should be a value object and what goes wrong with `float64` amounts.
- Implement `Money` in Rust with currency, validation and safe arithmetic, and explain your design choices (private fields, constructor, no setters).
- Name three value objects in the capstone that you would otherwise model as primitives.

#### 2.3 Entities, identity and lifecycle · 35 min
**Learn:** Objects with identity that persists through state changes. Choosing identity (UUID, natural key, database sequence), lifecycle states and guarding transitions. Factories for complex creation.
**Read:** [LDDD] section on entities; [IDDD] Entities.
**Done when you can:**
- Explain the difference between an entity and a value object using two capstone examples.
- Model an order lifecycle as explicit states with forbidden transitions (for example, a cancelled order cannot be shipped).
- Explain the trade-offs between generated UUIDs and database-generated IDs.

#### 2.4 Aggregates: consistency boundaries · 60 min
**Learn:** An aggregate is a cluster of objects that must be consistent together, guarded by one root. Invariants are rules that must always hold. The rule of thumb: one transaction modifies one aggregate. Reference other aggregates by ID only.
**Read:** [LDDD] section on aggregates; [EAD] part 1.
**Done when you can:**
- Define "invariant" and give three examples from the capstone.
- Explain why external code may only change an aggregate through its root.
- Explain why aggregates reference each other by ID, not by object pointer.

#### 2.5 Designing aggregates: size and boundaries · 50 min
**Learn:** Why small aggregates are preferred: contention, locking and loading cost. Using eventual consistency between aggregates. How to tell whether an invariant is truly transactional or can be eventually consistent (ask the business).
**Read:** [EAD] parts 2 and 3.
**Done when you can:**
- Take an oversized aggregate (for example, `Customer` containing all orders) and redesign it into smaller ones.
- Explain the business question you should ask before splitting an invariant across aggregates.
- Explain how aggregate size affects concurrency under high load.

#### 2.6 Domain services and application services · 40 min
**Learn:** Domain services hold domain logic that does not belong to one entity (for example, a pricing calculation across aggregates). Application services orchestrate use cases: load, call domain, save, publish. Keeping application services thin.
**Read:** [IDDD] Services and Application sections; [LDDD] relevant sections.
**Done when you can:**
- Explain the difference and give one example of each from the capstone.
- Recognize an "anemic domain model" where all logic leaked into services.

#### 2.7 Domain events · 45 min
**Learn:** Immutable facts in past tense that something meaningful happened. Events vs commands. Internal domain events vs integration events published to other contexts. Collecting events in the aggregate and dispatching after saving.
**Read:** [IDDD] Domain Events; [MF] "Domain Event".
**Done when you can:**
- Explain the difference between `PlaceOrder` (command) and `OrderPlaced` (event).
- Explain why internal events and integration events should usually have different schemas.
- Explain the risk of publishing an event before the transaction commits.

#### 2.8 Repositories and persistence ignorance · 40 min
**Learn:** A repository gives collection-like access to aggregates (one repository per aggregate root). The domain does not know about SQL or ORMs. Optimistic concurrency with a version field.
**Read:** [IDDD] Repositories; [DDDR] Repositories.
**Done when you can:**
- Write a Rust repository trait for the order aggregate and explain where it is defined (domain or application module or crate) and why.
- Explain why there is no repository for child entities inside an aggregate.
- Explain how a version field prevents lost updates when two requests modify the same aggregate.

#### 2.9 Architecture styles: layered, hexagonal, clean · 50 min
**Learn:** The dependency rule (dependencies point toward the domain). Ports and adapters. How these styles relate to each other. When they are overkill (simple supporting contexts).
**Read:** Alistair Cockburn's "Hexagonal Architecture" article; [LDDD] part on architectural patterns.
**Done when you can:**
- Draw the package structure of one capstone context in hexagonal style and show the direction of every dependency.
- Explain why the domain package must not import the database driver.
- Explain when a simple layered or CRUD structure is the better choice.

#### 2.10 Modular monolith · 45 min
**Learn:** One deployable unit with strictly separated modules aligned with bounded contexts. Enforcing boundaries in Rust (crates in a Cargo workspace, `pub` / `pub(crate)` visibility, module APIs). Communication between modules through public interfaces or in-process events. Why "monolith first" is often the right default.
**Read:** Kamil Grzybek's articles on modular monoliths; [MF] "MonolithFirst".
**Done when you can:**
- Explain the advantages of a modular monolith over microservices for a new product.
- Show how Rust's visibility rules and crate boundaries prevent one module from reaching into another.
- Explain what makes a modular monolith easy to split later.

#### 2.11 Testing domain logic · 35 min
**Learn:** Testing aggregates without a database. Given–when–then with events ("given these past events, when this command, then these new events or this error"). Table-driven tests in Rust.
**Read:** The Rust Book chapter on testing; articles on testing DDD aggregates.
**Done when you can:**
- Write table-driven tests for the order aggregate's invariants.
- Explain why domain tests should not need a database or network.

#### Capstone 2 — Modular monolith skeleton
Create the Rust modular monolith (a Cargo workspace): one module per bounded context from Capstone 1, hexagonal structure inside the core context, `Money` value object, `Order` aggregate with invariants and state machine, domain events collected in the aggregate, in-memory repositories, full table-driven tests. Write your first ADR (architecture decision record) explaining the module structure.

#### Kata 2 — Model a cinema seat booking
Model the domain of a cinema ticket booking system: screenings, seats, reservations with time limits, payments. Identify aggregates and their invariants. Decide whether "a seat can only be sold once" belongs inside one aggregate and justify the size you chose.

### Module 3 — Data fundamentals

#### 3.1 Data models and their trade-offs · 50 min
**Learn:** Relational, document, key–value, wide-column and graph models. Schema-on-write vs schema-on-read. How access patterns should drive the choice.
**Read:** [DDIA] part on data models and query languages.
**Done when you can:**
- Explain where document databases shine and where joins make relational models better.
- Choose a data model for three different capstone contexts and justify each.

#### 3.2 How indexes work · 50 min
**Learn:** B-tree index structure at a high level, composite index column order, covering indexes, selectivity, and the write cost of every index. Reading a query plan.
**Read:** "Use The Index, Luke" (use-the-index-luke.com) first chapters; PostgreSQL `EXPLAIN` documentation.
**Done when you can:**
- Explain why an index on `(customer_id, created_at)` helps one query and not another.
- Read a PostgreSQL `EXPLAIN ANALYZE` output and point out a sequential scan and its cause.
- Explain why adding indexes slows down writes.

#### 3.3 Transactions and ACID · 45 min
**Learn:** What atomicity, consistency, isolation and durability actually guarantee, and the confusions around each letter (the "C" is mostly the application's responsibility).
**Read:** [DDIA] part on transactions.
**Done when you can:**
- Explain each ACID property precisely, including what it does *not* guarantee.
- Explain why atomicity is about aborting safely, not about concurrency.

#### 3.4 Isolation levels and anomalies · 60 min
**Learn:** Dirty reads, non-repeatable reads, phantoms, lost updates and write skew. Read committed, snapshot isolation (repeatable read) and serializable. Which anomalies each level prevents. Defaults in PostgreSQL (read committed) and MySQL InnoDB (repeatable read).
**Read:** [DDIA] sections on weak isolation levels and serializability; PostgreSQL documentation on transaction isolation.
**Done when you can:**
- Describe each anomaly with a concrete example.
- Explain write skew with the "doctors on call" example and why snapshot isolation does not prevent it.
- Say which isolation level your production database at work uses and what that means for your code.

#### 3.5 Concurrency control in practice · 45 min
**Learn:** Pessimistic locking (`SELECT … FOR UPDATE`), optimistic locking (version column, compare-and-set), atomic updates (`UPDATE … SET stock = stock - 1 WHERE stock > 0`), and deadlocks.
**Read:** PostgreSQL documentation on explicit locking; [DDIA] section on preventing lost updates.
**Done when you can:**
- Implement inventory reservation that never oversells, in two different ways, and compare them under high contention.
- Explain when optimistic locking performs badly.
- Explain how a deadlock happens and two ways to avoid it.

#### 3.6 Zero-downtime schema changes · 40 min
**Learn:** Expand–contract (parallel change): add the new structure, write to both, backfill, switch reads, remove the old one. Why rolling deployments make this necessary. Risky operations such as locking table rewrites.
**Read:** [MF] "Parallel Change"; PostgreSQL notes on which `ALTER TABLE` operations lock or rewrite tables.
**Done when you can:**
- Plan the steps to rename a column used by a running service without downtime.
- Explain why old and new application versions must both work with the schema during deployment.

#### 3.7 Choosing a database · 40 min
**Learn:** A decision framework: data model fit, consistency needs, query patterns, scale, operational maturity, team experience. Why "just use PostgreSQL" is a strong default and when it stops being one.
**Read:** [DDIA] introduction on reliability, scalability and maintainability; selected engineering blog posts on database migrations.
**Done when you can:**
- Name five criteria for choosing a database and rank them for the capstone.
- Explain two situations where a relational database is the wrong choice.

#### Capstone 3 — Real persistence
Replace in-memory repositories in the core context with PostgreSQL. Implement optimistic concurrency with a version column. Write a concurrency test: 100 concurrent tasks or threads try to reserve the last 10 units of stock; prove there is no overselling. Write an ADR for your locking strategy.

#### Kata 3 — Ticket sales for a popular concert
Design the database part of a ticketing system where 50,000 people try to buy 5,000 seats when sales open. Cover the schema, the locking strategy, what happens to held seats that are not paid, and which isolation level you need. Estimate the write load on the database.

### Module 4 — Building blocks of scalable systems

#### 4.1 Back-of-envelope estimation · 50 min
**Learn:** Latency numbers every programmer should know, powers of two, converting daily active users into requests per second, estimating storage and bandwidth, peak vs average load.
**Read:** [SDI] chapter on back-of-the-envelope estimation; [SDP] latency numbers section.
**Done when you can:**
- Estimate requests per second, storage per year and bandwidth for a service with 10 million daily users, in under 10 minutes.
- Explain roughly how much slower a cross-region network call is than a memory read, and why that matters for design.

#### 4.2 Requirements, SLIs, SLOs and SLAs · 40 min
**Learn:** Functional vs non-functional requirements. Availability in "nines" and what it means in minutes of downtime. SLIs (what you measure), SLOs (your target), SLAs (the contract) and error budgets.
**Read:** [SRE] chapter on service level objectives.
**Done when you can:**
- Convert 99.9% and 99.99% availability into allowed downtime per month.
- Define two SLIs and SLOs for the capstone checkout.
- Explain why 100% availability is the wrong target.

#### 4.3 Scaling basics · 35 min
**Learn:** Vertical vs horizontal scaling, stateless services, where state should live, and why statelessness makes horizontal scaling and deployments easy.
**Read:** [SDP] scalability sections; [SDI] chapter on scaling from zero to millions of users.
**Done when you can:**
- Explain why session state on an application server blocks horizontal scaling and how to fix it.
- Describe the typical evolution of a system from one server to a multi-tier architecture.

#### 4.4 Load balancing · 45 min
**Learn:** L4 vs L7 load balancers, algorithms (round robin, least connections, consistent hashing), health checks, connection draining, sticky sessions and their drawbacks.
**Read:** [SDP] load balancer section; NGINX or HAProxy documentation overview.
**Done when you can:**
- Explain the difference between L4 and L7 balancing and when you need L7.
- Explain why sticky sessions complicate scaling and failover.
- Explain what happens to in-flight requests during a deployment and how connection draining helps.

#### 4.5 Caching fundamentals · 50 min
**Learn:** Where caches live (client, CDN, application, database). Strategies: cache-aside, read-through, write-through, write-behind. TTLs and eviction policies (LRU, LFU).
**Read:** [SDP] caching section; Redis documentation on eviction policies.
**Done when you can:**
- Explain each caching strategy and its consistency trade-off.
- Choose a caching strategy for the capstone product catalog and justify it.
- Explain why a cache hit ratio alone does not tell you whether a cache is useful.

#### 4.6 Caching pitfalls · 45 min
**Learn:** Cache invalidation, stale reads, cache stampede (thundering herd) and its fixes (request coalescing, probabilistic early expiration, locking), hot keys, and what happens when the cache fails completely.
**Read:** Engineering blog posts on cache stampedes; [ABL] article on caching challenges and strategies.
**Done when you can:**
- Explain a cache stampede and two ways to prevent it.
- Explain what happens to the database when the cache cluster restarts with an empty state, and how to protect it.
- Explain why caching inventory counts for a flash sale is dangerous.

#### 4.7 CDNs and edge caching · 30 min
**Learn:** How CDNs work, what to cache at the edge (static assets, sometimes API responses), cache-control headers, invalidation.
**Read:** [SDP] CDN section; MDN documentation on `Cache-Control`.
**Done when you can:**
- Explain the difference between push and pull CDNs.
- Write correct `Cache-Control` headers for a static asset and a personalized API response.

#### 4.8 Message queues and asynchronous processing · 45 min
**Learn:** Why asynchronous processing (decoupling, smoothing load spikes, retries). Queue (RabbitMQ, SQS: message removed after processing) vs log (Kafka: messages kept, consumers track position). Dead-letter queues.
**Read:** [SDP] asynchronism section; RabbitMQ and Kafka introduction pages.
**Done when you can:**
- Explain the difference between a queue and a log and give one use case for each.
- Explain how a queue protects a slow service from a traffic spike.
- Explain what a dead-letter queue is for.

#### 4.9 API design · 50 min
**Learn:** Resource-oriented REST, HTTP method semantics (safe, idempotent), status codes, cursor vs offset pagination, versioning, error formats, idempotency keys for POST. REST vs gRPC.
**Read:** Google API Design Guide or Microsoft REST API Guidelines; Stripe API documentation on idempotent requests.
**Done when you can:**
- Design the REST API for the capstone checkout, including errors and pagination.
- Explain why offset pagination breaks for large or changing datasets.
- Explain how an idempotency key makes a payment request safe to retry.

#### 4.10 Rate limiting · 40 min
**Learn:** Token bucket, leaky bucket, fixed window and sliding window algorithms. Where to enforce (gateway vs service). Distributed rate limiting with Redis. Returning `429` with `Retry-After`.
**Read:** [SDI] chapter on designing a rate limiter; Stripe engineering blog on rate limiters.
**Done when you can:**
- Implement a token bucket in Rust.
- Explain the weakness of fixed windows at the window boundary.
- Explain the trade-offs of a central Redis-based limiter vs local per-instance limits.

#### 4.11 Replication basics: read replicas · 35 min
**Learn:** Primary–replica setup, scaling reads with replicas, replication lag and its visible effects (a user doesn't see their own update). An introduction only; Module 6 goes deep.
**Read:** [DDIA] beginning of the replication part; PostgreSQL streaming replication overview.
**Done when you can:**
- Explain why read replicas help read-heavy but not write-heavy workloads.
- Describe one bug caused by replication lag and one way to avoid it.

#### 4.12 The system design process · 45 min
**Learn:** A repeatable approach: clarify requirements, estimate, define the API, design the data model, draw the high-level architecture, deep-dive into bottlenecks, discuss trade-offs and failure modes. How to write a short design document.
**Read:** [SDI] chapter on a framework for system design interviews; examples of public design docs (search "design doc template" from engineering blogs).
**Done when you can:**
- Walk through all steps for a simple system out loud in 45 minutes.
- Write a 1–2 page design doc with explicit "alternatives considered" and "trade-offs" sections.

#### Capstone 4 — Make it a real service
Expose the checkout through an HTTP API with idempotency keys on order creation, add a Redis cache for the catalog with stampede protection, add a token-bucket rate limiter, containerize with Docker Compose (app, PostgreSQL, Redis). Write a short design doc for the current system with estimates for 1,000 orders per minute.

#### Kata 4 — URL shortener and rate limiter
Two classic small designs, each as a 1–2 page doc: (a) a URL shortener with 100 million new URLs per month (estimates, ID generation, storage, caching, redirects); (b) a distributed rate limiter for a public API. Compare your solutions with [SDI] only after you finish.

#### Checkpoint — Phase 1 self-assessment
Without notes: explain the difference between subdomains and bounded contexts, design aggregates for a new domain, explain isolation anomalies, and design a standard web system with estimates. Give a 30-minute talk to a colleague on one Phase 1 topic.

## Phase 2 — Intermediate: distribution and consistency

**Phase goal:** for any design you make, you can explain what happens during a network partition, a node crash, a duplicate message or a slow dependency, and you can argue for synchronous or asynchronous communication between two specific contexts.

### Module 5 — Integrating bounded contexts

#### 5.1 Synchronous vs asynchronous integration · 45 min
**Learn:** Request/response vs events between contexts. Temporal coupling, availability multiplication (if service A calls B and C, A's availability is at most the product), latency chains. When a synchronous call is still the right answer.
**Read:** [HP] chapters on communication styles; [MSP] chapters on interprocess communication.
**Done when you can:**
- Calculate the combined availability of a request that synchronously calls three services with 99.9% availability each.
- Choose sync or async for three capstone interactions and justify each.

#### 5.2 Anti-Corruption Layer in depth · 40 min
**Learn:** Translating an external or legacy model into your own language at the boundary. Implementation options (adapter, translator, separate service). Using an ACL to isolate a third-party payment provider.
**Read:** [LDDD] section on integration patterns; [MF] and Microsoft architecture center articles on the ACL pattern.
**Done when you can:**
- Design the ACL between the capstone Payments context and a payment provider's API.
- Explain what leaks into your domain if you skip the ACL.

#### 5.3 Designing integration events · 45 min
**Learn:** Event notification vs event-carried state transfer ("thin" vs "fat" events). Published language. Event naming, envelopes (ID, type, timestamp, version), and what not to put in events.
**Read:** [MF] "What do you mean by Event-Driven?"; [BEDM] chapters on event design.
**Done when you can:**
- Explain the trade-offs between thin and fat events, including coupling and data freshness.
- Design the `OrderPlaced` integration event for the capstone with a full envelope.

#### 5.4 Contracts and schema evolution · 45 min
**Learn:** Backward and forward compatibility, schema registries (Avro, Protobuf, JSON Schema), safe vs breaking changes, consumer-driven contract testing (Pact).
**Read:** Confluent documentation on schema evolution and compatibility types; Pact documentation introduction.
**Done when you can:**
- Classify five schema changes as safe or breaking for consumers and producers.
- Explain how consumer-driven contracts catch a breaking change before deployment.

#### 5.5 Splitting a monolith: the strangler fig · 50 min
**Learn:** Incrementally extracting contexts from a monolith: routing via a facade, extracting data ownership, dealing with shared tables, and why data is the hardest part.
**Read:** [MF] "Strangler Fig Application"; Sam Newman's *Monolith to Microservices* (selected parts).
**Done when you can:**
- Plan the extraction of one capstone module into a service step by step, including the data migration.
- Explain why splitting the code first and the database later causes problems.

#### 5.6 Microservices: when and when not · 45 min
**Learn:** Benefits (independent deployment, team autonomy, independent scaling) and costs (distributed failures, data consistency, operational load). The distributed monolith anti-pattern. Granularity disintegrators and integrators.
**Read:** [HP] chapters on service granularity; [MF] "Microservice Premium".
**Done when you can:**
- List three valid reasons to split a service and three reasons to keep code together.
- Recognize the symptoms of a distributed monolith.

#### Capstone 5 — Extract the first service
Extract the Payments context from the modular monolith into its own Rust service with its own database. Integrate it through an ACL with a fake external payment provider. Define integration events with versioned schemas. Write an ADR on sync vs async for this boundary.

#### Kata 5 — Decomposing a legacy e-commerce monolith
A 10-year-old monolith with one shared database of 300 tables, 40 developers in 5 teams, and painful releases. Propose the target context map, which context to extract first and why, and the migration plan for the first year.

### Module 6 — Replication and consistency

#### 6.1 Leader–follower replication · 45 min
**Learn:** Synchronous vs asynchronous replication, adding new followers, follower failure and catch-up, leader failover and its dangers (lost writes, split brain).
**Read:** [DDIA] replication part, leaders and followers; [KL] replication lecture.
**Done when you can:**
- Explain what data can be lost during failover with asynchronous replication.
- Explain split brain and why it is dangerous.

#### 6.2 Problems with replication lag · 45 min
**Learn:** Read-your-writes, monotonic reads and consistent prefix reads, with techniques for each.
**Read:** [DDIA] section on problems with replication lag.
**Done when you can:**
- Describe each guarantee with a user-facing bug that happens without it.
- Implement read-your-writes for the capstone order page (for example, read from the primary for a short time after a write).

#### 6.3 Multi-leader replication · 45 min
**Learn:** Use cases (multi-datacenter, offline clients, collaborative editing), write conflicts and resolution strategies (last write wins, merge, custom logic, conflict avoidance).
**Read:** [DDIA] section on multi-leader replication.
**Done when you can:**
- Explain why last-write-wins silently loses data.
- Explain conflict avoidance by routing all writes for one record to the same leader.

#### 6.4 Leaderless replication and quorums · 50 min
**Learn:** Dynamo-style replication, quorum reads and writes (`R + W > N`), read repair, anti-entropy, sloppy quorums and hinted handoff, and why quorums do not guarantee linearizability.
**Read:** [DDIA] section on leaderless replication; Dynamo paper sections on replication.
**Done when you can:**
- Explain what `N=3, W=2, R=2` guarantees and what it does not.
- Explain how a sloppy quorum trades consistency for availability.

#### 6.5 Consistency models · 60 min
**Learn:** Linearizability, sequential and causal consistency, eventual consistency. The difference between linearizability (single object, real time) and serializability (transactions). Where each is needed (locks, leader election, uniqueness constraints).
**Read:** [DDIA] part on consistency and consensus, linearizability section; [JEP] consistency models map.
**Done when you can:**
- Explain linearizability vs serializability without mixing them up.
- Give one requirement in the capstone that needs linearizability and one where eventual consistency is fine.

#### 6.6 CAP and PACELC, correctly · 40 min
**Learn:** What CAP actually states (linearizability vs availability during a partition), why it is narrower than popular explanations, and PACELC's addition: even without partitions there is a trade-off between latency and consistency.
**Read:** Martin Kleppmann's "Please stop calling databases CP or AP" blog post; Daniel Abadi's PACELC article.
**Done when you can:**
- Explain why "partition tolerance" is not optional.
- Classify a familiar database by PACELC and explain the result.

#### Capstone 6 — Replication in practice
Add a PostgreSQL streaming replica to the capstone setup, route catalog reads to the replica, keep order reads on the primary after writes. Simulate replication lag (for example, by pausing replay) and show the bug you avoided.

#### Kata 6 — Global user profile service
Design a user profile and settings service used by apps in Europe, the US and Asia with 50 million users. Users must always see their own changes; other users may see slightly stale data. Choose a replication strategy and explain the behavior during a cross-region network partition.

### Module 7 — Partitioning (sharding)

#### 7.1 Partitioning strategies · 45 min
**Learn:** Partitioning by key range vs by hash of key, trade-offs for range queries and even distribution, choosing a partition key.
**Read:** [DDIA] partitioning part.
**Done when you can:**
- Choose a partition key for orders and explain which queries become expensive.
- Explain why hash partitioning breaks range queries.

#### 7.2 Consistent hashing · 45 min
**Learn:** The problem with `hash(key) mod N` when N changes, the hash ring, virtual nodes for even distribution.
**Read:** [SDI] chapter on consistent hashing; Dynamo paper section on partitioning.
**Done when you can:**
- Explain how much data moves when a node is added with mod-N hashing vs consistent hashing.
- Implement a consistent hash ring with virtual nodes in Rust and measure distribution.

#### 7.3 Hot spots and skew · 40 min
**Learn:** Celebrity or hot-key problems, key salting, splitting hot partitions, and why a perfect hash function does not remove hot keys.
**Read:** [DDIA] section on skewed workloads; engineering blog posts on handling hot keys.
**Done when you can:**
- Explain why one viral product can overload one partition even with a good hash.
- Describe two techniques for spreading a hot key and their read-side costs.

#### 7.4 Secondary indexes on partitioned data · 40 min
**Learn:** Local (document-partitioned) indexes with scatter–gather reads vs global (term-partitioned) indexes with more complex writes.
**Read:** [DDIA] section on partitioning and secondary indexes.
**Done when you can:**
- Explain the read and write cost of local vs global secondary indexes.
- Pick one for "find all orders by product" and justify it.

#### 7.5 Rebalancing and request routing · 40 min
**Learn:** Fixed number of partitions, dynamic partitioning, routing tiers, and the role of coordination services (ZooKeeper, etcd) in keeping routing metadata.
**Read:** [DDIA] sections on rebalancing and request routing.
**Done when you can:**
- Explain why "many more partitions than nodes" makes rebalancing easier.
- Describe three ways a client can find the node that owns a key.

#### Capstone 7 — Consistent hashing library
In a separate package of the capstone repo, implement a consistent hash ring with virtual nodes and a benchmark that measures key distribution and data movement when nodes are added or removed.

#### Kata 7 — Chat message storage
Design storage for a chat app with 100 million daily messages: partition key, retrieval of recent messages per conversation, handling one huge group chat, and adding capacity without downtime.

### Module 8 — Distributed systems fundamentals: failure, time and consensus

#### 8.1 Partial failures and unreliable networks · 45 min
**Learn:** The fallacies of distributed computing, why you cannot distinguish a slow node from a dead one, timeouts as the only failure detector, and process pauses (GC, VM migration).
**Read:** [DDIA] part on trouble with distributed systems; [KL] introductory lectures.
**Done when you can:**
- List the eight fallacies of distributed computing.
- Explain why a timeout cannot tell you whether the remote operation was executed.

#### 8.2 Physical clocks · 40 min
**Learn:** Time-of-day vs monotonic clocks, clock drift, NTP limits, leap seconds, and why ordering events by wall-clock timestamps is unsafe.
**Read:** [DDIA] section on unreliable clocks; [KL] lecture on time.
**Done when you can:**
- Explain why you must use a monotonic clock to measure durations (Rust's `std::time::Instant` is monotonic).
- Explain how clock skew breaks last-write-wins conflict resolution.

#### 8.3 Logical clocks: Lamport and vector clocks · 50 min
**Learn:** The happens-before relation, Lamport timestamps (total order consistent with causality), vector clocks (detecting concurrency).
**Read:** Lamport's paper "Time, Clocks, and the Ordering of Events in a Distributed System"; [KL] lecture on logical time.
**Done when you can:**
- Explain what Lamport timestamps can and cannot tell you about causality.
- Compare two vector clocks and decide: before, after or concurrent.
- Implement both in Rust with tests.

#### 8.4 Leader election, leases and fencing tokens · 50 min
**Learn:** Why distributed locks with expiry are dangerous (a paused process wakes up still believing it holds the lock), fencing tokens as the fix, leases.
**Read:** Martin Kleppmann's blog post "How to do distributed locking"; [DDIA] section on the truth being defined by the majority.
**Done when you can:**
- Describe the paused-process failure scenario step by step.
- Explain how fencing tokens prevent it and what the storage system must do to support them.

#### 8.5 The consensus problem · 40 min
**Learn:** What consensus guarantees (agreement, validity, termination), what it is used for (leader election, atomic commit, uniqueness, total-order broadcast), and the intuition behind the FLP impossibility result.
**Read:** [DDIA] section on consensus; [KL] lecture on consensus.
**Done when you can:**
- Explain why total-order broadcast and consensus are equivalent problems, at an intuitive level.
- Explain what FLP says in one sentence and why real systems still work (timeouts).

#### 8.6 Raft, part 1: leader election · 50 min
**Learn:** Terms, follower/candidate/leader states, randomized election timeouts, `RequestVote` and how a split vote is resolved.
**Read:** The Raft paper ("In Search of an Understandable Consensus Algorithm") sections on basics and leader election; the visualization at raft.github.io.
**Done when you can:**
- Explain how Raft guarantees at most one leader per term.
- Explain why election timeouts are randomized.

#### 8.7 Raft, part 2: log replication and safety · 60 min
**Learn:** `AppendEntries`, the log matching property, commit index, why a leader only commits entries from its own term by counting replicas, and the election restriction.
**Read:** Raft paper sections on log replication and safety; [MIT] Raft lectures.
**Done when you can:**
- Explain when an entry is considered committed.
- Explain why a candidate with an outdated log cannot become leader.
- Walk through what happens when a leader crashes after replicating an entry to only a minority.

#### 8.8 Coordination services in practice · 35 min
**Learn:** What etcd and ZooKeeper provide (linearizable key–value store, watches, leases), and typical uses: configuration, leader election, service discovery. Why you should rarely implement consensus yourself in production.
**Read:** etcd documentation overview; Kubernetes architecture overview (etcd's role).
**Done when you can:**
- Explain how Kubernetes uses etcd.
- Implement leader election between two Rust processes using an etcd client library.

#### 8.9 Distributed transactions and two-phase commit · 45 min
**Learn:** How 2PC works, why it blocks when the coordinator fails, XA transactions, and why microservice architectures usually avoid 2PC in favor of sagas.
**Read:** [DDIA] section on atomic commit and two-phase commit; [KL] lecture on distributed transactions.
**Done when you can:**
- Walk through 2PC and the "in doubt" state.
- Explain why 2PC hurts availability.

#### Capstone 8 — Raft (separate project)
Do the Raft lab from [MIT] 6.5840 (leader election first, then log replication). The lab's skeleton and test harness are in Go, which is readable for a Rust developer: either do it in Go as provided, or implement Raft in Rust against the Raft paper and the lab's test scenarios (then you must write your own simulated network and tests). This is a separate project, not part of the capstone service. Budget several sessions; it is hard and worth it.

#### Kata 8 — Distributed job scheduler
Design a scheduler that runs millions of scheduled jobs (for example, "cancel unpaid order after 15 minutes") across many workers, so each job runs exactly once in effect, even if workers crash. Discuss leases, fencing, idempotency and clock issues.

### Module 9 — Event-driven architecture

#### 9.1 Message delivery semantics · 45 min
**Learn:** At-most-once, at-least-once and "exactly-once" delivery. Why exactly-once delivery is impossible over unreliable networks, and how exactly-once *processing* is achieved (at-least-once delivery plus idempotency or transactions).
**Read:** Confluent blog posts on exactly-once semantics in Kafka; [BEDM] relevant chapters.
**Done when you can:**
- Explain why "exactly-once delivery" is misleading.
- Explain how at-least-once delivery plus idempotent processing gives an effectively-once result.

#### 9.2 Kafka's model · 60 min
**Learn:** Topics, partitions, offsets, consumer groups, rebalancing, retention, and ordering guarantees (only within a partition). Choosing message keys for ordering.
**Read:** Kafka documentation design section; *Kafka: The Definitive Guide* (selected chapters).
**Done when you can:**
- Explain why all events of one order should use the order ID as key.
- Explain what happens to ordering and duplicates during a consumer group rebalance.
- Explain when to commit offsets to avoid losing or duplicating work.

#### 9.3 Idempotent consumers · 45 min
**Learn:** Deduplication by message ID with a processed-messages table in the same transaction as the business change, natural idempotency (setting a value vs incrementing), and deduplication windows.
**Read:** [MSP] section on idempotent consumers; [MS] "Idempotent Consumer" pattern.
**Done when you can:**
- Implement an idempotent consumer in Rust with PostgreSQL.
- Explain why the deduplication record must be written in the same transaction as the business change.

#### 9.4 The dual-write problem and the transactional outbox · 50 min
**Learn:** Why "save to database, then publish to broker" loses or duplicates events, and how the outbox pattern fixes it: write the event to an outbox table in the same transaction, then relay it.
**Read:** [MS] "Transactional Outbox"; [MSP] chapter on transactional messaging.
**Done when you can:**
- Describe both failure cases of dual writes.
- Explain why the outbox gives at-least-once publishing, not exactly-once.
- Implement a polling outbox relay in Rust.

#### 9.5 Change data capture · 35 min
**Learn:** Reading the database's replication log (PostgreSQL WAL via logical decoding) to publish changes, Debezium, and CDC as an alternative outbox relay.
**Read:** Debezium documentation overview; [MS] "Transaction log tailing".
**Done when you can:**
- Compare polling relay vs CDC for the outbox (latency, load, operations).
- Explain why publishing raw table changes as integration events couples consumers to your schema.

#### 9.6 Sagas: choreography vs orchestration · 50 min
**Learn:** Managing a business transaction across services without 2PC. Choreography (services react to each other's events) vs orchestration (a coordinator tells services what to do). Visibility, coupling and testing trade-offs.
**Read:** [MS] "Saga"; [MSP] chapter on sagas; [HP] chapter on transactional sagas.
**Done when you can:**
- Model the capstone checkout as both a choreographed and an orchestrated saga.
- Explain when each style becomes hard to maintain.

#### 9.7 Compensation and saga failure design · 45 min
**Learn:** Compensating transactions, pivot transactions, retriable steps, and isolation problems in sagas (other requests see intermediate states). Countermeasures such as semantic locks ("PENDING" states).
**Read:** [MSP] sections on saga design and countermeasures.
**Done when you can:**
- Design compensations for each checkout step and identify the pivot transaction.
- Explain what a semantic lock is and why sagas need one.

#### 9.8 CQRS · 45 min
**Learn:** Separating write models from read models, projections, eventual consistency of reads, and when CQRS is overkill.
**Read:** [MF] "CQRS"; [LDDD] section on architectural patterns.
**Done when you can:**
- Explain the problem CQRS solves and its costs.
- Design a read model for "order history with product names and shipping status".
- Explain how to handle a user who expects to see their change immediately.

#### 9.9 Event sourcing · 60 min
**Learn:** Storing state as a sequence of events, rebuilding state by replaying (fold), projections, snapshots, and the relationship to CQRS.
**Read:** [LDDD] chapter on event-sourced domain models; [MF] "Event Sourcing".
**Done when you can:**
- Implement an event-sourced aggregate in Rust (apply events, replay, append with expected version).
- Explain how optimistic concurrency works with an event store.

#### 9.10 Event sourcing pitfalls · 45 min
**Learn:** Event versioning and upcasting, GDPR and deleting personal data (crypto-shredding), long streams and snapshots, rebuilding projections, and when event sourcing is the wrong choice.
**Read:** Greg Young's *Versioning in an Event Sourced System* (free online book); blog posts on event sourcing mistakes.
**Done when you can:**
- Explain three ways to evolve an event schema.
- Explain how to delete a user's personal data from an immutable event log.
- Name two situations where you would not use event sourcing.

#### Capstone 9 — Event-driven checkout
Connect the capstone services through Kafka (or NATS JetStream or Redpanda): transactional outbox in each service, idempotent consumers, and an orchestrated checkout saga (reserve inventory → charge payment → confirm order) with compensations. Write a test that kills the payment service mid-saga and shows the system recovers consistently.

#### Kata 9 — Payment system with a ledger
Design a payment system for a marketplace: charging buyers, holding funds, paying sellers, refunds. Use a double-entry ledger, idempotency throughout, reconciliation with the external provider, and handle "the provider timed out — did the charge happen?".

### Module 10 — Resilience and observability

#### 10.1 Timeouts, retries and backoff · 45 min
**Learn:** Choosing timeouts from latency percentiles, retry storms and retry amplification across layers, exponential backoff with jitter, retry budgets, and only retrying idempotent operations.
**Read:** [ABL] "Timeouts, retries, and backoff with jitter"; [RI] stability patterns.
**Done when you can:**
- Explain how retries at three layers can multiply load on a failing service.
- Implement exponential backoff with full jitter in Rust.

#### 10.2 Circuit breakers and bulkheads · 40 min
**Learn:** Circuit breaker states (closed, open, half-open), bulkheads that isolate resources (separate connection pools or concurrency limits, for example semaphores, per dependency).
**Read:** [RI] stability patterns; [MF] "Circuit Breaker".
**Done when you can:**
- Implement a circuit breaker in Rust with tests for each state transition.
- Explain how a bulkhead stops one slow dependency from taking down the whole service.

#### 10.3 Overload: load shedding and backpressure · 45 min
**Learn:** Why queues grow without bound under overload, latency collapse, rejecting early (load shedding), prioritizing important traffic, and backpressure through bounded queues.
**Read:** [ABL] "Using load shedding to avoid overload"; [MBB] posts on queues and overload.
**Done when you can:**
- Explain why an overloaded service with an unbounded queue serves nobody well.
- Add load shedding to a Rust HTTP server with a bounded concurrency limit.

#### 10.4 Graceful degradation and fallbacks · 35 min
**Learn:** Degrading features instead of failing (show cached recommendations, skip non-critical calls), and the danger of fallback code paths that are rarely tested.
**Read:** [ABL] "Avoiding fallback in distributed systems".
**Done when you can:**
- List which capstone features can degrade and which must fail fast.
- Explain why Amazon recommends avoiding many fallback paths.

#### 10.5 Observability: logs, metrics, traces · 45 min
**Learn:** The three signals and when each answers a question, structured logging, metric types (counter, gauge, histogram), cardinality problems, RED and USE methods.
**Read:** [SRE] monitoring chapter; Charity Majors' writing on observability.
**Done when you can:**
- Explain why high-cardinality labels (like user ID) break a metrics system.
- Define RED metrics for the capstone API.

#### 10.6 Distributed tracing · 40 min
**Learn:** Spans, trace context propagation (W3C Trace Context), propagating context through Kafka messages, sampling strategies.
**Read:** OpenTelemetry documentation (concepts and Rust getting started).
**Done when you can:**
- Instrument two Rust services with OpenTelemetry and see one trace across HTTP and Kafka.
- Explain head-based vs tail-based sampling.

#### 10.7 SLOs, error budgets and alerting · 40 min
**Learn:** Alerting on symptoms (user-visible errors) rather than causes, burn-rate alerts, using error budgets to balance reliability and feature work.
**Read:** [SRE] and *The Site Reliability Workbook* chapters on alerting on SLOs.
**Done when you can:**
- Define an SLO and a burn-rate alert for the capstone checkout.
- Explain why alerting on CPU usage is usually a mistake.

#### 10.8 Safe deployments · 40 min
**Learn:** Rolling, blue/green and canary deployments, feature flags, automatic rollback, and deploying database changes safely (link back to 3.6).
**Read:** [ABL] articles on safe deployments; [SRE] release engineering chapter.
**Done when you can:**
- Compare rolling, blue/green and canary deployments.
- Plan a canary release with an automatic rollback criterion for the capstone.

#### Capstone 10 — Production readiness
Add timeouts, retries with jitter, circuit breakers and load shedding around the payment provider call; instrument all services with OpenTelemetry (traces, RED metrics, structured logs); define SLOs. Run a chaos experiment: make the payment provider slow and show the system degrades gracefully.

#### Kata 10 — Notification system
Design a notification system (email, SMS, push) sending 50 million notifications per day, with user preferences, rate limits per channel, retries, unreliable third-party providers and no duplicate sends.

#### Checkpoint — Phase 2 self-assessment
Without notes: walk through a network partition, a node crash and a duplicate message in your capstone design; explain Raft's safety; design a saga with compensations. Present the capstone architecture to colleagues and defend it.

## Phase 3 — Expert: judgment, internals and evolution

**Phase goal:** you can review someone else's design and spot its failure modes quickly, make decisions under uncertainty while naming the trade-offs you accept, and connect architecture to teams, cost and business strategy. Much of this phase happens at work: design reviews, design docs, incidents.

### Module 11 — Storage engine internals

#### 11.1 B-trees in depth · 50 min
**Learn:** Pages, fan-out, splits and merges, why B-trees fit disks, and how B-tree updates interact with the write-ahead log.
**Read:** [DBI] parts on B-tree basics and implementation; [DDIA] storage and retrieval part.
**Done when you can:**
- Explain why a B-tree with high fan-out needs only a few disk reads to find a key among billions.
- Explain what a page split is and why random inserts (for example, UUIDv4 keys) cause more of them.

#### 11.2 Write-ahead log and crash recovery · 45 min
**Learn:** Why databases write the log before data pages, `fsync` and the OS page cache, checkpoints, and replaying the log after a crash.
**Read:** [DBI] part on transaction processing and recovery; PostgreSQL documentation on WAL.
**Done when you can:**
- Explain what can be lost if a database skips `fsync`.
- Implement an append-only log in Rust that recovers correctly after a truncated final record.

#### 11.3 LSM-trees · 60 min
**Learn:** Memtables, immutable SSTables, flushing, compaction strategies (size-tiered vs leveled), and the write path vs read path.
**Read:** [DBI] part on log-structured storage; [DDIA] section on SSTables and LSM-trees; RocksDB wiki overview.
**Done when you can:**
- Walk through a write and a read in an LSM-tree.
- Explain why LSM-trees handle heavy writes well.
- Explain the difference between size-tiered and leveled compaction.

#### 11.4 Bloom filters and read-path optimizations · 35 min
**Learn:** How Bloom filters work, false positives vs false negatives, sizing, and their role in avoiding unnecessary SSTable reads.
**Read:** Wikipedia's Bloom filter article; [DBI] relevant sections.
**Done when you can:**
- Implement a Bloom filter in Rust and measure its false positive rate.
- Explain why a Bloom filter can never produce a false negative.

#### 11.5 B-tree vs LSM trade-offs · 40 min
**Learn:** Read, write and space amplification, and why no structure is best at all three. Which databases use which (PostgreSQL and InnoDB vs RocksDB, Cassandra and ScyllaDB).
**Read:** [DDIA] section comparing B-trees and LSM-trees; RocksDB and database engineering blog posts on amplification.
**Done when you can:**
- Define read, write and space amplification.
- Choose a storage engine type for a write-heavy metrics workload and a read-heavy catalog, with reasons.

#### 11.6 MVCC · 50 min
**Learn:** Multi-version concurrency control, how PostgreSQL implements snapshot isolation with tuple versions, visibility rules, vacuum and table bloat.
**Read:** PostgreSQL documentation on MVCC and vacuum; [DDIA] section on snapshot isolation implementation.
**Done when you can:**
- Explain how a reader and a writer avoid blocking each other in PostgreSQL.
- Explain why long-running transactions cause table bloat.

#### Capstone 11 — Mini key–value store (separate project)
Build a small LSM-based key–value store in Rust: WAL with crash recovery, memtable, SSTable flush, Bloom filters, and simple compaction. Benchmark writes and reads.

#### Kata 11 — Metrics time-series store
Design a store for 10 million metric data points per second with queries over the last hour (fast) and last year (aggregated). Choose a storage engine, data layout, downsampling and retention.

### Module 12 — Advanced distributed data

#### 12.1 Spanner and TrueTime · 60 min
**Learn:** External consistency across regions, TrueTime's bounded clock uncertainty, commit wait, and why Spanner can offer serializable transactions globally.
**Read:** The Spanner paper (Corbett et al.); [KL] lectures on related topics.
**Done when you can:**
- Explain commit wait and why it makes timestamps safe.
- Explain the cost Spanner pays for strong consistency (latency).

#### 12.2 Distributed SQL architecture · 45 min
**Learn:** How systems like CockroachDB and YugabyteDB combine range partitioning with a Raft group per range, distributed transactions, and hybrid logical clocks.
**Read:** CockroachDB architecture documentation.
**Done when you can:**
- Explain how a write is replicated in a Raft-per-range database.
- Explain where latency comes from in a multi-region distributed SQL transaction.

#### 12.3 CRDTs · 50 min
**Learn:** Conflict-free replicated data types: state-based vs operation-based, counters, sets, and their use in collaborative and offline-first applications.
**Read:** [KL] lectures on replication and CRDTs; crdt.tech resources.
**Done when you can:**
- Explain why a grow-only counter converges without coordination.
- Implement a PN-counter in Rust.
- Name a problem CRDTs cannot solve (for example, enforcing "stock never below zero").

#### 12.4 Jepsen: how real systems break their promises · 45 min
**Learn:** How Jepsen tests systems under partitions and clock faults, and common findings (lost writes, stale reads, broken isolation claims).
**Read:** [JEP] two or three analyses of databases you know.
**Done when you can:**
- Summarize what went wrong in one Jepsen analysis and why.
- Explain why you should verify a database's consistency claims for your actual configuration.

#### 12.5 Multi-region architecture · 50 min
**Learn:** Active-passive vs active-active, data residency (GDPR), cell-based architecture, failover testing, and latency budgets across regions.
**Read:** [ABL] articles on static stability and cell-based thinking; AWS whitepapers on multi-region design.
**Done when you can:**
- Compare active-passive and active-active for the capstone checkout.
- Explain cell-based architecture and how it limits the blast radius.

#### 12.6 Stream processing · 50 min
**Learn:** Event time vs processing time, windows, watermarks, late data, stateful processing, exactly-once in stream processors (Flink, Kafka Streams).
**Read:** Tyler Akidau's "Streaming 101" and "Streaming 102" articles; [DDIA] stream processing part.
**Done when you can:**
- Explain watermarks and how late events are handled.
- Design a real-time "top-selling products in the last 10 minutes" pipeline.

#### Capstone 12 — Multi-region thought experiment
Write a design doc for running the capstone in two regions: which data is global, which is regional, how the checkout behaves during a region outage, and the cost. No implementation required.

#### Kata 12 — Global e-commerce checkout
Design a checkout for customers in Europe, the US and Asia with regional data residency, a global product catalog, inventory shared across regions, and a 99.99% availability target.

### Module 13 — Socio-technical architecture and strategy

#### 13.1 Conway's law · 35 min
**Learn:** Systems mirror the communication structure of the organizations that build them. The inverse Conway maneuver: shaping teams to get the architecture you want.
**Read:** [MF] "Conway's Law"; [TT] introduction.
**Done when you can:**
- Explain one example in your company where architecture mirrors team structure.
- Explain why reorganizing teams can be an architectural decision.

#### 13.2 Team Topologies · 50 min
**Learn:** Four team types (stream-aligned, enabling, complicated-subsystem, platform), three interaction modes (collaboration, X-as-a-Service, facilitating), and cognitive load as a design constraint.
**Read:** [TT] key chapters; teamtopologies.com key concepts.
**Done when you can:**
- Map your current organization's teams to the four types.
- Explain how bounded contexts help assign team ownership.

#### 13.3 Wardley mapping · 50 min
**Learn:** Value chains, evolution stages (genesis, custom-built, product, commodity), and using maps to decide what to build, buy or outsource. Connection to core, supporting and generic subdomains.
**Read:** Simon Wardley's free online book (on Medium); learnwardleymapping.com.
**Done when you can:**
- Draw a Wardley map for the capstone business.
- Explain how map evolution relates to subdomain classification changing over time.

#### 13.4 Architecture decision records and design docs · 35 min
**Learn:** ADR format (context, decision, consequences), when to write one, how design docs are reviewed, and keeping a decision log.
**Read:** Michael Nygard's original ADR article; adr.github.io.
**Done when you can:**
- Write an ADR for a real decision at work.
- Explain why recording rejected alternatives matters.

#### 13.5 Architecture characteristics and trade-off analysis · 45 min
**Learn:** Identifying architecture characteristics ("-ilities"), choosing the few that matter most, and structured trade-off analysis.
**Read:** [FSA] chapters on architecture characteristics.
**Done when you can:**
- Pick the top three architecture characteristics for the capstone and justify them.
- Explain why optimizing for all characteristics at once fails.

#### 13.6 Evolutionary architecture and fitness functions · 40 min
**Learn:** Automated checks that protect architectural properties (dependency rules, latency budgets, coupling), and designing for change.
**Read:** *Building Evolutionary Architectures* (Ford, Parsons, Kua) overview; ArchUnit-style tools, or Rust equivalents such as dependency checks on `cargo metadata` / `cargo tree` and `cargo-deny`.
**Done when you can:**
- Write a fitness function test that fails if one capstone module imports another's internals.
- Explain how fitness functions keep an architecture from eroding.

#### 13.7 Large-scale DDD: evolving models and boundaries · 45 min
**Learn:** Refactoring bounded contexts as understanding grows, merging and splitting contexts, managing a context map across many teams, and strategic patterns at organization scale.
**Read:** [LDDD] parts on evolving design decisions and DDD in the real world; Virtual DDD talks on large-scale DDD.
**Done when you can:**
- Recognize signals that a boundary is wrong (constant cross-context changes, chatty integration).
- Plan how to move a capability from one context to another without breaking consumers.

#### Capstone 13 — Architecture documentation
Bring the capstone docs to a professional standard: C4 diagrams (context, container, component), an updated context map, ADRs for all major decisions, architecture fitness functions in CI.

#### Kata 13 — Organizing teams around a platform
A company with 60 engineers in 8 teams has a shared codebase and constant coordination problems. Propose team types, ownership of bounded contexts, interaction modes and a migration path. Explain the trade-offs.

### Module 14 — Performance and cost

#### 14.1 Performance methodology · 45 min
**Learn:** The USE method (utilization, saturation, errors) for resources and the RED method for services. Avoiding guess-driven tuning.
**Read:** Brendan Gregg's website on the USE method; [SP] relevant chapters.
**Done when you can:**
- Apply USE to CPU, memory, disk and network on one server.
- Explain why high utilization alone does not prove a resource is the bottleneck.

#### 14.2 Tail latency · 40 min
**Learn:** Percentiles (p50, p99, p999), why averages lie, fan-out amplifying tail latency, and hedged requests.
**Read:** "The Tail at Scale" (Dean and Barroso).
**Done when you can:**
- Explain why a request fanning out to 100 servers is often slow even if each server is usually fast.
- Explain hedged requests and their cost.

#### 14.3 Profiling Rust · 50 min
**Learn:** CPU profiling with `perf` and flame graphs (for example `cargo-flamegraph`), allocation profiling, async-runtime diagnostics (for example `tokio-console`), reading flame graphs, benchmarking with Criterion and release-mode builds with debug symbols.
**Read:** *The Rust Performance Book*; Criterion documentation; the documentation of your chosen profiler.
**Done when you can:**
- Profile the capstone under load and find the top CPU and allocation hot spots.
- Read a flame graph and explain what it shows.

#### 14.4 Concurrency performance · 50 min
**Learn:** Lock contention, `Mutex` vs `RwLock` vs channels vs atomics, false sharing, atomic memory orderings, how `Send` and `Sync` prevent data races in safe Rust, and tools such as Miri, `loom` and ThreadSanitizer.
**Read:** *Rust Atomics and Locks* (Mara Bos), selected chapters; the `std::sync::atomic` documentation.
**Done when you can:**
- Benchmark a contended counter with mutex vs atomics and explain the results.
- Explain what a data race is, how `Send`/`Sync` and ownership prevent it in safe Rust, and which problems remain (race conditions, deadlocks, `unsafe` code) and how Miri, `loom` or ThreadSanitizer help find them.

#### 14.5 Capacity planning and load testing · 45 min
**Learn:** Load-testing tools (k6, vegeta), open vs closed workload models, finding the saturation point, Little's Law, and planning headroom.
**Read:** k6 documentation; articles on Little's Law for capacity planning.
**Done when you can:**
- Use Little's Law to estimate required concurrency for a target throughput and latency.
- Load-test the capstone and find the throughput at which p99 latency degrades.

#### 14.6 Cost as an architectural constraint · 35 min
**Learn:** Cloud cost drivers (compute, storage, data transfer between zones and regions), cost per request, and designs that are cheap at small scale but expensive at large scale (or vice versa).
**Read:** AWS Well-Architected Framework cost optimization pillar.
**Done when you can:**
- Estimate the monthly cloud cost of the capstone at 1,000 orders per minute.
- Name three design choices that significantly affect the cost.

#### Capstone 14 — Performance pass
Load-test the capstone with k6, profile with a Rust profiler (for example `perf` and flame graphs), fix the top two bottlenecks, and record the before/after results in an ADR.

#### Kata 14 — p99 latency investigation
A checkout API's p99 latency jumped from 200 ms to 2 s after a release, while p50 is unchanged. Write an investigation plan: which signals you check, in which order, and which hypotheses each one confirms or rules out.

### Module 15 — Learning from real systems

#### 15.1 How to read a systems paper · 30 min
**Learn:** The three-pass method: skim, understand, then critically re-derive.
**Read:** S. Keshav's "How to Read a Paper".
**Done when you can:**
- Apply the three passes to the next paper and write a one-page summary.

#### 15.2 Paper: Dynamo · 60 min
**Learn:** How Amazon combined consistent hashing, vector clocks, sloppy quorums and anti-entropy into a highly available key–value store.
**Read:** "Dynamo: Amazon's Highly Available Key-value Store" (DeCandia et al.).
**Done when you can:**
- Explain each technique Dynamo uses and which problem it solves.
- Explain the business requirement that justified choosing availability over consistency.

#### 15.3 Essay: "The Log" · 45 min
**Learn:** Jay Kreps' argument that the append-only log is the unifying abstraction for databases, replication and data integration.
**Read:** "The Log: What every software engineer should know about real-time data's unifying abstraction" (Jay Kreps).
**Done when you can:**
- Explain how the log connects replication, CDC, event sourcing and stream processing.

#### 15.4 Studying postmortems · 45 min
**Learn:** How real outages happen: cascading failures, configuration changes, retry storms, expired certificates. Patterns that repeat across companies.
**Read:** The `danluu/post-mortems` collection on GitHub; public postmortems from cloud providers.
**Done when you can:**
- Summarize three postmortems, including root cause, contributing factors and the fix.
- Identify which Phase 2 resilience pattern would have reduced the impact of each.

#### 15.5 Case study analysis · 45 min
**Learn:** Reading engineering blog architecture posts critically: what problem they had, what constraints shaped the choice, what they don't tell you.
**Read:** One architecture post from an engineering blog (for example, Uber, Discord, Shopify, Stripe or Netflix).
**Done when you can:**
- Write a one-page analysis: problem, constraints, solution, trade-offs, and what you would do differently.

#### Capstone 15 — Teach it
Give an internal tech talk or write a blog post about one decision from your capstone (for example, outbox vs CDC, or saga design). Teaching is the final test of understanding.

#### Kata 15 — Design review
Take a real design document from your workplace (or a public one) and review it as an architect: missing requirements, unhandled failure modes, unjustified choices, and missing numbers.

#### Checkpoint — Phase 3 self-assessment
Review a colleague's design and give feedback that changes it for the better. Lead one design review at work. Write down the three biggest trade-offs in your current production system and what would make you revisit them.


