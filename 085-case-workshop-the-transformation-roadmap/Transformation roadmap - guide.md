# Transformation roadmap

Lesson 85 · Case workshop: the transformation roadmap

A transformation roadmap is the ordered plan from where a company stands to AI at scale: each step with its timing,
what it needs, its money, and the gate it must pass before the next step starts. Nothing in it should be new. It is
assembled from what you already made: the readiness scorecard, the maturity level, the gap map, the investment
order, the budget, and the plans for people and for scale. The work is to put those pieces in the right order and to
be able to say why each step sits where it does.

Three files come with this guide:

- **Transformation roadmap - Lindmoor example.ods**: the finished roadmap from the lesson, with its two sources as
  sheets (`Readiness`, the readiness scorecard, and `Budget`, the year-one budget).
- **Transformation roadmap - template.ods**: the same workbook, empty. The `Roadmap` sheet keeps the seven steps and
  their labels, and column C tells you what each line needs. Score your five dimensions on the `Readiness` sheet (its
  average and weakest score fill in by themselves), or copy your own scorecard in under that name; fill in the
  `Budget` sheet with your program's lines.
- This guide.

Both open in LibreOffice Calc (free, no account) and in most other spreadsheet programs.

## One number, one source

Every figure on the roadmap has one source. The readiness figures come from the scorecard and every dollar comes
from the budget, so the roadmap **fetches** them with a reference instead of typing them again. If the budget
changes, the roadmap follows, and the two can never drift apart. The lines in column C are explanation, not figures.

## The seven steps, and the question each answers

| Step | The question it answers | Where it comes from | Why it sits here |
|---|---|---|---|
| 1 · Where we stand | How ready are we, how far along, and what is missing? | readiness scorecard (lesson 65), maturity level (66), gap map (67) | every later step starts from here |
| 2 · Fix the pace first | What does the weakest dimension need before anything runs? | investment order (68), governance (53), data ownership (71) | the weakest dimension sets the pace, and every pilot needs it |
| 3 · The long jobs | What takes longest, and what waits for it? | enabling investments (68), data foundation (70, 71) | they take longest, and the next wave waits for them |
| 4 · First pilots | Where do we prove the value small, and how is each judged? | business case (44), decision gate (30), people (73-78) | prove the value small, with a gate, before you spend more |
| 5 · After the gate | Is it ready to run, and how does it reach everyone? | readiness checks (83), staged rollout (84), value review (82), center of excellence (81) | ready to run first, then rolled out in steps that hold |
| 6 · Next wave | What waits for the foundations, and for the first wave's evidence? | phases and exit tests (79) | only what passed a gate builds on it |
| 7 · Enterprise-wide | How does what works spread? | quick wins to enterprise scale (80) | each step earns the next at its gate |

Under the last step: what is **not on a step yet** (anything paused, with its conditions, and the contingency), the
**total**, which must equal the budget, and the **review line**: when the roadmap is updated.

## Follow along (about 30 minutes, nothing to sign up for, nothing to delete)

Any spreadsheet program works. The steps use LibreOffice Calc. Your roadmap is a document: nothing runs or bills,
so there is nothing to clean up afterwards.

1. Open the template, or the spreadsheet that holds your readiness scorecard. Make sure it has your scorecard on a
   sheet named `Readiness` and your year-one budget on a sheet named `Budget` (one line per item, a total at the
   foot). Add a sheet named `Roadmap`. Short sheet names without spaces make references easy to type.
2. On `Roadmap`, write a title and, under it: from readiness to scale, who it is for, and the currency.
3. Lay out the steps, each with a header row: where we stand; what sets the pace; the long jobs; the first pilots;
   after the gate; the next wave; enterprise-wide; and what is not on a step yet. Column A for the label, column B
   for the figure, column C for one line. On each header row, write in column C why the step sits there.
