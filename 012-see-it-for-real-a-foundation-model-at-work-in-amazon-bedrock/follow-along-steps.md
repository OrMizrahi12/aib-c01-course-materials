# Lesson 12 · See it for real: a foundation model at work in Amazon Bedrock — follow-along steps

Use your AWS account on the Free plan (opened in lessons 6 to 8). Nothing in this lesson requires a paid plan, and nothing you do here creates a resource you need to delete. Console screens were checked on 2026-12-01; AWS updates its interface from time to time, so a label or layout may shift slightly.

## Part 1: Open Amazon Bedrock and read a model
1. Sign in to the AWS Management Console (**Console Home**).
2. Click the top search box, type `bedrock`, and press **Enter** to open **Amazon Bedrock** (the first result; skip the locked "mantle endpoint" entry).
3. On the **Overview** page, scan the left navigation (**Discover**, **Labs**, **Test**, **Infer**, **Build**).
4. Under **Discover**, choose **Model catalog**.
5. Under **Filters > Providers**, tick **Amazon**.
6. In **Find models**, type `Nova Lite` and select **Model name = Nova Lite**.
7. Open the **Nova Lite** tile to view the model's page. Read it like a product sheet:
   - the short description at the top;
   - **Input modalities** (Text, Image, Video) and **Output modalities** (Text);
   - **Max input** (300K tokens — how much text the model can read at once);
   - **Deployment type** (Serverless — AWS runs the infrastructure for you).
   - *Region note:* Nova Lite runs in-Region in Europe (Stockholm). If your AWS project uses a different Region and Nova Lite is not listed there, choose another Amazon Nova model available in your Region.

## Part 2: Send one prompt in the Chat playground
8. At the top right of Nova Lite's page, choose **Open in playground**.
9. Confirm **Mode** is **Chat** and **Nova Lite** is selected. Leave the settings behind the sliders icon at their defaults. Notice **Input**, **Output**, and **Latency** at the top right (all showing `---` before a run).
10. Click the prompt box and paste this general care prompt (no company documents needed):

```text
A customer asks how to remove a coffee stain from a fabric sofa. Write a friendly reply in three short steps.
```

11. Choose **Run**:
    - **If the model answers:** read the three-step reply, then read **Input** (tokens sent in), **Output** (tokens returned), and **Latency** (response time) at the top right. On an open Free plan account, one short request uses a tiny fraction of a cent from your credits.
    - **If a red banner says `ValidationException` / `Operation not allowed`:** your new account has an account-level restriction. Continue to Part 3 and open the companion one-pager, `operation-not-allowed-what-to-do.md`.

## Part 3: Check Service Quotas (if refused)
12. In the top search box, type `service quotas` and press **Enter**.
13. Under **Manage quotas**, open **AWS Services**, type `bedrock`, choose **Amazon Bedrock**, and select **View quotas**.
14. In **Search by quota name**, type `Amazon Nova Lite`. Check **On-demand model inference tokens per minute for Amazon Nova Lite** (**Applied account-level quota value** against **AWS default quota value**).
    - Some restricted accounts show `0`; others show AWS's default (such as `200,000` in Europe (Stockholm)) and are still blocked by an account-level restriction.
15. Clear the filter and type `Cross-Model`. Check **Cross-Model Max Tokens Per Day** and confirm **Adjustability** reads **Not adjustable**. Do not press **Request increase at account level**.

## Part 4: File a free AWS Support case (if refused)
16. In the top search box, type `support` and press **Enter** to open **Support Center** (plan: **Basic Support**, free).
17. In **Describe your issue to get support**, paste the sample request from `operation-not-allowed-what-to-do.md` with your own account creation date, Region, and what Service Quotas showed, then choose the send arrow.
18. Wait about a minute while the automated assistant runs its checks. When it says it cannot offer a recommendation, choose **Create a case**.
19. Fill in the inline form:
    - **Subject:** `Amazon Bedrock: Operation not allowed on a new account`
    - **Description:** pre-filled from your message (confirm nothing personal is included)
    - **Case type:** `Account and billing` (never `Technical`, which requires a paid plan)
    - **Service:** `Account`
    - **Category:** `Other Account Issues` (scroll the list to find it)
    - **Severity:** `General question`
    - **Communication preference:** `English`, `Web`
    - **Additional contacts:** leave empty; attach no files.
20. Choose **Submit**. The case opens with status **Work in progress**.

## Part 5: Check AWS's reply — and practice in Amazon Quick if refused
21. Check your email or return to **Support Center > Pick up where you left off** later to read AWS's reply.
22. If AWS returns an automated refusal saying access depends on regional availability, account history, and usage patterns and changes automatically as time passes, do **not** upgrade your plan or buy paid support. Open **Amazon Quick** on its Free plan (lesson 9) and run the exact same prompt above live in chat while your AWS account ages.

## Clean-up
23. **Nothing to delete.** Running or attempting a prompt in the Amazon Bedrock playground creates no AWS resource, and your support case closes automatically once resolved.
