# Account opening guide

Lesson 6 · Open your AWS account on the Free plan, step by step

This guide follows the sign-up shown in the lesson, screen by screen. The steps and the documentation quoted here
were checked on 27 November 2026. AWS changes its sign-up from time to time: if a screen looks different, follow
what it asks and use the notes in part 3.

## 1. Before you start

- [ ] A current web browser.
- [ ] A mailbox you can open right now. AWS sends a code to it, and the code expires in 30 minutes.
- [ ] Your real contact details: country, address and phone number. The country decides where AWS places your
      project (part 4), and that cannot be changed later.
- [ ] A password you will keep (rules in step 6).
- [ ] Be ready for a card request. Our sign-up asked for none, but AWS's documentation says it might (part 3).

## 2. Step by step

- [ ] **1. Open AWS's home page.** In a new browser tab, type `aws.amazon.com` and press Enter. A chat bubble may
      offer to connect you with sales: you can ignore it.
- [ ] **2. Create account.** Choose **Create account** at the top right. The **Sign up for AWS** page opens in a
      new tab.
- [ ] **3. Read the offer.** The box at the top says what new customers get: up to USD 200 in credits for most new
      customers (USD 100 to start, up to USD 100 more for completing activities) and select services free for up to
      6 months.
- [ ] **4. Your e-mail.** Type your e-mail address in **Email** and choose **Continue with email**. (You can
      instead sign up with a login you already have: Google, GitHub, Apple or Amazon. If you are already signed
      in to Google in this browser, AWS uses that account.) The address bar moves through a few AWS sign-in pages
      and the screen may go blank for a few seconds: that is normal.
- [ ] **5. Your name.** On **Enter your name**, replace the grey example with your name and choose **Continue**.
      AWS shows this name to the people you later invite to your projects.
- [ ] **6. The code.** On **Verify your email**, open your mailbox, find AWS's message and type the 6-digit code.
      It can take up to 5 minutes to arrive and it expires in 30 minutes; **Resend code** becomes available after
      60 seconds. Choose **Continue**.
- [ ] **7. Your password.** On **Create your password**, type it twice and choose **Continue**. AWS's rules:
      - 8 to 128 characters;
      - at least three of these four kinds: capital letters, small letters, numbers, symbols;
      - not the same as your account name or e-mail address.
- [ ] **8. Your contact details.** On **Enter your contact details**, set **Country or Region** (it starts on
      United States), then your address and phone number, and choose **Continue**. The phone number shown in
      grey is only an example.
- [ ] **9. Wait for the set-up.** AWS sets up your account and your first project, then opens the AWS Management
      Console with a welcome panel.
- [ ] **10. Welcome panel, step 1 of 3.** It offers to connect a coding tool to AWS. This course writes no code:
      choose **Next: your first project**.
- [ ] **11. Step 2 of 3: your first project.** Read it: what you build lives in a project, which holds your
      resources, the people you invite and your cost controls. Note your project's name (AWS chose ours:
      *Minimum Delightful Product*; yours will differ, and you can rename it). You sign in with your **AWS Builder
      ID**. Choose **Next: ways to get started**.
- [ ] **12. Step 3 of 3: what do you want to create?** Create nothing yet. Choose **Done: go to the AWS Management
      Console**.
- [ ] **13. Check where you are.** You should see **Console Home** with your project's name, and no recently
      visited services. That is the starting point of lesson 7.

## 3. If your sign-up looks different

| What you see | What it means | What to do |
|---|---|---|
| A request for card details | AWS's documentation: "we might request payment information". It holds USD 1 (or the equivalent) for 3 to 5 days to verify the account, and you are not charged until you upgrade to a paid plan. | Enter a card you control. Expect the small hold to disappear after a few days. |
| You are placed on the **Paid plan** | AWS's documentation: you "might be ineligible for the Free Tier"; then you give payment details and are placed on the Paid plan, which bills usage beyond your credits. | Do lesson 8 (budget and alert) before anything else, and follow the course's clean-up steps after every demo. |
| A phone check by text message | AWS documents a phone check for its other sign-up path ("Sign up for AWS (advanced)"). Ours had none. | Use a phone you can reach in the next few minutes and type the code from the message. |
| A different project name | AWS names each first project itself. | Nothing: you can rename it in AWS Settings. |
| A different Region | AWS picks it from the country in your contact address (part 4). | Nothing: it is expected. |

## 4. What you get, and where it lives

- **Plan:** the Free plan, when AWS offers it. No charges while you explore. It ends after six months or when your
  credits are used up, whichever comes first; then the account closes by itself. AWS keeps your content for 90 days,
  during which you can upgrade to the Paid plan to keep it; after that the account and its resources are deleted.
- **Credits:** USD 100 at sign-up, and up to USD 100 more for completing activities (lesson 7 shows where).
- **AWS Builder ID:** the personal profile you sign in with. AWS creates it at sign-up, one per e-mail address.
  Amazon Quick (lesson 9) can sign you in with it too.
- **Project:** what you build lives in a project. AWS made the first one for you and named it.
- **Region:** AWS places your project in one Region, from the country in your contact address:

| Your contact address is in | Your project's Region |
|---|---|
| North, Central and South America and the Caribbean | US East (Ohio) |
| Europe, the Middle East and Africa | Europe (Stockholm) |
| Asia, including Central and South Asia, and the Pacific | Asia Pacific (Sydney) |

  AWS publishes the full list of countries for each Region (sources below). Changing your contact details later
  does not change the Region.

## 5. Clean-up

Nothing to delete: this lesson creates the account the rest of the course uses, and nothing in it yet.

- [ ] Keep the account. Do not choose **Upgrade plan**.
- [ ] Create nothing until lesson 8 has set a cost budget with an e-mail alert.
- [ ] On the Free plan the account closes by itself after six months or when the credits are used up. The last
      lesson of the course shows how to remove whatever the demos left.

## Sources (checked 27 November 2026)

- Sign up for AWS (new): https://docs.aws.amazon.com/accounts/latest/reference/sign-in-new.html
- Choosing a plan (Free plan and Paid plan): https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html
- AWS Regions for your projects: https://docs.aws.amazon.com/accounts/latest/reference/project-regions.html
- Compare sign-up options: https://docs.aws.amazon.com/accounts/latest/reference/sign-up-for-aws.html
- Sign up for AWS (advanced), for the phone check: https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-creating.html
