# Risk classification worksheet: Lindmoor Home

A worked example for the case company used throughout the course. Lindmoor Home, its people and its numbers are
fictional. A blank copy of this worksheet is in `risk-classification-worksheet-blank.md`.

This worksheet sorts AI use cases into risk tiers so that each one gets the governance its risk calls for. It is a
planning tool for a business team. It is not legal advice, and it does not decide whether any law applies to a
system: that question goes to your legal team.

## Where the method comes from

| Source | What this worksheet takes from it |
|---|---|
| EU AI Act, four levels of risk (European Commission, "AI Act" policy page, checked 2026-11-27) | The four tiers: unacceptable risk, high risk, transparency risk (often called limited risk), minimal or no risk |
| AWS Well-Architected Framework, Responsible AI Lens, "Assess risks" (RAIBR03) | Rating each potential harm by likelihood and severity, combining them into a risk level, and keeping a risk registry current |
| NIST AI Risk Management Framework 1.0 (voluntary), section 1.2.3 "Risk prioritization" | The principle: the highest risks get the most thorough process; a system with unacceptable risk stops until the risk can be managed |

Lindmoor sells only in the US, so the EU AI Act does not apply to it. It borrows the Act's four levels as an
internal scale. A company that does operate in the EU checks its legal duties with counsel; this worksheet does not
replace that.

## How to use it

1. **Describe the use.** What does the system do, who uses it, who is affected by it, and what data does it use?
   Classify the use, not the technology: the same model can sit in two tiers in two uses.
