# Cost plan

Lesson 39 · Plan and control AI cost: Pricing Calculator, Cost Explorer, Savings Plans

A one-page plan for the running cost of one AI initiative: what you assume, what the estimate says, what it leaves
out, and the controls that keep the bill where you planned it. Fill in the blank template for your own initiative.
The worked example below it is Lindmoor's support assistant, as priced in the lesson.

## The rule in one line

**Estimate before, read after, and name the overspend before you pick its control.**

## The four controls

| Control | The overspend it answers | What it does | Fits when |
|---|---|---|---|
| **Budget alert** (AWS Budgets) | Spend nobody noticed | Warns when spending passes a limit; stops nothing | Always, from day one |
| **Tier choice** (Amazon Bedrock: Standard, Priority, Flex) | Paying for speed you don't need | Prices each request by how fast it must be served | You know how fast answers must be |
| **Batch** (batch inference) | Big jobs run at on-demand rates | About half the on-demand price for select models; results come later | The work can wait |
| **Commitment** (Savings Plans; Bedrock's Reserved tier) | Steady use paid at on-demand rates | A lower rate in exchange for a fixed commitment | Use is steady and proven |

Two tools sit around the four. **AWS Pricing Calculator** estimates the cost before anything runs. **AWS Cost
Explorer** shows what was really spent, by month, day or service, so it tells you which overspend you have.

Points to remember:

- A budget warns; it switches nothing off. AWS says it on the Budgets page: "Budgets don't set hard spend limits."
- Savings Plans cover compute such as Amazon EC2 (with AWS Fargate and AWS Lambda) and Amazon SageMaker AI
  machines. They don't cover Amazon Bedrock's tokens: Bedrock's own way to commit is its Reserved tier.
- Free account plans don't include Savings Plans. Commit only after Cost Explorer shows steady use.
- An estimate counts only what you type into it. AWS's own note: it "provides only an estimate of your AWS fees",
  and "your actual fees depend on a variety of factors, including your actual usage of AWS services."

---

## Template (fill in for your initiative)

**Initiative:** ______________________ **Owner of the running cost:** ______________________

### 1. The inputs (every one is an assumption: write where it comes from)

| Input | Value | Where it comes from |
|---|---|---|
| Volume a year (contacts, documents, cases ...) | | |
| Requests to the model per item | | |
| Requests a month (as the calculator counts them) | | |
| Average input tokens per request | | |
| Average output tokens per request | | |
| Service, Region, model | | |

### 2. The tier choice

Which inference type, and why? (Standard for everyday answers; Priority only where seconds matter to the person
waiting; Flex or batch for work that can wait.)

______________________________________________________________________________

### 3. The figures

| Figure | Value |
|---|---|
| Monthly cost (the estimate) | |
| Total 12 months cost | |
| Cost per request (monthly cost ÷ requests a month) | |
| The plan's line for this cost | |
| The estimate as a share of the plan's line | |

### 4. What the estimate leaves out

List what the estimate does not count (other services, people, monitoring, more requests per item, longer
passages, a larger model) and what you will do about the gap.

______________________________________________________________________________

### 5. The controls

| Control | Set? | Detail (amount, who gets the alert, when it is read) |
|---|---|---|
| Budget alert | | |
| Tier choice | | |
| Batch for work that can wait | | |
| Commitment (only once use is steady) | | |
| Cost Explorer, read every month against the estimate | | |

---

## Worked example: Lindmoor's support assistant

The assistant helps service staff answer customers' questions about returns, refunds, products and warranties. It
runs on Amazon Bedrock with a knowledge base of the company's documents. Only the model's own use is estimated here.

### 1. The inputs

| Input | Value | Where it comes from |
|---|---|---|
| Volume a year | about 900,000 contacts in scope | the business case |
| Requests to the model per item | 1 question per contact | an estimating assumption |
| Requests a month | 75,600 (3 a minute × 60 × 14 hours × 30 days) | the calculator counts 30-day months and whole requests a minute |
| Average input tokens per request | 3,000 | an assumption: the question plus the passages the knowledge base finds |
| Average output tokens per request | 400 | an assumption: a drafted answer with its source |
| Service, Region, model | Amazon Bedrock, US East (N. Virginia), In-Region, Amazon Nova Pro | an estimating choice: the calculator offers this model in all four inference types; it is not a decision about which model to use |

### 2. The tier choice

On Demand - Standard. Service staff use the answers while a customer waits, so the answers can't wait like Flex or
batch work; Priority's premium buys speed nobody has shown is needed.

What the other types gave for the same inputs (AWS Pricing Calculator, November 2026; prices change, so check on
the day):

| Inference type | Monthly cost |
|---|---|
| On Demand - Standard | 278.21 USD |
| On Demand - Priority | 486.86 USD (75 % more) |
| On Demand - Flex | 139.10 USD (half) |
| Batch | the calculator showed 48.38 USD, but its working priced only the output tokens; with the input at batch's half price too, about 139.10 USD |

### 3. The figures

| Figure | Value |
|---|---|
| Monthly cost (the estimate) | 278.21 USD |
| Total 12 months cost | 3,338.52 USD (about $3,340) |
| Cost per request | about $0.0037, a third of a cent a question |
| The plan's line for this cost | about $70,000 a year, for the model's use and the knowledge base |
| The estimate as a share of the plan's line | about 5 % |

### 4. What the estimate leaves out

The estimate counts only the model's tokens at these assumed volumes. The knowledge base is billed through other
services and is not in it; more questions a contact, longer passages or a larger model would raise it. The model's
own tokens turn out to be a small part of the running cost. **Decision:** the plan keeps its $70,000 line until the
pilot's real use is read in Cost Explorer, and the gap goes into the business case as a note.

### 5. The controls

**Standard tier, a monthly budget, Cost Explorer read monthly, no commitment before steady use.**

| Control | Set? | Detail |
|---|---|---|
| Budget alert | Yes, once it runs | a monthly cost budget sized from the estimate, its alert to the people who watch the assistant's cost |
| Tier choice | Yes | On Demand - Standard |
| Batch for work that can wait | Not for live answers | batch suits a backlog that waits for review, such as drafting product descriptions, if that work is built on Amazon Bedrock |
| Commitment | No, not before steady use | a Savings Plan would not cover Bedrock's tokens anyway; a commitment fits steady machine use later, such as a forecasting model on SageMaker AI once its weekly runs are steady |
| Cost Explorer, read every month | Yes | against this estimate; the monthly review of the cost to serve starts from it |

What makes this cost rise? More questions, because the model is paid per use.
