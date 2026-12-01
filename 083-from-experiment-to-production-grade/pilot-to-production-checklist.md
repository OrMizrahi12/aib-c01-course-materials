# Pilot-to-production checklist

Use one copy per AI initiative, after its pilot has met its target at the decision gate and before it goes live for
everyone. Passing the pilot proves the AI works; this checklist asks whether your organization can run it every day,
for every user, after the people who built it move on. A worked example is in
`pilot-to-production-checklist-lindmoor.md`.

1. Write down what the pilot was and what production will be (part 1). The gap between the two columns is what this
   checklist has to close.
2. Run the eight checks (part 2). For each, write the evidence and the person who owns it, not an impression.
3. Give the initiative a verdict (part 3). Any check marked **Gap** blocks the launch until it has an owner and a plan.

## 1. From pilot to production

| | The pilot | Production |
|---|---|---|
| Who uses it | | |
| How long it runs | A set time | Every day, with no end date |
| Who approved it, and for what | | |
| Who watches it, and how | | |
| Who users call when it goes wrong | | |
| Who pays, from which budget | | |
| The question it answers | Did it work? | Does it keep working? |

## 2. The eight readiness checks

Two checks for each of the four things that change. Mark each **In place** (done, with evidence), **To do** (known,
owned, dated, and it will be done before go-live), **At the gate** (decided at the decision gate itself) or **Gap**
(nobody owns it yet, or the work is bigger than the time left).

| # | Change | Check | The question to ask | Evidence | Owner | Mark |
|---|---|---|---|---|---|---|
| 1 | Governance | Approved to run | Has the body that decides on AI approved it for production, and does one named business owner answer for its results? | | | |
| 2 | Governance | Release criteria passed | Has it passed every yes-or-no test agreed before the build (accuracy, safety, fairness, legal review where customers are involved)? | | | |
| 3 | Operations | Watched, with thresholds | Is it monitored all the time, with a threshold on each measure and a named person who acts when one is crossed? | | | |
| 4 | Operations | A tested way back | Can the old way of working return within minutes, and has someone tried it? | | | |
| 5 | Support | A support line | When it breaks, who takes the first call, who fixes it, and is it written in a runbook? | | | |
| 6 | Support | Every user trained | Is everyone who will use it trained, beyond the keen volunteers of the pilot? | | | |
| 7 | Cost | Running cost funded | Is the monthly cost to run it in a budget, with an owner, beyond the pilot budget? | | | |
| 8 | Cost | Cost tracked per use | If you pay by use, is the cost per use measured, so a rise shows up before the bill does? | | | |

Questions that help when a check is hard to mark:

- **Changes.** In the pilot, changes were made on the spot. In production, is every change (a new document, a new
  model version, a new instruction) tested before it goes live?
- **Office hours.** Who notices a problem outside the builders' working hours?
- **The builders.** If the people who built it left tomorrow, which of the eight checks would fail?

## 3. Verdict

| Verdict | When to give it |
|---|---|
| **Ready to go live** | Every check is **In place**, and the approval is given at the gate |
| **Ready on conditions** | Some checks are **To do**: each has an owner and a date before go-live; the launch waits for them |
| **Not ready** | Any check is a **Gap**: hold the launch until the gap has an owner and a plan |

**Verdict:** ______________________ **What blocks the launch:** ______________________ **Owner:** ______________

## 4. Words used

- **Production-grade:** an AI system built and run to work every day, for all its users, without its builders on
  hand: approved, monitored, supported and funded.
- **Readiness check:** one condition that has to be true before an AI system goes live in production.
- **Runbook:** the written steps for running a system and for what to do, and who does it, when something goes wrong.
- **Running cost:** what an AI system costs each month to keep in use after launch: model use, monitoring, support
  and upkeep.
