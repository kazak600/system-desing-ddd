# Capstone 1 — Strategic design of ShopFlow

> Module 1 practice · 2–4 hours (split into two sessions if you like) · No code yet

## The task (from the roadmap)

Produce in your capstone repo (`/docs`):

- the EventStorming result (photo or export);
- a subdomain list with classification and a Core Domain Chart;
- a context map;
- one Bounded Context Canvas;
- a glossary per context.

**ShopFlow** is the backend of an online store, and it grows through the whole plan. In Phase 1 it becomes a modular monolith. In Phase 2 parts are extracted into services with events and sagas. The boundaries you draw now are the module boundaries of Capstone 2 and the service boundaries of Capstone 5. **Take them seriously, but don't aim for perfect.** You'll revisit them, and noticing that a boundary was wrong is part of the learning (Module 13.7).

The roadmap mentions typical contexts like Catalog, Ordering, Inventory, Payments, Shipping and Notifications. **Don't start from that list.** Run the discovery and see what *you* find. If you end up close to it, good. If you end up somewhere else with reasons, even better.

---

## Before you start

1. Create the capstone repository (for example `shopflow/`) with a `docs/strategic/` folder. The Rust code comes in Capstone 2.
2. Have these open: [1.7 EventStorming](07-big-picture-eventstorming.md) (solo procedure), [1.8 heuristics](08-bounded-contexts.md), [1.9 patterns](09-context-mapping.md), [1.10 canvas](10-bounded-context-canvas.md).
3. Pick a drawing tool: Excalidraw (free, exports PNG and `.excalidraw` files you can commit), Miro, or paper and a phone camera.

### Suggested layout

```
docs/strategic/
  README.md                      ← one-page summary + links (write it last)
  00-business-premise.md
  01-eventstorming.png           ← export or photo
  01-eventstorming-notes.md
  02-subdomains.md               ← table + Core Domain Chart
  03-bounded-contexts.md         ← contexts + heuristics used
  04-context-map.md              ← diagram + relationship table
  05-canvas-<core-context>.md
  glossary/
    <context-a>.md
    <context-b>.md
    ...
```

---

## Step 0 — Business premise (15 min)

**You can't classify subdomains without a business strategy** (1.4). "Core" means "what makes customers choose us", so you need an *us*. Write one paragraph:

- What ShopFlow sells, and to whom.
- **Why customers choose ShopFlow over competitors.** This is the most important sentence.
- Rough scale: orders per day, number of products, countries.

**Constraint:** keep it a store that sells **physical goods with limited stock, a checkout, payments and shipping**. Later capstones depend on these: inventory reservation under concurrency (Capstone 3), idempotent checkout (Capstone 4), payment extraction (Capstone 5), the checkout saga (Capstone 9).

To see how much the premise matters, here are three contrasting premises. Don't just pick one; notice how the core would differ for each:

- **A.** A marketplace where independent coffee roasters sell beans; customers choose it for curation and a freshness guarantee (shipped within 7 days of roasting).
- **B.** An electronics retailer that competes on next-day delivery and no-questions-asked returns.
- **C.** Household refills by subscription; customers choose it because they "never run out".

For each, ask yourself which subdomain is core. They're all online stores, and they have different cores. Write your own premise, or adapt one of these.

**Output:** `00-business-premise.md`.

---

## Step 1 — Big Picture EventStorming, solo (90 min)