2. **Check for a banned use.** If the use is one no control can make acceptable (the EU AI Act's examples include
   social scoring and manipulation that exploits people's vulnerabilities), the tier is **unacceptable**. Stop here.
3. **List the possible harms and rate each one.**
   - **Likelihood**, 1 to 5: how likely the harm is when the system is used as designed (1 highly unlikely, 3
     possible, 5 almost certain).
   - **Severity**, 1 to 5: how bad it is for the people affected, and whether it can be undone (1 minimal and easily
     undone, 3 serious, 5 extreme and lasting).
   - **Risk level** = likelihood × severity: 1–4 low, 5–9 medium, 10–16 high, 20–25 critical. (An example scale.
     AWS's guidance is to fix your scale before you assess, and to use one scale for every use case so they can be
     compared.)
   - A control that acts **before** the harm happens lowers its likelihood (a copywriter approving every text before
     it is published). A control that acts **after** the harm has happened does not (a supervisor deciding a flagged
     return: the customer has already been flagged).
4. **Set the tier from the worst harm.**
   - Critical: treat as **unacceptable** until the risk can be brought down; do not build or launch.
   - High: **high risk**. Typical sources: the system judges people, sets what they pay, or acts with no person
     approving.
   - Medium or low: **transparency risk** if people talk to it, read what it writes, or are recorded by it;
     otherwise **minimal risk** (used inside the company, where a mistake is small and easy to undo).
5. **Apply the controls of the tier** (table below), at the checkpoints of the lifecycle: use case, design, release
   and operation.
6. **Write down the re-classification triggers** and classify the use again when one of them happens.

## The controls each tier calls for

| Tier | Controls | Checked |
|---|---|---|
| Unacceptable risk | Never built or bought | Stopped at the use case |
| High risk | A fairness and impact assessment before the build; a person decides every case; activity logs; documentation of the system and its purpose; release criteria agreed before the build | At every checkpoint, plus an independent check by people outside the team; monitoring in operation |
| Transparency risk | People are told AI is involved and how to reach a person; a person reviews what goes out; legal check before launch | Before launch, then in operation |
| Minimal risk | A named owner; an approved tool; the company's AI policy applies | At the use case, then on any trigger below |

## Re-classification triggers

A tier is not fixed. Classify the use again when any of these happens:

- **New users:** the system reaches people it did not reach before (for example, customers instead of staff).
- **More autonomy:** a tool that suggests starts to decide or act by itself.
- **New data:** personal or sensitive data flows in where none did.
- **New evidence:** monitoring, a complaint or an incident shows a harm nobody rated, or a rating was wrong.

## Worked example 1: returns fraud detection (the model)

**What it does:** gives every store and online return a risk score; a high score sends the return to a supervisor,
who decides. The model never refuses a return by itself. Year one enforces the existing rule on returns without a
receipt in the till system (rules, not AI) and runs a fairness assessment; the model comes in wave two.

**Who it affects:** customers returning goods; staff at the returns desks; the loss-prevention investigators.

**Data:** seven years of store returns, online returns, ID scans at the desk, about 2,300 confirmed fraud cases.

**Banned use?** No.

| Possible harm | Who | Likelihood | Severity | Risk level |
|---|---|---|---|---|
| Honest customers in some neighborhoods are flagged more often, because postal code or payment type stands in for income or ethnicity | Customers | 4 | 3 | 12 high |
| ID data from the desk is exposed or used for something else | Customers | 2 | 4 | 8 medium |
| Staff cannot give the customer a reason for a flag | Customers, staff | 4 | 2 | 8 medium |
| Fraud patterns change and the model misses them | Lindmoor | 4 | 2 | 8 medium |

**Worst harm:** unfair flags (12, high). A supervisor deciding every flag does not lower it: the customer has
already been flagged. **Tier: high risk.**

**Controls:** the fairness assessment before any model is built; fairness written into the release criteria; a
supervisor decides every flagged return; each flag carries its main reasons; ID data stays in approved systems with
limited access; activity logs; an independent check of the fairness results; monitoring of flag rates after launch.

**Triggers to watch:** the model starts to refuse returns by itself (more autonomy); a new data source is added (new
data); flag rates drift apart between stores (new evidence).

## Worked example 2: meeting notes

**What it does:** a bought assistant records meetings, writes a summary and lists the actions. Pilot of 50 seats,
then up to 660.

**Who it affects:** everyone in a recorded meeting: headquarters staff, store and regional managers.

**Banned use?** No.

| Possible harm | Who | Likelihood | Severity | Risk level |
|---|---|---|---|---|
| People are recorded without knowing it | Staff | 3 | 3 | 9 medium |
| A confidential meeting (board, HR, legal) is recorded and kept by the vendor | Staff, Lindmoor | 3 | 3 | 9 medium |
| The summary lists a wrong action | Staff | 3 | 1 | 3 low |

**Worst harm:** medium, and people are recorded by it. **Tier: transparency risk.** Buying the tool does not lower
its tier: the vendor builds it, Lindmoor decides how it is used.

**Controls:** everyone in the meeting is told it is recorded and summarized; no recording of board, HR or legal
meetings; the contract covers where recordings are kept and that the vendor does not train on them; a legal check
before the rollout.

## Lindmoor's six, classified

The ratings are planning judgments for the review, not company data.

| Initiative | Worst harm | Rating | Tier | Controls in brief |
|---|---|---|---|---|
| Returns fraud detection (the model, wave two) | Honest customers flagged unfairly | 4 × 3 = 12, high | High | Fairness assessment, a person decides, reasons, logs, independent check |
| Automated pricing (paused) | A price nobody approved reaches every customer; consumer-protection questions | 4 × 3 = 12, high | High | Paused; if it returns as price suggestions a person approves, classified from scratch |
| Support assistant on the website (phase two) | A confident wrong answer on a refund or warranty reaches a customer | 3 × 3 = 9, medium | Transparency | Customers told it is an assistant, a way to reach a person, guardrails, legal check |
| Marketing content | A false product claim is published | 2 × 4 = 8, medium | Transparency | A copywriter approves every text, claims on safety and materials checked |
| Meeting notes | A confidential meeting recorded and kept by the vendor | 3 × 3 = 9, medium | Transparency | People told, confidential meetings excluded, contract terms, legal check |
| Demand forecasting | A wrong forecast leaves shelves empty or full | 3 × 2 = 6, medium | Minimal | An owner, planners review every forecast, monitoring for drift |
| Support assistant for service staff (phase one) | A wrong answer, caught by the staff member | 3 × 2 = 6, medium | Minimal | An owner, an approved tool, staff check every answer |

The support assistant appears twice: it moves from minimal to transparency when it reaches customers (new users).

## Where the review time goes first

1. **Returns fraud detection:** high risk and going ahead, so the full review starts now, with the fairness
   assessment in year one, before any model exists.
2. **Automated pricing:** high risk but paused. No review time until it comes back; then it is classified again.
3. **Support assistant on the website, marketing content, meeting notes:** the checks of the transparency tier, each
   before its launch.
4. **Demand forecasting, support assistant for staff:** an owner, an approved tool, and the triggers above.

## Sign-off

| | |
|---|---|
| Prepared by | AI program lead |
| Reviewed by | Elena Novak, General Counsel |
| Date | Day 60 |
| Next review | At the next checkpoint of each initiative, or when a trigger happens |
