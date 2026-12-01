# Solution-type decision card

**Lesson 15 · Rules or AI? Start with the simplest tool that works**
Exam skill 1.2.1: determine when to use rule-based automation and when to use AI solutions.

Use this card on any request that says "AI". Start at the top of the ladder and stop at the first rung that does
the job.

---

## 1. The ladder

| Rung | Ask | If yes, use | What you get |
|---|---|---|---|
| 1 | Can you write the rule down, and will it hold? | **Rule-based automation** | The same answer for the same input, every time |
| 2 | Is the job a prediction from past data (a forecast, a score, a class)? | **Machine learning** | A best estimate with a degree of confidence |
| 3 | Does the job read or write language (questions, documents, drafts, summaries)? | **Generative AI** | New content created for the moment |
| 4 | Must the work plan several steps and use tools along the way? | **AI agent** | Independent action within set limits; add it only when the task needs it |
| – | None of these fits | **Define the problem first** | Then choose a tool |

## 2. Rules or AI, side by side

| | Rule-based automation | AI that learns from data |
|---|---|---|
| How it decides | Follows logic its authors wrote | Follows patterns found in past data |
| Same input, twice | Same answer (deterministic) | Best estimate (probabilistic); sometimes wrong |
| What it needs | Clear, stable logic | Enough relevant, good-quality data |
| Explaining a result | Point to the rule | Harder to trace |
| When things change | Someone edits the rule | Retrain and monitor |
| Cost over time | Low and predictable | Keeps running: usage, monitoring, retraining |

## 3. Four signs a rule has run out

Tick any that apply. None ticked: try a rule first.

- [ ] **Too many factors.** The answer depends on so many overlapping, finely tuned factors that people cannot
      write the rules down accurately.
- [ ] **Language.** The input or output is free text, documents or images that no list of conditions can read.
- [ ] **Moving patterns.** The pattern keeps changing (fraud adapts as soon as you block it; tastes and seasons
      shift).
- [ ] **Judgment at scale.** People can make the judgment well by hand, but it is needed millions of times.

## 4. The price of choosing AI where a rule would do

- Data to gather and clean that the rule never needed
- A build cost up front, then a cost for every use
- Answers that are likely instead of certain: some wrong results, some honest customers flagged
- Decisions that are harder to explain to a customer, a clerk or an auditor
- Monitoring and retraining for as long as it runs
- A longer wait before any benefit

## 5. Rules and AI together: the hybrid solution

Many good designs mix the two: rules handle the clear-cut cases, and AI takes only what the rules cannot describe.
Fix the steps you can write down, and put AI only at the steps that need judgment.

## 6. Exam tells

| The scenario says… | It points to… |
|---|---|
| a fixed threshold, a written policy, a set formula, "the same result every time", must be fully auditable | Rule-based automation |
| predict, forecast, score, many variables, historical data | Machine learning |
| free-text questions, documents, drafting, summarizing | Generative AI |
| complete a multi-step task, use several tools, act on its own | AI agent (only if the task truly needs it) |

Watch for the trap: **having a lot of data does not mean a problem needs machine learning.** If the decision can be
written as clear, stable rules, rules win.

---

## Worked example: Lindmoor Home (the course's case company, fictional)

| Request | Signs ticked | Rung | Decision |
|---|---|---|---|
| Returns fraud | None for the receipt rule (at most 3 returns without a receipt in 90 days, with ID); moving patterns for the rest | 1, then 2 | **Rules first:** enforce the receipt rule in the till system, with a reason the clerk can give. **Machine learning later** for patterns no rule describes (items worn once and returned, stolen goods returned for cash): a hybrid |
| Order status (nearly a quarter of contact-center contacts) | None | 1 | **Rules:** proactive delivery messages and a tracking page, a feature of the online shop. No AI needed |
| Policy questions from contact-center service staff | Language | 3 | **Generative AI:** answers to service staff's own questions from about 1,400 policy and product documents |
| Demand forecast (by product, store and week) | Too many factors | 2 | **Machine learning:** sales depend on prices, promotions, seasons and weather, too many factors to write as rules |

---

## Your turn: blank card

| Request | What goes in, what comes out | Signs ticked (factors · language · moving · scale) | Rung (1–4) | Decision and reason | Price if you overreach |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |

One-line takeaway: **when a request says AI, ask first whether a rule could do it.**
