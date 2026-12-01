# Pilot-to-production checklist: worked example

**Case company:** Lindmoor Home (fictional), the home-goods retailer of this course.
**Initiative:** the support assistant for service staff, which answers policy questions from the company's own
documents, with a person checking every answer.
**When:** written for the decision gate this fall, at the end of the pilot that runs from June. Say the pilot meets
its target; the question is whether the assistant can go to all 240 service staff.

## 1. From pilot to production

| | The pilot | Production |
|---|---|---|
| Who uses it | The service staff in the pilot | All 240 service staff and 30 supervisors |
| How long it runs | June to the gate this fall | Every day, with no end date |
| Who approved it, and for what | The AI governance council, as a trial with a decision gate | The AI governance council, to run; Jordan Blake (VP Customer Care) answers for its results |
| Who watches it, and how | The technical team, by hand | Monitoring with thresholds; a named person on each |
| Who users call when it goes wrong | The technical team | The IT service desk first, with a runbook |
| Who pays, from which budget | The year-one AI program budget | A running cost of about $190,000 a year |
| The question it answers | Did it work? | Does it keep working? |

## 2. The eight readiness checks

| # | Check | Evidence for Lindmoor | Owner | Mark |
|---|---|---|---|---|
| 1 | Approved to run | The AI governance council decides at the gate: scale, pause or stop | Ruth Adeyemi (chair); Jordan Blake answers for the results | **At the gate** |
| 2 | Release criteria passed | Not written yet. To agree before the gate: the yes-or-no tests the assistant must pass | Jordan Blake, with the technical team | **To do** |
| 3 | Watched, with thresholds | The measures are known (answer quality, cost per answer, errors); the thresholds and the person on each are still blank | Technical team (Tomás Ferreira) and the contact-center supervisors | **To do** |
| 4 | A tested way back | Service staff can go back to the policy documents they search today; switching the assistant off must be tried once before launch | Technical team | **In place** (try it before launch) |
| 5 | A support line | Nobody on the technical team has run an AI model in production yet; the IT service desk has no runbook for the assistant | Not named | **Gap** |
| 6 | Every user trained | $60,000 for training and change is in the plan | Jordan Blake, with Daniel Cho (Chief People Officer) | **In place** |
| 7 | Running cost funded | About $190,000 a year (model use and the knowledge base, one content owner who keeps the documents current, monitoring) | Jordan Blake | **In place** |
| 8 | Cost tracked per use | The assistant is paid by use, so the cost grows with every question; cost per answer is to be watched | Technical team | **To do** |

## 3. Verdict

**Verdict:** Not ready yet. **What blocks the launch:** the support line (check 5). **Owner:** to name before the gate.

Checks 2, 3 and 8 are paperwork with owners and can be done before the gate. Check 5 is the real gap: a pilot can
lean on its builders, and production has to run without them. The decision: the assistant goes to all service staff
only when the support line is named.

| Line | Who | What they do |
|---|---|---|
| First line | The IT service desk | Takes the call and follows the runbook |
| Second line | The technical team | Fixes the assistant itself |
| The documents | The content owner | Fixes the document behind a wrong answer |

The same checklist comes back for each later step. For the returns fraud model in wave two, check 2 includes its
fairness test: honest customers flagged at similar rates across stores, within the gap the business agreed.
