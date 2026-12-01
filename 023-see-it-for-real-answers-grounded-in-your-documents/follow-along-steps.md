# Lesson 23 · See it for real: answers grounded in your documents — follow-along steps

Use your AWS account on the Free plan (opened in lessons 6 to 8) and the five Lindmoor policy Word files included in this lesson's student kit. Everything here runs inside your Free plan credits (on an open account, syncing and running the test questions uses a fraction of a cent from your credits; creating the bucket and knowledge base without syncing incurs no charge). Console screens were checked on 2026-12-01; AWS updates its interface from time to time, so a label or layout may shift slightly.

> **If your new AWS account is still restricted (lesson 12):** you can follow Parts 1 to 3 today, or wait until AWS lifts the restriction before building resources you would later delete. Part 4 (**Sync** and **Test**) calls Amazon Bedrock models and returns `Operation not allowed` on a restricted account. Do **not** upgrade your plan or buy paid support. While your account ages, lessons 17 and 61 show live cited answers from this exact same policy text in **Amazon Quick** on its Free plan.

---

## Included policy files (5 Word documents)

All five files hold the same Lindmoor Home sample policies used in lesson 17, split into one file per policy so every citation names the exact document it came from (fictional company, for training only):

- `Lindmoor returns policy.docx`
- `Lindmoor delivery and assembly.docx`
- `Lindmoor warranty.docx`
- `Lindmoor price adjustment policy.docx`
- `Lindmoor Rewards.docx`

---

## Part 1: Create a private bucket in Amazon S3

1. Sign in to the AWS Management Console (**Console Home**).
2. Click the top search box, type `s3`, and press **Enter** to open **Amazon S3**.
3. On a new account, S3 opens on a start page with a **Create a bucket** card. Choose **Create bucket**.
4. Confirm your **AWS Region** (shown as text) and leave **Bucket type** on **General purpose**.
5. Leave **Bucket namespace** on **Global namespace** (the default; the Account Regional option automatically appends your AWS account number to the bucket name).
6. Enter a unique **Bucket name**, such as `lindmoor-policies-` followed by a few random letters of your own (for example, `lindmoor-policies-kb` is already taken globally). Bucket names in the global namespace are visible globally, so include no personal information.
7. Scroll down and verify AWS's security defaults without changing them:
   - **Object Ownership:** `ACLs disabled (recommended)`
   - **Block Public Access settings for this bucket:** **Block all public access** ticked (all four sub-boxes ticked — essential so internal company policies are never public)
   - **Bucket Versioning:** `Disable`
   - **Default encryption:** `Server-side encryption with Amazon S3 managed keys (SSE-S3)` with **Bucket Key** set to `Enable`
8. Choose **Create bucket**. AWS opens your new bucket's page directly with a green **Successfully created bucket** banner.

---

## Part 2: Upload the five policy documents

9. On your bucket's **Objects** tab (`Objects (0)`), choose **Upload**.
10. Choose **Add files**, open the folder where you saved the five `.docx` policy files from this kit, select all five files, and choose **Open**.
11. Confirm **Files and folders (5 total, 28.4 KB)** lists all five Word documents and **Destination** shows `s3://<your-bucket-name>`.
12. Scroll to the bottom and choose **Upload**.
13. Wait a moment until the green banner reads **Upload succeeded** (`5 files, 28.4 KB (100.00%)`), then choose **Close**.
14. Confirm the bucket page now lists **Objects (5)**.

---

## Part 3: Create an Amazon Bedrock Knowledge Base on S3 Vectors

15. Click the top search box, type `bedrock`, and press **Enter** to open **Amazon Bedrock**.
16. In the left navigation under **Build**, choose **Knowledge Bases (KB)**. On a first open, you will see a **How it works** panel (1. Create a Knowledge Base, 2. Test, 3. Integrate) over an empty list.
17. Choose **Create**. This launches the four-step **Create Knowledge Base (KB) with vector store** wizard directly.
18. **Step 1 — Provide Knowledge Base details:**
    - Replace the generated **Knowledge Base name** with `lindmoor-policies`.
    - Optional **Knowledge Base description:** `Lindmoor customer policies for service staff`.
    - Under **Runtime role**, keep **Create and use a new service role** (Bedrock creates one scoped service role and three policies automatically).
    - Under **Choose data source type**, notice the six connectors (**Amazon S3**, Confluence, Salesforce, SharePoint, Web Crawler, Custom) and keep **Amazon S3** selected.
    - Choose **Next**.
