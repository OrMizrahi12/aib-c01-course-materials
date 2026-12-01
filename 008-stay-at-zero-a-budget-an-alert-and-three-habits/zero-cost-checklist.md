# Zero-cost checklist

Lesson 8 · Stay at zero: a budget, an alert and three habits

Use this checklist with your own AWS account open, on the Free plan from lesson 6. Your account shows its own
numbers and dates. In this lesson you create **one thing, a cost budget, and you keep it**: it stays on your
account for the whole course. Lesson 100 shows how to delete it, together with everything else, when you decide to
close your account or move it to a paid plan.

## What a budget does, and what it doesn't

- **AWS Budgets** compares your account's costs with a limit you set and e-mails you when they pass it.
- **It warns; it does not stop anything.** AWS says it plainly on the Budgets page: "Budgets don't set hard spend
  limits." Acting on the e-mail is up to you.
- **It is not instant.** AWS refreshes budget information up to three times a day, and there can be a further delay
  between using a resource and seeing its cost. The e-mail can arrive hours after the spending starts.
- **It costs nothing.** Budgets and their e-mail alerts are free. (Budget *reports* and more than two budgets with
  *actions* do cost money; this checklist uses neither.)
- **Why on a Free plan?** The Free plan never charges you: usage comes out of your credits. But a Free plan can
  become a paid one, and AWS upgrades it by itself in some cases (for example, if the account joins AWS
  Organizations). From then on, charges are real, and the budget is already watching. Setting it up also earns
  USD 20 in credits.

## Follow along

- [ ] **1. Sign in to the AWS console.** It opens on **Console Home**.
- [ ] **2. Search for the tool.** Click the search box at the top, type `budgets` and press **Enter**. The first
      result is **Budgets**, a feature of Billing and Cost Management. The Budgets page opens; the list says
      **No budgets**.
- [ ] **3. Press Create budget.**
- [ ] **4. Keep Use a template (simplified)** and the template **Zero spend budget**. Both are selected already.
      (The other template, Monthly cost budget, waits for an amount you choose. On the Free plan, any real charge
      at all is worth knowing about, so zero spend is the one to use.)
- [ ] **5. Keep the budget name** AWS suggests, **My Zero-Spend Budget**, or type your own.
- [ ] **6. Type your e-mail address in Email recipients**: an address you read every day. You can add up to 10,
      separated by commas.
- [ ] **7. Read the two lines under it:** the scope ("All AWS services are in scope in this budget.") and the
      promise ("You will be notified via email when any spend above $0.01 is incurred.").
- [ ] **8. Press Create budget.** A green banner confirms it. In the list: your budget, **Thresholds OK**,
      **Budget $1.00**. Amount used may show only a dash at first.
- [ ] **9. Find the verification e-mail.** Right after you create the budget, AWS sends **one verification e-mail**
      to each new address. Its subject reads "Verify [your address] for AWS accountId [your account number]", and
      it comes from an `@aws.com` address. **Look in Spam** if it isn't in your inbox: when we did this, the message
      landed in Spam. In Gmail, a message in Spam has its button switched off: mark it **Not spam** first.
- [ ] **10. Resend it if it expired.** The message expires after **12 hours**. If it has expired, or never came:
      in AWS Budgets, open your budget (click its name), scroll to **Email verification**, and press **Resend
      verification** next to your address. AWS confirms: "Verification email sent to 1 recipient."
- [ ] **11. Press Verify email** in the message, while you are signed in to the same AWS account. A new tab
      confirms: "Your email has been verified."
- [ ] **12. Check that it worked.** Back on the budget's page, reload it. Under **Alerts**, **Email verification**
      reads "1/1 email verified", and in the **Email verification** table your address shows **Verified**. Until
      then it shows **Pending**, and **no budget alert reaches you**. (The page says why: "Recipients added on or
      after September 30, 2026 must verify their address before they can receive budget alerts.") If the table
      already shows Verified, there is nothing to do.
- [ ] **13. Check your usage against the Free plan.** Search `free tier` and press **Enter** (press **Escape** if
      the search panel stays open). Read the banner and the **Summary**: service offers in use, offers at or above
      their limits, and the credit balance that any usage above the free limits comes out of.
- [ ] **14. Collect the reward.** Within minutes the credits rise by USD 20 (AWS says new credits can take up to
      ten minutes to appear). Check it on **Console Home > Cost and usage**, or in **AWS Settings > Billing**:
      click the **Credits remaining** amount. The **Credits** page lists the new credit, "Explore AWS: Set up a cost
      budget using AWS Budgets", USD 20.
- [ ] **15. Keep the budget.** Do not delete it during the course.

Clean-up: none in this lesson. The budget stays on purpose.

## Three habits

| Habit | What it means | Why |
|---|---|---|
| **One Region** | Create everything in your project's Region (AWS Settings > Projects > Additional info shows it) | Everything you create lives in a Region. Keep to one and you always know where to look for it |
| **Delete what you finish with** | Every follow-along in this course ends with a clean-up checklist: run it every time | Anything left running keeps drawing on your credits |
| **Look every week** | Credits remaining, days remaining and this month's cost: the account menu (top right), Console Home > Cost and usage, or AWS Settings > Billing | Two minutes a week, and nothing takes you by surprise |

## Your weekly look

| Date | Credits remaining | Days remaining | This month's cost | Anything running you don't need? |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |
| | | | | |

## E-mails AWS sends you anyway

On the Free plan, AWS also e-mails you on its own: when 50 %, 25 % and 10 % of your credits remain, and when 15, 7
and 2 days are left in the six-month plan (AWS's "Control your AWS costs" tutorial). AWS Free Tier usage alerts
also e-mail the account's own address when a service passes 85 % of its free limit. The zero spend budget comes on
top of these, at the address you chose.

## Sources (checked on 2026-11-27)

- AWS Cost Management guide, "Using a budget template (simplified)":
  https://docs.aws.amazon.com/cost-management/latest/userguide/budget-templates.html
- "Managing your costs with AWS Budgets" (updates up to three times a day; the delay before a notification):
  https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html
- "Best practices for AWS Budgets" (up to 10 e-mail addresses per alert):
  https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-best-practices.html
- "Adding email recipients to a budget notification" (verification):
  https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-email-recipients.html
- The AWS Budgets console and the verification e-mail itself, as seen on 2026-11-28 (the statuses Pending and
  Verified, Resend verification, the 12-hour expiry)
- AWS Budgets pricing: https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/
- "Choosing a plan" (the Free plan, automatic upgrade):
  https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html
- "Earning additional credits": https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans-activities.html
- "Tracking your AWS Free Tier usage":
  https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/tracking-free-tier-usage.html
- "Control your AWS costs" tutorial (credit and plan-end e-mails; credits can take up to ten minutes to appear):
  https://docs.aws.amazon.com/hands-on/latest/control-your-costs-free-tier-budgets/control-your-costs-free-tier-budgets.html
