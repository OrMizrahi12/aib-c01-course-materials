# Final review pack: the whole exam on four pages

AWS Certified AI Business Strategist (AIB-C01) · Lesson 89 · 4 domains, 13 tasks, 58 skills · Checked 1 December 2026

## Exam blueprint at a glance

| Domain | Share | Tasks | Skills | Teaching lessons | Recap & drill |
|---|---|---|---|---|---|
| **Domain 1 · AI Fundamentals and Literacy** | 24 % | 3 | 13 | 10 to 24 | 25, 26 |
| **Domain 2 · AI Strategy and Business Value Creation** | 28 % | 3 | 14 | 27 to 44 | 45, 46 |
| **Domain 3 · AI Governance and Responsible AI Leadership** | 24 % | 3 | 12 | 47 to 62 | 63, 64 |
| **Domain 4 · Business Readiness, Leadership, and AI Transformation** | 24 % | 4 | 19 | 65 to 85 | 86, 87 |

- **Scoring:** scaled score 100 to 1,000, pass mark 700, compensatory scoring (no separate pass mark per domain; every domain contributes). No penalty for guessing; blanks score as incorrect; multiple-response questions require every correct pick.
- **Scope:** strategic business decisions only. No coding, service configuration, model deployment, or infrastructure administration is tested.
- **One connected chain (Lindmoor Home, fictional case):** Domain 1 names the right tool (rules for order status, Amazon Bedrock with RAG for service staff, machine learning for demand forecasting). Domain 2 proves full-cost ROI with baselines and gates inside the $4M year-one budget. Domain 3 earns trust through the AI governance council, risk tiers, guardrails, and monitoring. Domain 4 closes readiness gaps (data foundation, literacy, center of excellence) and stages rollout with fallback drills.

---

## Page 1 · Domain 1: AI Fundamentals and Literacy (24 %)

**How the tasks connect.** Core concepts (1.1) name the AI layer, how models learn and answer, and why data and shared terms matter. Solution types (1.2) pick the simplest tool that works, set agent limits, watch for drift, and bring shadow AI into a register. Generative AI (1.3) turns foundation models into dependable work through prompts, context planning, retrieval, and the right AWS service.

| Skill | Topic | Rule to remember | Lesson |
|---|---|---|---|
| **1.1** | **Core AI concepts** | | |
| 1.1.1 | Training and inference | Ask what it learned from, and budget for every answer | 11 |
| 1.1.1 | Bedrock in practice | No training bill; every answer meters per token | 12 |
| 1.1.2 | AI, ML and GenAI | Ask what it gives back to know its layer | 10 |
| 1.1.3 | Structured and unstructured | Match data type to approach; prepare unstructured text first | 13 |
| 1.1.4 | Data quality | When an AI disappoints, look at its data first | 13 |
| 1.1.5 | Historical training data | Models repeat the past, including every gap in its history | 11 |
| 1.1.6 | ISO/IEC 23053 and 42001 | Describe the system, run the business, agree your words | 14 |
| **1.2** | **AI solution types** | | |
| 1.2.1 | Rules or AI? | Ask first whether a rule could do the job | 15 |
| 1.2.2 | AI agents | Ask what it is allowed to do on its own | 16 |
| 1.2.2 | Assistant and agent live | Judge a tool by what it does on its own | 17 |
| 1.2.3 | Drift and monitoring | No model stays finished; budget to watch and retrain | 18 |
| 1.2.4 | Shadow AI register | Take stock, sort into three classes, make safe easy | 19 |
| **1.3** | **Generative AI techniques** | | |
| 1.3.1 | Prompt engineering | Same model, same request; a better prompt changes the output | 20 |
| 1.3.2 | Tokens and context | Plan what fills the window; send only what's needed | 21 |
| 1.3.3 | RAG and fine-tuning | Missing facts, retrieve them; missing behavior, fine-tune | 22 |
| 1.3.3 | Knowledge bases | Retrieve the passage, cite the source, verify the answer | 23 |
| AWS | Quick, Bedrock, SageMaker AI | Start most managed; build custom only when data earns it | 24 |

### Domain 1 lists worth knowing by heart

- **Nested layers (10):** artificial intelligence (umbrella), machine learning (learns patterns to predict), generative AI (creates new content on foundation models).
- **Training vs. inference (11):** training builds the model from history (paid per run); inference runs it on new cases (paid per use, never alters the model).
- **Data quality checks (13):** accuracy, completeness, consistency, timeliness, representativeness.
- **Global standards (14):** ISO/IEC 23053 describes ML-based AI systems in common terminology; ISO/IEC 42001 sets auditable requirements for an AI management system.
- **Solution-type ladder (15):** rule-based automation (deterministic), machine learning (probabilistic), generative AI (language), AI agent (multi-step tools); mix rules and AI in a hybrid solution.
- **Agent capabilities (16, 17):** autonomy, tool use, agent-to-agent communication, orchestration; set permitted tools, limits, and hand-over before launch.
- **Drift and monitoring (18):** data drift (inputs shift) and concept drift (drivers change); budget baseline monitoring, an error threshold, an owner, and tested retraining.
- **Shadow AI classes (19):** take stock without blame, then sort into approved, under evaluation (with a decision date), or blocked (with a safe alternative).
- **Prompting and context (20, 21):** five parts (role, context, task, constraints, output format), sharpened with few-shot examples and system prompts; five layers share one context window (instructions, history, documents, question, room for reply); tight output limits cut replies mid-sentence.
- **Model adaptation ladder (22, 23):** better prompt, then RAG (current facts with citations via embeddings and a vector store), then fine-tuning (consistent style or structure), then custom model from scratch only as a last resort.
- **Three AWS AI services (24):** Amazon Quick (business users, seat-based), Amazon Bedrock (developers on ready models, consumption-based per token), Amazon SageMaker AI (ML team on custom models, instance-based per compute hour).

---

## Page 2 · Domain 2: AI Strategy and Business Value Creation (28 %)

**How the tasks connect.** Strategy (2.1) picks what to back, in what order, by which route. Value (2.2) proves it against a baseline and the full cost, and the gate turns that into scale, pause, or terminate. Advantage (2.3) says where to respond first and how much to spend.

| Skill | Topic | Rule to remember | Lesson |
|---|---|---|---|
| **2.1** | **AI strategy** | | |
| 2.1.1 | High-impact use cases | Start from the goal, then find the AI that moves it | 27 |
| 2.1.2 | Build, buy or partner | Let the constraints choose the route | 31 |
| 2.1.2 | AWS Marketplace | Your questions show what you're buying | 32 |
| 2.1.3 | Prioritize the portfolio | Score on four lenses, then ask what can start now | 29 |
| 2.1.3 | Scale, pause or stop | Decide on the evidence, never on what's spent | 30 |
| 2.1.4 | When AI isn't the answer | Ask why it happens before you fund AI | 28 |
| 2.1.5 | Moving to AI | Never switch without a way back | 33 |
| **2.2** | **Business value** | | |
| 2.2.1 | KPIs | Intangible is fine. Unmeasured is not. | 34 |
| 2.2.2 | Baseline first | Measure the before while it still exists | 35 |
| 2.2.3 | Calculating ROI | Count every cost. Prove the benefit. | 36 |
| 2.2.4 | Leading indicators | Watch what moves first, while you can still act | 37 |
| 2.2.5 | How AI is priced | Before you compare prices, ask what each bill counts | 38 |
| 2.2.5 | Plan and control cost | Name the overspend, then pick its control | 39 |
| **2.3** | **Competitive advantage** | | |
| 2.3.1 | Competitive landscape | Respond where the gap matters most | 40 |
| 2.3.2 | New business models | Ask what you sell, to whom, and how you are paid | 41 |
| 2.3.3 | Advantage that lasts | Rivals can rent the model. Only you can build the loop. | 42 |
| 2.3.4 | How much to invest | Let the market set the amount, use by use | 43 |

### Domain 2 key formulas and lists worth knowing by heart

- **Core formulas (29, 35, 36):**
  - **Full cost** = build + change + run (for the stated period).
  - **ROI** = (benefit minus full cost) divided by full cost, over a stated period. Never double-count time saved and productivity; bank only hours really converted to cost reduction.
  - **Payback period** = one-time cost divided by (annual benefit minus annual running cost); multiply by 12 for months.
  - **Prioritization total** = sum of (score from 1 to 5 times agreed weight) across the four lenses; run a sensitivity test before locking the order.
- **Wrong tool signs (28):** no clear problem, simpler tool works, root cause elsewhere, no data, no room for error, cost above value.
- **Four scoring lenses (29):** business value, feasibility, sustainability, strategic alignment; matrix plots value against feasibility.
- **Decision gate (30):** scale, pause (written restart conditions, owner, date), or terminate; ignore sunk cost.
- **Sourcing and transitions (31 to 33):** weigh build, buy, partner on budget, timeline, capabilities, compliance, and vendor proposals (claim, full price, data handling, SLA and exit); cutover steps are pilot, parallel run (shadow deployment), cutover, review with rollback trigger.
- **Benefits, baselines, indicators (34, 35, 37):** tangible (cost reduction, revenue growth) and intangible (customer satisfaction, productivity); fair baseline uses same definition, same scope, normal period, comparison group; leading indicators move early on the path to value while you can still act.
- **Pricing shapes and controls (38, 39):** consumption (tokens in and out; Bedrock tiers Standard, Priority, Flex, Reserved, plus Batch inference), instance (machine hours busy or idle; Savings Plans for steady compute like SageMaker AI), seat (per user per month); control spend with AWS Pricing Calculator, AWS Budgets, AWS Cost Explorer, tier choice, batch, and commitments only after steady use.
- **Competitive strategy (40 to 43):** landscape map (gap for parity, lead for differentiation); new business model changes offer, customer, or revenue model; lasting advantage comes from proprietary data, redesigned work, and learning loops; investment levels are explore small, bet in stages, catch up now, adopt when it pays.

---

## Page 3 · Domain 3: AI Governance and Responsible AI Leadership (24 %)

**How the tasks connect.** Principles (3.1) say what responsible means for a use and when a person steps in. Structures (3.2) say who decides, which rules apply, how risky the use is, and who may reach what. Risks (3.3) are watched once it is live, and what monitoring finds goes back to the use case.

| Skill | Topic | Rule to remember | Lesson |
|---|---|---|---|
| **3.1** | **Responsible AI principles** | | |
| 3.1.1 | Eight dimensions | Check all eight, then find the one most at risk | 47 |
| 3.1.1 | Responsible AI Lens | Ten dimensions, one use case at a time | 52 |
| 3.1.2 | Trade-offs | Keep both where you can. Trade on purpose where you can't. | 48 |
| 3.1.3 | Governance by design | Responsible AI starts at the use case | 49 |
| 3.1.4 | Human oversight | Decide in advance where a person steps in | 50 |
| 3.1.4 | Guardrails at work | Guardrails stop; people hand over | 51 |
| **3.2** | **Structures and compliance** | | |
| 3.2.1 | Who decides | Every risk at the table, and one name per decision | 53 |
| 3.2.2 | Compliance risk | Find the risk in the process. Call legal at the first trigger. | 54 |
| 3.2.3 | Access and data security | Give every layer the least access that works | 56 |
| 3.2.3 | Shared responsibility | You can hand AWS the cloud. Your data and who uses it stay yours. | 57 |
| 3.2.4 | Risk classification | Sort by risk first, then govern each tier to match | 55 |
| **3.3** | **Enterprise AI risks** | | |
| 3.3.1 | Controls and monitoring | Every signal needs a threshold and an owner | 58 |
| 3.3.2 | Bias and bias drift | Bias gets in at every stage, so keep checking | 59 |
| 3.3.3 | Harmful content and IP | Check every output for harm. Settle IP before you start. | 60 |
| 3.3.4 | Reliability | Give it a source. Then check the source. | 61 |

### Domain 3 lists worth knowing by heart

- **Eight responsible AI dimensions (47):** fairness, explainability, privacy and security, safety, controllability, veracity and robustness, governance, transparency.
- **Responsible AI Lens (52):** ten dimensions (splits privacy, security, veracity, and robustness onto separate lines) across eight lifecycle focus areas; constructive review for one use case at a time, never a compliance or assurance checklist.
- **Trade-offs and checkpoints (48, 49):** keep both goals where possible (narrow the use case, add oversight); otherwise set an agreed limit and log a trade-off record; embed checkpoints at use case, design, release, and operation instead of retrofitting.
- **Human oversight and guardrails (50, 51):** people decide on costly, hard-to-undo, unsure, out-of-scope, or requested cases; layered safeguards pair grounding, Amazon Bedrock Guardrails (denied topics, content filters including prompt attacks, PII masking, contextual grounding checks), escalation criteria, and human review.
- **Governance and legal triggers (53, 54):** cross-functional AI governance council with one accountable owner per decision and a decision log; call legal early when a use decides about people or prices, uses personal data in a new way, faces customers, or enters a new market or terms.
- **Risk tiers (55):** unacceptable, high, transparency (limited), minimal; re-classify on new users, more autonomy, new data, or monitoring evidence.
- **Access and shared responsibility (56, 57):** least privilege across people, data, and agent actions (approved tools, classify, minimize, mask, encrypt, log); AWS secures of the cloud, customer secures in the cloud across five generative AI security scopes (Scope 1 consumer app to Scope 5 self-trained model).
- **Production risks (58 to 61):** monitoring loop (monitor, alert, act, with change control and rollback); bias enters in data, design, deployment, and use, and drifts via feedback loops; settle IP inputs, outputs, ownership, and licenses before launch; reliability counters hallucinations (grounding), degrading data (input quality checks and owners), and drift (monitoring).

---

## Page 4 · Domain 4: Business Readiness, Leadership, and AI Transformation (24 %)

**How the tasks connect.** Readiness (4.1) finds what sets the pace. Foundations (4.2) and people (4.3) close the gaps it finds. Scale (4.4) proves the work in gated steps; each round starts with a new readiness check.

| Skill | Topic | Rule to remember | Lesson |
|---|---|---|---|
| **4.1** | **Readiness and maturity** | | |
| 4.1.1 | AI readiness | The weakest sets the pace | 65 |
| 4.1.1 | The AWS CAF, applied to AI plans | Who owns the fix picks the perspective | 69 |
| 4.1.2 | AI maturity models | Place by evidence, then name the next level | 66 |
| 4.1.3 | Capability gaps | Sort a gap by what would close it | 67 |
| 4.1.4 | Investment and pathways | Fund the next rung first | 68 |
| **4.2** | **Data and infrastructure** | | |
| 4.2.1 | Data quality, access, silos | Data is only ready for a use | 70 |
| 4.2.2 | Data strategy, owners | Every data set an AI uses needs one owner | 71 |
| 4.2.3 | Technology foundations | Before the model, check its foundation | 72 |
| **4.3** | **People and change** | | |
| 4.3.1 | Sponsors and champions | Momentum needs a sponsor, aligned leaders and champions with time | 73 |
| 4.3.2 | Cross-functional teams | A seat for every area, one name per decision | 74 |
| 4.3.3 | Communication with staff | Say what's decided, and what isn't | 75 |
| 4.3.4 | Cultural barriers | Name the worry first, then fit the fix | 76 |
| 4.3.5 | AI literacy at scale | Give each audience the approach that fits its work | 77 |
| 4.3.6 | From doing to overseeing | Give AI the checkable work. Give people the judgment. | 78 |
| **4.4** | **From pilot to enterprise** | | |
| 4.4.1 | Transformation in phases | Move on only when the test is passed | 79 |
| 4.4.2 | Quick wins to scale | Win small, count it, then reuse it | 80 |
| 4.4.3 | Centers of excellence | Build it once, share it with every team | 81 |
| 4.4.4 | Feedback and metrics | Keep measuring after the applause stops | 82 |
| 4.4.5 | Experiment to production | Pilot: did it work? Production: does it keep working? | 83 |
| 4.4.6 | Continuity while scaling | Scale only as fast as the business can hold | 84 |

### Domain 4 lists worth knowing by heart

- **Readiness dimensions (65):** leadership alignment, data quality, cultural preparedness, technical infrastructure, governance; report the weakest score next to the average.
- **Maturity levels vs. work phases (66, 79):** Envision, Experiment, Launch, Scale — maturity measures the whole company by evidence today; phases measure where one initiative stands, each with an exit test.
- **Gap areas and AWS CAF (67, 69):** four gap areas (people, process, technology, governance); AWS CAF organizes 47 foundational capabilities across six perspectives (business, people, governance, platform, security, operations) and four phases (envision, align, launch, scale).
- **Data and technology foundations (70 to 72):** six data checks (available, accessible, joined up, good enough, permitted, owned); roles are data owner, data steward, data custodian; five technology layers are infrastructure, AI platform, data, integration, security and operations.
- **People, culture, literacy, roles (73 to 78):** active sponsor + aligned leaders + champions with protected time; cross-functional teams with RACI accountability; transparent two-way communication; three cultural barriers (risk aversion, resistance to change, fear of failure); four literacy approaches (training programs, responsible AI training, proof-of-concept programs, hackathons) across four steps (aware, responsible, practicing, building); human strengths in role redesign are critical thinking, empathy, creativity (watch for automation bias).
- **Scaling to enterprise (80 to 84):** quick wins to prove, extend, reuse, scale; AI center of excellence (centralized first, federated later; front door, experts on loan, community of practice, reuse library; approves no uses and owns no results); measure-learn-adjust loop and quarterly value reviews against value fade; eight production readiness checks (two each for governance, operations, support, cost); six scaling factors (capacity, fallback drill, support, performance, timing, people) with staged rollout to limit blast radius.

