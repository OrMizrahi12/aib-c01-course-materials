# Follow-along steps

Lesson 39 · Plan and control AI cost: Pricing Calculator, Cost Explorer, Savings Plans

What you need: a web browser for the estimate (no AWS account needed), and your AWS account on the Free plan from
lesson 6, with the budget from lesson 8, for the Cost Explorer and Budgets steps. Nothing in these steps costs
money. Screens change from time to time: if a label differs, look for the closest match.

What you keep at the end: nothing new. The estimate is deleted, the budget from lesson 8 stays, and AWS Cost
Explorer stays turned on (once opened, it can't be turned off; using it in the console is free).

## Part 1: an estimate before anything runs (AWS Pricing Calculator)

1. Open **calculator.aws**. The page says "Use public pricing calculator without signing in." Choose **Create
   estimate**.
2. In **Find Service**, type `bedrock`. On the **Amazon Bedrock** card, choose **Configure**.
3. **Description**: `Support assistant`. Type nothing personal here: it is the only free text on the page.
   **Choose a Region**: **US East (N. Virginia)** (choose it if another Region shows). Under **Amazon Bedrock**, turn
   on **Amazon** and turn off any other provider that is on (one is on by default).
4. Under **Amazon feature**: **Select your inference route**: **In-Region**. **Select your inference type**: **On
   Demand - Standard**. **Select Model**: **Amazon : Nova Pro**.
5. Under **Model Settings**, enter the four values:
   - **Average requests per minute**: `3` (the field takes whole numbers only)
   - **Hours per day at this rate**: `14`
   - **Average input tokens per request**: `3000`
   - **Average output tokens per request**: `400`

   Leave image input and prompt caching at **No**. Read **Total Monthly cost** at the bottom (278.21 USD when this
   lesson was made; prices change). Open **Show calculations** to see the working: input tokens and output tokens,
   each times its price.
6. Compare the tiers. Change **Select your inference type** to **On Demand - Priority**, then to **On Demand -
   Flex**. Each type keeps its own fields, so enter the four values again each time, and read the total.
   Optional: **Batch** asks for **Total Number of Records** instead of a rate: choose **Amazon : Nova Pro** again
   and enter `75600` records, `3000` input tokens and `400` output tokens per record. Open **Show calculations** and
   check which tokens it prices (when this lesson was made, it priced only the output tokens).
   Then go back to **On Demand - Standard**, choose **Amazon : Nova Pro** again and enter the four values again.
7. Choose **Save and view summary**. On **My Estimate**, read **Upfront cost**, **Monthly cost** and **Total 12
   months cost**. Do not press **Share**: it saves the estimate on AWS's servers and makes a public link. Do not
   **Export** either. Leave this tab open if you want to delete the estimate at the end with the lesson (step 12).

## Part 2: read what you really spend (AWS Cost Explorer, your account)

8. Sign in to your AWS account. In the console, select the search box at the top, type `cost explorer` and press
   **Enter**. Cost Explorer opens on its report; opening it the first time turns it on. On a new account every
   figure shows "-" and the graph says "Data unavailable": AWS prepares the current month's data in about a day.
   Leave the API and hourly settings alone: both cost money.
9. The next day, search `cost explorer` again and press **Enter**. The report opens on the last six full months,
   which leave out this month. Open **Date Range**, scroll down in it to **Auto-select range (Relative)**, choose
   **Month to Date**, then **Apply**. Read **Total cost**, **Average monthly cost** and **Service count** (on a Free
   plan account that runs nothing, the costs read $0.00; a few services may show up at zero). Change
   **Granularity** to **Daily**, then back to **Monthly**; never choose **Hourly**. Leave **Group by: Dimension** on
   **Service**, and scroll to **Cost and usage breakdown**: one row per service. Nothing is saved: the range is not
   kept as a report.

## Part 3: the controls you already have, and the one you can't buy yet

10. Search `budgets` and press **Enter**. **My Zero-Spend Budget** from lesson 8 is listed (Budget $1.00, Amount
    used $0.00 on an account that spends nothing). Read the line above it: "Budgets don't set hard spend limits."
    Leave the budget as it is: it stays for the whole course.
11. Read AWS's page **"What are Savings Plans?"** (docs.aws.amazon.com, Savings Plans User Guide): a commitment to
    a set amount of compute an hour for one or three years, in exchange for lower rates. Then the note on
    **"Choosing a plan"** (AWS Billing User Guide): free account plans don't include Savings Plans. Nothing to buy.

## Clean-up

12. Back in the calculator tab, on **My Estimate**, tick the **Amazon Bedrock** row, choose **Delete**, then
    **Delete** in the dialog. The table reads "Empty Estimate" and the summary goes back to 0.00 USD. If you closed
    the tab earlier, the estimate is already gone: it was never shared, so it was never saved anywhere.

## Check yourself

- Why did the Standard estimate come out so far below the plan's running cost line? What does the estimate count,
  and what does it leave out?
- The bill doubled and nobody noticed for a month: which control answers that?
- A weekly job summarizes thousands of documents at on-demand rates, and nobody reads the results until Monday:
  which control?
- When is a commitment the right control, and why not before?
