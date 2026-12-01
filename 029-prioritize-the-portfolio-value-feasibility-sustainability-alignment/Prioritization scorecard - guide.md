# Prioritization scorecard

Lesson 29 · Prioritize the portfolio: value, feasibility, sustainability, alignment

A prioritization scorecard scores every AI initiative on the same four lenses, with weights agreed before anyone
scores, and ranks them by total. Then a prioritization matrix shows which of them can start now. The ranking and
the schedule are two different things: the total says what matters most, and the matrix says what can start.

Two files come with this guide:

- **Prioritization scorecard - Lindmoor example.ods**: the finished scorecard from the lesson, sorted by total.
- **Prioritization scorecard - template.ods**: the same sheet, empty, with the formulas in place. Rename the six
  rows and score your own initiatives.

Both open in LibreOffice Calc (free, no account) and in most other spreadsheet programs.

## The four lenses, one question each

| Lens | The question to ask |
|---|---|
| Business value | How much does it move a goal the company has named, in money or in a number it tracks, and how sure is that number? |
| Feasibility | Can we deliver it now: is the data ready, do we have the skills and systems, what will it cost and take, and can we control its risks? |
| Sustainability | Will the value last, and can we keep it running: running cost against benefit, upkeep, an edge that holds or fades, and its environmental footprint? |
| Strategic alignment | How directly does it serve the strategy the leadership has approved? |

Score each lens from 1 (low) to 5 (high), and write one reason beside every score. A score with no reason can't be
defended when someone challenges the order.

## Follow along (about 15 minutes, nothing to sign up for, nothing to delete)

1. Open a new spreadsheet, or open the template and skip to step 6.
2. Type the column labels: Initiative, Business value, Feasibility, Sustainability, Strategic alignment, Total.
3. List your initiatives, one a row. (The lesson's six, in the order they arrived: Support assistant, Marketing
   content, Demand forecasting, Automated pricing, Returns fraud detection, Meeting notes.)
4. Leave one blank row under the list, then add a Weight row with 1 under each lens. Agree the weights with
   everyone involved before anyone scores.
5. In the Total column of the first initiative, enter `=SUMPRODUCT(B5:E5;B$12:E$12)` and fill it down to the last
   initiative (in some programs the separator is a comma: `=SUMPRODUCT(B5:E5,B$12:E$12)`). With weights of 1 this
   is simply the four scores added up. The total adds up as you enter each score.
6. Score every initiative 1 to 5 on each lens, with one reason for each score. Tab moves to the next lens; Enter
   ends the row.
7. Select the labels and the initiative rows, but not the weight row (A4:F10 for six initiatives). Choose Data,
   Sort. Set Sort Key 1 to Total and Descending, leave "Range contains column labels" ticked, and press OK. Check
   that every total is still beside its own initiative.
8. Test the order: type 2 in the weight under one lens and press Enter. If the first place changes, the order
   depends on your weights, so say that when you present it. Type 1 again.
9. Plot the initiatives on a prioritization matrix: business value up the side, feasibility across, the lines at a
   score of 3. Decide what starts now (see below).
10. Save the file. It is your scorecard.

## Lindmoor Home, worked example

Lindmoor's program lead scored the six proposals on Day 30, with equal weights.

| Initiative | Value | Feasibility | Sustainability | Alignment | Total |
|---|---|---|---|---|---|
| Support assistant | 4 | 4 | 4 | 5 | 17 |
| Demand forecasting | 5 | 2 | 4 | 5 | 16 |
| Marketing content | 3 | 5 | 3 | 4 | 15 |
| Meeting notes | 2 | 5 | 3 | 2 | 12 |
| Returns fraud detection | 4 | 2 | 2 | 3 | 11 |
| Automated pricing | 4 | 1 | 2 | 3 | 10 |

The reasons behind the scores:

