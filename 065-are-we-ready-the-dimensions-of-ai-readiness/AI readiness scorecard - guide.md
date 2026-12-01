# AI readiness scorecard

Lesson 65 · Domain 4 · Task 4.1

One sheet that tells you whether a company can take its next step with AI, and which part of it decides how fast
that step can happen. Two files come with this guide:

- `AI readiness scorecard - template.ods`: the empty scorecard, ready for your own company.
- `AI readiness scorecard - Lindmoor example.ods`: the scorecard filled in for Lindmoor Home, as in the lesson.

Both open in LibreOffice Calc, which is free and needs no account. Any spreadsheet program works.

## Readiness is always for something

Readiness asks whether the company can take its next step; maturity asks how far it has already come. So write the
next step at the top of the sheet before you score anything. Lindmoor's next step is its first pilots. A company
can be ready for a pilot and far from ready for a company-wide rollout.

## The five dimensions, one question each

The exam names five dimensions of readiness. Ask one question of each:

| Dimension | The question to ask |
|---|---|
| Leadership alignment | Do the leaders this step depends on agree on its goals, commit their part, and agree how results will be judged? (A cautious leader can still be aligned.) |
| Data quality | Is the data this step needs accurate, complete and current enough for the job? |
| Cultural preparedness | Are the people whose work changes willing, and do they feel safe, to work in a new way? |
| Technical infrastructure | Do the systems the AI will run on and connect to exist, and can they be connected? |
| Governance | Are there rules, owners and reviews that decide which uses go ahead and catch problems early? |

## How to score

1. **Evidence first.** For each dimension, write one line of what you actually found: what people said, what you
   saw in the data, what exists and what does not.
2. **Then the score**, from 1 (low) to 5 (high). The higher the score, the readier that dimension is.
3. A score with no evidence beside it is only an opinion. If you cannot write the line, you are not ready to score.

## How to read it

- **Average:** one number for the whole company. Useful, and dangerous on its own: four decent scores can hide one
  empty one.
- **Weakest:** the lowest score, and the dimension it belongs to. **The weakest dimension sets the pace.** A pilot
  needs all five at once: a sponsor, usable data, willing people, working systems and someone with the authority to
  approve it. Strengths do not add up to cover a gap, so the step can only go as fast as its weakest dimension.
- **Report both**, the weakest next to the average, never the average alone.
- **In a tie, both rows are the pace.** Two dimensions on the same lowest score both hold the step back.
- **A score says how far behind a dimension is.** Working out what exactly to fix is the next piece of work (the
  capability gap map of lesson 67).
- **Check again after every fix.** When the weakest dimension improves, the limit passes to the next weakest.

## Follow-along: build it yourself

The steps from the lesson, in order. Nothing here needs an account, and nothing needs deleting.

