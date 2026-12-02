# Kata 1 — Strategic design of a food delivery company

> Module 1 practice · 2–3 hours · Paper, whiteboard or Excalidraw · Do it after chapter 1.9 or 1.10

## The task (from the roadmap)

**Without looking at existing solutions:** identify the subdomains of a food delivery business (customers, restaurants, couriers, payments, support), classify them, propose bounded contexts and draw a context map. Write **one page explaining your three hardest decisions**.

## Rules

- **No searching** for "food delivery DDD", "delivery app architecture", talks, blog posts or GitHub repos until you've finished. The kata trains judgment under uncertainty, and looking up an answer skips exactly that.
- **Timebox: 2–3 hours.** If you run out of time, stop and write the one-pager anyway. Deciding with incomplete information is the skill.
- **State your assumptions.** You have no domain experts, so every assumption you write down replaces a conversation you'd have had.
- Using your own experience as a *customer* of delivery apps is allowed and encouraged: that's your domain-expert proxy.

---

## Deliverables

1. **Business premise:** one paragraph. Which city or cities, which customers, and **why customers choose this company over competitors**. Pick a strategy; the core depends on it.
2. **Subdomain list** with core / supporting / generic classification and one-sentence justifications. A Core Domain Chart is optional but recommended.
3. **Bounded contexts:** a list with a purpose for each, and the heuristics you used.
4. **Context map** with a pattern on every relationship, including external systems.
5. **One page: "My three hardest decisions."**

---

## Suggested approach

| Time | Step | Chapter to use |
|---|---|---|
| 10 min | Write the business premise | 1.3, 1.4 |
| 40 min | Solo Big Picture EventStorming: 30+ events, 3–5 pivotal events, hot spots | 1.7 |
| 20 min | Subdomains and classification | 1.2, 1.3 |
| 30 min | Bounded contexts: test candidates with heuristics; find homonyms | 1.5, 1.8 |
| 20 min | Context map | 1.9 |
| 30 min | The one-page write-up | — |

Play at least these roles during EventStorming: **customer, restaurant staff, courier, support agent, finance**. Each sees a different timeline of the same order.

---

## Questions to push your thinking

These are prompts, not hints toward a particular answer. Use them when you're stuck.

**Discovery**
- What happens when things go wrong: food is late, cold, missing an item, the restaurant is closed, the courier never shows up, the customer isn't home?
- Where does money move, and when? Who is paid what, when, and what happens on a refund?
- What does "delivery time" mean to the customer, to the restaurant and to the courier? Is it the same number?
- Which events happen many times a minute, and which once a month?

**Classification**
- With your premise, what would a competitor need to copy to beat you?
- Which subdomains would you never build yourself, even with unlimited budget?
- Is anything "important but generic"? Is anything "technically hard but not core"?

**Boundaries**
- Find at least **two words that mean different things to different actors**. Each one is a boundary candidate.
- Which rules must be consistent instantly, and which can be consistent a few seconds later?
- Where would a single "Order" model start to accumulate attributes from every department?

**Relationships**
- Who has the power in each relationship? A huge restaurant chain vs a small local restaurant, an external payment provider, a map or routing provider.
- Where is an ACL worth its cost here, and where would you just conform?

---

## The one-page write-up

For each of your three hardest decisions:

```markdown
### Decision N: <short title>

**The question:** what you had to decide.
**Options considered:** at least two, ideally three.
**What I chose and why:** referring to heuristics, classification or relationships, not taste.
**What I'm giving up:** the cost of this choice.
**What would change my mind:** the fact or assumption that, if wrong, would flip the decision.
```

Good "hardest decisions" are ones where **reasonable people could disagree**. If the answer was obvious, it wasn't hard. Typical hard ones involve a contested classification, a boundary between two contexts that share a lot of language, or the pattern for a powerful external party.

---

## Self-review rubric

Score yourself 0–2 on each (0 = missing, 1 = present but weak, 2 = solid).

| Criterion | 0–2 |
|---|---|
| The premise states why customers choose this company | |
| Classifications refer to the premise, not to technical difficulty | |
| At most 2–3 core subdomains, with at least one important-but-generic one identified | |
| At least two homonyms found and used to justify boundaries | |
| Contexts have business purposes; no entity services | |
| Every context map line has U/D and a pattern with a reason | |
| At least one ACL and one Conformist, both justified | |
| Each hard decision lists options, costs and what would change your mind | |
| Assumptions are written down explicitly | |

**14–18:** strong. **9–13:** good; revisit the weak rows. **Below 9:** redo the weakest step after rereading its chapter.

---

## After you finish

1. **Get a review.** Use the feedback prompt from [Capstone 1](capstone-1-strategic-design.md#getting-feedback), replacing "online store" with "food delivery company". Ask for challenge, not a redesign.
2. **Now you may look at others' work.** Search for talks and articles on food delivery or marketplace domain modeling. Compare: what did they find that you missed, and what did you decide differently and why? Write 3–5 sentences on it.
3. **Compare with Kestrel.** Car rental and food delivery share some structure: capacity, matching, physical hand-offs, damage or quality disputes. Which of Kestrel's patterns appeared in your design, and which didn't fit?