Follow the solo procedure in [1.7](07-big-picture-eventstorming.md#running-a-solo-eventstorming-for-capstone-1):

1. Gather expert proxies. Read 2–3 real stores' FAQ, shipping, returns and terms pages, and a marketplace's seller help pages if your premise is a marketplace. Note every rule and edge case you find.
2. Play roles: customer, warehouse worker, finance, support agent, marketing, and seller if relevant.
3. Chaotic exploration: **at least 30 events, aim for 50**, all in past tense.
4. Enforce the timeline; mark **3–5 pivotal events**.
5. Reverse narrative from the last event.
6. **At least 5 hot spots.** Include money (refunds, partial payments), failures (payment failed, out of stock after payment) and returns.
7. Add actors and external systems: payment provider, carrier, email service.
8. Mark 4–6 **candidate contexts**.

**Output:** `01-eventstorming.png` (or `.excalidraw`) and `01-eventstorming-notes.md` with the pivotal events, the candidates with the evidence for each, and the top hot spots.

---

## Step 2 — Subdomains, classification, Core Domain Chart (30 min)

1. List 8–15 subdomains (problem space, 1.2). Use your EventStorming chapters and the departments a company like yours would have.
2. Classify each as core, supporting or generic, with **a one-sentence justification that refers to your premise** (1.3).
3. Draw the Core Domain Chart: **business differentiation horizontally, model complexity vertically** (1.4).
   - At most 2–3 dots in core.
   - At least one complex generic subdomain you'd buy.
   - At least one arrow showing expected movement.
4. Write one assumption that would change the chart if it were false.

**Template for `02-subdomains.md`:**

```markdown
# Subdomains

| Subdomain | Type | Justification (one sentence, tied to the premise) | Build / buy |
|---|---|---|---|
| | | | |

## Core Domain Chart
(image or ASCII; differentiation →, complexity ↑)

## Assumptions
- ...
```

---

## Step 3 — Bounded contexts (30 min)

1. Start from the EventStorming candidates.
2. Test each boundary with **at least four heuristics** from [1.8](08-bounded-contexts.md#heuristics-for-drawing-boundaries): language, rules, rate of change, team, lifecycle phase, non-functional needs, subdomain type, consistency.
3. Decide the subdomain-to-context mapping. Note any place where one subdomain gets two contexts, or one context covers two subdomains, or say why there is none.
4. Note **one place where you deliberately did not split**, and why.
5. Note **the boundary you're least sure about**.

**Template for `03-bounded-contexts.md`:**

```markdown
# Bounded contexts

| Context | Purpose (one sentence) | Subdomain(s) | Type | Heuristics that justify its boundary |
|---|---|---|---|---|
| | | | | |

## Homonyms that drove boundaries
- "<word>": means X in <context A>, Y in <context B>.

## Deliberately not split
- ...

## Least certain boundary
- ...
```

---

## Step 4 — Glossary per context (30 min)

One file per context in `glossary/`. Use the format from [1.5](05-ubiquitous-language.md#the-glossary):

```markdown
# <Context> glossary

| Term | Meaning in this context | Example | Don't say / not to be confused with | In code |
|---|---|---|---|---|
```

- **Core context: at least 10 terms.** Other contexts: at least 5.
- Every homonym from Step 3 appears in at least two glossaries, each with its own meaning and a "not to be confused with" pointer to the other.
- Code names you'll actually use in Capstone 2.

---

## Step 5 — Context map (30 min)

1. Draw all contexts **plus external systems** (payment provider, carrier, email or SMS service, etc.).
2. On every line: upstream and downstream ends and a named pattern (1.9).
3. Include **at least one ACL with a reason** (the fake payment provider is a natural candidate), **at least one Conformist with a reason** and **at least one OHS**.
4. Note the owning team per context. It's "me" today, but imagine the 4–6 teams that would own this at a real company.
5. List the 2–3 riskiest relationships and why.

**Template for `04-context-map.md`:** a diagram (Mermaid, Excalidraw or image) plus:

```markdown
| Upstream | Downstream | Pattern (U end / D end) | Sync or async (first guess) | Why |
|---|---|---|---|---|
```

---

## Step 6 — Bounded Context Canvas for the core context (30 min)

Fill in all 11 sections from [1.10](10-bounded-context-canvas.md) for your most important (core) context. Then critique it with the smells table. Write 3–5 sentences on which smell came closest to applying and what you did about it.

**Output:** `05-canvas-<context>.md`.

---

## Step 7 — Summary (10 min)

`docs/strategic/README.md`: one page with the premise in two sentences, the list of contexts with types, the context map image, and links to everything else. This is the page you'll show someone in a design review.

---

## Self-review checklist

Go through this before you call it done. Be strict.

**EventStorming**
- [ ] 30+ events, all past tense, no UI clicks, no CRUD "updated".
- [ ] 3–5 pivotal events marked; 5+ hot spots, including money and failure cases.

**Subdomains**
- [ ] A premise exists, and every classification refers to it.
- [ ] At most 2–3 core subdomains; at least one complex generic one to buy.
- [ ] The chart uses the correct axes and shows at least one movement arrow.

**Contexts**
- [ ] Each context has a one-sentence business purpose.
- [ ] No entity services ("Product Service", "Customer Service").
- [ ] At least one homonym is identified and resolved by a boundary.
- [ ] The least-certain boundary is named.

**Language**
- [ ] One glossary per context; the core one has 10+ terms.
- [ ] Every homonym appears in each relevant glossary with its local meaning.

**Context map**
- [ ] Every line has U/D and a pattern.
- [ ] Contains an ACL, a Conformist and an OHS, each with a reason.

**Canvas**
- [ ] Business decisions are real rules with values, not "validates data".
- [ ] Assumptions, metrics and open questions are filled in honestly.

---

## Common mistakes

- **Skipping the premise.** Then "core" becomes "whatever seems complex", which is the trap from 1.3.
- **Copying the roadmap's list of contexts** and back-filling the reasons.
- **Entity-shaped contexts** (Product, Customer, Order as separate contexts each "owning" a noun). Ask which *rules* each one enforces.
- **Ordering everything.** An "Ordering" context that also handles payment, stock and shipping is a hidden Big Ball of Mud. Check its language for homonyms.
- **An ACL everywhere** "because it's best practice". Say why each one pays off.
- **Treating Notifications or Payments as core** because they're important or technically interesting.

---

## Getting feedback

Ask a colleague, or use an AI as a reviewer, not as a designer. A prompt that works:

> "I'm learning strategic DDD. Below are my business premise, subdomains with classification, bounded contexts, context map and one Bounded Context Canvas for an online store. Act as a demanding DDD coach. Don't redesign it for me. Challenge my classifications against my premise, test my boundaries with the usual heuristics (language, rules, rate of change, ownership, consistency), point out entity-shaped contexts, unjustified patterns on the context map and vague canvas sections. Ask me questions where my reasoning is missing."

Then update the docs with what you learned, and keep a short "Revisions" note at the bottom of `docs/strategic/README.md`. Seeing how your boundaries changed over time is part of the portfolio.