- **Support assistant.** Value 4: about $810,000 a year, most of it money finance can bank, and it moves customer
  satisfaction; not 5, because the forecast is worth far more. Feasibility 4: ready after a clean-up of its
  documents, a managed service supplies the model, and a person checks every answer. Sustainability 4: about
  $190,000 a year to run against that benefit, built on documents only Lindmoor holds; not 5, because keeping them
  current never stops. Alignment 5: it serves satisfaction and margin directly.
- **Demand forecasting.** Value 5: the largest prize, about $12 million a year from year two, plus cash freed from
  inventory. Feasibility 2: the sales data isn't joined up yet, the work takes 9 to 12 months and needs a shared
  data foundation first, and nobody has run a model in production. Sustainability 4: a lasting advantage from years
  of sales history, but the model needs regular checks and retraining. Alignment 5: inventory, markdowns and margin.
- **Marketing content.** Value 3: most of its estimated value is a sales lift nobody has tested yet. Feasibility 5:
  ready now, and a copywriter approves every text. Sustainability 3: the brand voice can drift, so review never
  stops. Alignment 4: it serves online growth.
- **Meeting notes.** Value 2: the value is time saved, which finance does not bank. Feasibility 5: it is bought,
  nothing is built. Sustainability 3: seats are paid for as long as it runs, and any rival can buy the same edge.
  Alignment 2: it serves none of the four goals directly.
- **Returns fraud detection.** Value 4: a target of about $5.1 million a year. Feasibility 2: the records aren't
  joined, and a fairness assessment comes first. Sustainability 2: fraud keeps changing, so the model is retrained
  often, and every new version needs its fairness test again. Alignment 3: margin, and it decides how honest
  customers are treated at the returns desk.
- **Automated pricing.** Value 4: the vendor claims large gains, unproven in home goods. Feasibility 1: paper shelf
  labels, incomplete data, open legal questions, and no person approves a price. Sustainability 2: high license
  fees, dependence on one vendor, and legal and brand-trust exposure every day it runs. Alignment 3: margin, against
  customer trust.

## Reading the matrix

| Corner | Meaning | Lindmoor's initiatives |
|---|---|---|
| Top right: start now | High value, ready | Support assistant; marketing content just above the line, with a pilot that tests its sales lift before anyone counts it |
| Top left: prepare, then start | High value, not ready yet | Demand forecasting, returns fraud detection, automated pricing |
| Bottom right: try small | Ready, small value | Meeting notes, as a small pilot |
| Bottom left: leave aside | Low value, hard | None, which is good news |

So the support assistant goes first: it is the only initiative high on both value and feasibility, the document
clean-up it needs is work the plan does anyway, and it has the highest total. Demand forecasting is second by total
and still can't start, so its data foundation starts now and the forecast waits for it. Returns fraud detection
starts with simple rules while its model waits for a fairness review. Automated pricing waits too; the next lesson
decides how.

## Try it yourself: does the order hang on the weights?

In the example file, type 2 in the weight under each lens in turn (and 1 again before the next). For each one,
note the new first place before you look at the answers.

<details>
<summary>Answers</summary>

| Lens counted twice | Support assistant | Demand forecasting | Marketing content | Meeting notes | Returns fraud detection | Automated pricing |
|---|---|---|---|---|---|---|
| Business value | 21 | 21 | 18 | 14 | 15 | 14 |
| Feasibility | 21 | 18 | 20 | 17 | 13 | 11 |
| Sustainability | 21 | 20 | 18 | 15 | 13 | 12 |
| Strategic alignment | 22 | 21 | 19 | 14 | 14 | 13 |

Only counting value twice brings the forecast level with the support assistant, and even then the forecast can't
start yet. Doubling any other lens keeps the support assistant first on its own. So the order holds, and you can say
exactly how much it depends on the weights.

</details>

## Checklist before you present a scorecard

- The weights were agreed before anyone scored.
- Every score has a one-line reason.
- The sort kept every total beside its own initiative.
- You tested the order by changing one weight, and you can say whether first place moved.
- The matrix shows what can start now, and the plan names what the high-value, not-ready initiatives start with.
