# AWS services one-pager: Amazon Quick, Amazon Bedrock, Amazon SageMaker AI

Lesson 24 · Domain 1 · Task 1.3

Three AWS services that often get mixed up, each with its own job. The exam asks about them at a strategic level:
what each is for, who uses it, how it is priced and when to choose it. It never asks you to set one up.

Pages and prices were checked on 27 November 2026. AWS updates these pages often, so a heading or a price may have
changed by the time you read this.

## At a glance

|  | Amazon Quick | Amazon Bedrock | Amazon SageMaker AI |
|---|---|---|---|
| **In one line** | A ready assistant | Build on ready models | Your own models |
| **Who uses it** | Business users, no code | Your developers | Your machine learning team |
| **For what** | Everyday work: chat, research, documents | Generative AI in your own apps | Train, tune and host models |
| **How it's priced** | Per user, per month | Per use: tokens in and out | Per hour of the compute you pick |
| **The exam's word** | Seat-based | Consumption-based | Instance-based |
| **What your team runs** | Nothing to build | The app, its data and prompts | The model itself |

All three are **managed services**: AWS runs the machines underneath. What changes is how much of the work stays
with your team. Many organizations use more than one of them.

A **token** is a small piece of text, often part of a word, that a model reads or writes. An **instance** is a
machine of a size you choose. A model's **weights** hold what it learned in training.

## Which one? Most managed option first

AWS's advice: begin with the most managed option that meets your requirements, and move toward more control only
when a specific requirement calls for it. Go down the ladder and stop at the first "yes".

1. **Will people use a ready assistant as it is?** Yes: **Amazon Quick**. Adopt it; no developers needed.
2. **Is it generative AI inside your own app or process?** Yes: **Amazon Bedrock**. Build on ready foundation
   models, fitted to your business with prompts, a knowledge base or fine-tuning (lesson 22).
3. **Does it need a model of your own?** Yes: **Amazon SageMaker AI**. Your team trains and runs it; AWS runs the
   machines.
4. **None of these fits?** Rethink the need. It may not need AI at all (lessons 15 and 28).

Each rung down keeps more of the work, the skills and the cost with your team.

## When is a model of your own justified?

For generative work, a ready model adapted with a better prompt, a knowledge base or fine-tuning is nearly always
enough. A model of your own earns its place when all three hold:

- [ ] The job is a **prediction from your own data** that no ready model makes (a forecast, a score).
- [ ] You need **control of the model itself**: its weights, how it is trained and where it runs.
- [ ] The **value pays for the team** that has to build and run it.

## Applied to the case company

Lindmoor Home is the course's fictional retailer.

| Request | Where it stops | Why |
|---|---|---|
| Support assistant for service staff | Amazon Bedrock | Lives inside Lindmoor's own contact center (later its website), built by the technical team; answers from the policy documents through a knowledge base; no training, paid per use |
| Demand forecast by product, store and week | Amazon SageMaker AI | A prediction from seven years of Lindmoor's own sales in 140 stores, which no ready model has; worth about $12 million a year from year two. Who builds it is decided in lesson 31 |
| Help with everyday work for a team at headquarters (an illustration) | Amazon Quick | People use a ready assistant as it is, priced per seat; anyone can try it on the Free plan |

## Follow along (about 10 minutes, no account needed)

Signed out, in any browser:

1. [ ] Open **aws.amazon.com/quick**. AWS's pages call the product "AWS Quick"; the exam calls it Amazon Quick.
       Read the heading, then scroll past "Go from chat to deliverable" and "Build the app your team needs" to the
       plans: Free $0, Plus $20 and Max $100 per user per month, billed annually ($25 and $125 billed monthly).
2. [ ] Open **aws.amazon.com/bedrock**. Read the heading, scroll to "Capabilities", read "Model choice", then select
       the **Customization** tab: Knowledge Bases, Bedrock Data Automation, prompt engineering and fine-tuning.
3. [ ] Open **aws.amazon.com/sagemaker/ai**. Read the heading, scroll to "Common questions" and open
       **Who is SageMaker AI best for?** and **When should I use SageMaker AI vs. Amazon Bedrock?**
4. [ ] Open **aws.amazon.com/sagemaker/ai/pricing**. Read "Pricing overview", then under "On-demand pricing" select
       **Training**: you pay for the instance type you choose, by the hour (the table shows one AWS Region's prices
       by default).

If a chat or sales bubble appears on an AWS page, close it or ignore it. Nothing on these pages needs an account,
and there is nothing to delete afterwards.

## Check yourself

- Which of the three would you pay for per person, the same whether they use it a little or a lot, up to what the
  seat includes? (Amazon Quick: a seat.)
- A team wants generative AI inside its own customer app, built by its developers, on its own documents. Which
  rung? (Amazon Bedrock, with a knowledge base.)
- A finance team with no developers wants help turning a pile of spreadsheets into its weekly report. Which rung?
  (Amazon Quick.)