4. **Where we stand:** fetch the readiness average and the weakest score from your scorecard. Click the cell in
   column B, type `=`, click the `Readiness` tab, click the score, press Enter. Calc brings you back to `Roadmap`
   with the figure in place. Fetch the weakest dimension's name the same way, or type the reference:
   `=$Readiness.C12` in LibreOffice (the sheet name, a dot, the cell), `=Readiness!C12` in Excel and Google Sheets.
   A reference to a text cell brings the text. Then add your maturity level and one gap in each area (people,
   process, technology, governance), from your gap map.
5. **What sets the pace:** the fix for your weakest dimension, who owns what, and the budget line that pays for it,
   fetched from `Budget`. End the step with its gate.
6. **The long jobs:** the enabling investments that take longest (data, hiring), fetched from your budget, starting
   the day the plan is approved. End with the test that says they are done.
7. **The first pilots:** each with its money (fetched), what keeps it safe, what the people involved are told and
   taught, the gate with its date, and the maturity level the company reaches.
8. **After the gate:** the readiness checks before launch, the rollout in steps, how value is reviewed, and the gate
   (value that holds in daily use).
9. **The next wave and enterprise-wide:** what waits for the foundations, each with its own gate, and the maturity
   levels ahead. Write "no date yet" where that is the truth.
10. **What is not on a step:** anything paused (with its conditions) and the contingency, both fetched.
11. **The total:** add up the money column with `=SUM(...)` over the money cells only, and check it equals your
    budget's total. In the template, `=SUM(B13:B53)` is already in B54: it starts at row 13, so the two scores in B5
    and B6 are never added.
12. **The review line:** say when the roadmap is updated (after every gate). Save the file.

To keep the title on screen while you page down: click A4, then View > Freeze Rows and Columns (LibreOffice) or
View > Freeze Panes (Excel).

## Lindmoor Home, worked example

Lindmoor's roadmap goes to the board on Day 91. Open the example file and read it top to bottom.

**Page 1: where we stand, and the first two steps**
- **1 · Where we stand (Day 30).** Readiness averages 2.6 across five dimensions scored 1 to 5, and the weakest is
  governance, at 1: both fetched from `Readiness`. Lindmoor is at Level 1, Envision: experimenting, but not yet at
  the Experiment level. The gap map has one gap in each area: production skills, a document review routine, a data
  foundation, and a policy people actually use.
- **2 · Before June.** Governance goes first because it sets the pace and every pilot needs it: the AI governance
  council, an AI policy staff know, and one owner for the 1,400 documents, each confirmed with the team that sets it
  and then reviewed. The program office line, $900,000, carries governance and AI literacy all year. Gate: Day 91,
  when the board approves the plan.
- **3 · From approval day.** The longest jobs start at once, because wave 2 waits for them: the data foundation
  ($750,000: one customer ID, the promotions history, the contact-center data), up to three hires while the
  forecasting partner hands its skills over, and demand forecasting's proof of concept ($650,000; its pilot waits
  for the data). Gate: the forecast can read store, online and promotions data in one place.

**Page 2: wave 1, and after the gate**
- **4 · Wave 1, June to October.** Prove the value small before the 1 November freeze: the support assistant for
  service staff, with a person checking every answer ($580,000); marketing content, with a copywriter approving every
  text ($210,000); a 50-seat meeting-notes pilot ($170,000); and returns starting with rules and a fairness
  assessment, no model yet ($150,000). Staff are told when the plan is approved, training starts with the pilot
  teams, and service reps check each draft. Gate this fall: each pilot against its target, scale, pause or stop.
  Lindmoor reaches Level 2, Experiment, during wave 1.
- **5 · After the gate.** The assistant goes to all service staff once its support line is named; the pilot teams
  keep it through peak and the other teams join after mid-January, a few at a time; a quarterly value review decides
  keep going, adjust or stop; the center of excellence grows from the program office as one front door for new
  ideas. Gate: the value holds in daily use, team by team.

**Page 3: wave 2 and beyond, and the total**
- **6 · Wave 2, from about month 9.** Once the data is joined and wave 1 has proven itself: the forecast runs in
  parallel through peak and cuts over after mid-January; the returns model comes only after its fairness review; the
  website assistant for customers is its own round, not before 15 January. Each passes its own gate. That is the
  climb toward Level 3.
