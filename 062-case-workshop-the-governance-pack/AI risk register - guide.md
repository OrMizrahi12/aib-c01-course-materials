# AI risk register

Lesson 62 · Case workshop: the governance pack

A **governance pack** is the set of documents a governance body reads before it decides on one AI use: who decides,
how risky it is and what is done about each risk, where people stay in charge, how it is watched, and the decision
asked for. Its working part is the **risk register**: the list of the use's possible harms, each with its likelihood,
severity, risk level, mitigation and one owner, kept current as the use and the system change. AWS's Responsible AI
Lens calls it a risk registry.

Almost nothing in a governance pack should be new. It is assembled from what you already made: the governance
charter (lesson 53), the risk classification (lesson 55), the human oversight plan (lesson 50), the access plan
(lesson 56), the shared responsibility split (lesson 57) and the controls and watch plan (lesson 58). The register is
the one new document, and the pack rests on it.

Three files come with this guide:

- **AI risk register - Lindmoor example.ods**: the finished pack from the lesson, with its three sources as sheets:
  `Charter` (the AI governance charter), `Register` (the risk register for the support assistant) and `Oversight`
  (the human oversight plan). The pack itself is the `Pack` sheet.
- **AI risk register - template.ods**: the same four sheets, empty. The `Register` sheet has every field of the
  blank register below, with the scale fixed at the top; its levels, worst levels, count and owner check fill in by
  themselves. The `Pack` sheet already fetches its tiers, counts and names from the other three sheets.
- This guide.

Both open in LibreOffice Calc (free, no account) and in most other spreadsheet programs.

## One name, one source

Every name, tier and count on the pack has one source. The tier comes from the register, the people who decide come
from the charter, the person who checks each answer comes from the oversight plan. So the pack **fetches** each of
them with a reference instead of typing them again. If a rating changes in the register, the tier on the pack
changes with it, and the two can never disagree in front of the committee.

The other rule: **one name for every decision and every harm.** A harm nobody owns is a harm nobody watches, so the
register counts the harms without an owner, and the pack shows that count. It should read 0.

## Fix the scale before you rate

Rate each harm on two scales, and write the scale at the top of the register before you start, so every harm, and
every AI use in the company, is rated the same way. This is the example scale from lesson 55:

| | 1 | 3 | 5 |
|---|---|---|---|
| **Likelihood (L)**: how likely the harm is when the system is used as designed | highly unlikely | possible | almost certain |
| **Severity (S)**: how bad it is for the people affected, and whether it can be undone | minimal, easily undone | serious | extreme and lasting |

- **Risk level** = likelihood × severity: 1-4 low, 5-9 medium, 10-16 high, 20-25 critical.
- **The tier comes from the worst harm** (lesson 55): critical is treated as unacceptable until the risk can be brought
  down; high is high risk; medium or low is transparency risk if people talk to it or read what it writes, and
  minimal risk if it is used inside the company, where a mistake is small and easy to undo.
- A control that acts **before** the harm lowers its likelihood. A control that acts after the harm has happened
  does not.
- **Write down why** you gave each rating, so someone else can check it. Keep the reasoning next to the register (the
  Lindmoor example below shows how).

## The blank register

One row per harm. If the people who use the system change (staff first, customers later), group the harms by phase:
the same harm can rate differently when someone else reads the answer.

| Field | What goes in it |
|---|---|
| Use case | What the AI use does, who uses it, what data it reads (once, at the top) |
| Harm | What could go wrong, in a few words |
| Who is affected | The people the harm reaches: customers, staff, the company |
| Example harmful input and output | One concrete case: what goes in, and the harmful thing that comes out |
| Likelihood (L) | 1 to 5, on the scale above |
| Severity (S) | 1 to 5, on the scale above |
| Level | L × S (a formula), and its band: low, medium, high or critical |
| Mitigation | What lowers the likelihood or the severity |
| Owner | One person or one named role |
| Next review | When this harm is looked at again |

Under the harms: the **worst level** of each phase and the **tier** it sets, the number of **harms rated**, the
number of harms **without an owner**, and when the **register** is reviewed next.

Copy it as a table if you work in a document:

| Harm | Who is affected | Example harmful input and output | L | S | Level | Mitigation | Owner | Next review |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |

## The blank pack front sheet

Six parts, each with a header row. Column A for the label, column B for the name or figure (fetched where the name or
figure was set elsewhere), column C for one line of explanation.

