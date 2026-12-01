# Follow-along steps: the AWS Cloud Adoption Framework

Lesson 69 · Domain 4 · Task 4.1

You read three public AWS pages the way the lesson does: the AWS Cloud Adoption Framework (AWS CAF) page, then two
pages of AWS's whitepaper "An Overview of the AWS Cloud Adoption Framework". You find what the framework is for, its
six perspectives and who owns each one, and its four phases. Then you check a plan of your own against it. It takes
about 25 minutes.

What you need: a web browser. You don't need an AWS account, and you don't sign in. You only read, so nothing is
created and there is nothing to delete at the end.

Screens and wording were checked on 28 November 2026 (the whitepaper's latest revision on that day: February 19,
2023). AWS changes its page designs often: if a button or a panel looks different, look for the same words.

## Before you start

- [ ] Open a new browser window. You don't need to sign in anywhere.
- [ ] If a chat or "AWS representative" bubble opens on AWS's page, close it or ignore it. The steps never need it.

## Part 1: what the framework is

1. [ ] **Open the AWS CAF page.** Go to `aws.amazon.com/cloud-adoption-framework`. The heading reads **AWS Cloud
       Adoption Framework (AWS CAF)**.
2. [ ] **Read the overview.** Find three things in its paragraph:
       - what the capabilities help you improve (your **readiness**);
       - the **six perspectives**: Business, People, Governance, Platform, Security and Operations;
       - the framework's three jobs: identify and prioritize opportunities, evaluate and improve readiness, and evolve
         the roadmap step by step.
3. [ ] **One link to know about.** Below the overview, a list of links ends with **CAF for AI whitepaper**. AWS now
       marks that AI edition for historical reference only, and it kept the same six perspectives and four phases.
       The exam guide names the AWS CAF itself, which is what these steps use. You don't need to open the link.
4. [ ] **Make a guess.** Before the next step, write down whether you think AWS's own page names any AI uses.
5. [ ] **Where AI fits.** Scroll down to **Use cases** and select **Process**. Read the machine learning uses AWS
       names: customer service, employee productivity and decision-making, business forecasting, fraud detection
       and prevention. Note which of them are on your own organization's list.

## Part 2: the six perspectives

6. [ ] **Open the whitepaper.** Search for "An Overview of the AWS Cloud Adoption Framework", or go to
       `docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/foundational-capabilities.html`.
       The contents are on the left; on a narrow window they may sit behind a menu button.
7. [ ] **What a capability is.** On **Foundational capabilities**, read the sentence that begins "A capability is an
       organizational ability", then the sentence that ends "functionally related stakeholders own or manage".
8. [ ] **The six columns.** Look at the figure: six perspectives, 47 capabilities. Don't learn the boxes by heart;
       note what each column is for.
9. [ ] **Who owns each perspective.** Read the six items below the figure. For each one, note what it is for and
       its common stakeholders. These are the people who would own a fix in that perspective.

## Part 3: the four phases

10. [ ] **Open the journey.** In the contents on the left, select **Your cloud transformation journey**.
11. [ ] **Why phases.** Read the sentence that begins "Transforming incrementally".
12. [ ] **The loop.** In the figure, follow Envision, Align, Launch and Scale, then find the arrow that runs from
        Scale back to Envision.
13. [ ] **One job per phase.** Read the four phase items. Mark the one that finds the capability gaps across the six
        perspectives (**Align**).
14. [ ] **The last line.** Read the sentence that begins "You may not need to tackle all the foundational
        capabilities at once".

## Part 4: check a plan

15. [ ] **Sort six problems.** Take an AI plan you know (or Lindmoor's, below). Write one problem under each
        perspective and the people who own its fix. A problem belongs to the perspective whose people own its fix,
        wherever it shows up.
16. [ ] **Find the thin one.** Mark the perspective your plan covers least. That's the next thing to fix.
17. [ ] **Place the plan.** Write which of the four phases your plan is in today.
18. [ ] **Nothing to clean up.** You only read public pages: there is nothing to delete.

## Worked example: Lindmoor Home on Day 30

Lindmoor Home is the course's fictional retailer. Its six problems, one per perspective:

| Perspective | Lindmoor's problem | AWS CAF capability that fixes it |
|---|---|---|
| Business | Six proposals, each a team's own: which serve the strategy? | Portfolio management |
| People | Store and service staff are anxious about their jobs | Change acceleration |
| Governance | The product recommendations have run for years and were never measured | Benefits management |
| Platform | Store and online data are not joined (no shared customer ID) | Data engineering |
| Security | Chat transcripts hold customers' personal data | Data protection |
| Operations | Nobody has run a model in production | Performance and capacity management |

The perspective the plan covers least: **Operations**. Before the forecast goes live, name who runs its weekly
accuracy check.

Lindmoor's plan on the four phases:

| Phase | Lindmoor |
|---|---|
| Envision | Days 0 to 30: the six initiatives tied to the board's goals, each with an owner and a number to move |
| Align | Day 30 to Day 91: readiness scores, gap map, investment order, the AI governance council, the dependencies |
| Launch | June to October: three pilots with real users, a decision gate for each this fall |
| Scale | From about month 9: what passed reaches more people, and its benefits are measured until they hold |

On Day 30, Lindmoor is at maturity level 1 (Envision), and its plan is in the CAF's Align phase. A level measures the
whole company; a phase is a step of the plan.

## Your sheet

| Perspective | Problem in your plan | Who owns the fix |
|---|---|---|
| Business | | |
| People | | |
| Governance | | |
| Platform | | |
| Security | | |
| Operations | | |

The perspective my plan covers least: ______________________

The phase my plan is in today: ______________________

## Check yourself

- What does the AWS CAF help you improve, and what are its six perspectives?
- A problem shows up in customer service, but nobody owns the data behind it. Which perspective owns the fix?
- In which phase do you find the capability gaps across the six perspectives?
