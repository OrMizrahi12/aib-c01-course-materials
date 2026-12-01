# Domain 1 cheat sheet

AI Fundamentals and Literacy · Lesson 25 · 24 % of the exam · 3 tasks, 13 skills · Checked 1 December 2026

**How the tasks connect.** Core concepts (1.1) name the AI layer, how models learn and answer, and why data and shared
terms matter. Solution types (1.2) pick the simplest tool that works, set agent limits, watch for drift, and bring
shadow AI into a register. Generative AI (1.3) turns foundation models into dependable work through prompts, context
planning, retrieval, and the right AWS service.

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

## Lists worth knowing by heart

- **Nested layers (10):** artificial intelligence (umbrella), machine learning (learns patterns to predict), generative AI (creates new content on foundation models).
- **Training vs. inference (11):** training turns history into a model (paid per run); inference runs that model on a new case (paid per use, never alters the model).
- **Bedrock new-account block (12):** Operation not allowed can appear even at default Service Quotas; file a free Account and billing support case and practice live in Amazon Quick (Free plan) while the account ages.
- **Data quality checks (13):** accuracy, completeness, consistency, timeliness, representativeness.
- **Global standards (14):** ISO/IEC 23053 describes ML-based AI systems in common terminology; ISO/IEC 42001 sets auditable requirements for an AI management system.
- **Solution-type ladder (15):** rule-based automation (deterministic), machine learning (probabilistic), generative AI (language), AI agent (multi-step tools); mix rules and AI in a hybrid solution.
- **Four signs a rule has run out (15):** too many factors, language, moving patterns, judgment at scale.
- **Agent capabilities (16, 17):** autonomy, tool use, agent-to-agent communication, orchestration; set permitted tools, limits, and hand-over before launch.
- **Drift and monitoring (18):** data drift (inputs shift) and concept drift (drivers change); budget baseline monitoring, an error threshold, an owner, and tested retraining.
- **Shadow AI classes (19):** take stock without blame, then sort into approved, under evaluation (with a decision date), or blocked (with a safe alternative).
- **Prompt engineering (20):** five parts (role, context, task, constraints, output format), judged on three checks (true to facts, brand voice, fits the page); sharpen with few-shot examples and developer system prompts.
- **Context-window layers (21):** instructions, conversation history, attached documents, current question, room for the reply; Nova Lite lists 300K max input tokens; a tight output limit cuts replies mid-sentence.
- **Model adaptation ladder (22):** better prompt, then RAG (current facts with citations), then fine-tuning (consistent style or structure), then a custom model from scratch only as a last resort.
- **Knowledge bases on AWS (23):** private Amazon S3 bucket, Titan Text Embeddings V2, Amazon S3 Vectors; sync indexes passages without training the model; verify every citation (see lessons 17 and 61 for live cited answers in Amazon Quick while a new Bedrock account ages).
- **Three AWS AI services (24):** Amazon Quick (business users, seat-based), Amazon Bedrock (developers on ready models, consumption-based per token), Amazon SageMaker AI (ML team on custom models, instance-based per compute hour).

**How to use this page with lesson 26:** sit the Domain 1 decision drill in lesson 26 cold first. Every question you miss points to one skill in the table above, and that row sends you straight back to its lesson.
