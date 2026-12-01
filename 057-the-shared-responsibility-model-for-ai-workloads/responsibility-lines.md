# Lesson 57 · Who answers for what: one line per AI tool

## The model: five layers of an AI workload

| Layer | What it holds | Who holds it |
|---|---|---|
| 5. Who uses it, and for what | Access, use, your people's training | Always you |
| 4. Your data | What goes in, and the rules for it | Always you |
| 3. The application | What is built around the model | Depends on how you source it |
| 2. The model | Who trains, hosts and updates it | Depends on how you source it |
| 1. Facilities, hardware, network | Where everything runs | The cloud provider (on AWS: AWS) |

The line between the provider and you moves only in layers 2 and 3. Layers 4 and 5 never move: whatever you buy or
build on, your data and who uses it stay yours. A provider's certifications and audits cover the provider's part,
never your use of the system.

## Lindmoor Home's three routes (the course's fictional company)

| Tool | Scope | What the provider or vendor holds | What stays Lindmoor's, and who answers |
|---|---|---|---|
| Meeting notes, bought per seat | 2 (Buy) | The vendor runs the cloud, the model and the application | What goes in (no confidential meetings) and who uses it (seats, consent to record); the contract: where recordings are kept, no training on them. Vendor security review: Grace Oduya. Owner: Priya Raman |
| Support assistant on Amazon Bedrock | 3 (Build) | AWS runs its cloud and hosts the model; the service encrypts data in transit and at rest | The assistant and its knowledge base; the documents (owner Jordan Blake; the content owner keeps them current); who may ask what (Grace Oduya); the encryption choices; staff training (Daniel Cho) |
| Demand forecast on Amazon SageMaker AI, with a partner | Outside the matrix (not generative AI); a model of its own | AWS runs its cloud and the managed platform | The model and every retrained version (signed off by Alan Whitford); the forecast in the planners' orders; seven years of sales data; the planners who use it. The partner works under a contract that says who owns the model and the data |

No line says "the provider handles the security".

## Your lines

| Tool | Scope (1-5, or outside) | What the provider or vendor holds | What stays yours | Who answers (a name) |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |
| | | | | |

## Quick check
For each line, ask: if the provider did everything perfectly, what would still be left for us? That is your part.
