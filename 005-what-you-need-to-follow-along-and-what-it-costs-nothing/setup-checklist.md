# Setup checklist

Lesson 5 · What you need to follow along, and what it costs: nothing

The exam itself asks for no hands-on work. AWS's exam guide says the target candidate needs no coding and no
hands-on AWS implementation experience, and it puts configuring, deploying and administering AWS services out of
scope. Following along is optional. It helps, because the exam's scenarios name real services, and they are easier
to judge once you have seen them work.

Plan details below were checked on AWS's pages on 27 November 2026. AWS changes its plans from time to time, so
check the pages listed at the end before you sign up.

## 1. Have these ready

- [ ] **A web browser.** Any current version of a mainstream browser.
- [ ] **A mailbox you can open during the sign-up.** Both sign-ups send a verification code to it.
- [ ] **A phone nearby.** AWS's documentation says the sign-up may check your phone. Ours did not.
- [ ] **Know that a card may be asked for.** AWS's documentation says it may ask for payment details and hold
      USD 1 (or the equivalent) for 3 to 5 days to verify the account. Our sign-up asked for no card.
- [ ] **A spreadsheet app, for later.** Any one will do, free ones included. A few later lessons fill in
      templates for the case company.

## 2. The two accounts and what each is for

| Account | Plan | What the course uses it for | Opened in |
|---|---|---|---|
| AWS account | Free plan | Amazon Bedrock with its guardrails and knowledge bases, and the tools that show and control cost (AWS Budgets, the Billing pages) | Lesson 6 |
| Amazon Quick | Free plan | An AI assistant for business users: chat, custom chat agents, actions, Flows, a personal Space | Lesson 9 |

- **One sign-in for both.** The AWS sign-up also creates an **AWS Builder ID**, a free personal profile. Amazon
  Quick's Free plan signs you in with the same Builder ID. Quick's Free plan does not need an AWS account.
- **The name.** The exam guide calls the product **Amazon Quick**. AWS's own pages may say **AWS Quick**. It is
  the same product.
- **What the AWS sign-up asked for in our run:** an e-mail address, a name, a code sent to that mailbox, a
  password, and contact details (country, address, phone). It offered no plan choice and gave the Free plan.
- **Your Region.** AWS chooses one Region for your account from the country in your contact address (US East
  (Ohio), Europe (Stockholm) or Asia Pacific (Sydney)), and you cannot change it later. That is expected.

## 3. AWS account plans at a glance

| | Free plan | Paid plan |
|---|---|---|
| Charges | None | You pay for usage beyond your credits |
| Credits | USD 100 at sign-up, and up to USD 100 more for completing activities | The same |
| Services | A selection of AWS services and features | All AWS services and features |
| How it ends | After six months, or when the credits are used up, whichever comes first, the account closes by itself | Stays open |
| Your work at the end | You have 90 days to upgrade to the Paid plan and keep it; after that, AWS deletes the account and its resources | Kept |

If AWS ever tells you your sign-up is not eligible for the Free plan, it places you on the Paid plan. In that case,
set the budget alert in lesson 8 before you do anything else.

## 4. Keep the bill at zero

- [ ] **Rule 1: Free plans only.** Both accounts stay on their Free plans for the whole course. Never choose
      "Upgrade plan" in the AWS account.
- [ ] **Know what upgrades an AWS Free plan by itself.** AWS lists these actions: joining AWS Organizations,
      setting up an AWS Control Tower landing zone, joining the AWS Partner Network, creating a Professional
      Services contract, enrolling in an Enterprise Agreement, buying an AWS Skill Builder Team subscription, or
      designating the account as HIPAA or SEC compliant. The course does none of these.
- [ ] **Rule 2: no Enterprise trial, no overage in Amazon Quick.** Quick's Free plan costs USD 0 for one user with
      1 GB of storage (no shared Spaces, no browser extensions). Its pricing page also offers a 30-day trial of the
      Enterprise plan, and at day 30 customers with an AWS account start being billed for it: do not start it.
      Free users can switch on paid overage in the account and billing settings: leave it off.
      Every new Quick account also starts with a 30-day Free Trial, which AWS's Quick documentation describes as
      30 days of Plus at no cost (checked 2026-11-27), so you will see a "Free Trial" with an end date at first:
      add no payment method and keep additional usage off (it is off until you switch it on).
- [ ] **Rule 3: a budget alert, then clean-up.** In lesson 8, before we build anything, set a cost budget with an
      e-mail alert. Every demo ends by deleting what it made, and a clean-up lesson at the end of the course
      removes whatever is left.
- [ ] **Write down your Free plan end date** once you can see it on the Billing page (lesson 7).

## 5. Where to check the plans yourself

- AWS Free plan and Paid plan: https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html
- AWS sign-up options: https://docs.aws.amazon.com/accounts/latest/reference/sign-up-for-aws.html
- AWS sign-up (new), what it asks for: https://docs.aws.amazon.com/accounts/latest/reference/sign-in-new.html
- AWS Builder ID: https://docs.aws.amazon.com/signin/latest/userguide/sign-in-aws_builder_id.html
- Amazon Quick pricing: https://aws.amazon.com/quick/pricing/
- AWS Certified AI Business Strategist exam guide: https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01.html