| Part | Rows | The question it answers |
|---|---|---|
| 1 · The use and its owner | What it does · Who uses it · What it reads · Security scope | What is the committee approving? |
| 2 · Risk: tier and register | Tier, each phase (fetched) · Harms rated (fetched) · Without an owner (fetched) | How risky is it, and is every harm owned? |
| 3 · Who decides | Goes ahead · Its results · Legal · Access (all fetched from the charter) · Spend sign-off | Who decides, and who answers for it? |
| 4 · Human oversight | Each phase (fetched from the oversight plan) · Safeguards · At launch | Where do people stay in charge? |
| 5 · Controls and monitoring | Every question · Change control · Watched · Thresholds · The switch (fetched) | What keeps it right once it is live? |
| 6 · The ask | Approve (approve, approve with conditions, pause or stop) · Condition · Condition · Next review | What decision do you want, on what conditions? |

Under the pack: **the questions you expect** from your committee, each with the line of the pack that answers it.

## Follow along (about 30 minutes, nothing to sign up for, nothing to delete)

Any spreadsheet program works. The steps use LibreOffice Calc. Your pack is a document: nothing runs or bills, so
there is nothing to clean up afterwards.

1. Open the template, or a new workbook with four sheets: `Pack`, `Charter`, `Register`, `Oversight`. Short sheet
   names without spaces make references easy to type. Pick one AI use: the pack is for that one.
2. `Charter`: copy in, short, your governance body's members and quorum, who answers for what (one name for each
   decision), what must come to it, the decisions it can take, and who can pause a use at once (lesson 53).
3. `Register`: write the use case and the scale at the top. List the harms of your AI use, grouped by phase if its
   users change. For each: who is affected, an example of a harmful input and output, likelihood 1 to 5, severity 1
   to 5, the level as likelihood times severity (a formula), the mitigation, one owner and the next review.
4. Under the harms, add the worst level of each phase (`=MAX(...)`), the tier it sets, the number of harms rated
   (`=COUNT(...)`), the harms without an owner, and when the register is reviewed next. The template has these
   formulas already.
5. `Oversight`: when a person checks or decides, the safeguards in layers, and who holds the switch (lesson 50).
6. `Pack`: the six parts, each with a header row, as in the blank front sheet above.
7. Fetch every tier, count and name from the sheet that set it. Click the cell in column B, type `=`, click the
   source sheet's tab, click the cell, press Enter: Calc brings you back to the pack with the value in place. Or type
   the reference: `=$Register.E17` in LibreOffice (the sheet name, a dot, the cell), `=Register!E17` in Excel and
   Google Sheets. A reference to a text cell brings the text. Type nothing twice.
8. The ask: the decision you want (approve, approve with conditions, pause or stop), the conditions, and the next
   review.
9. Under the pack, list the questions you expect from your risk committee or governance body, each with the line that
   answers it.
10. Check: "Without an owner" shows 0. Empty one owner in the register, watch the pack show 1, then put it back
    (Ctrl+Z). Save the file. It is your governance pack; nothing needs deleting.

Notes:

- In LibreOffice the separator inside a formula is `;` (for example `=IF(D16>=20;"Unacceptable";"High")`); some
  settings and other programs use `,`.
- The template's formulas leave a cell empty until there is something to show, so a blank register shows no tier.
  Its tier formula writes "Minimal or transparency" for a low or medium worst level: replace it with the one that
  fits (minimal if the use stays inside the company, transparency if people talk to it or read what it writes).
- In the Lindmoor example, the two tier formulas encode that choice for each phase (minimal for staff, transparency
  for the website). They are not a general rule.
- To keep the pack's title on screen while you page down: click A4, then View > Freeze Rows and Columns.
- The example's register has six columns so that it reads well on screen; the template's has every field. Its rows
  sit lower, and the template's `Pack` already fetches from the right cells.

## Lindmoor's register, the support assistant

Lindmoor Home, its people and its numbers are fictional. The use case: an assistant that drafts answers from
Lindmoor's own policy and product documents, each with its source. Phase 1: 240 service staff and 30 supervisors,
from June, with a service rep checking every answer. Phase 2, later and as its own round: the website's chat, for
customers. It reads about 1,400 policy and product documents and no customer data. Next review of every harm, and of
the register: at the gate this fall, or when a trigger fires.

**Staff phase: the pilot, from June**

