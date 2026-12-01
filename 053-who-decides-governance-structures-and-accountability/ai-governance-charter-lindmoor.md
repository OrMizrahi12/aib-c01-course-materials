# AI governance charter: Lindmoor Home

A worked example for the case company used throughout the course. Lindmoor Home, its people and its numbers are
fictional. A blank copy of this charter is in `ai-governance-charter-blank.md`.

A charter is the short document that sets up a governance body: what it is for, what it covers, who sits on it,
what it decides, who is accountable for each kind of decision, how often it meets and what it writes down. It
answers two questions the exam asks about any AI governance structure:

1. **Representation:** does every function that sees a different risk have a seat?
2. **Accountability:** does every decision have one named person who answers for it?

## 1. Purpose

The AI governance council decides which uses of AI go ahead at Lindmoor Home, on what conditions, and who answers
for each decision. It keeps every use of AI in line with the company's strategy, the law, and the trust of its
customers and staff.

The council is called a council because Lindmoor already has a board of directors, which receives the AI plan.
Other companies call the same body an AI governance board, a steering committee or a review board.

## 2. Scope

Every use of AI at Lindmoor, however it arrives:

- **Built** by the technical team (for example the customer support assistant and demand forecasting).
- **Bought** as a product or as a feature of a vendor's platform (for example meeting notes, and the product
  recommendations already switched on in the e-commerce platform).
- **Free or public tools** used with company data (for example public chat assistants and free note-takers).

Buying a tool does not move the decision, or the accountability for it, to the vendor.

## 3. Members

| Role on the council | Who | Why they have a seat |
|---|---|---|
| Chair | Ruth Adeyemi, Chief Executive Officer (executive sponsor of the AI program) | Executive accountability: settles what the council cannot agree on and answers for its decisions |
| Runs the council | The AI program lead | Agenda, papers, the decision log, follow-up; brings each decision to the table |
| Business and finance | Martin Kowalski, Chief Financial Officer | Value, budget, payback; the $750,000 sign-off rule |
| Technology and data | Priya Raman, Chief Information Officer, with Tomás Ferreira, Head of Data and Engineering | What can be built, run, monitored and supported; the data it needs |
| Legal, risk and security | Elena Novak, General Counsel; Grace Oduya, Chief Information Security Officer | Law, privacy, consumer protection; access, data security, vendor security |
| People and operations | Daniel Cho, Chief People Officer; Keisha Moreno, VP Store Operations | Roles, training, staff concerns; the 140 stores and their returns desks |
| Initiative owners (for their own items) | Jordan Blake (support assistant), Alan Whitford (demand forecasting, automated pricing), Sofia Marchetti (marketing content), Marcus Hale (returns fraud detection), Priya Raman (meeting notes) | Answer for their initiative's results; present it and its risks |

**Quorum:** the chair (or a deputy the chair names for that meeting), legal, security and the owner of the item.
No decision on an item is taken without its owner in the room.

## 4. Decision rights: what must come to the council

| Comes to the council | Examples at Lindmoor |
|---|---|
| Every new use of AI, before it starts | A new pilot; a vendor's AI add-on; a free tool used with company data |
| Every launch to customers | The support assistant on the website (phase 2) |
| Any new use of personal data | Chat transcripts, loyalty members' data, ID scans at the returns desk |
| Any AI that shapes decisions about customers or staff | Returns fraud scores; any change to how staff work |
| Every decision gate of a pilot | Scale, pause or stop, judged against the target agreed before the pilot |
| Changes to the approved AI tools list | Which tools staff may use, and with which data |

**Decisions the council takes:** approve, approve with conditions, pause, or stop.

**What does not come to the council:** day-to-day running within an approved plan. That stays with the
initiative's owner and the technical team, inside the conditions the council set.

## 5. Accountability: one name for every decision

Accountable: the one person who answers for the decision. Consulted: heard before the decision is taken.
Informed: told once it is taken.

| Decision | Accountable (one name) | Consulted | Informed |
|---|---|---|---|
| Which uses of AI go ahead, are paused or stopped | Ruth Adeyemi, as chair | The whole council | The initiative's team |
| An initiative's results (its target, its value) | Its business owner (for example Jordan Blake for the support assistant) | Tomás Ferreira's team, Martin Kowalski | The council |
| Legal sign-off before any customer-facing launch | Elena Novak | The business owner, Grace Oduya | The council |
| Spend over $750,000 on one initiative in year one | Martin Kowalski | The council | The business owner |
| Data access and security for an AI system | Grace Oduya | Priya Raman, Tomás Ferreira | The business owner |
| A bought AI tool (for example meeting notes) | Its business owner (for meeting notes: Priya Raman) | Grace Oduya (vendor security review), Elena Novak | The council |
| Putting a retrained model live | Its business owner (for example Alan Whitford for demand forecasting) | Tomás Ferreira's team | The council |
| Role changes and training for staff | Daniel Cho | The business owners, Keisha Moreno | Staff affected |
| The approved AI tools list | Priya Raman | Grace Oduya, Elena Novak | All staff |

Two rules keep this table honest:

- **One name per decision.** A decision that belongs to everyone belongs to no one. Many people can be consulted;
  one answers.
- **Accountability stays at home.** A vendor answers for its product under its contract. It cannot answer for how
  Lindmoor uses it.

## 6. Meetings and escalation

- **Monthly**, and sooner when the chair calls a meeting for an urgent item.
- **Pause at once:** Elena Novak (on a legal issue) or Grace Oduya (on a security issue) can pause any use of AI
  immediately. The council confirms or lifts the pause at its next meeting.
- **Disagreement:** every member is heard; the chair decides; a member's objection is written in the log.

## 7. Records

Every decision goes into the decision log with: the date, the decision, the one person accountable, who was
consulted, the conditions set, and the date of the next review. The log is the answer when anyone later asks who
decided, and why.

## 8. First items on the agenda

From the AI plan that goes to the board of directors on Day 91:

- The three wave-1 pilots, before they start in June: the support assistant for service staff, marketing content
  with a person reviewing every draft, and a 50-seat pilot of meeting notes.
- Returns fraud detection: the receipt-less return rule in the till system and the fairness assessment in year one;
  the model comes back to the council in wave two, with Marcus Hale, Elena Novak, Grace Oduya, Tomás Ferreira and
  Keisha Moreno in the room.
- Automated pricing stays paused. Governance is one of the conditions for revisiting it; when it returns, it comes
  to this council.

## 9. Review of this charter

The council reviews this charter every six months, and whenever the scope of AI at Lindmoor changes (for example
when the first AI reaches customers on the website).

## Check your own structure

- [ ] Is there one named body, with a chair, that meets on a fixed schedule?
- [ ] Does every function that sees a different risk have a seat: business and finance, technology and data,
      legal, risk and security, people and operations?
- [ ] Does the scope cover bought tools and free tools, as well as what you build?
- [ ] Is it written down what must come to the body, and what it can decide?
- [ ] Does every kind of decision have one accountable name?
- [ ] Can someone pause an AI use at once when it goes wrong, and is it clear who?
- [ ] Is every decision logged with its owner, conditions and next review?