- **7 · Enterprise-wide.** Extend what holds and reuse its parts. Level 4 is on the roadmap with no date yet.
- **Not now, and held back.** Automated pricing gets $0 this year, paused until the data, shelf labels, governance
  and a price approver are in place; $590,000 is contingency, not yet assigned to a step.
- **Year one in all: $4,000,000**, the sum of the money column, the same as the budget's total. Every dollar sits on
  a step or is held back on purpose.
- **Roadmap review:** updated after every gate, with what we learned, at the AI governance council, where every gate
  decision goes.

## Where the roadmap climbs

The four maturity rows on the roadmap, stacked, using the four levels of AWS's maturity model for generative AI:

| Level | On Lindmoor's roadmap |
|---|---|
| Level 1 · Envision | Day 30: where it stands |
| Level 2 · Experiment | reached during wave 1, June to October |
| Level 3 · Launch | the climb starts in wave 2, from about month 9 |
| Level 4 · Scale | enterprise-wide, no date yet |

Levels 3 and 4 depend on gates nobody has passed yet, so the roadmap says what each one needs and lets the gates
decide when.

Keep a **level** apart from a **phase**. A level measures how far the whole company has come; a phase is a step of
the plan it is running. Read against the AWS Cloud Adoption Framework's four phases (lesson 69), Lindmoor's steps 1
and 2 are Align, wave 1 is Launch, and from there it is Scale, while the company itself is at Level 2.

## Gates, not dates

Put dates where the business fixes them, and gates everywhere else. Lindmoor's real dates are Day 91, wave 1 from
June to October, and the freeze from 1 November to 15 January. Beyond wave 1, each step shows the gate that releases
it, because any date there would be a guess, and the roadmap is updated after every gate.

AWS's guidance says the same, in our words: the AWS Cloud Adoption Framework recommends transforming in increments
and evolving your roadmap as you learn from experience, and its governance perspective asks you to validate the
roadmap regularly with your business sponsors. AWS's maturity model for generative AI counts developing a roadmap as
part of the transformation work at every level.

## Why this order: seven rules

1. Start from where you stand: readiness, maturity and gaps.
2. Fix what sets the pace first: the weakest dimension.
3. Start the longest jobs early, like the data foundation, because the next wave waits for them.
4. Prove the value small, with a gate.
5. Make it ready to run before it goes live.
6. Scale in steps that hold.
7. Beyond what is proven: gates, not dates.

Each step earns the next one.

## Your turn

Build your own roadmap in the template, from your own scorecard and budget. Then read it out loud, step by step,
and for each step say why it sits there, what releases the next one, and where its money comes from.

## Before you show it: a checklist

- [ ] Every figure is fetched from its source, not typed.
- [ ] The weakest dimension is on page 1, and step 2 fixes it.
- [ ] The long jobs start the day the plan is approved.
- [ ] Every step ends with a gate: who decides, on what evidence.
- [ ] The maturity level is stated where it changes, and "no date yet" where that is the truth.
- [ ] What is paused, and the contingency, are on the roadmap, not missing from it.
- [ ] The total equals the budget's total.
- [ ] The review line says when the roadmap is updated.

## Key terms

- **Transformation roadmap:** the ordered plan from where a company stands to AI at scale: each step with its timing,
  what it needs, its money, and the gate it must pass before the next step starts.
- **Progression pathway** (lesson 68): the ordered steps of investment that move an organization from its current AI
  maturity level to the next one, with a check before each step gets money. A roadmap carries it inside.
- **Decision gate** (lesson 30): a review set in advance at which results are judged against the target agreed
  before the work started: scale, pause or stop.
- **Enabling investment** (lesson 68): an investment that earns nothing by itself but that other uses need, such as
  a shared data foundation.
- **Staged rollout** (lesson 84): extending an AI system to its users a few teams at a time, taking the next step
  only when the last one holds.
