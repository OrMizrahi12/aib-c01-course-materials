# Business case template

Lesson 44 · Case workshop: the business case, end to end

A business case is the document that asks for a decision and the money behind it, and shows why both are worth it:
the problem, the use case, the value against the full cost, the route and its risks, and the ask with its decision
gate. Everything in it should already exist somewhere. The work is to assemble it so every figure can be traced, and
to walk into the review knowing the questions you will be asked.

Three files come with this guide:

- **Business case - Lindmoor example.ods**: the finished case from the lesson, for Lindmoor's support assistant, with
  its three sources as sheets (`Scorecard`, `ROI`, `Budget`).
- **Business case - template.ods**: the same workbook, empty. The `Case` sheet keeps its seven parts and its labels,
  and column C tells you what each line needs. Copy your own scorecard and ROI model into the `Scorecard` and `ROI`
  sheets, and fill in the `Budget` sheet.
- This guide.

Both open in LibreOffice Calc (free, no account) and in most other spreadsheet programs.

## One number, one source

Each figure in the case has one source. Where that source is a sheet in the workbook, the case **fetches** the
figure with a reference instead of typing it again. If the source changes, the case changes with it, and nobody has
to keep two copies in step. A figure whose source is not a sheet (a count from a report, a cost estimate from a
calculator) is typed in, with its source named beside it.

## The seven parts, and the question each answers

| # | Part | The question it answers | Where its figures come from |
|---|---|---|---|
| 1 | The problem and the goal | What is wrong today, and which company goal does fixing it serve? | Your use-case map (lesson 27) |
| 2 | The use case, and what isn't AI | What exactly does the AI do, for whom, at what scale, and what is solved without AI? | The use-case map; the "is AI the answer?" check (lesson 28) |
| 3 | Why it goes first | Why this one, and why now? | The prioritization scorecard (lesson 29); the competitive picture (lessons 40, 43) |
| 4 | How we'll know it worked | What will be measured, against what, and when is the decision? | The KPIs (34), the baseline and comparison group (35), the leading indicators (37), the decision gate (30) |
| 5 | Value against the full cost | What does it return, on what cost, and what does that rest on? | The ROI model (lesson 36) |
| 6 | Route, cost and risks | How is it built, how is it priced, what keeps the cost in line, what could go wrong, and what lasts? | Build, buy or partner (31); pricing (38); the cost plan (39); the advantage that lasts (42) |
| 7 | The ask, and its gate | What decision, how much money, by when, owned by whom, and who signs off? | The year-one budget |

Under the seven parts, list **the questions you expect at the review**, each with the line of the case that
answers it.

## Follow along (about 30 minutes, nothing to sign up for, nothing to delete)

Any spreadsheet program works. The steps use LibreOffice Calc.

1. Open the template (or a new workbook). Copy your prioritization scorecard and your ROI model into it as sheets
   named `Scorecard` and `ROI`, and fill in the `Budget` sheet with your program's lines for the year. Short sheet
   names without spaces make references easy to type.
2. On `Case`, write a title and, under it, the initiative, "draft for review", and the currency.
3. Keep the layout: seven parts, each with a header row; column A for the label, column B for the figure, column C
   for one line of explanation.
4. **Problem and goal:** the problem in the business's own numbers, and the goal it serves.
5. **Use case:** what the AI does, who uses it, where a person checks it, its scope in numbers, and what is not AI.
6. **Why first:** fetch the total from your scorecard. Click B14, type `=`, click the `Scorecard` tab, click the
   total, press Enter. Calc brings you back to `Case` with the figure in place. Then say how it ranks, and why now.
7. **How we'll know:** the targets, the baseline and how it is taken, the early signals, and the date of the
   decision gate.
8. **Value against the full cost:** fetch the yearly benefit, the one-time cost, the yearly running cost, both ROIs
   and the payback from your ROI model the same way. You can also type a reference: `=$ROI.E18` in LibreOffice
   (the sheet name, a dot, the cell), or `=ROI!E18` in Excel and Google Sheets. Add one line on what the result
   rests on, and what happens if it comes in lower.
9. **Route, cost and risks:** the route and why, the option you did not take with its price, how it is priced, your
   cost estimate and the controls, the main risks and where they are owned, and the advantage that lasts.
10. **The ask:** fetch the year-one amount from your budget; then the running cost, the pilot's dates, the gate, the
    owner, and who must sign off.
11. Under the case, list the questions you expect at the review, each with the line that answers it.
12. Change one input in your ROI model and check that the case changes with it; then put it back (Ctrl+Z). Save the
    file. It is your business case; nothing needs deleting.

Tip: to keep the title on screen while you page down, click A4, then View > Freeze Cells > Freeze Rows and Columns.

## Lindmoor Home, worked example

The support assistant answers service staff's questions from the company's own documents. The case is a draft for
the finance chief's review; every figure is an estimate before the pilot. Figures marked "fetched" come from a sheet
in the workbook.

