# Ten-dimension review sheet

Lesson 52 · Domain 3 · Task 3.1

Use the Responsible AI Lens's ten dimensions as a review list for one AI decision. The sheet has two parts: a blank
copy to fill in for your own plan, and a worked example for Lindmoor Home's returns fraud model (Lindmoor Home, its
people and its numbers are fictional).

The ten are AWS's eight dimensions (lesson 47) with two of them split: **privacy and security** becomes Privacy and
Security, and **veracity and robustness** becomes Veracity and Robustness. Either count is AWS's. The lens is a review
aid: it improves a plan, and it is not a compliance or assurance checklist. Legal questions go to legal counsel.

## How to use it

1. Write down the use case: what the system does, who it affects, and who owns it.
2. For each dimension, write what the plan already answers ("In the plan", with the evidence) or what it still has to
   answer ("Ask", written as a question). "Not relevant" is an answer, if you can say why.
3. Look hardest at the split pairs: a plan can answer one half and leave the other open.
4. Make a recommendation (approve, approve with conditions, pause or stop) and turn every "Ask" into a condition with
   an owner and a deadline.

## Blank sheet

**Use case:** ____________________ · **Owner:** ____________________ · **Who it affects:** ____________________

| # | Dimension (lens) | The lens's words | In the plan, or Ask? | Evidence, or the question to ask |
|---|---|---|---|---|
| 1 | Fairness | Considering impacts on different groups of stakeholders | | |
| 2 | Explainability | Having mechanisms to understand system behavior | | |
| 3 | Privacy | Appropriately obtaining, using, and managing data | | |
| 4 | Security | Protecting data and models from exfiltration and adversarial inputs | | |
| 5 | Safety | Blocking harmful system output and misuse | | |
| 6 | Controllability | Having mechanisms to monitor and steer AI system behavior | | |
| 7 | Veracity | Achieving factually correct system outputs | | |
| 8 | Robustness | Achieving correct system outputs for both expected and unexpected inputs | | |
| 9 | Governance | Incorporating best practices into the AI supply chain, including providers and deployers | | |
| 10 | Transparency | Enabling stakeholders to make informed choices about their engagement with an AI system | | |

The lens's words are quoted from its home page (checked 28 November 2026). Rows are in the order of AWS's eight, with
each split pair kept together.

**Recommendation:** ____________________

**Conditions (question, owner, by when):**
1. ____________________
2. ____________________
3. ____________________

## Worked example: returns fraud detection at Lindmoor Home

**Use case:** a model scores every store and online return; a high score sends the return to a supervisor, who
decides. The model never refuses a return by itself. **Owner:** Marcus Hale. **Who it affects:** customers returning
goods, the staff at the returns desks, loss-prevention investigators. **Where it goes:** the AI governance council, for
approval in wave two.

| # | Dimension | In the plan, or Ask? | Evidence, or the question to ask |
|---|---|---|---|
| 1 | Fairness | In the plan | A fairness assessment runs before any model; no model reaches the desks unless honest customers are flagged at similar rates across stores and neighborhoods; the same check runs monthly and before every retrained version. |
| 2 | Explainability | In the plan | Each flag carries its main reasons, so desk staff can give the customer a reason. |
| 3 | Privacy | In the plan | ID data stays in approved systems with limited access; the ID scans need approval. |
| 4 | Security | **Ask** | How does the model hold up against people who learn what gets flagged and shape their returns to slip under it (adversarial inputs, attempts to work out how it decides)? |
| 5 | Safety | In the plan | A supervisor decides every flag; supervisors' decisions are tracked group by group, so a flag treated as a verdict shows up. |
| 6 | Controllability | In the plan | The model can be switched off; past the agreed gap it pauses and the rules carry on. |
| 7 | Veracity | **Ask** | How often must a flag be right before it reaches a desk? The plan has a fairness criterion but none for this, and past cases show where investigators looked as well as where fraud was. |
| 8 | Robustness | In the plan | The model is retrained as fraud patterns change, and every version takes the same fairness test. |
| 9 | Governance | In the plan | One owner (Marcus Hale), reporting to the AI governance council. |
| 10 | Transparency | **Ask** | What is a customer told when a return is flagged? It is to be decided with legal, and not decided yet. |

**What the split pairs show:** on the eight-word list, "privacy and security" looks done, because the ID data is locked
down; the lens's ten show that security is still open. "Veracity and robustness" looks done because of retraining;
veracity is still open.

**Recommendation:** approve with conditions. The build can start, and three answers come back before any flag reaches a
returns desk:
1. How the model resists people learning its flags (security).
2. How often a flag has to be right (veracity).
3. What a customer is told (transparency).

The legal review before any customer-facing launch still stands: the lens does not replace it.
