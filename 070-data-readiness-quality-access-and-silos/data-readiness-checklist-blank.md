# Data readiness checklist

Use one copy per AI initiative: data is ready or not ready *for a use*, never in general. A worked example is in
`data-readiness-checklist-lindmoor.md`.

1. Write down the initiative and the data it needs. List every source, including the ones nobody has looked at yet.
2. Map where each source lives and what connects it to the others (part 2). Gaps in the map are where silos hide.
3. Run the six checks (part 3). For each, write the evidence you found, not an impression.
4. Give the initiative a verdict (part 4) and name the gap to close first.

## 1. The initiative

| | |
|---|---|
| Initiative | |
| What it does | |
| Business owner | |
| Data it needs (every source) | |

## 2. Where the data lives

One row per source. "Joins to" is the key that links it to other sources (a customer ID, a product ID, an order
number), or "nothing".

| Source | What it holds | Where it lives (system, team or vendor) | Joins to | Who can reach it today |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |
| | | | | |

## 3. The six readiness checks

Mark each check **Pass**, **Partial**, **Fail** or **Not needed** (a check the initiative does not depend on, such as
joining systems when it uses one source only). "Not needed" needs a reason.

| # | Check | The question to ask | Evidence | Mark |
|---|---|---|---|---|
| 1 | Available | Does the data exist, with enough history for this use? | | |
| 2 | Accessible | Can the team reach it, in a place it can work with, when it needs it? | | |
| 3 | Joined up | Does it connect across the systems the initiative needs, on a shared key? | | |
| 4 | Good enough | Does it pass the five quality checks: accuracy, completeness, consistency, timeliness, representativeness? | | |
| 5 | Permitted | Is it cleared for this use? Personal or sensitive data needs security and legal approval first. | | |
| 6 | Owned | Is there a named person who keeps it right? | | |

Checks 1, 2 and 4 are the three words of AWS's guidance for a generative AI proof of concept: is the required data
*available*, *accessible* and *of sufficient quality*? Checks 3, 5 and 6 split out what those words hide.

## 4. Verdict

| Verdict | When to give it |
|---|---|
| **Ready now** | Every check passes or is not needed; small gaps can be closed inside the work (for example, by hand in review) |
| **Ready after fixes** | One or two checks fail, and the fix is known, owned and short |
| **Not ready** | A check fails that only a larger piece of work can close, such as joining systems or collecting history that does not exist yet |

**Verdict:** ______________________ **First gap to close:** ______________________ **By whom:** ______________

## 5. If the data sits in silos

A data silo is data held in one system or one team where the rest of the organization cannot easily reach it or
combine it. Look for these signs:

- [ ] The same thing (a customer, a product) is kept in several systems with no shared key.
- [ ] Data moves between systems as exported files matched by hand.
- [ ] A source is run by a vendor or one department and was never loaded where the data team works.
- [ ] Two reports of the same figure disagree.

What silos cost an AI initiative:

1. **A model that underperforms**, because the signal it needs sits in a system it never saw.
2. **Delay and errors**, because people move and match data by hand.
3. **The same work paid for again**, because every initiative connects the same systems on its own.

Shared data reverses each one: data flows to one place on a schedule, records join on shared keys (for customers,
a single customer view), and the connection is built once and reused by every initiative.

## Sign-off

| | |
|---|---|
| Prepared by | |
| Date | |
| Review again when | |