19. **Step 2 — Configure data source:**
    - Keep the default **Data source name** and **This AWS account**.
    - Choose **Browse S3** to open **Choose an archive in S3**, click the **round radio button** beside your bucket (not the bucket's clickable name), and choose **Choose**. Confirm the S3 URI reads `s3://<your-bucket-name>`.
    - Scroll down and confirm **Parsing strategy** is **Amazon Bedrock default parser** (notes that it does not incur extra charges; leave Foundation models as a parser unselected).
    - Confirm **Chunking strategy** is **Default chunking** (splits text into passages of roughly 300 tokens while keeping whole sentences intact).
    - Choose **Next**.
20. **Step 3 — Configure data storage and processing:**
    - Under **Embeddings model**, choose **Select model**, keep **Amazon** selected, pick **Titan Text Embeddings V2** (`v2.0`), and choose **Apply**.
    - Scroll down to **Vector store** and keep **Quick create a new vector store - Recommended**.
    - Open the **Vector store type - new** dropdown and choose **Amazon S3 Vectors - new** (avoid Amazon OpenSearch Serverless, which bills hourly even when idle; S3 Vectors charges only for storage and queries).
    - Choose **Next**.
21. **Step 4 — Review and create:**
    - Check Step 1 (`lindmoor-policies`, **Amazon S3**) and scroll to Step 3 (**Titan Text Embeddings v2**, `1024` dimensions, **Amazon S3 Vectors**).
    - Choose **Create Knowledge Base**. Creation takes about half a minute.
    - Confirm the green banner reads **Knowledge Base 'lindmoor-policies' created successfully**, **Status** reads **Available**, and **Data source (1)** appears with a **Sync** button.

---

## Part 4: Sync and test (when your account has model access)

22. Under **Data source (1)**, select your data source's radio button and choose **Sync**.
    - *If your new account is restricted:* AWS returns `Operation not allowed`. Stop here and see live cited answers from this exact policy text in **Amazon Quick** (lessons 17 and 61).
    - *On an open account:* wait for the sync status to complete (all 5 files scanned and indexed into S3 Vectors; nothing about the foundation model is trained or altered).
23. Choose **Test** to open the test window, confirm **Generate responses** is turned on, choose **Select model** > **Amazon** > **Nova Lite** (or another Amazon Nova model available in your Region) > **Apply**.
24. Paste the price-adjustment question and choose **Run**:

```text
A customer bought a bookcase from Lindmoor Home 10 days ago. We have lowered its price since, and another store sells it for less. What can we offer?
```

25. Read the grounded reply (within 14 days Lindmoor refunds the difference to its own lower price on request, and does not match competitors' prices). Click a **footnote** marker to view the excerpt from `Lindmoor price adjustment policy.docx`, then choose **Show source details** to read the exact raw passage retrieved from S3.
26. *(Optional gap test)* Ask a question the five files never answer:

```text
Does Lindmoor deliver on Sundays?
```

Notice that a knowledge base can ground only what your documents state; when a fact is absent, the model has no source to back an answer.

---

## Clean-up: Keep for lesson 100, or delete everything now

In this course, your S3 bucket, five files, knowledge base, S3 vector store, service role, and three IAM policies **stay on your account until lesson 100 deletes them cleanly** (costing a fraction of a cent from Free plan credits while idle).

If you prefer to **delete everything now**, follow these four steps in exact order (deleting a knowledge base does **not** automatically delete its S3 vector store or its IAM policies):

1. **Delete the knowledge base:** open **Amazon Bedrock > Build > Knowledge Bases (KB)**, select `lindmoor-policies`, choose **Delete**, type **`delete`**, and confirm.
2. **Delete the S3 vector index and vector bucket:** open **Amazon S3 > Vector buckets**, open the vector bucket whose name starts with `bedrock-knowledge-base-`, select its vector index (`bedrock-knowledge-base-default-index`), choose **Delete**, and type **`confirm`**. Then return to **Vector buckets**, select that vector bucket, choose **Delete**, and type **`confirm`**.
3. **Empty and delete the S3 bucket:** open **Amazon S3 > General purpose buckets**, select your bucket (`lindmoor-policies-...`), choose **Empty**, and type **`permanently delete`**. Return to **General purpose buckets**, select your bucket again, choose **Delete**, and type your bucket's exact name.
4. **Delete the IAM service role and its three policies:**
   - Open **IAM > Roles**, search for `AmazonBedrockExecutionRoleForKnowledgeBase_`, open the matching role, note the short suffix at the end of its name, choose **Delete**, and type the role's exact name.
   - Open **IAM > Policies**, filter by **Customer managed**, and find the **three** policies Bedrock created with that same suffix (`...FoundationModelPolicy...`, `...S3Policy...`, and `...S3VectorStorePolicy...`). Delete each one by typing its exact policy name.
