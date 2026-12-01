# Clean-up checklist

Lesson 100 · Clean up: delete what you built, and keep or close your accounts

**Skip what you did not make.** If you skipped a hands-on demo earlier in the course, skip its rows below as well. If your AWS Free plan has already ended, you cannot sign in to delete resources: AWS permanently erases the account and its content 90 days after the Free plan ends unless you upgrade first.

## Delete in dependency order

Delete what uses a resource before the resource it uses, and leave the spending watchers for last so they stay active while you remove everything else. All deletions below are free.

- [ ] **1. Knowledge base `lindmoor-policies` (lesson 23)**
  Console search `bedrock` > press **Enter** > left menu **Build > Knowledge Bases (KB)** > select the radio button next to `lindmoor-policies` > **Delete** > type `delete` > **Delete**. Wait about a minute while AWS deletes it asynchronously, then refresh to confirm **No Knowledge Base**.
  *Note:* Deleting a knowledge base removes its data source and stored vectors, while the underlying vector store stays and continues billing until you delete it in step 2.

- [ ] **2. S3 Vector index and vector bucket (lesson 23)**
  Console search `buckets` > press **Enter** > left menu **Vector buckets** > open your `bedrock-knowledge-base-...` vector bucket > select the radio button next to `bedrock-knowledge-base-default-index` > **Delete** > type **`confirm`** (not `delete`) > **Delete vector index** > confirm **No vector indexes**.
  Return to **Vector buckets** > select your empty vector bucket > **Delete** > type **`confirm`** > **Delete vector bucket** > confirm **No vector buckets**.
  *Note:* A vector bucket cannot be deleted while it still holds an index.

- [ ] **3. Documents bucket `lindmoor-policies-...` and its five files (lesson 23)**
  Console search `buckets` > press **Enter** > **General purpose buckets** > select the radio button next to your `lindmoor-policies-...` bucket > **Empty** > type **`permanently delete`** > **Empty** > on **Empty bucket: status** confirm 5 objects deleted with 0 failures > choose **Exit**.
  Select the same bucket again > **Delete** > type your bucket's exact name > **Delete bucket** > confirm the green banner and **No buckets**.
  *Note:* An Amazon S3 bucket must be empty before AWS lets you delete it.

- [ ] **4. IAM service role and its three customer-managed policies (lesson 23)**
  Console search `roles` > press **Enter** (lands directly on **IAM > Roles**) > filter by `AmazonBedrockExecution` > tick `AmazonBedrockExecutionRoleForKnowledgeBase_...` > **Delete** > enter the full role name > **Delete** > confirm the **Role deleted** banner.
  Next, console search `policies` > press **Down** to select **Policies · IAM feature** > press **Enter** > filter by the 5-character suffix from the end of your role name (all three `Customer managed` Bedrock policies appear with `Used as: None`: FoundationModel, S3, and S3VectorStore) > select each policy by its radio button > **Delete** > enter the exact policy name > **Delete** until each **Policy deleted.** banner appears and the filtered list reads **No matches**.
  *Note:* IAM roles and policies cost nothing, yet removing unused permissions keeps your account tidy.

- [ ] **5. Guardrail `lindmoor-support-assistant` (lesson 51)**
  Console search `guardrails` > press **Down** to select **Guardrails · Amazon Bedrock feature** > press **Enter** > select the radio button next to `lindmoor-support-assistant` > **Delete** > type `delete` > **Delete** > confirm **No guardrails**.
  *Note:* Deleting a guardrail removes its working draft and any published versions together.

- [ ] **6. Amazon Quick items (lessons 17, 20, and 61)**
  Open Amazon Quick > check **Spaces** (should read **No spaces yet**) and **Recents** (should be empty). If any leftover space, chat, or agent remains, open its `⋮` menu and choose **Delete**.

