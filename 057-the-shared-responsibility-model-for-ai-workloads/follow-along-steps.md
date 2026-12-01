# Lesson 57 · The shared responsibility model for AI workloads: follow-along steps

You only read three public AWS pages. You need no AWS account, you sign in to nothing, and there is nothing to
delete at the end. Any browser works. The pages were checked on 2026-11-28; AWS changes its pages from time to time,
so a heading or a layout may differ a little when you read them.

## Part 1: AWS's split
1. Open **aws.amazon.com/compliance/shared-responsibility-model**.
2. Read the **Overview**. Find three things:
   - "Security and Compliance is a shared responsibility between AWS and the customer."
   - the sentence that says your responsibilities vary depending on the services you use;
   - "Security “of” the Cloud versus Security “in” the Cloud".
3. Look at the diagram beside the Overview. To see it large, right-click it and choose **Open image in new tab**.
   - The lower half is AWS's part ("security of the cloud"): facilities, hardware, network, the software of its services.
   - The upper half is yours ("security in the cloud"). Its first row is **customer data**.
   - Close the image tab when you are done.
4. Under **Understanding the AWS Shared Responsibility Model**, select **Customer responsibility** to open it. Find:
   - what AWS operates for abstracted (managed) services: the infrastructure, the operating system and the platform;
   - what stays yours: managing your data (encryption options included), classifying it, and setting permissions.
5. Open **Inherited Controls** (what you take over from AWS, such as physical and environmental controls) and
   **Shared Controls**. Find **Awareness & Training**: AWS trains its employees, and you train yours.

## Part 2: how the split moves
6. Open **aws.amazon.com/ai/security/generative-ai-scoping-matrix**. The page is headed "AI Security Scoping
   Matrix"; the framework's full name is the Generative AI Security Scoping Matrix.
7. Find the diagram on the page. To see it large, select its **Full screen** button; press **Esc** to return.
   - Five scopes, numbered from least ownership to most: Consumer app, Enterprise app, Pre-trained models,
     Fine-tuned models, Self-trained models.
   - "Buy" covers Scopes 1 and 2; "Build" covers Scopes 3 to 5.
8. Under **Determining your scope**, open each scope in turn (select its name). For each, note what you own.
   AWS's Scope 3 example is a customer support chatbot that uses your own data with Retrieval-Augmented
   Generation (RAG) on Amazon Bedrock.
9. Under **Security Considerations Across Scopes**, select the tabs **Governance and compliance**, **Legal and
   privacy** and **Risk management**. Note what the scope of your solution asks of you, for example:
   - Scope 1: providers may use what you send to improve their services;
   - Scope 2: contractual protections and opt-out options;
   - Scopes 3 and 4: check both the service's terms and the model provider's terms;
   - every scope: your own risk management responsibilities as a customer of the service.

## Part 3: one managed service, read for its split
10. Open **aws.amazon.com/bedrock/security-compliance** (Amazon Bedrock Security and Privacy).
    - Find what the service does for you: your data is encrypted in transit and at rest; your data is not shared
      with model providers and not used to improve the base models; the service is in scope for common compliance
      standards such as ISO and SOC.
    - Find what stays yours: identity-based policies that control what users and roles can do, which means you
      decide who may use what.

## Part 4: your own lines
11. List the AI tools your organization uses or plans. Place each in a scope (a model your company trains for
    prediction, which is not generative AI, sits outside the matrix: place it by the rule "the more of the model is
    yours, the more of its security is yours").
12. Write one line per tool: its scope, and the duties that stay yours, each with a person's name. The sheet
    `responsibility-lines.md` has a blank table and Lindmoor's three lines as an example.
13. Nothing to clean up: you only read. If a small pop-up offers to connect you with a sales representative, or to
    highlight text, close it with its own close button.
