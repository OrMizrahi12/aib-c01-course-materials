# ROI model

Lesson 36 · Calculating AI ROI

An ROI model turns an AI initiative's benefits and costs into two numbers finance asks for: the return on
investment over a stated period, and the payback period. It is only as honest as its costs, so it counts every
cost, and it counts every benefit once.

Two files come with this guide:

- **ROI model - Lindmoor example.ods**: the finished model from the lesson, for the support assistant.
- **ROI model - template.ods**: the same sheet with the inputs and costs empty and the formulas in place. Type your
  own numbers into the Inputs block and the cost rows, and rename the rows to fit your case.

Both open in LibreOffice Calc (free, no account) and in most other spreadsheet programs. In the template, the ROI
and payback cells show an error until the cost rows have numbers in them; that is normal.

## The formulas

| Number | Formula | What it answers |
|---|---|---|
| Return on investment (ROI) | (benefit − cost) ÷ cost, over a stated period | How much the investment returns on each dollar it costs |
| Payback period | one-time cost ÷ (a year's benefit − a year's cost of running it) | How long until the benefit has repaid the one-time cost |

Always name the period. A first-year ROI and a three-year ROI of the same initiative can be very different numbers,
and both are true.

## The four kinds of benefit, each counted once

| Kind | How it enters the model |
|---|---|
| Time savings | Hours a year: work × minutes × the share saved ÷ 60. Kept in hours, outside the dollar total |
| Productivity gains | The same hours, seen as more work done in an hour. Never added again |
| Cost reduction | Dollars, only when the hours or the spend really go down (for example, jobs not refilled when people leave), plus any other saving, such as shorter training |
| Revenue growth | Dollars, only when sales really rise and a test can show it. Zero if the case claims none |

The classic inflated ROI counts the same hours twice: once as productivity and once as the cost they save.

## The full cost, in three kinds

| Kind | What it holds | When |
|---|---|---|
| Build | Building the solution and getting its data ready (for example, cleaning up documents) | One-time, in year 1 |
| Change | Training people and changing how they work | One-time, in year 1 |
| Run | Model use, the services it runs on, upkeep, monitoring, support | Every year it runs |

## Follow along (about 20 minutes, nothing to sign up for, nothing to delete)

1. Open a new spreadsheet, or open the template and skip to step 9. Type a title and, under it, "estimates" and the
   currency.
2. To the right, make an Inputs block:
   - the work the AI helps with (contacts, cases or documents a year);
   - the minutes each takes today (from your baseline);
   - the share of time saved;
   - the loaded cost of an hour;
   - any training or other driver your case claims.
3. Make four columns: Year 1, Year 2, Year 3, 3 years.
4. Benefits:
   - one row for the hours saved, in hours (in the lesson: `=H5*H6*H7/60`), kept out of the dollar total;
   - one row for the hours you will really bank, in dollars (in the lesson: `=B5*H8`);
   - one row for each other cost reduction;
   - one row for revenue growth (zero if the case claims none);
   - a total of the dollar rows only.
5. Costs: one row each for build, change (training and the change itself) and run (every year it runs). One-time
   costs go in Year 1 only. Add a total.
6. Benefit minus cost, for each year and for three years.
7. ROI = (benefit − cost) ÷ cost, for Year 1 (in the lesson: `=B16/B15`) and for three years (`=E16/E15`).
8. Payback in months = one-time cost ÷ (yearly benefit − yearly running cost) × 12 (in the lesson:
   `=(B11+B12)/(B9-B13-B14)*12`).
9. Fill in your own numbers: the inputs first, then the four cost rows. Watch the totals, the ROI and the payback
   recalculate as each number lands.
10. Under the numbers, list the benefits that are not in dollars, with their targets.
11. Change the input you are least sure of and watch the results move. Then put it back (Ctrl+Z). Write down which
    input the case rests on.
12. Save the file. It is your ROI model; nothing needs deleting.

## Lindmoor Home, worked example

