# Responsible AI review checklist: Lindmoor Home

A worked example for the case company used throughout the course. Lindmoor Home, its people and its numbers are
fictional. A blank copy of this checklist is in `responsible-ai-review-checklist-blank.md`.

## How to use it

1. Write down the initiative, who it affects and what it does.
2. Ask the question for each of the eight dimensions. Write what could go wrong, for whom, and what is planned
   about it. "Not relevant" is an answer, if you can say why.
3. Mark the one dimension most at risk: the one that would hurt someone first, or most, if nothing is done.
   That is where the review starts.

## The eight dimensions

AWS defines responsible AI through a core set of dimensions that it updates over time (checked on
2026-11-27: eight). The exam guide names six as examples (fairness, explainability, privacy, safety,
transparency, robustness); questions can use any of them.

| # | Dimension | What it means | The question to ask |
|---|---|---|---|
| 1 | Fairness | Considering the impact on different groups of people | Does any group get worse outcomes than others? |
| 2 | Explainability | Understanding and evaluating why the system produced an output | Can we say why it gave this answer, score or decision? |
| 3 | Privacy and security | Obtaining, using and protecting data and models properly | Is the data collected, used and kept the right way, and is the system protected? |
| 4 | Safety | Preventing harmful output and misuse | Can it produce harmful content, or be pushed into it? |
| 5 | Controllability | Having ways to monitor and steer the system's behavior | Can we watch it, correct it and stop it? |
| 6 | Veracity and robustness | Correct output, even with unexpected or adversarial input | Is it right, and does it stay right on unusual or tricky input? |
| 7 | Governance | Building good practice into the whole AI supply chain, providers and deployers | Who sets the rules and owns them, and do they cover our vendors? |
| 8 | Transparency | Letting people make an informed choice about how they engage with an AI system | Do people know AI is involved and what it does? |

Explainability and transparency are easy to mix up: transparency tells people that AI is involved;
explainability tells them why it produced a particular output.

## Worked review: returns fraud detection

**What it does:** gives every store and online return a risk score; a high score sends the return to a
supervisor, who decides. The model never refuses a return by itself. Year one enforces the existing
receipt-less return rule and runs a fairness assessment; the model comes later.

**Who it affects:** customers returning goods, the staff at the returns desks, loss-prevention investigators.

| # | Dimension | What could go wrong, and for whom | What is planned |
|---|---|---|---|
| 1 | Fairness | Postal code, store location or payment type can stand in for income or ethnicity, so honest customers in some areas are flagged more often | A fairness assessment before any model is built; check outcomes by group after launch |
| 2 | Explainability | Desk staff need a reason they can give the customer; a bare score gives none | Each flag carries its main reasons; the rule-based part is explainable by design |
| 3 | Privacy and security | ID scans taken at the desk are personal data | Keep ID data in approved systems; limit who can see it |
| 4 | Safety | Low: the system scores returns and produces no content for customers | No action beyond the general controls |
| 5 | Controllability | A score that refuses returns on its own would take the decision away from people | A supervisor decides every flagged return; the model can be switched off |
| 6 | Veracity and robustness | Fraud patterns adapt, so scores grow less accurate; the labeled fraud cases are few (about 2,300 in three years) | Monitor accuracy after launch and retrain when it falls |
| 7 | Governance | No AI policy or owner exists today | Business owner: Head of Loss Prevention; review before launch |
| 8 | Transparency | Customers may not know their return was scored | Decide with legal what customers are told |

**Most at risk:** **Fairness.** A biased flag hurts honest customers quietly, long before a complaint reaches
anyone, which is why the fairness assessment comes before any model.

## The six initiatives at a glance

The dimension most at risk for each, with the reason. Most initiatives touch several dimensions; this is the
one the review starts with.

| Initiative | Most at risk | Why |
|---|---|---|
| Support assistant | Veracity and robustness | A confident wrong answer on refunds or warranty, or one taken from an out-of-date document, reaches a customer through the service rep; on the website later, safety and transparency join it |
| Demand forecasting | Explainability | Planners will not trust, and will override, a forecast nobody can explain |
| Marketing content | Veracity and robustness | False product claims (a draft once called a bunk bed "certified safe" when it was not) become legal liability; every draft is reviewed before it is published |
| Returns fraud detection | Fairness | Proxies such as postal code can flag honest customers in some areas more often |
| Meeting notes | Privacy and security | It records people: consent, confidential meetings, where the vendor keeps recordings and whether it trains on them |
| Automated pricing | Controllability | Prices would change every day with no person approving them |

## Sign-off

| | |
|---|---|
| Initiative | Returns fraud detection |
| Business owner | Marcus Hale, Head of Loss Prevention |
| Reviewed by | Elena Novak, General Counsel; the AI program lead |
| Date | Day 60 |
| Most at risk | Fairness |
| Next review | Before the model is built |