| Part | Line | Figure | Explanation |
|---|---|---|---|
| 1 | Problem | | Service staff search 1,400 documents while the customer waits; answers differ by rep; new staff need 6 weeks; turnover 38 % a year |
| 1 | Goal it serves | | Better service at a lower cost to serve: customer satisfaction and operating margin |
| 2 | What it does, who uses it | | Answers from the company's own documents, with the source; 240 service staff and 30 supervisors; a person checks every answer |
| 2 | In scope | 900,000 (fetched) | Contacts a year: returns, products, assembly and care, warranty |
| 2 | Not AI | 432,000 | Order-status contacts: delivery messages and a tracking page |
| 3 | Scorecard total | 17 (fetched) | Of 20, first of six; rivals' websites already answer customers: catch up now |
| 4 | Targets, baseline, signals, gate | | First-contact resolution 68 % to 75 %, satisfaction 3.9 to 4.2, handle time −15 %; ordinary weeks before June with a comparison group; answers used as given, weekly users, spot checks; the gate this fall: scale, pause or stop |
| 5 | Benefit a year | $808,960 (fetched) | Hours banked $576,000 + shorter training $232,960; no revenue claimed |
| 5 | One-time cost | $480,000 (fetched) | Build and document clean-up $420,000 + training and change $60,000 |
| 5 | Running a year | $190,000 (fetched) | Model and knowledge base $70,000 + upkeep and monitoring $120,000 |
| 5 | ROI, first full year | 21 % (fetched) | On $670,000, the first full year's whole cost |
| 5 | ROI, three years | 131 % (fetched) | On $1,050,000 over three years |
| 5 | Payback | 9.3 months (fetched) | Inside the program's 18-month payback rule |
| 5 | It rests on | 15 % (fetched) | Handle time saved; at 10 %, first-year ROI −8 %, payback 13.5 months |
| 6 | Route, pricing | | Build on Amazon Bedrock (the vendor's add-on, about $450,000 over three years against about $1.05 million to build, can't reach the website); paid per use of the model |
| 6 | Cost estimate | $3,340 | A year of model tokens (AWS Pricing Calculator); the plan keeps its $70,000 line until real use is read |
| 6 | Controls, risks, lasting edge | | Standard tier, a monthly budget, Cost Explorer read monthly, no commitment before steady use; confident wrong answers and out-of-date documents, owned in the governance pack; the model is rented, the documents and staff corrections are not |
| 7 | Approve | $580,000 (fetched) | In year one: the one-time $480,000 plus part of a year's running |
| 7 | Then, owner, sign-off | | $190,000 a year to run; pilot June to October; gate this fall. Owner: Jordan Blake, VP Customer Care; champion Nadia Hassan. Below the $750,000 line that needs the finance chief's own sign-off; reviewed anyway |

How to read it:

- **The ask is a decision, a sum and a date.** $580,000 now, for the pilot, with the gate this fall as its condition.
  The rest of the program builds on the gate's evidence, so the case does not ask for it.
- **The return rests on one number.** At 15 % less handle time the first year returns 21 %. The 10 % line is a
  what-if, not a result: only the pilot's comparison group can turn the 15 % into a fact.
- **Saying what isn't AI** (order status, solved with delivery messages and a tracking page) makes the rest of the
  case easier to believe.
- **The case claims only its own payback.** The program as a whole must pay back within 18 months; the support
  assistant alone pays back in about 9. The case does not state a payback for the whole program.

## Where it sits in year one

An executive will always ask where one case sits in the whole budget.

| Line | Year one |
|---|---|
| Program office, governance, AI literacy | $900,000 |
| Shared data foundation | $750,000 |
| Demand forecasting | $650,000 |
| **Support assistant (this case)** | **$580,000** |
| Marketing content | $210,000 |
| Meeting notes | $170,000 |
| Returns: rules, fairness check | $150,000 |
| Automated pricing (paused) | $0 |
| Contingency | $590,000 |
| **Total** | **$4,000,000** |

The support assistant is under a sixth of the year (14.5 %). The two largest lines are no model at all: the program
office and the data foundation, $1.65 million together, about 41 %. A model that can't reach clean, joined data, or
that nobody governs, earns nothing.

## The questions to expect

| Question | The line that answers it |
|---|---|
| Time saved isn't money? | The hours are banked: some leavers' jobs are not refilled; no revenue is claimed |
| What makes the cost rise? | More questions: the model is paid per use; the rest stays flat |
| Why not buy the add-on? | It stops at the contact center; phase 2 is the website |
| What if the 15 % is wrong? | At 10 %, year one goes negative; the comparison group measures it |
| How do we know early? | Answers used as given, weekly users and spot checks, from week one |
| What can't a rival buy? | Our documents, kept current, and the corrections staff make |
| Who stops it if it fails? | The gate this fall, on targets agreed before June |

Why prepare them: AWS's guidance on running generative AI applications lists "no clear path to return on investment"
among the reasons generative AI projects struggle to prove their value and secure sustained funding, and it says
business executives must validate that a solution delivers on the promised ROI (AWS Prescriptive Guidance, GLOE
framework: https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/understanding-gloe.html
and https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/prod-value.html,
read 2026-11-28).

## Your turn

For your own case, write five questions you expect, and for each, the line of your case that answers it. If a
question has no line, that is the line your case is missing.

## Before the review: a checklist

- Every figure has one source, and the figures from a sheet are fetched, not retyped.
- Both ROIs name their period, and the cost they are on is the full cost.
- One line says what the return rests on, and what happens if it comes in lower.
- What isn't AI is written down.
- The ask is a decision, a sum and a date, with an owner and a gate.
- The risks are named and point to where they are owned.
- The questions you expect are listed, each with its answer.

## Key terms

- **Business case:** the document that asks for a decision and the money behind it, and shows why both are worth it:
  the problem, the use case, the value against the full cost, the route and its risks, and the ask with its decision
  gate.
- **Decision gate:** a review set in advance at which an initiative's results are judged against the target agreed
  before it started, and the initiative is scaled, paused or terminated on that evidence.
- **Payback period:** how long until the benefit an initiative brings, after its running costs, has repaid its
  one-time cost.
