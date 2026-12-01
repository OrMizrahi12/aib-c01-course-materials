# Risk classification worksheet

Use one copy per AI use case. A worked example for a fictional company is in
`risk-classification-worksheet-lindmoor.md`. This worksheet is a planning tool, not legal advice: whether a law
applies to a system is a question for your legal team.

The tiers are the EU AI Act's four levels of risk, used as a scale; the harm rating follows AWS's Responsible AI Lens
(likelihood and severity); the principle that the highest risks get the most thorough process is from the NIST AI Risk
Management Framework.

## 1. Describe the use

| | |
|---|---|
| Use case | |
| What the system does | |
| Who uses it | |
| Who is affected by it | |
| Data it uses (personal or sensitive?) | |
| Does it decide or act by itself, or does a person approve? | |
| Lifecycle stage now (use case, design, release, operation) | |

## 2. Banned use?

Is this a use that no control can make acceptable (for example social scoring, or manipulation that exploits
people's vulnerabilities)?

- [ ] No, continue
- [ ] Yes: tier **unacceptable**. Do not build or buy. Stop here.

## 3. Possible harms

Likelihood 1 to 5 (1 highly unlikely, 3 possible, 5 almost certain), when the system is used as designed.
Severity 1 to 5 (1 minimal and easily undone, 3 serious, 5 extreme and lasting).
Risk level = likelihood × severity: 1–4 low, 5–9 medium, 10–16 high, 20–25 critical.
A control counts toward likelihood only if it acts before the harm happens.

| Possible harm | Who is affected | Likelihood | Severity | Risk level |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |
| | | | | |

## 4. Tier

Worst harm: ______________________ Rating: ______

- [ ] Critical: treat as **unacceptable** until the risk can be brought down
- [ ] High: **high risk** (often: it judges people, sets what they pay, or acts with no person approving)
- [ ] Medium or low, and people talk to it, read what it writes or are recorded by it: **transparency risk**
- [ ] Medium or low, used inside the company, a mistake is small and easy to undo: **minimal risk**

## 5. Controls for the tier

| Tier | Controls | Checked |
|---|---|---|
| Unacceptable risk | Never built or bought | Stopped at the use case |
| High risk | Fairness and impact assessment before the build; a person decides every case; logs; documentation; release criteria agreed before the build | Every checkpoint, plus an independent check; monitoring in operation |
| Transparency risk | People told AI is involved and how to reach a person; a person reviews what goes out; legal check before launch | Before launch, then in operation |
| Minimal risk | A named owner; an approved tool; the AI policy applies | At the use case, then on any trigger |

Controls planned for this use:

1.
2.
3.

## 6. Re-classification triggers

Classify again if any of these happens. Write what each would look like for this use.

| Trigger | What it would look like here |
|---|---|
| New users | |
| More autonomy | |
| New data | |
| New evidence (monitoring, complaint, incident) | |

## 7. Sign-off

| | |
|---|---|
| Prepared by | |
| Reviewed by | |
| Date | |
| Next review | |
