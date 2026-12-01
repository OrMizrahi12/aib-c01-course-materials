# AI pricing one-pager: consumption, instance and seat

Lesson 38 · Domain 2 · Task 2.2

AI services on AWS are priced in three shapes, and the exam names all three. This page shows what each one counts,
what makes each bill grow, and how to match a price to the way something will be used. It is about the shape of a
price, so it lists no prices to remember.

The pages were checked on 28 November 2026. AWS changes its prices, tiers and plans often: always read the pricing
page on the day you need a number.

## The three shapes side by side

|  | Consumption-based | Instance-based | Seat-based |
|---|---|---|---|
| **Example on AWS** | Amazon Bedrock | Amazon SageMaker AI | Amazon Quick |
| **You pay** | Per use: tokens in and out | Per hour of the compute you pick | Per user, per month |
| **It grows with** | More questions, longer answers | Bigger machines, more hours | More people with access |
| **In an idle month** | Little or nothing | Every hour it's left on | Every seat, still |
| **Fits use that is** | Uneven or hard to predict | Steady and heavy, or your own model | Daily, by known people |

The trade-off: consumption is cheap when things are quiet and can surprise you when use jumps. Instance and seat
prices are predictable, and they keep costing when nobody uses them.

A **token** is a small piece of text, often part of a word, that a model reads or writes. **Input** tokens are
everything sent to the model: the question, plus any passages a knowledge base found for it. **Output** tokens are
what the model writes back, and they are priced higher. An **instance** is a machine of a size you choose.

## The label describes how you are billed

The three services each have a main shape, and each also offers another:

- **Amazon Bedrock** charges per token on its Standard, Priority and Flex service tiers (the same tokens at a
  standard rate, a premium rate for faster answers, or a discounted rate for work that can wait), and batch work
  costs less for some models. Its **Reserved** tier is different: you book capacity for one or three months at a
  fixed price, billed monthly, used or not.
- **Amazon SageMaker AI** charges for the instance you choose, by how long it runs. Its **Serverless Inference**
  option bills by use instead, for traffic that is quiet for stretches.
- **Amazon Quick**'s plans for organizations charge per user per month, plus a fixed fee for each account. Each
  seat includes an allowance of **agent hours** (Quick's unit for the time its AI features spend working), and use
  beyond it is billed per agent hour.

In AWS Marketplace (lesson 32) the same three shapes have other names: usage-based pricing is consumption-based,
contracts per seat are seat-based, and machine images by the hour are instance-based.

## Three questions to ask of any AI price

1. **What does this bill count?** Tokens, machine hours or people?
2. **What makes it grow?** More questions, more hours, or more people?
3. **What does an idle month cost?** Little or nothing, every hour left on, or every seat?

## Applied to the case company

Lindmoor Home is the course's fictional retailer. Its draft business case has three yearly running costs.

| Initiative | Running cost a year | Shape | What makes the bill grow |
|---|---|---|---|
| Support assistant (Amazon Bedrock with a knowledge base) | About $190,000, of which model use and the knowledge base about $70,000 | Consumption | The model's share grows with every question service staff ask; the content owner and monitoring in the rest do not |
| Demand forecasting (a model of Lindmoor's own, run once a week) | About $350,000 once live, including monitoring, retraining and review | Instance | Machine size and hours, however many planners read the forecast |
| Meeting notes (a bought product) | $20 a seat a month: about $158,000 at 660 seats | Seat | The number of seats, used or not |

The twist: the same support job, bought as the contact-center vendor's add-on at $45 a seat a month, would be a seat
bill of about $130,000 a year for 240 seats, growing with headcount. The shape comes with how a thing is sold.

## Follow along: read the four pages yourself

You need no account for this: the pages are public, and nothing is created, so there is nothing to delete.

- [ ] Open aws.amazon.com/bedrock/pricing. Under Model Pricing, read the first three sentences, then pick the
      provider "Amazon". Scroll to "Pricing for Understanding Models": the tables "Standard Tier", "Priority Tier"
      and "Flex Tier" each have a row "Amazon Nova 2 Lite" with a "Price per 1M input tokens" and a "Price per 1M
      output tokens": the same tokens, three rates. (The tables can take a few seconds to fill in, and the Region
      picker may show another Region.)
- [ ] Open aws.amazon.com/bedrock/service-tiers. Select the tabs Standard, Priority, Flex and Reserved and read
      each tier's "Pricing:" line. Which one stops counting tokens?
- [ ] Open aws.amazon.com/sagemaker/ai/pricing. Under "On-demand pricing", select "Batch Transform", then
      "Serverless Inference". Near the end, under "Pricing examples", open #15 and #12 and count the machine hours
      in each.
- [ ] Open aws.amazon.com/quick/pricing. Read the plans for organizations (a price per user per month plus a fee
      per account, and the agent hours each includes), then open "What are agent hours?" and "What happens if I go
      over my monthly entitlement?".

If a chat or sales bubble appears on an AWS page, you can ignore it or close it.

## Check yourself

1. A team's AI use doubles in the busiest month of the year. Which of the three shapes moves with it?
2. A model must answer around the clock under a steady, heavy load. Which shape fits, and what does a quiet hour
   cost?
3. Why can the same job come with two different price shapes?

Answers: 1. Consumption: it is billed per use. 2. Instance: machines priced by the hour, and a quiet hour costs the
same as a busy one. 3. The shape comes with how the thing is sold (per use, per machine hour or per seat), not with
the AI inside it.
