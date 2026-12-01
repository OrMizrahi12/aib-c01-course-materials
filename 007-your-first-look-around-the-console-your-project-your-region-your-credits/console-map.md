# Console map

Lesson 7 · Your first look around: the console, your project, your Region, your credits

Use this map to find your way around a new AWS account on the Free plan. Follow the steps in order with your own
account open. Your account shows its own numbers: your project's name, your Region, your days left and your dates
will differ from the ones in the lesson. Nothing in this lesson creates anything, so there is nothing to delete.

## Where to find what

| You want to know | Where to look |
|---|---|
| Which project you are in | The account menu (top right, your project's name), and the title of Console Home |
| Credits left and days left | Account menu > Free plan status; AWS Settings > Projects > Overview; Console Home > Cost and usage |
| What is left of each credit, and when it expires | AWS Settings > Billing > Credits |
| Whether anything is costing you money | AWS Settings > Billing > Amount due (this is where a bill would appear) |
| Cost per project, this month | AWS Settings > Billing > Cost by project |
| Your Region | AWS Settings > Projects > Additional info |
| How to earn more credits | Console Home > Explore AWS > Filter > Earn AWS credits |
| A service | The search box at the top, or the services menu (the grid button) |

## Follow along

- [ ] **1. Sign in to the AWS console.** It opens on **Console Home** for your project; the project's name is in
      the page title. AWS chose that name when it made your account (you can rename the project later).
- [ ] **2. Read the top bar, left to right.** The AWS assistant, the services menu (grid button), the search box,
      notifications, help, and the account menu with your project's name. The bar is the same on every console
      page.
- [ ] **3. Search for a service.** Click the search box and type a service name, for example *bedrock*, then
      *billing*. Read the results without opening any. A small lock with "Access to this service is not supported"
      means your account cannot open that service as it is set up now. Clear the box and press **Escape**.
- [ ] **4. Browse by category.** Click the grid button. Services are listed by category: **Machine Learning** holds
      the AI services, **Cloud Financial Management** holds the cost tools (lesson 8 uses one of them). Press
      **Escape** to close the menu.
- [ ] **5. Open the account menu** (your project's name, top right). Under **Free plan status** you see credits
      remaining and days remaining. The Free plan ends when either runs out, whichever comes first. Press
      **Escape**.
- [ ] **6. Press Manage projects** on Console Home. **AWS Settings** opens in a new tab on **Projects** (it can take
      several seconds). Read the overview: your projects, your team members, days remaining and credits remaining.
      Below, your project and its status, **Active**.
- [ ] **7. Leave "Activate advanced features" alone.** AWS's documentation says activities stop earning credits
      once advanced features are activated.
- [ ] **8. Find your Region** (optional): on the Projects page, expand **Additional info**. That panel also shows
      your AWS account number: keep it out of screenshots and screen shares.
- [ ] **9. Click the credits amount** on the Projects page. The **Credits** page shows the total remaining, the total
      used and each credit with its expiration date. Estimated amounts update about once every 24 hours.
- [ ] **10. Click Billing** in the left navigation of AWS Settings. Read **Amount due** (this is where a bill would
      appear; on the Free plan there are no charges), the **Current plan**, and **Cost by project**.
- [ ] **11. Back on Console Home, scroll to Cost and usage.** Credits remaining, days remaining, this month's cost
      and the month-end forecast.
- [ ] **12. Scroll to Explore AWS**, open its **Filter** and choose **Earn AWS credits**. Look at the list only: do
      not start an activity yet (lesson 8 does the budget one).

Clean-up: nothing to delete. You may leave the Explore AWS filter on Earn AWS credits.

## The numbers, and what they mean

- **Credits:** USD 100 at sign-up. Usage is counted against them before anything is billed.
- **Days remaining:** the Free plan lasts six months from sign-up, or until the credits are used up, whichever comes
  first. Then the account closes by itself; AWS keeps your content for 90 days, during which you can upgrade to the
  Paid plan to keep it.
- **Credit expiration date:** the credit itself may carry a later date (in the lesson, one year after sign-up). On
  the Free plan the plan's own end date comes first, so that is the date to watch.
- **Amount due:** what a bill would ask you to pay now. On the Free plan it stays at zero.
- **Earn AWS credits:** six activities, USD 20 each, up to USD 100 more in all:

| Activity | Uses some of your credits (AWS's note) |
|---|---|
| Create a web app using AWS Lambda | Yes |
| Use a foundation model in the Amazon Bedrock playground | Yes |
| Create an Aurora or RDS database | Yes |
| Create your first Amazon DynamoDB table | Yes |
| Set up a cost budget using AWS Budgets | No note |
| Launch an instance using EC2 | Yes |

  You cannot earn credits from activities after you activate advanced features, join AWS Organizations or set up an
  AWS Control Tower landing zone.

## Your Region

Your project lives in one Region, picked from the country in your contact address when the account was made:

| Region | Code | Contact address in |
|---|---|---|
| US East (Ohio) | us-east-2 | the Americas |
| Europe (Stockholm) | eu-north-1 | Europe, the Middle East and Africa |
| Asia Pacific (Sydney) | ap-southeast-2 | Asia and the Pacific |

AWS publishes the full list of countries for each Region (sources below). Changing your contact details later does
not change the Region.

## Sources (checked on 27 November 2026)

- Choosing a plan: https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html
- Earning additional credits: https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans-activities.html
- Tracking your AWS Free Tier usage: https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/tracking-free-tier-usage.html
- AWS Regions for your projects: https://docs.aws.amazon.com/accounts/latest/reference/project-regions.html