- [ ] 1. Open a new spreadsheet.
- [ ] 2. At the top, write the next step you are assessing readiness for (Lindmoor's: the first pilots). Under it,
      the scale: each dimension scored 1 (low) to 5 (high).
- [ ] 3. Type the column labels: Dimension, Score, What the assessment found.
- [ ] 4. List the five dimensions, one a row: Leadership alignment, Data quality, Cultural preparedness, Technical
      infrastructure, Governance.
- [ ] 5. For each dimension, write the evidence first (one line of what you found), then the score.
- [ ] 6. Below the table, add `Average` with `=AVERAGE(B5:B9)` and `Weakest (sets the pace)` with `=MIN(B5:B9)`.
      To name the weakest dimension beside it: `=IF(B12="";"";INDEX(A5:A9;MATCH(B12;B5:B9;0)))`, or just read the
      lowest score. (If your spreadsheet uses commas between arguments, write `,` where this shows `;`.)
- [ ] 7. Optional: select A5:C9, then Format, Conditional, Condition..., choose "Formula is", enter
      `$B5=MIN($B$5:$B$9)` and the style Bad. The weakest row now turns red by itself. In a tie, both rows turn red:
      both are the pace.
- [ ] 8. Test it: raise your strongest dimension by one and watch the weakest (it does not move). Then raise the
      weakest and see which dimension sets the pace next. Put both back.
- [ ] 9. Save the file. It is your scorecard.

The template already holds the formulas and the red rule. Two small differences keep it tidy while it is empty: its
red rule is `AND($B5<>"";$B5=MIN($B$5:$B$9))`, so blank rows stay plain, and the name of the weakest appears once all
five scores are in. Until then, Average shows an error (there is nothing to average yet) and Weakest shows 0.

## Worked example: Lindmoor Home, Day 30

Next step: the first pilots.

| Dimension | Score | What the assessment found |
|---|---|---|
| Leadership alignment | 4 | CEO committed as sponsor; CFO cautious |
| Data quality | 2 | About 1 in 5 documents out of date; product data 30% incomplete |
| Cultural preparedness | 3 | Store and contact-center staff anxious about their jobs |
| Technical infrastructure | 3 | Online shop and warehouse on AWS; ERP and tills in own data center |
| Governance | 1 | No AI policy, no owner, no review |
| **Average** | **2.6** | |
| **Weakest (sets the pace)** | **1** | **Governance** |

How to read it:

- **Leadership alignment, 4.** The chief executive sponsors the program; the finance chief is cautious. A skeptic
  can still be aligned.
- **Data quality, 2.** An assistant built on these documents would quote some rules that no longer apply.
- **Cultural preparedness, 3.** Behind the line are remarks the assessment heard again and again: "Ban it until
  we're sure", "Why change what already works?", "If it fails, it's my name on it". Real worry, said out loud.
- **Technical infrastructure, 3.** Half the systems already run on AWS; the half where orders are placed does not,
  so a pilot that needs orders has a connection to build first.
- **Governance, 1.** No written rule for AI, nobody whose job it is to decide, nothing that checks a use before it
  starts. In January an analyst pasted about 2,000 loyalty members' e-mail addresses into a free AI tool, and there
  was no policy to point to.
- **The reading.** 2.6 looks like "about halfway ready". It is not: a pilot cannot start 2.6 ready. Governance, at 1,
  sets the pace for the first pilots.

## Try it yourself

Use the Lindmoor example file. Change one score at a time, read the Average and the Weakest, then put it back.

1. Say leadership alignment went from 4 to 5. What happens to the average, and to the weakest?
2. Say governance went from 1 to 3. What happens to both, and which dimension sets the pace now?
3. Say governance went from 1 to 2 instead. What does the sheet show?

Answers:

1. The average rises to 2.8. The weakest stays 1, Governance, and the red row does not move. Raising the strongest
   dimension moves the average and leaves the pace where it was.
2. The average rises to 3.0. The weakest is now 2, Data quality: the limit passed to the next weakest dimension.
3. A tie: Data quality and Governance both score 2, both rows turn red, and the average is 2.8. The name cell shows
   the first of the two (Data quality), but both are the pace.

These what-ifs are exercises, not Lindmoor results.

## Key terms

- **AI readiness:** whether a company can take its next step with AI, and make it work.
- **Readiness assessment:** scoring each readiness dimension from evidence, before a step is taken.
- **Readiness dimensions:** the five areas the exam names: leadership alignment, data quality, cultural preparedness,
  technical infrastructure and governance.
- **Cultural preparedness:** people are willing, and feel safe, to work in a new way.
- **Technical infrastructure:** the systems AI runs on and connects to.
- **The weakest dimension sets the pace:** a step that needs all five dimensions at once can only go as fast as the
  lowest one allows, whatever the average says.

## Where this comes from

The exam guide for the AWS Certified AI Business Strategist exam (skill 4.1.1) names the five dimensions. AWS's
guidance for adopting generative AI asks a company at its first level to assess its cultural readiness, evaluate its
data infrastructure and quality, and write a first set of guidelines for responsible AI use. The 1-to-5 scale and
the reading of the average against the weakest are the method this course uses.
