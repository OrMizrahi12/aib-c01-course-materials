# Follow-along steps: the Well-Architected Responsible AI Lens

Lesson 52 · Domain 3 · Task 3.1

You read two public AWS pages the way the lesson does: AWS's page on responsible AI, then the Responsible AI Lens in
the AWS documentation. You find what the lens is for, its ten dimensions, how it is built, and the one harm a fraud
model must answer for. Then you use the ten as a review list on a plan of your own. It takes about 25 minutes.

What you need: a web browser. You don't need an AWS account, and you don't sign in. You only read, so nothing is
created and there is nothing to delete at the end.

Screens and wording were checked on 28 November 2026 (the lens's publication date on that day: November 19, 2025).
AWS changes its page designs often: if a button or a panel looks different, look for the same words.

## Before you start

- [ ] Open a new browser window. You don't need to sign in anywhere.
- [ ] Have the review sheet from this lesson's kit to hand (`ten-dimension-review-sheet.md`).
- [ ] If a chat or "sales representative" bubble opens on AWS's page, close it or ignore it. The steps never need it.

## Part 1: AWS's eight dimensions

1. [ ] **Open AWS's responsible AI page.** Go to `aws.amazon.com/ai/responsible-ai`. Find the heading **What is
       responsible AI?** and the dimensions beside it.
2. [ ] **Read the first four.** The page shows four dimensions: Fairness, Explainability, **Privacy and security**,
       Safety. Note that one of them is two words joined by "and".
3. [ ] **Open the rest.** Select **Show more**. Read the other four: Controllability, **Veracity and robustness**,
       Governance, Transparency. That makes eight, the list from lesson 47.

## Part 2: the lens's home page

4. [ ] **Open the Responsible AI Lens.** Search for "AWS Well-Architected Responsible AI Lens", or go to
       `docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/responsible-ai-lens.html`. The title reads
       "Responsible AI Lens - AWS Well-Architected Framework". The contents are on the left; on a narrow window they
       may sit behind a menu button.
5. [ ] **What it is for.** In the first paragraph, find the words "specific AI use cases": the lens reviews one use case
       at a time.
6. [ ] **Make a guess.** Before you scroll, write down how many dimensions you think the lens lists.
7. [ ] **The ten.** Scroll to the paragraph that begins "Responsible AI is the discipline" and the list below it.
       Count the dimensions. Find the two pairs from Part 1 and note how the lens defines **Security** and
       **Robustness**.
8. [ ] **Who it is for.** Read the three audiences: AI builders, AI technical leaders, responsible AI specialists.
       Note which one fits your own role.
9. [ ] **How to use it.** Under **How to use this guidance**, find the three layers: eight **focus areas**, the key
       **questions** in each, and the **best practices** that answer them. Note who decides which ones apply.
10. [ ] **What it is not.** In the numbered list below, find:
        - the use cases the lens is not meant for (problems that can be solved without machine learning);
        - how to treat its questions and best practices (as considerations);
        - the line that begins **Do not use this guidance as a compliance or assurance checklist**, and who it sends
          you to for regulations.
11. [ ] **What "risk" means.** Read the next item: what "high risk" and "medium risk" rate, and the sentence that
        begins "In neither case".
12. [ ] **Optional: Lens availability.** The last section says teams can import the lens into AWS Well-Architected
        Tool. You don't need to do that for this exercise, and nothing here asks you to sign in.

## Part 3: one question and one best practice

13. [ ] **The eight focus areas.** In the contents on the left, read the eight focus areas from **Use case** to
        **Monitoring**.
14. [ ] **Use case.** Select **Use case**. Its page opens and its five questions appear under it on the left.
15. [ ] **The first question.** Select **Define your specific problem**. Read the question and the sentence on why a
        narrow use case helps.
16. [ ] **One best practice.** Select **RAIUC01-BP02 Verify that AI is required to solve the problem**. Note the line
        **Level of risk exposed if this best practice is not established** and its value. Then scroll to
        **Implementation considerations** and read the first one, about a clear and compact set of rules.

## Part 4: harmful events and the security best practice

17. [ ] **Benefits and risks.** In the contents, select **Benefits and risks**. Its four questions appear under it.
18. [ ] **Harmful events.** Select **Harmful events**. Read its question, then scroll to its best practices: one for
        each of eight dimensions, plus a ninth on using more than one way to look. Note the two dimensions that have
        no best practice in this list.
19. [ ] **Security.** Select **RAIBR02-BP06 Identify potential harmful events impacting system and data security**.
        Read the sentence about adversarial inputs from authorized users, then the list of threats. Pick the two
        threats that fit a model meant to catch fraud.

## Part 5: your own review

20. [ ] **Review one plan.** Take an AI plan you know (or Lindmoor's returns fraud plan, filled in on the review sheet).
        For each of the ten dimensions, write what the plan already answers and what it still has to answer.
21. [ ] **Make the call.** Decide what you would recommend (approve, approve with conditions, pause or stop) and write
        the conditions as questions with an owner.
22. [ ] **Nothing to clean up.** You only read public pages: there is nothing to delete.

## Check yourself

- What is the lens for, and what does AWS say it must not be used as?
- Which two of AWS's eight dimensions does the lens split, and into what?
- A best practice says "Level of risk ... High". High risk to what?
