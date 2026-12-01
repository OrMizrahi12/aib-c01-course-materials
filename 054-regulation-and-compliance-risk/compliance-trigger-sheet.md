# Compliance trigger sheet

Lesson 54 · Domain 3 · Task 3.2 · Regulation and compliance risk

Two tools from the lesson on one sheet: six questions that find where compliance risk sits in a process, and a
ladder that says when legal and compliance come in. Then Lindmoor Home's six initiatives, worked through, and a blank
sheet for a process of your own.

This sheet is not legal advice. It tells you which questions to take to your legal and compliance team, and when;
what the law requires is theirs to say.

## Part 1: where compliance risk sits

Compliance risk comes from what the process does with AI, so ask these of the process, never of the model alone. The
same model can carry little compliance risk in one process and a lot in another.

| # | Ask of the process | Why it matters | Where you saw it in the lesson |
|---|---|---|---|
| 1 | Does it **decide about people**, or what they pay? | Decisions made by a machine alone that significantly affect someone are what regulators and providers single out | The EDPB's guide (solely automated decisions); AWS's "consequential decisions"; the AI Act's high-risk examples |
| 2 | Does it use **personal data**? | Privacy law cares about consent, purpose, and where the data is kept | The EDPB's guide (individuals' rights under the GDPR) |
| 3 | Do **customers talk to it**, or read what it writes? | Telling people they are dealing with AI can be a duty | The AI Act's transparency risk |
| 4 | Does it **make claims**? | A misleading claim is a compliance risk whoever drafts it, a person or a model | 15 U.S.C. 45(a)(1): unfair or deceptive practices |
| 5 | Whose **terms** does it run on? | A provider's policy and service terms bind the customer | The AWS Responsible AI Policy |
| 6 | Does it **cross a line**: a new market, or a regulated field (health, credit, hiring, insurance)? | Each brings rules of its own, and a law can reach a company because of where its AI is sold or used | The AI Act, Article 2(1)(a) and (c) |

On question 5: if you buy AI software through AWS Marketplace, read which contract the listing uses. AWS's page on
standardized contracts (checked 28 November 2026) says that "The AI Addendum is part of the Standard Contract for AWS
Marketplace for AI products", and that optional addendums, once agreed between the parties, are applied by the seller
in a private offer. Your legal team reads what a particular listing actually includes.

## Part 2: when legal comes in

Read the ladder from the top. **The first yes decides how early legal and compliance join**; a later yes adds a check,
never a later start.

| Rung | Question | If yes |
|---|---|---|
| 1 | Does it decide about people, or what they pay? | **Legal from the use case**, before any design: a review at the end can only stop a decision that is built in |
| 2 | Does it use personal data in a new way? | **Privacy before data moves**: consent, purpose, where it is kept (and in a contract, before it is signed) |
| 3 | Will customers see its output or talk to it? | **Legal review before launch**: disclosure and claims checked |
| 4 | New market, new field or new terms? | **Legal checks the rules again**: which laws apply now |
| - | None of these | **The organization's normal route**: an owner, an approved tool, a record (at Lindmoor, the AI governance council, where legal sits in the quorum) |

Who does what: legal and compliance say what the law requires. The AI program lead spots the trigger and brings them
the facts: what the process decides, which data it uses, who sees its output, where it runs, and on whose terms.

Dates: before you rely on any compliance date, read it at its source on the day. The EU AI Act's own timeline moved in
2026.

## Part 3: Lindmoor Home's six (worked example)

Lindmoor sells and ships only in the US, so the EU AI Act does not reach it today; which US rules apply where it sells
is the call of Elena Novak's team (legal, compliance and privacy). The placements below say when legal comes in.

| Initiative | Six questions: what applies | First yes on the ladder | When legal and compliance come in |
|---|---|---|---|
| Returns fraud detection | 1 decides how a customer's return is handled; 2 ID scans | Rung 1 | Now, during the rules and the fairness assessment: what customers are told and how ID data is kept are decided with legal |
| Automated pricing (paused) | 1 would set what people pay; 3 customers see prices move | Rung 1 | At the use case, if it ever comes back; the consumer-protection and competition questions legal already raised come first |
| Meeting notes | 2 records people; 5 a vendor's terms | Rung 2 | Before the contract is signed: consent to record, confidential meetings, where recordings are kept, no vendor training on them |
| Marketing content | 3 customers read it; 4 product claims | Rung 3 | The legal review before launch |
| Support assistant, website round (later) | 2 brings customers' own messages in (a new use of personal data); 3 customers talk to it | Rung 2 | Privacy and legal before customers' messages reach it; then the legal review before launch, with disclosure that customers are talking to AI |
| Support assistant for service staff | none of the six reaches customers | No rung | The normal route; Elena Novak still joins its pilot team before the first document (earlier is always allowed) |
| Demand forecasting | none: predicts sales by product, no customer data | No rung | The council's normal route, where legal sits in the quorum |

The answer for the chief executive: does the EU AI Act reach us? Not today, because Lindmoor sells only in the US.
Is a legal review before launch enough? For marketing content, yes. For returns fraud detection, automated pricing,
meeting notes and the assistant's website round, no: legal comes in earlier, at the first trigger.

## Part 4: your process (blank)

Process: ______________________________________________   Owner: ______________________

| # | Question | Yes / No | What in the process makes it so |
|---|---|---|---|
| 1 | Decides about people, or what they pay? | | |
| 2 | Uses personal data (in a new way)? | | |
| 3 | Customers see its output or talk to it? | | |
| 4 | Makes claims? | | |
| 5 | Runs on someone's terms (which)? | | |
| 6 | Crosses a line (new market, regulated field)? | | |

First yes on the ladder: rung ______ · Legal and compliance come in: ______________________________

Facts to bring them:

- What it decides, and whether a person can change or reverse the outcome:
- Which data it uses, and where that data is kept:
- Who sees its output:
- Where it runs and where it is sold or used:
- Whose terms it runs on:
