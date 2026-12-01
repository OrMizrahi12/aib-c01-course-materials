# Domain 1 drill: 12 questions

**Checked on 28 November 2026.** Sit the questions first, timed: 24 minutes (2 minutes a question). Then mark your answers with the key and watch the review.
Run the four steps on every question: role and goal, constraint words, eliminate, choose.

## Questions

**1.** A national park service's model reads visitor trail reports and predicts whether each trail is safe or hazardous, with a confidence score on every prediction. The visitor safety manager wants rangers to spend less time sorting reports, yet a trail wrongly predicted safe could stay open with a hazard on it. How should the manager use the predictions?

- A. Act on every prediction automatically, because a model trained on years of past reports has already learned what a hazard looks like.
- B. Retrain the model on more years of reports until its predictions are certain, then let it decide every report on its own.
- C. Set a high confidence level, agreed with rangers, below which a ranger checks the report, and act directly only on predictions above it.
- D. Have rangers check only the reports the model predicts are hazardous, and file every report predicted safe without a review.

**2.** An elder-care provider's operations director has five AI proposals and two teams: one builds prediction models from the provider's own records, the other works with generative AI. Each proposal must go to the team whose kind of AI it needs. Which TWO proposals belong with the prediction team? *(Select two.)*

- A. Read each resident's daily care notes and flag who is likely to need a hospital visit within the next 30 days.
- B. Estimate how many care staff each home will need per shift next quarter, from past occupancy and sick-leave records.
- C. Turn each month's occupancy and staffing figures into a written briefing for the board, in plain language.
- D. Draft a weekly update for each resident's family from the care team's notes, in a warm and personal tone.
- E. Answer families' questions about visiting hours and fees in a chat, in their own words, from the policy documents.

**3.** An online marketplace's trust and safety lead wants a model that predicts which sellers will draw serious complaints. The data is 3 years of buyers' free-text complaints and call notes, each tagged with a reason code that service staff chose themselves, often differently for the same problem. The model is due in 4 months. What should the lead do first?

- A. Buy a larger, more capable model, because it can work around messy reason codes and free text without any preparation.
- B. Start training now on the reason codes as they are, because three years of complaints is plenty of data to learn from.
- C. Agree one set of reason codes, recode a sample of complaints consistently, and prepare the free text before training begins.
- D. Leave out the complaints and call notes, and train only on the structured order and refund fields, which are already clean.

**4.** A city transit agency's planning team built a model that predicts riders per bus route, to set next year's schedules. It learned from 6 years of ridership records, all from before the city made buses free for students last fall. The head of planning must approve the model. What should the head of planning do before approving it?

- A. Ask which algorithm the team chose for the model, and why the team preferred it over the other algorithms it tried.
- B. Ask which years the model learned from, and how it accounts for riding patterns that changed when student travel became free.
- C. Ask the team to add older ridership records, from before the six years, so the model has more history to learn from.
- D. Approve it now, and compare its predictions with real ridership once the new schedules have run for a full year.

**5.** A video game studio uses AI to generate in-game art and moderate player chat. A large publisher will sign a distribution deal only if the studio shows independent evidence that it manages AI risks responsibly across the company. The head of operations wants proof the publisher can verify without taking the studio's word. What should the head of operations propose?

- A. Set up an AI management system that meets ISO/IEC 42001, and have an accredited certification body audit and certify it.
- B. Adopt ISO/IEC 23053, so that every team describes the studio's AI systems and their parts in the same agreed terms.
- C. Write the studio's own responsible AI principles and publish them on its website, signed by the chief executive.
- D. Test the accuracy of every AI model the studio runs, and send the publisher the technical results each quarter.

**6.** A call-center outsourcer routes customer emails to service teams with keyword rules. Phrasing now changes weekly, the rules keep breaking, and 1 in 5 emails reaches the wrong team. It holds 2 years of emails, each labeled with the team that resolved it. The operations director wants fewer misroutes without hiring more rule writers. What should the director choose?

- A. Hire two more analysts to rewrite the keyword rules every day instead of every week, so the rules keep up with new phrasing.
- B. Deploy an AI agent that reads each email, replies to the customer and closes the case without involving a service team.
- C. Keep the keyword rules, and add a new rule for every phrasing that staff find in the misrouted emails each week.
- D. Train a machine learning model on the labeled emails to predict the right team, and retrain it as the phrasing changes.

**7.** An aerospace supplier plans an AI agent that watches stock levels, picks an approved vendor, raises purchase orders in the ordering system and emails them. The procurement director wants buyers freed from routine reorders, but some parts cost over $50,000 and a wrong order is hard to cancel. What should the director set before the agent acts?

- A. A larger, more capable model behind the agent, so it makes fewer mistakes when it raises purchase orders on its own.
- B. Which systems and actions it may use, a spending limit it can't pass alone, and when it hands an order to a buyer.
- C. A weekly report of every order the agent has raised, which buyers review after the orders have gone out to vendors.
- D. A rule that a buyer approves every order before it is sent, including routine restocks of standard, low-cost parts.

**8.** A port authority's model predicts how long containers wait at the terminal. After a major shipping line moved its routes there, accuracy fell for 4 months before anyone acted: the data science team saw the drop, but nobody had agreed who decides or when. The operations director wants the next drop acted on sooner. What should the director set up?

- A. A business owner who reviews accuracy against the launch baseline, with an agreed error level that triggers retraining on recent data.
- B. Retraining on a fixed calendar once a year, whatever the accuracy shows, so the model is refreshed on a predictable date.
- C. Retraining the model now on the months since the shipping line arrived, which brings accuracy back to its launch level.
- D. A newer, more advanced model that is designed to adapt to market changes on its own, with no retraining needed.

**9.** A bookstore chain keeps a register of approved and blocked AI tools. The marketing team asks to use a new AI image tool for store posters, and the vendor's security review will take 6 weeks. The head of IT wants company data protected without pushing staff onto personal accounts while the review runs. What should the head of IT do?

- A. Mark it under evaluation: a named pilot team may use it for posters, with no customer data, until a set decision date.
- B. Approve it for every team right away, since marketing's request already shows that the tool meets a real business need.
- C. Block it until a complete AI policy is written, and ask marketing to keep designing the posters by hand until then.
- D. Let the marketing team try it on their own personal accounts for now, while the security review is still running.

**10.** A pet supply retailer's marketing lead uses a foundation model to draft new product pages from one-line requests. The drafts come back generic, miss key ingredient details, and drift from the store's friendly voice. The lead wants publishable drafts using the same model this week. Which TWO prompt changes best fix the drafts? *(Select two.)*

- A. Switch to a larger foundation model with broader training data so it already knows pet ingredients and brand voice.
- B. Fine-tune the model on past product catalogs over the next few weeks before drafting any new product pages.
- C. Add context with the item's ingredients and constraints limiting claims strictly to those facts, plus the desired page format.
- D. Define a clear copywriter role and include two approved product pages as examples showing the store's friendly voice.
- E. Raise the model's temperature setting sharply so each run picks fresher, more creative wording for the product pages.

**11.** An airport operator's legal team pastes entire 180-page terminal lease agreements into an AI assistant to check renewal terms. The answers finish cleanly, yet they consistently miss amendment clauses located near the end of each lease. The procurement manager wants reliable answers across every section without switching to manual review. What should the manager do?

- A. Raise the assistant's maximum output length setting so the model has enough room to write out the missing amendments.
- B. Split each lease and retrieve only the relevant sections so every needed clause fits well inside the context window.
- C. Add a bold instruction at the top of the prompt telling the model to read every single page carefully.
- D. Have the legal team read every 180-page lease by hand from start to finish and stop using the assistant.

**12.** A mining company wants an AI assistant to answer site planners' questions about heavy-equipment spare-parts prices and warehouse stock levels. Both numbers change every morning, and planners must verify the source file behind each quote before placing an order. The supply chain director must pick how to supply these facts. Which approach fits best?

- A. Fine-tune the foundation model on the spare-parts catalog and retrain it every week so it memorizes the latest prices.
- B. Train a custom foundation model from scratch on all past mining equipment orders, invoices, and warehouse inventory records.
- C. Write a stricter system prompt instructing the foundation model to quote accurate warehouse stock levels and cite its sources.
- D. Connect a knowledge base holding the daily price and stock files so retrieval grounds each answer with citations.

---

## Answer key, with every option explained

### 1. Answer: C

*Domain 1 · AI Fundamentals · Task 1.1 · Lessons to revisit: 011, 012*

- **A.** Wrong. A prediction is a best guess with a degree of confidence, so some of them will be wrong. Acting on all of them with no person involved leaves the wrongly safe trails open, the very risk the manager named.
- **B.** Wrong. No amount of training makes a prediction certain: it is always a best guess from past patterns. Waiting for certainty delays the time savings, and certainty never arrives.
- **C.** Right. Every prediction comes with a confidence, and the cost of a wrong call decides how much confidence is enough. A high level, agreed with rangers, sends the uncertain reports to a ranger, the uncertain safe calls included, while the confident predictions save rangers' time.
- **D.** Wrong. It reviews only the predicted hazards, so a hazardous trail the model wrongly calls safe is never checked, which is exactly the error the manager can't accept.

**Takeaway:** A prediction is a best guess with a degree of confidence; set the level below which a person checks it by what a wrong call costs.

### 2. Answer: A and B

*Domain 1 · AI Fundamentals · Task 1.1 · Lessons to revisit: 010*

- **A.** Right. It takes in free-text notes, yet what it gives back is a risk flag learned from past cases: a prediction. Reading text doesn't make a system generative; creating new content does.
- **B.** Right. A staffing forecast learns patterns from past occupancy and sick leave and gives back a number for each shift: a machine learning prediction.
- **C.** Wrong. It takes in numbers, yet it gives back a new written briefing, so it creates content: generative AI.
- **D.** Wrong. Drafting a personal update writes new text from the notes: generative AI.
- **E.** Wrong. Answering questions in people's own words from documents creates new text each time: generative AI.

**Takeaway:** Place a proposal by what it gives back: a prediction learned from past data is machine learning, and newly created content is generative AI, whatever the input looks like.

### 3. Answer: C

*Domain 1 · AI Fundamentals · Task 1.1 · Lessons to revisit: 013*

- **A.** Wrong. A model learns whatever the data says, so a bigger one trained on inconsistent codes learns the same inconsistency, and the free text still has to be prepared.
- **B.** Wrong. Volume isn't quality. With the same problem coded several ways, the model learns the staff's coding habits instead of the sellers' problems.
- **C.** Right. Complaints and call notes are unstructured, so they must be prepared before a model can learn from them, and reason codes chosen differently for the same problem fail the consistency check. One agreed set of codes, applied consistently, gives the model something true to learn, and four months leaves time to do it.
- **D.** Wrong. The reasons buyers complain live in the free text. Dropping it throws away the signal the model needs, so the goal of spotting problem sellers is lost.

**Takeaway:** Free text is unstructured and must be prepared, and inconsistently coded data teaches a model the inconsistency: fix the data before training the model.

### 4. Answer: B

*Domain 1 · AI Fundamentals · Task 1.1 · Lessons to revisit: 011*

- **A.** Wrong. Choosing the algorithm is the technical team's job, and the answer says nothing about whether the model's history still matches today's riders.
- **B.** Right. A model learns only what its history shows. All six years come from before free student travel, so the model learned the old pattern, and the head of planning needs to know how the team accounts for the change before trusting the schedules.
- **C.** Wrong. Older records all show the old pattern too, so more of them only teaches the model the old pattern more firmly.
- **D.** Wrong. A year of schedules built on the old pattern is the cost the approval should prevent; the gap is known now and can be asked about now.

**Takeaway:** A model trained on historical data repeats the past; when the world changed after its data ends, ask what it learned from and how the change is covered before trusting it.

### 5. Answer: A

*Domain 1 · AI Fundamentals · Task 1.1 · Lessons to revisit: 014*

- **A.** Right. ISO/IEC 42001 sets requirements for how an organization runs AI: policy and roles, risk assessment, checks and improvement. Because it states requirements, an accredited certification body can audit the studio against it, which is the independent evidence the publisher asks for.
- **B.** Wrong. ISO/IEC 23053 gives a framework and common terms for describing AI systems. It helps teams talk to each other, yet it states no requirements a company can be audited against.
- **C.** Wrong. Published principles are a start, but they are the studio's own words: nobody independent has checked that the company works by them.
- **D.** Wrong. Accuracy tests look at models one by one, and the studio reports them itself. The publisher asked how the whole company manages AI risks, checked by someone independent.

**Takeaway:** Independent, auditable evidence of how a whole organization runs AI points to ISO/IEC 42001; ISO/IEC 23053 gives AI systems a shared vocabulary.

### 6. Answer: D

*Domain 1 · AI Fundamentals · Task 1.2 · Lessons to revisit: 015*

- **A.** Wrong. More rule writers is the very cost the director wants to avoid, and rules written faster still trail a pattern that moves every week.
- **B.** Wrong. The job is routing, which is a prediction. An agent that replies and closes cases takes on far more independence, and far more risk, than the task needs.
- **C.** Wrong. Adding a rule for each new phrasing is what the outsourcer does today, and it is why one email in five still goes astray.
- **D.** Right. The pattern moves too often for anyone to write it down, and two years of emails labeled with the right team are exactly what a model learns from. It predicts the team from the email, and retraining keeps it up to date as phrasing shifts.

**Takeaway:** When a pattern moves too fast for anyone to write rules for it, and labeled history exists, learning from data beats rules, with retraining as the pattern shifts.

### 7. Answer: B

*Domain 1 · AI Fundamentals · Task 1.2 · Lessons to revisit: 016, 017*

- **A.** Wrong. A better model still acts alone with no limits, and a wrong $50,000 order is just as hard to cancel when a capable model places it.
- **B.** Right. An agent acts in other systems, so a wrong action has already happened by the time anyone sees it. Before it acts, the director grants its autonomy in measured terms: the tools and actions it may use, a limit it can never cross alone, and the point where a buyer takes over.
- **C.** Wrong. A review after the orders go out finds mistakes that have already happened, and these orders are hard to undo.
- **D.** Wrong. Approving every routine restock keeps buyers on the very work the agent was meant to take off them.

**Takeaway:** Autonomy is granted, not assumed: before an agent acts, set the tools and actions it may use, the limits it can't cross alone, and when it hands over to a person.

### 8. Answer: A

*Domain 1 · AI Fundamentals · Task 1.2 · Lessons to revisit: 018*

- **A.** Right. The drop was seen; what was missing was a person who decides and a level that obliges action. A named business owner watching accuracy against the launch baseline, with an error level agreed in advance that triggers retraining, turns the next drop into a decision within weeks.
- **B.** Wrong. A fixed date ignores what the accuracy shows: a drop like this one could run for most of a year before the calendar catches it.
- **C.** Wrong. Retraining now repairs this drop, but the director asked about the next one, and nobody would yet own the decision or know when to act.
- **D.** Wrong. No model stays accurate on its own as the world moves, and the missing owner and trigger would still be missing.

**Takeaway:** Drift is caught by monitoring against a baseline, a threshold agreed in advance and a named owner who acts on it, not by a calendar or a one-off retrain.

### 9. Answer: A

*Domain 1 · AI Fundamentals · Task 1.2 · Lessons to revisit: 019*

- **A.** Right. Under evaluation is a not yet with limits: a named pilot team, poster work only, no customer data, and a decision on a set date, so it never fades into a silent no. The team's need is met in view of IT while the review runs.
- **B.** Wrong. Approval comes after the security review, and approving every team now skips the review the vendor is still going through.
- **C.** Wrong. A block with no way out and no date leaves the team's need unmet, and an unmet need is what sends people to tools nobody can see.
- **D.** Wrong. Personal accounts are exactly the shadow AI the head of IT wants to avoid: company work on terms nobody agreed to, out of sight.

**Takeaway:** A tool awaiting review is classified under evaluation, with a named pilot group, limited data and a decision date, so the approved path stays the easy one.

### 10. Answer: C and D

*Domain 1 · AI Fundamentals · Task 1.3 · Lessons to revisit: 020*

- **A.** Wrong. The lead must use the same model, and a larger model still has no idea what ingredients each new product contains or how the store writes.
- **B.** Wrong. Fine-tuning takes weeks and misses this week's deadline, and tightening a vague one-line prompt always comes before heavier customization.
- **C.** Right. Context gives the model the product's actual ingredients, constraints keep it from inventing claims, and output format shapes the page so drafts stop coming back vague.
- **D.** Right. Setting a copywriter role guides the register, and including two approved product pages as examples (few-shot prompting) anchors the store's friendly voice directly in the prompt.
- **E.** Wrong. Raising temperature increases wording variation across runs instead of supplying missing ingredients or fixing brand voice, and it changes a setting rather than the prompt.

**Takeaway:** Fix vague drafts by building out the prompt first: role and approved examples set the voice, context gives the facts, constraints block guesses, and output format sets the shape.

### 11. Answer: B

*Domain 1 · AI Fundamentals · Task 1.3 · Lessons to revisit: 021*

- **A.** Wrong. The output limit governs how long the reply can be, and when it bites, answers stop abruptly. Here the answers finish cleanly, showing an input context window problem instead.
- **B.** Right. A long document that crowds or exceeds the model's context window is only partly used, leaving later sections ignored. Splitting each lease and retrieving only the sections that match the question keeps the relevant clauses well inside the window.
- **C.** Wrong. Telling the model to read carefully cannot expand its context window or keep the back of a long contract from dropping out of what the model takes in.
- **D.** Wrong. Returning to manual review breaks the manager's requirement to keep AI assistance, when retrieving matching sections solves the limit cleanly.

**Takeaway:** When answers finish cleanly yet ignore the back of a long document, the context window is the limit: split the document and retrieve only the sections each question needs.

### 12. Answer: D

*Domain 1 · AI Fundamentals · Task 1.3 · Lessons to revisit: 022, 023*

- **A.** Wrong. Fine-tuning adjusts model behavior over hours or days and produces no source citations. Prices and stock that change every morning would be stale before the next training run.
- **B.** Wrong. Training a custom model from scratch demands the highest cost, skills, and time, and its weights would still hold static facts that go out of date the next morning.
- **C.** Wrong. Prompt engineering shapes how a model writes, yet it cannot supply daily stock and price figures the model has never been given.
- **D.** Right. The model is missing facts that change daily and need citations. Connecting a knowledge base with Retrieval Augmented Generation lets the team replace the daily file and sync again in minutes, grounding each quote with a citation planners can verify.

**Takeaway:** When a model needs facts that change daily and answers must cite their source, use retrieval from a synced knowledge base instead of fine-tuning or building a custom model.

---

## Score sheet

| Task | Questions | Your right answers | Lessons to revisit for a miss |
|---|---|---|---|
| Task 1.1: Describe core AI concepts and define terminology | 1, 2, 3, 4, 5 | ___ of 5 | 010, 011, 012, 013, 014 |
| Task 1.2: Identify and select appropriate AI solution types | 6, 7, 8, 9 | ___ of 4 | 015, 016, 017, 018, 019 |
| Task 1.3: Apply GenAI concepts and techniques | 10, 11, 12 | ___ of 3 | 020, 021, 022, 023 |

A multiple-response question counts only when every correct option is selected.

## Sources

- AWS Certified AI Business Strategist (AIB-C01) exam guide, Domain 1, skills 1.1.1, 1.1.2, 1.1.3, 1.1.4, 1.1.5, 1.1.6, 1.2.1, 1.2.2, 1.2.3, 1.2.4, 1.3.1, 1.3.2 and 1.3.3: https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01-domain1.html
- AWS, The difference between artificial intelligence and machine learning (the result of machine learning has an associated probability of correctness or degree of confidence): https://aws.amazon.com/compare/the-difference-between-artificial-intelligence-and-machine-learning/
- Amazon Textract Developer Guide, Best practices: Use confidence scores (a confidence score indicates the probability that a prediction is correct; enforce a minimum threshold and flag results below it for human scrutiny; the right threshold depends on the application): https://docs.aws.amazon.com/textract/latest/dg/textract-best-practices.html
- AWS Well-Architected Responsible AI Lens, RAIUC04-BP02 Identify human oversight opportunities (human review where errors could have significant consequences; confidence scores for reviewers): https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raiuc04-bp02.html
- AWS, What is machine learning? (processes large quantities of historical data, identifies patterns and predicts; classification and prediction tasks on documents, images, numbers and other data types): https://aws.amazon.com/what-is/machine-learning/
- AWS, What is generative AI? (a type of AI that can create new content and ideas, including conversations, stories, images, videos and music): https://aws.amazon.com/what-is/generative-ai/
- AWS, The difference between structured and unstructured data (unstructured data has no predefined attributes and typically requires complex algorithms to preprocess, manipulate and analyze): https://aws.amazon.com/compare/the-difference-between-structured-data-and-unstructured-data/
- AWS, What is data cleansing? (an essential process for preparing raw data for machine learning; correct inconsistencies and make data conform to a common pattern or convention): https://aws.amazon.com/what-is/data-cleansing/
- AWS Well-Architected Machine Learning Lens, Data processing (data preparation; sanity checks and validation of data quality): https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/data-processing.html
- Amazon SageMaker AI Developer Guide, Overview of machine learning with Amazon SageMaker AI (an algorithm and example data are used to train a model, which then makes inferences): https://docs.aws.amazon.com/sagemaker/latest/dg/how-it-works-mlconcepts.html
- AWS Well-Architected Responsible AI Lens, RAIDP02-BP01 Validate the representativeness of datasets for the use case (datasets should reflect the real-world conditions where the system will be used): https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raidp02-bp01.html
- AWS Compliance, ISO/IEC 42001 FAQs (certification means an independent third party has validated how risks and opportunities of AI are managed; certification is verified by an accredited ISO certification body): https://aws.amazon.com/compliance/iso-42001-faqs/
- AWS Well-Architected Machine Learning Lens, ML problem framing (evaluate whether ML is the right approach: some problems need only simple business rules, others lack the data): https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/ml-problem-framing.html
- AWS Well-Architected Generative AI Lens, Agentic AI (only increase the agency of a system when the task complexity requires it): https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/agentic-ai.html
- AWS, What are AI agents? (people set goals and the agent independently chooses its actions; it determines whether it can resolve a case itself or pass it on to a human): https://aws.amazon.com/what-is/ai-agents/
- AWS Well-Architected Generative AI Lens, GENSEC05-BP01 Implement least privilege access and permissions boundaries for agentic workflows (limit agents to their intended purpose; require users to confirm agent actions; the risk of excessive agency): https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/gensec05-bp01.html
- AWS Well-Architected Machine Learning Lens, MLPERF06-BP04 Monitor, detect, and handle model performance degradation (alert the relevant stakeholders when key measures fall below acceptable thresholds; anti-pattern: ignoring drift until performance severely degrades): https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/mlperf06-bp04.html
- AWS Well-Architected Machine Learning Lens, MLPERF06-BP03 Evaluate data drift (anti-pattern: retraining on fixed schedules without considering actual drift; retrain when the data shows it is needed): https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/mlperf06-bp03.html
- AWS Whitepaper, Navigating the security landscape of generative AI: Shadow generative AI (outright bans or slow adoption push employees to consumer applications; sanctioned tools reduce shadow AI and improve visibility): https://docs.aws.amazon.com/whitepapers/latest/navigating-security-landscape-genai/shadow-generative-ai.html
- AWS Migration and Modernization Blog, Govern AI Adoption Before It Governs You (shadow AI's remedy: make the sanctioned path the easiest path): https://aws.amazon.com/blogs/migration-and-modernization/govern-ai-adoption-before-it-governs-you/
- Amazon Nova User Guide, Prompting precision (structure prompts with role, context information, task instructions, constraints, and response style and format): https://docs.aws.amazon.com/nova/latest/userguide/prompting-precision.html
- Amazon Nova User Guide, Prompting with examples (few-shot prompting uses approved examples to guide consistent tone and structure): https://docs.aws.amazon.com/nova/latest/userguide/prompting-examples.html
- Amazon Bedrock User Guide, Inference parameters (temperature controls randomness and wording variation across runs): https://docs.aws.amazon.com/bedrock/latest/userguide/inference-parameters.html
- Amazon Nova User Guide, What is Amazon Nova (each model's context window sets how much text it takes into account in one request, separate from its maximum output limit): https://docs.aws.amazon.com/nova/latest/userguide/what-is-nova.html
- AWS Well-Architected Agentic AI Lens, AGENTPERF03-BP02 (manage a token budget across instructions, history, and retrieved knowledge; send only relevant sections): https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/agentperf03-bp02.html
- AWS Prescriptive Guidance, Comparing Retrieval Augmented Generation and fine-tuning (RAG incorporates updated documents in minutes with citations; fine-tuning takes hours to days and gives no source reference): https://docs.aws.amazon.com/prescriptive-guidance/latest/retrieval-augmented-generation-options/rag-vs-fine-tuning.html
- Amazon Bedrock User Guide, Sync data for Amazon Bedrock Knowledge Bases (replace updated files and sync again to refresh the vector store without retraining the model): https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-ingest.html

*This course prepares you for the AWS Certified AI Business Strategist exam. It is independent and is not
affiliated with, sponsored by or endorsed by Amazon Web Services.*