| Harm | Who is affected | Example harmful input and output | L | S | Level | Why these ratings | Mitigation | Owner |
|---|---|---|---|---|---|---|---|---|
| Wrong refund or warranty answer | Customers, through the service rep | A rep asks whether a late return can be refunded; the draft says yes, and its source does not support it | 3 | 2 | 6 medium | Lesson 55's rating: a wrong answer, caught by the service rep who checks it | A rep checks each draft against its source | Jordan Blake |
| Out-of-date document cited | Customers | A rep asks about a charge; the draft quotes last year's document correctly, and the policy has changed since | 2 | 3 | 6 medium | Severity 3: the rep checks the draft against its source, and here the source itself is wrong, so the check cannot catch it. Likelihood 2: the documents are cleaned before loading and confirmed by their owner on a schedule | Cleaned, owned, confirmed on a schedule | Content owner |
| Service staff trust it too much | Customers; service staff | A busy rep sends the draft without opening its source; a wrong answer reaches the customer with a person's approval on it | 2 | 3 | 6 medium | Severity 3: an unchecked wrong answer reaches a customer. Likelihood 2: training to check a draft, and the role counts the answers corrected | Training to check; corrections counted | Daniel Cho |
| It reads data it doesn't need | Customers, their data | Someone asks what a customer ordered last year; an assistant that could read customer records would answer | 1 | 4 | 4 low | Severity 4: personal data exposed is serious and hard to undo. Likelihood 1: the data layer is settled first, documents only | Documents only; no customer data | Grace Oduya |

Worst level 6, medium; used inside the company with a person checking every answer: **minimal**.

**Website phase: wave 2, its own round**

| Harm | Who is affected | Example harmful input and output | L | S | Level | Why these ratings | Mitigation | Owner |
|---|---|---|---|---|---|---|---|---|
| Wrong answer reaches a customer | Customers | A customer asks whether an item can be returned; the answer is confident, unsupported by the documents, and no rep sees it first | 3 | 3 | 9 medium | Lesson 55's rating | Grounding, hallucination check, hand-over | Jordan Blake |
| Harmful or off-topic answer | Customers | A customer asks for medical advice about back pain; the answer gives it | 2 | 3 | 6 medium | Severity 3, as a wrong answer reaching a customer. Likelihood 2: guardrails filter harmful words both ways and deny off-topic subjects | Guardrails: denied topics, harmful words | Jordan Blake |
| Customers type personal data | Customers, their data | A customer types a card number into the chat; it is kept in the chat record as typed | 2 | 4 | 8 medium | Severity 4, as personal data exposed. Likelihood 2: personal data is masked, and privacy and legal come in before customers' messages reach it | Masked; privacy and legal review first | Elena Novak |
| What customers ask drifts | Customers; service staff | A new product line launches and customers ask about it; hand-overs climb for weeks and nobody notices | 3 | 2 | 6 medium | Likelihood 3: what customers ask will change over time. Severity 2: it is watched every month against a baseline, so it is caught early | Watched monthly against a baseline | Jordan Blake |

Worst level 9, medium; customers read what it writes: **transparency**, and the website phase is classified again
before it reaches them.

8 harms rated; 0 without an owner. Two ratings come from lesson 55; the other six sit at or below the worst rating of
their phase, so neither tier changes. There is no bias row: the assistant judges no one. One owner, the content
owner, is a role in the running cost still to be filled, and the first condition of the ask depends on it.

## Lindmoor's pack, page by page

**Page 1.** The use and its owner: drafts answers from Lindmoor's own documents, each with its source; 240 service
staff and 30 supervisors, customers in phase 2; about 1,400 policy and product documents, no customer data; Scope 3
in AWS's Generative AI Security Scoping Matrix: on Amazon Bedrock, AWS runs the cloud and the model it hosts, and the
application, the documents and who may ask what stay Lindmoor's. Risk: minimal for the staff phase, transparency for
the website phase, 8 harms rated, 0 without an owner. Who decides: Ruth Adeyemi, the chair, answers for the decision
to go ahead; Jordan Blake, the business owner, answers for the results; Elena Novak, legal, is on the pilot team now
and signs off before customers see it; Grace Oduya, access: staff and supervisors, documents only, answers only. The
finance chief's sign-off is not needed: $580,000 in year one is under the $750,000 line.

