# Build-buy-partner scorecard

**Lesson 31 · Build, buy or partner**
Exam skill 2.1.2: evaluate build-buy-partner decisions for AI implementations, considering budget, timelines,
capabilities, vendor proposals and regulatory compliance requirements.

Use one scorecard for each AI initiative. Fill in the constraints first, then run the two gates, then score the
routes that pass. Part 5 is a blank copy; part 6 is the scorecard filled in for the course's case company.

---

## 1. The three routes

| | Build | Buy | Partner |
|---|---|---|---|
| What it means | Your own team puts the solution together and owns it, usually on a managed service with a foundation model paid for by use | You pay for a finished product or feature; the vendor decides how it works | An outside firm with the expertise delivers it with you, under a contract, and hands the skills over |
| Budget | Highest up front, and you pay to run it | Low up front, then fees every year (often per seat) | Fees for expertise, plus running costs |
| Timeline | Slowest to first value | Fastest: the product already exists | In between: the partner has done it before |
| Capabilities | Needs your own AI team | Little needed in-house | Lent to you while your team learns |
| Control | Design and data are yours | The vendor's roadmap and terms | Set in the contract |
| Compliance | You build every control | The vendor must meet your rules | Shared, written into the contract |

Your company stays accountable for compliance on every route.

On AWS, the same layers: Amazon Quick is a ready assistant you adopt; Amazon Bedrock is a managed service you build
generative AI applications on; Amazon SageMaker AI is for teams that train, customize and host their own models.

## 2. The route ladder

Start with the most managed option that meets your needs, and stop at the first "yes".

| Rung | Ask | If yes |
|---|---|---|
| 1 | Does a ready product fit the need and your rules? | **Buy**, if the proposal passes the four checks (part 3) |
| 2 | Can your own team build it and run it in time? | **Build** on a managed service; you own the result |
| 3 | Can a partner close the gap and hand the skills over? | **Partner** |
| – | None of these | **Not yet**: fix what is missing, then revisit |

## 3. Four checks for every vendor proposal

| Check | Ask |
|---|---|
| The claim | Is there proof, from a customer like us (same industry, similar size)? |
| The full price | Every seat, every year, plus setup and connection work; what happens to the price after year one? |
| Our data | Where is it kept? Does the vendor use it to train or improve its models? Can we opt out in the contract? |
| Service and exit | What service level does the vendor commit to, and how do we leave, with our data, if we need to? |

Free consumer tools may use what you type to improve their models; enterprise products usually come with contract
terms that protect your data. Read the terms either way.

## 4. How to score

1. **Constraints.** Write down the budget, the deadline, the people you have and the rules that apply.
2. **Gate A: fits the need.** Can the route do the whole job the initiative needs, including the parts planned for
   later? A route that cannot is out, however well it scores.
3. **Gate B: meets the rules.** Can the route meet every legal, privacy and internal requirement? A route that
   cannot is out. Price never outweighs a compliance requirement.
4. **Score the routes that pass**, 1 (poor) to 5 (strong), on budget, timeline, capabilities and control.
5. **Decide**: the route, the deciding factor in one line, the conditions (contract terms, a pilot, a review) and
   when to revisit.

## 5. Blank scorecard

**Initiative:** ______________________  **Owner:** ______________________  **Date:** __________

**Constraints**

| Budget | Deadline | People and skills | Rules that apply |
|---|---|---|---|
| | | | |

**Gates**

| Gate | Build | Buy | Partner |
|---|---|---|---|
| A. Fits the need, including later phases (pass / fail) | | | |
| B. Meets the rules (pass / fail) | | | |

**Scores** (only for routes that pass both gates; 1 to 5)

| Factor | Build | Buy | Partner | Notes |
|---|---|---|---|---|
| Budget | | | | |
| Timeline | | | | |
| Capabilities | | | | |
| Control | | | | |
| **Total** | | | | |

**Vendor proposal checks** (one row per proposal)

| Proposal | The claim | The full price | Our data | Service and exit |
|---|---|---|---|---|
| | | | | |

**Decision**

| Route | Deciding factor | Conditions | Revisit |
|---|---|---|---|
| | | | |

---

## 6. Worked example: Lindmoor Home (the course's case company, fictional)

Day 30 of the ninety-day plan. The chief financial officer wants one word next to each initiative: build, buy or
partner.

### 6.1 The support assistant, scored in full

**Constraints.** Year-one AI budget $4 million in all; any single initiative over $750,000 in year one needs the
chief financial officer's sign-off; pilots from June to October, before the change freeze on 1 November; a technical
team of 14 (strong in reporting and integration); customer data stays in approved systems, and every
customer-facing use of AI gets a legal review.

**The two options on the table**