- [ ] **7. Cost Anomaly Detection (lesson 39) — Skip if you keep building on this account**
  Console search `cost anomaly detection` > press **Enter**.
  - **On a new-experience Free-plan account:** AWS displays *"This feature is only available in enterprise AWS"*. No monitor or alert subscription was created, so there is nothing to delete.
  - **On a classic or enterprise account:** open **Cost monitors**, select the monitor AWS created, choose **Delete**, and confirm; then open **Alert subscriptions**, select the daily summary subscription, choose **Delete**, and confirm.
  *Note:* **AWS Cost Explorer** stays on permanently once enabled (it cannot be turned off, and viewing it in the console is free).

- [ ] **8. Budget `My Zero-Spend Budget` (lesson 8) — Skip if you keep building on this account**
  Console search `budgets` > press **Enter** > tick the checkbox next to `My Zero-Spend Budget` > **Actions > Delete > Confirm** > confirm the green banner and **No budgets**.
  *Note:* Deleting a budget removes its email alerts with it. On a new-experience Free-plan account, **AWS User Notifications** opens a simplified **Notification center** with no Contacts panel and nothing left behind to delete (free).

## When the AWS Free plan ends

1. The AWS Free plan ends at **six months** or when your **credits run out**, whichever comes first, and it cannot be extended.
2. When it ends, AWS **suspends** the account and its projects; you have **90 days** to upgrade to a Paid plan and restore access.
3. After those 90 days, AWS **permanently erases** the account and everything inside it.

## Decide for each account: keep, upgrade, or close

| Question | If yes | What to do (AWS and Amazon Quick) |
|---|---|---|
| **Still practicing, or building at no cost?** | **Keep it on Free** | Keep AWS on Free until month six or zero credits; keep Amazon Quick on its Free plan at $0 after the 30-day Free Trial. |
| **Need more than Free allows?** | **Upgrade** | Put a payment method on file, upgrade from **AWS Settings > Billing > Upgrade** (or Quick **Manage plan**), and keep your budget and spend limit running. Upgrading AWS moves every project to pay-as-you-go and cannot be undone (remaining credits still apply). |
| **Done for now?** | **Close it, or let Free run out** | Follow the close route below (or let the AWS Free plan expire on its date). Both AWS and Amazon Quick give a **90-day post-closure period** to reopen before permanent deletion. |

### How to close each account

- **AWS (new experience / projects sign-up):** From Console Home choose **Manage projects** (opens **AWS Settings**). Open your project and choose **Close project** (AWS requires closing every project first). Then return to **Projects**, open **Actions**, and choose **Close management account**. Your **AWS Builder ID** stays free and does not need to be closed.
- **AWS (classic / "advanced" sign-up):** Open the console account menu (top right) > **Account** > scroll to **Close account** and confirm.
- **Amazon Quick:** Open your profile menu (bottom left) > **Manage account** > **Plan and billing** > **My account** > **Close account**. After closing, you have 90 days to reopen through AWS Support before chats, agents, spaces, and files are permanently deleted.

## Sources (checked 2026-11-28 and 2026-12-01)

- AWS Billing, "Choosing a plan" and Free Tier FAQs: https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html
- AWS Account Management, "Close a project in AWS Settings" and "Close your account in AWS Settings": https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-closing.html
- Amazon Bedrock, "Delete a knowledge base" and "Delete a guardrail": https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-manage.html
- Amazon S3, "Emptying a bucket", "Deleting a bucket", and "Deleting a vector bucket": https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html
- AWS IAM, "Deleting roles": https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage_delete.html
- AWS Cost Management, "Opting out of Cost Anomaly Detection" and "Deleting a budget": https://docs.aws.amazon.com/cost-management/latest/userguide/cad-opt-out.html
- Amazon Quick, plans, FAQs, and closing an account: https://docs.aws.amazon.com/quick/
- Live AWS Management Console, AWS Settings, and Amazon Quick screens verified 2026-12-01 (`confirm` for S3 Vectors index/bucket deletion, `permanently delete` for S3 Empty bucket, Free-plan Cost Anomaly Detection notice, and simplified Notification center)
