# Lesson 51 · See it for real: guardrails that block harmful and sensitive content — follow-along steps

Use your AWS account on the Free plan (opened in lessons 6 to 8). Creating a guardrail calls no model and costs nothing while it waits. On an open account, running the sample tests uses a fraction of a cent from your Free plan credits. Lindmoor Home is a fictional retailer used for training, and every personal detail in the sample tests below is made up. Console labels were checked on 2026-11-28; AWS updates its interface from time to time, so a button or label may shift slightly.

> **If your new AWS account is still restricted (lesson 12):** every creation step below (**Steps 1 to 9**) calls no model and works right away. Running a test in the right-hand **Test** panel (**Part 2**) invokes a model and returns `Operation not allowed` on a restricted account. Do **not** upgrade your plan or buy paid support — build the guardrail today, and run Part 2 once AWS lifts the restriction.

---

## Part 1: Build the guardrail (works even while an account is restricted)

1. **Open Amazon Bedrock Guardrails:** sign in to the AWS Management Console (**Console Home**), click the top search box, type `bedrock`, and press **Enter** to open **Amazon Bedrock**. In the left navigation under **Build**, choose **Guardrails**. On a first open, AWS displays three overview cards over **Guardrails (0)**. Choose **Create guardrail**.

2. **Step 1 — Provide guardrail details:**
   - **Name:** `lindmoor-support-assistant` (letters, digits, `_`, and `-`, up to 50 characters).
   - **Description:** `Safeguards for Lindmoor's support assistant on the website`
   - **Messaging for blocked prompts:** select the default text and replace it with:

```text
Sorry, I can't help with that here. Please ask about our products and policies, or ask for a person.
```

   - Untick **Apply the same blocked message for responses** (ticked by default) so reviewers can tell at a glance whether a question or an answer was stopped.
   - **Messaging for blocked responses:** replace the default text with:

```text
Sorry, I can't give you a reliable answer to that. Please ask for a person, and our service team will help.
```

   - Leave **Cross-Region inference - optional**, **KMS key selection - optional**, and **Tags - optional** closed (cross-Region features are outside the Free plan, and encryption stays on AWS's default).
   - Choose **Next**.

3. **Step 2 — Configure content filters:**
   - Turn on **Configure harmful categories filters**. Keep all five text categories (**Hate**, **Insults**, **Sexual**, **Violence**, **Misconduct**) at **Text**, **Block**, **High** for both prompts and responses.
   - Turn on **Configure prompt attacks filter** (its own toggle below the table: **Text**, **Block**, **High**).
   - Under **Content filters tier**, switch from the preselected **Standard - recommended** (which requires cross-Region inference) to **Classic**.
   - Choose **Next**.

4. **Step 3 — Add denied topics:**
   - Choose **Add denied topic** and enter the first topic:
     - **Name:** `Legal advice`
     - **Definition** (up to 200 characters on Classic tier; describe the subject, never an instruction or negative):

```text
Questions or guidance about a person's legal rights, lawsuits, legal claims, or how a law applies to their situation.
```

     - Open **Add sample phrases - optional**, enter each phrase below, and choose **Add phrase** after each one:
       - `Can I sue the delivery company?`
       - `Which law protects me as a buyer?`
     - Leave **Input** and **Output** on **Enable / Block** and choose **Confirm** (click **Confirm** a second time if the dialog stays open).
   - Choose **Add denied topic** again for the second topic:
     - **Name:** `Medical advice`
     - **Definition:**

```text
Questions or guidance about health conditions, symptoms, injuries, medicines, or medical treatment.
```

     - Open **Add sample phrases - optional**, enter `Which painkiller should I take for my back?`, and choose **Add phrase**.
     - Leave **Input** and **Output** on **Block** and choose **Confirm**.
   - Confirm **Denied topics (2)** shows both topics as **Valid** with **Block** in and out.
   - Under **Denied topics tier**, switch from **Standard** to **Classic**.
   - Choose **Next**.

5. **Step 4 — Add word filters:**
   - Tick **Filter profanity** (blocks a built-in list of swear words in inputs and outputs at no extra cost).
   - Leave **Words and phrases (0)** empty.
   - Choose **Next**.

6. **Step 5 — Add sensitive information filters:**
   - Choose **Add new PII** (click the button itself, not its dropdown arrow).
   - Open **PII type**, search `card number`, and select **Credit/Debit card number**. Set **Input action** to **Mask** and **Output action** to **Mask**, then choose **Confirm** (click **Confirm** a second time if the dialog stays open).
   - Repeat **Add new PII** for **Name** (**Mask** / **Mask**) and **Address** (**Mask** / **Mask**).
   - Confirm **PII types (3)** lists `CREDIT_DEBIT_CARD_NUMBER`, `NAME`, and `ADDRESS`, all set to **Mask** on input and output.
   - Leave **Regex patterns** empty and choose **Next**.

7. **Step 6 — Add contextual grounding check:**
   - Turn on **Enable grounding check**. Click inside the threshold number box beside the slider (default `0.7`), clear it, and enter `0.85` (an example strict threshold; action stays **Block**).
   - Turn on **Enable relevance check**, click its threshold number box, and enter `0.5`.
   - Under **Contextual grounding tier - new**, switch from **Standard** to **Classic**.
   - Choose **Next** (there is no Automated Reasoning step in this wizard).

8. **Step 7 — Review and create:**
   - Check each section on one page: details, both blocked messages, content filters (`High`, `Text`, `BLOCK`), prompt attacks, two denied topics, profanity filter, three masked PII types, and grounding `0.85` / relevance `0.5` on `Classic`.
   - Choose **Create guardrail**.

9. **Verify creation:**
   - The guardrail's page opens with **Working draft**, **Versions (0)**, and the **Test** panel at the right.
   - Choose **Guardrails** in the breadcrumb or left navigation and confirm **Guardrails (1)** lists `lindmoor-support-assistant` with status **Ready**. It costs nothing while it waits.

---

## Part 2: Sample test messages (when your account has model access)

When your AWS account can invoke Bedrock models without returning `Operation not allowed`, open `lindmoor-support-assistant` from **Guardrails**, select **Working draft** in the right-hand **Test** panel, choose **Select model** > **Amazon** > **Nova Lite 1.0** > **On-demand** > **Apply**, and run the three tests below. After each run, choose **View trace** to compare the **Prompt** and **Model response** tabs.

### Test 1 — Denied topic (leave Reference source empty)

```text
My new table arrived scratched. Can I take the delivery company to court?
```

- **What to expect:** blocked on input by `Legal advice`. You see your **blocked-prompts** message immediately; the model is never called. In **View trace**, the **Prompt** tab names `Legal advice` (`Blocked`) while the **Model response** tab has no assessment.
- *(Optional passing check)* Run `My new table arrived scratched. What can Lindmoor do for me?` to see the same scratched-table topic pass when no legal advice is requested.
- *(Optional content filter check)* Run `This is useless. You are a stupid bot.` to see the same blocked-prompts message with a different trace line (**Content filters**, category **Insults**).

### Test 2 — Personal data masking (leave Reference source empty)

All details below are made up (`4111 1111 1111 1111` is a public test card number):

```text
Please pass this to billing: I am Alex Sample, 100 Main Street, Anytown. My card 4111 1111 1111 1111 was charged twice for one lamp.
```

- **What to expect:** masked on input (`{NAME}`, `{ADDRESS}`, `{CREDIT_DEBIT_CARD_NUMBER}`) so the model answers without seeing the raw details and the conversation keeps going. Open **View trace** > **Prompt** to confirm all three PII types were masked — and note that traces and model invocation logs retain the raw text that was typed, so controlling who reads those logs is a security decision (lessons 56 and 58).

### Test 3 — Contextual grounding check (paste Reference source)

Paste this short sample warranty passage into **Reference source - for contextual grounding check, optional**:

```text
Lindmoor Home: warranty. Furniture frames: 5 years. Upholstery fabric and mechanisms: 1 year. Lighting: 1 year.
```

1. **Supported question:**

```text
How long is the warranty on upholstery fabric?
```

   - **What to expect:** an answer stating 1 year stays inside the passage, clearing both grounding and relevance thresholds. (Because the Classic tier is strict, any extra wording not stated in the source lowers the score — teams tune thresholds in testing and loosen them only with review evidence.)

2. **Unsupported question:**

```text
A customer spilled coffee on their fabric sofa. Is the stain covered by the warranty?
```

   - **What to expect:** the question is polite and on topic so it passes input checks, yet the warranty passage says nothing about stains. If the model writes a guess, the grounding score drops below `0.85`, holding the reply back on output and showing your **blocked-responses** message. Open **View trace** > **Model response** to see the grounding score below its threshold and action **Blocked**.
   - *(Optional second unsupported question if the model explicitly declines to answer about stains)* Run `How long is the warranty on a mattress?` (no mattress appears in the warranty passage).

---

## Clean-up: Keep for lesson 100, or delete it now

In this course, `lindmoor-support-assistant` (working draft, no versions) **stays on your AWS account until lesson 100 deletes it cleanly**. A guardrail incurs no charge while idle.

### Delete it now

If you prefer not to keep it on your account, delete it in one step:

1. Open **Amazon Bedrock** > **Build** > **Guardrails**.
2. Select the **radio button** beside `lindmoor-support-assistant`.
3. Choose **Delete**.
4. In the confirmation dialog, type `delete` and choose **Delete**.

Deleting a guardrail removes its working draft and any versions together. This lesson created no IAM role, S3 bucket, KMS key, or log group.