| | Buy: the contact-center vendor's AI add-on | Build on Amazon Bedrock |
|---|---|---|
| One-time | $60,000 setup | $480,000 (build and document clean-up $420,000; training and change $60,000) |
| Running | $45 a seat a month × 240 service staff × 12 ≈ $130,000 a year | $190,000 a year |
| Three years | ≈ $450,000 | ≈ $1,050,000 |
| What it can do | Answers for service staff, inside the vendor's tool only | Answers for service staff now; the website's chat for customers later |

**Gates**

| Gate | Build | Buy | Partner |
|---|---|---|---|
| A. Fits the need, including later phases | Pass | **Fail**: cannot serve the website (phase two, and the online growth goal) | Pass |
| B. Meets the rules | Pass: data stays in Lindmoor's own cloud account; in Amazon Bedrock the model providers have no access to prompts and answers; legal review before the website phase | Not scored (out at gate A) | Pass, if the contract limits the partner's access to data |

**Scores**

| Factor | Build | Partner | Notes |
|---|---|---|---|
| Budget | 3 | 2 | Build fits the year-one line ($480,000 plus part-year running); a partner adds fees on top (no quote yet) |
| Timeline | 3 | 4 | Both can pilot for service staff before the change freeze |
| Capabilities | 4 | 4 | The team is strong at connecting systems; the managed service supplies the model |
| Control | 5 | 4 | Build keeps design and data in-house |
| **Total** | **15** | **14** | |

**Vendor proposal check: the add-on**

| The claim | The full price | Our data | Service and exit |
|---|---|---|---|
| No benefit claim in the offer; ask for a reference customer | ≈ $130,000 a year plus $60,000 setup, rising with every seat | Runs inside the contact-center platform, which already holds transcripts with personal data: ask whether the vendor trains on them | Tied to the contact-center contract; cannot follow the assistant onto the website |

**Decision**

| Route | Deciding factor | Conditions | Revisit |
|---|---|---|---|
| **Build on Amazon Bedrock** | The add-on stops at the contact center; the strategy needs the website | Phase one for service staff in the wave 1 pilot; documents cleaned and given owners first; legal review and guardrails before customers use it | At the end of the pilot |

### 6.2 All six initiatives

| Initiative | Ladder | Route | Deciding factor | Conditions |
|---|---|---|---|---|
| Support assistant | Rung 1 fails (no website); rung 2 holds | **Build** on Amazon Bedrock | Must reach the website later | See 6.1 |
| Demand forecasting | Rung 1: no product fits Lindmoor's data as it stands; rung 2 fails; rung 3 holds | **Build with a partner** | Only two people have built a model, and none has run one in production; 9 to 12 months to production | One-time cost about $800,000, so the chief financial officer signs off; the shared data foundation comes first; the contract hands the skills to the team and says who owns the model and the data |
| Marketing content | Rung 1 and rung 2 both possible | **Build or buy**, decided in the pilot | A feature of the marketing platform, or a build on Amazon Bedrock; estimated one-time cost about $150,000 | A copywriter approves every text; check the feature's terms on data and on who owns generated text |
| Returns fraud detection | Rules first, in the existing till system | **Rules now; build the model later** | The receipt-less rule is cheap and explainable; the model waits for wave 2 | A fairness review before any model |
| Meeting notes | Rung 1 holds | **Buy** (50-seat pilot, then rollout) | Common work every company does the same way; $20 a seat a month | Contract covers consent to record, no recording of confidential meetings (board, HR, legal), where recordings are kept, and no training on them; track seats actually used |
| Automated pricing | Falls through every rung | **Not yet** (decline the vendor for now) | The vendor's claim (gross margin up 1.5 points) has no reference customer in home goods; stores use paper shelf labels; data incomplete; legal questions | Revisit when the data, electronic shelf labels, governance and human approval of prices are in place |

**Vendor proposal check: automated pricing**

| The claim | The full price | Our data | Service and exit |
|---|---|---|---|
| About $36 million a year, unproven; no reference customer in home goods | $1.2 million a year license plus $500,000 to connect it | Prices, costs and sales history leave for the vendor's system: terms not yet reviewed | No human approves a price; legal has open questions on consumer protection and competition |

---

## 7. Exam tells

| The scenario says… | It points to… |
|---|---|
| a common task many firms do the same way, a tight deadline, a ready product that meets the rules | Buy |
| the solution must use your own data, set you apart or grow into later phases, and the team has the skills | Build, on a managed service |
| no in-house skills, a deadline, and a need to own the result later | Partner, with the skills handed over |
| the vendor's terms use your data for training, and a rule forbids it | That proposal is out, however cheap |
| an unproven vendor claim, no reference customer, data not ready | Not yet |

Watch for the traps: **the cheapest offer is not automatically the right one** (check what it cannot do), and
**training a model from scratch is almost never the answer** for a business that needs results this year.