---

## Pre-exam diagnostic plan (before Practice Exams 1 and 2)

Use this three-step protocol whether you followed the **full path** (all lessons in order) or the **fast track** (22 lessons: 2, 4, 25, 26, 45, 46, 63, 64, 86, 87, 88, 89, plus both practice exams):

1. **Sit Practice Exam 1 cold under the real clock** (Lessons 90 to 94: 65 questions in 130 minutes, 2 minutes per question; domain mix: D1 16, D2 18, D3 16, D4 15). Follow Lesson 88's three-pass plan, check the clock every 20 questions, leave zero blanks, and flag doubts.
2. **Score by domain and map every miss** using the table below. Look up any unfamiliar term in `glossary.md`. Revisit only the specific lessons tied to missed skills rather than rereading domains you already command.
3. **Confirm on Practice Exam 2** (Lessons 95 to 99: 65 questions in 130 minutes; domain mix: D1 15, D2 18, D3 16, D4 16). Target at least 80 % overall and no domain below 70 % before sitting the real exam.

### Weak-area diagnostic table

| Domain | Exam 1 score | Exam 2 score | If you missed questions on... | Recap & drill | Revisit these lessons |
|---|---|---|---|---|---|
| **Domain 1 (24 %)** | ___ / 16 | ___ / 15 | AI/ML/GenAI layers, training vs. inference, Bedrock, data quality, ISO standards | 25, 26 | 10, 11, 12, 13, 14 |
| | | | Rules vs. AI, AI agents, Amazon Quick, drift monitoring, shadow AI | 25, 26 | 15, 16, 17, 18, 19 |
| | | | Prompt engineering, tokens/context windows, RAG vs. fine-tuning, Knowledge Bases, AWS services | 25, 26 | 20, 21, 22, 23, 24 |
| **Domain 2 (28 %)** | ___ / 18 | ___ / 18 | Use cases, when not AI, prioritization, gates, build/buy/partner, Marketplace, transitions | 45, 46 | 27, 28, 29, 30, 31, 32, 33 |
| | | | KPIs, baselines, ROI & payback, leading indicators, pricing structures, cost controls | 45, 46 | 34, 35, 36, 37, 38, 39 |
| | | | Competitive landscape, business models, lasting advantage, investment levels, business case | 45, 46 | 40, 41, 42, 43, 44 |
| **Domain 3 (24 %)** | ___ / 16 | ___ / 16 | Responsible AI dimensions, Lens, trade-offs, governance by design, oversight, Guardrails | 63, 64 | 47, 48, 49, 50, 51, 52 |
| | | | Governance council, legal/compliance triggers, risk tiers, least privilege, shared responsibility | 63, 64 | 53, 54, 55, 56, 57 |
| | | | Production monitoring, bias & bias drift, harmful content & IP, reliability, governance pack | 63, 64 | 58, 59, 60, 61, 62 |
| **Domain 4 (24 %)** | ___ / 15 | ___ / 16 | Readiness dimensions, maturity levels, gap analysis, investment pathways, AWS CAF | 86, 87 | 65, 66, 67, 68, 69 |
| | | | Data readiness & silos, data ownership & sharing, technology foundation layers | 86, 87 | 70, 71, 72 |
| | | | Sponsors & champions, RACI teams, communication, cultural barriers, literacy, role redesign | 86, 87 | 73, 74, 75, 76, 77, 78 |
| | | | Phased transformation, quick wins, CoE, value fade, production readiness, staged rollout | 86, 87 | 79, 80, 81, 82, 83, 84, 85 |
| **Exam skills** | | | Pacing, flagging, four traps, four right-answer patterns, four-step method | — | 2, 4, 88 |

### Final exam-day reminders (Lesson 88)

- **Strike the four traps:** technical fix for a business decision; one goal dropped; wrong-sized step (all at once or wait for perfect); already in place in the scenario.
- **Prefer the four right-answer marks:** keeps both goals; a person stays accountable; measure then scale; simplest fix first.
- **Tie-breaker:** when two options survive, choose the one that keeps both goals.

---

*This course prepares you for the AWS Certified AI Business Strategist exam. It is independent and is not affiliated with, sponsored by or endorsed by Amazon Web Services.*