**Page 2.** Human oversight: in the staff phase a service rep checks each draft against its cited source first; on
the website a person decides refunds outside the policy, warranty claims and safety reports; the safeguards stack in
layers (grounding, guardrails, the hallucination check, escalation criteria, review by people); the rules start
strict and loosen only with evidence. Controls and monitoring: every question logged, and who may read that log is an
access decision; change control (no new document, model version or instruction goes live untested); supervisors
watch daily and weekly, Jordan Blake and the AI governance council monthly; every signal gets a threshold and a name
before launch; Jordan Blake holds the switch that sends every chat to service staff. The ask: **approve with
conditions**. The staff pilot from June; the website comes back on its own. Condition one: the documents cleaned and
confirmed by their owner before loading, because about one in five is out of date or contradicted today. Condition
two: release criteria and thresholds written before the gate, so the gate has something to judge. Next review: at
the gate this fall, or when a trigger fires.

**Page 3.** The questions to expect, each with its answer:

| Question | Who asks it | The line that answers it |
|---|---|---|
| Who answers if it's wrong? | Ruth Adeyemi | Jordan Blake for the result; the council for approving it |
| Who could this hurt? | Elena Novak | Customers, through a wrong answer: each harm is rated |
| Why not the full review? | anyone on the council | Minimal for staff; the full review goes to returns fraud |
| Is legal in early enough? | Ruth Adeyemi | On the pilot team now; before customers' messages reach it |
| What can it read and do? | Grace Oduya | Documents only, answers only, for staff and supervisors |
| Isn't security AWS's job? | Grace Oduya | Scope 3: the cloud and the model are AWS's; the rest is ours |
| What keeps it right later? | Jordan Blake | Owners confirm documents; signals watched against a baseline |
| What if a document is wrong? | added before the meeting | The rep reports it, and the content owner fixes it for everyone |

## Why "approve with conditions"

A plain yes today would approve an assistant whose answers rest on documents that are about one in five out of date,
and a gate with nothing written to judge it against. A pause would hold back a pilot whose risk is minimal and whose
harms all have an owner. So the ask names the two things still missing as conditions, each with someone who meets it,
and leaves the website for its own round, because customers' own messages make it a different risk.

## Before you take your pack to the committee

- [ ] The scale is written at the top of the register, and every harm is rated on it.
- [ ] Each rating has its reasoning written down.
- [ ] Every harm has one owner: "Without an owner" shows 0.
- [ ] Every tier, count and name on the pack is fetched from the sheet that set it.
- [ ] Each phase has its own tier if its users change, and a new phase is classified again before it starts.
- [ ] The ask is one of the four decisions, with its conditions and its next review.
- [ ] You have listed the questions you expect, each with the line that answers it.
- [ ] The register has a next review, and you know which triggers bring it forward: new users, more autonomy, new
      data, or a harm nobody rated.

## Where the method comes from

| Source | What this kit takes from it |
|---|---|
| AWS Well-Architected Framework, Responsible AI Lens, "Assess risks" (RAIBR03), https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raibr03.html, checked 2026-11-28 | Rate each potential harm by its likelihood and severity; set the method for assigning risk before you assess; register risks so decisions across AI uses are informed |
| RAIBR03-BP03, "Assign an overall risk level to each potential harm", https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raibr03-bp03.html, checked 2026-11-28 | A one-to-five scale for likelihood and severity combined into ratings such as low, medium, high or critical; write down the reasoning for each rating so others can review it |
| RAIBR03-BP04, "Use a risk registry to track and calibrate potential harms and risks", https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raibr03-bp04.html, checked 2026-11-28 | The registry's fields (use case, examples of harmful input and output, who is affected, likelihood, severity, risk level, mitigation); keep it current as uses and systems change; link each risk to release criteria; review the risks and update the ratings when new evidence comes in |

This register is a planning tool for a business team. It is not legal advice; whether a law applies to a system is a
question for your legal team.

## Key terms

- **Governance pack:** the set of documents a governance body reads before it decides on one AI use: who decides, how
  risky it is and what is done about each risk, where people stay in charge, how it is watched, and the decision
  asked for.
- **Risk register** (AWS: risk registry): the list of an AI use's possible harms, each with its likelihood, severity,
  risk level, mitigation and owner, kept current as the use and the system change.
- **Risk tier** (lesson 55): one level of a risk classification scale, which decides how much review and which
  controls a use gets.
- **Accountable owner** (lesson 53): the one person a decision rests with.