The support assistant answers service staff's questions from the company's policy documents. Every figure is an
estimate for a full year at full use, before the pilot.

**Inputs:** 900,000 contacts a year in scope · 8 minutes each (the baseline) · 15 % of handle time saved (the
target) · $32 an hour, loaded · 91 new hires a year, each working on their own 2 weeks sooner, at 40 hours a week.

| | Year 1 | Year 2 | Year 3 | 3 years |
|---|---|---|---|---|
| Time saved, hours | 18,000 | 18,000 | 18,000 | 54,000 |
| Hours banked | $576,000 | $576,000 | $576,000 | $1,728,000 |
| Shorter training | $232,960 | $232,960 | $232,960 | $698,880 |
| Revenue growth | $0 | $0 | $0 | $0 |
| **Total benefit** | **$808,960** | **$808,960** | **$808,960** | **$2,426,880** |
| Build and clean-up | $420,000 | | | $420,000 |
| Change and training | $60,000 | | | $60,000 |
| Run: model, knowledge base | $70,000 | $70,000 | $70,000 | $210,000 |
| Run: upkeep and monitoring | $120,000 | $120,000 | $120,000 | $360,000 |
| **Total cost** | **$670,000** | **$190,000** | **$190,000** | **$1,050,000** |
| Benefit minus cost | $138,960 | $618,960 | $618,960 | $1,376,880 |
| **ROI** | **21 %** | | | **131 %** |
| **Payback** | **9.3 months** | | | |

Not in dollars: customer satisfaction 3.9 to 4.2, first-contact resolution 68 % to 75 %. Both are real benefits,
named under the numbers and not priced, because the case gives them no dollar value.

How to read it:

- **The hours count once.** 18,000 hours a year is the time saving and the productivity gain at the same time. It
  becomes money ($576,000) only because Lindmoor banks the hours by not refilling some jobs people leave.
- **Running it costs more than building it.** Over three years, running it costs $570,000 against $420,000 to
  build. The model's own bill is the smaller part of running it.
- **Year 1 is the hard year**, because it carries every one-time cost: 21 %. Over three years: 131 %. Payback, about
  nine months, sits inside the 18 months Lindmoor's program as a whole must meet.
- **The case rests on the 15 %.** Say the pilot's comparison group credits only 10 %: the benefit drops to $616,960
  a year, Year 1 loses $53,040 (ROI −8 %), payback stretches to 13.5 months, and three years still return 76 %. The
  estimate also assumes full use all year. Only the pilot can turn these targets into facts.

## What is missing from an ROI? A checklist

- A cost row left out: running it every year, or training people and changing how they work.
- An hour counted twice: as time saved or productivity, and again as the cost it saves.
- A dollar value invented for an intangible benefit, such as satisfaction.
- No baseline, so there is no measured gap to credit.
- An estimate presented as a result.
- No period named.

## Try it yourself

A company's AI tool will save $300,000 a year. It costs $250,000 to build, $50,000 to train staff, and $100,000 a
year to run.

1. What is the first-year ROI?
2. What is the three-year ROI?
3. What is the payback period, in months?

Answers:

1. Year 1 cost = $250,000 + $50,000 + $100,000 = $400,000. ROI = ($300,000 − $400,000) ÷ $400,000 = **−25 %**.
2. Three-year cost = $300,000 + 3 × $100,000 = $600,000; benefit = $900,000. ROI = ($900,000 − $600,000) ÷
   $600,000 = **50 %**.
3. Payback = $300,000 ÷ ($300,000 − $100,000) = 1.5 years = **18 months**.

A negative first year is not a verdict: it says how long the investment needs, which is why the period is always
named.

## Key terms

- **Return on investment (ROI):** the gain from an investment over a stated period minus its full cost, divided by
  that cost.
- **Payback period:** how long until the benefit an initiative brings, after its running costs, has repaid its
  one-time cost.
- **Full cost:** every cost an AI initiative brings over a period: building it, changing how people work, and running
  it each year.
