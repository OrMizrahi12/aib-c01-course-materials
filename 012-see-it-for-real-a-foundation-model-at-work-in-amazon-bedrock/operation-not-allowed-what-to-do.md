# "Operation not allowed" in Amazon Bedrock: what to do

One-page reference for Lesson 12. Checked against AWS documentation and console screens on 2026-12-01.

## What the error means
When a playground prompt returns a red banner reading **`ValidationException` / `Operation not allowed`**, AWS's troubleshooting guidance explains four things:
1. **Account security restriction:** AWS has placed an account-level restriction on Bedrock model invocations (common on brand-new accounts).
2. **Hidden in Bedrock:** The restriction does not appear anywhere inside the Amazon Bedrock console.
3. **Not a permission or model-access bug:** Editing IAM permissions or model access settings will not clear it. It can happen even when Service Quotas displays AWS's normal default values (as well as when applied values read `0`).
4. **One free route to ask AWS:** Check Service Quotas to see what your account shows, then open a free **Account and billing** case in AWS Support Center.

## Which door to use (and what to avoid)

| | Service Quotas increase button | AWS Support case (Account and billing) |
|---|---|---|
| **Built for** | Raising an adjustable quota above AWS's default | Account restrictions held below normal access |
| **Nova Lite on-demand rows** | Marked **Not adjustable** | Handled by AWS Support |
| **Cost** | Free | **Free on every plan (Basic Support included)** |
| **Who answers** | Support review (not automatic) | AWS Support via web and email |

- **Never choose Case type `Technical`** (it requires a paid support plan).
- **Never upgrade from the AWS Free plan or buy a paid support plan** hoping to speed this up. Nothing paid removes this restriction faster, and this course stays on free plans.

## Support Center form choices (Basic Support, free)
Open **Support Center**, paste your description into **Describe your issue to get support**, send it, wait about a minute for the automated checks, and choose **Create a case**, then select:
- **Case type:** `Account and billing`
- **Service:** `Account`
- **Category:** `Other Account Issues`
- **Severity:** `General question`
- **Communication preference:** `English`, `Web` (leave **Additional contacts** empty; attach no files)

## Sample support request (fill in the bracketed blanks; include nothing personal)

**Subject:**
```text
Amazon Bedrock: Operation not allowed on a new account
```

**Description:**
```text
This is a new account on the Free plan, opened on [date opened], in [your AWS Region].
In Service Quotas, Amazon Bedrock shows [the default quotas / 0] for Amazon Nova Lite, and every request in the Bedrock playground returns "ValidationException: Operation not allowed".
Please lift the account restriction so this account can use Amazon Bedrock models.
Planned use: learning Amazon Bedrock in the console with Amazon Nova models, a small knowledge base and a guardrail, a few hundred short requests paid from the Free plan's credits.
Thank you.
```

## What AWS may answer — and how to keep practicing today
- **Honest expectation:** AWS publishes **no waiting time** for lifting a new-account restriction. On a brand-new Free plan account, AWS Support often sends an **automated refusal** stating that model access depends on regional availability, account history, and usage patterns, that they are unable to approve the request right now, and that **accessibility is subject to change automatically as time passes**.
- **Do not stall and do not pay:** No paid plan or support tier speeds up automated account aging. Keep your Free plan and check back later.
- **Practice live right now in Amazon Quick (Free plan):** Open **Amazon Quick** (set up in lesson 9) on its Free plan and run the lesson's prompts live in chat immediately. Every later Bedrock lesson in this course shows what works on a restricted account and includes the exact prompts in its kit so you can follow every concept without missing a beat.
