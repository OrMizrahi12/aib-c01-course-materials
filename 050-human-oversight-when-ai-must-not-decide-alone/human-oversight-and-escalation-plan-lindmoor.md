# Human oversight and escalation plan: Lindmoor Home

A worked example for the case company used throughout the course. Lindmoor Home, its people and its numbers are
fictional. A blank copy of this plan is in `human-oversight-and-escalation-plan-blank.md`.

## 1. The system

| Question | Answer |
|---|---|
| What does the system do? | The support assistant answers questions about Lindmoor's policies and products (returns and refunds, product questions, assembly and care, warranty) from the company's own policy documents, with citations |
| Who sees its output? | Phase 1: service staff in the contact center, who check each answer before they reply. Phase 2: online customers, directly, in the website's chat |
| What happens today if an answer is wrong? | Phase 1: the service rep catches it. Phase 2: the customer reads it, and may act on it, unless the plan catches it |
| Business owner | Jordan Blake, VP Customer Care |
| Reviewed before launch by | Elena Novak, General Counsel (every customer-facing use of AI gets a legal review) |

## 2. When must a person decide?

| Situation in the website chat | Question that catches it | Who acts | How fast |
|---|---|---|---|
| A customer asks for a refund or return outside the written policy | 1: costly, and a yes is a promise | Service staff decide; the assistant explains the policy and hands over | During the chat |
| A customer reports a safety issue, such as a cracked rail on a bunk bed | 1: someone's safety | Service staff, at once, flagged urgent | Immediately |
| A warranty claim on a damaged product | 1: money, and it needs judgment | Service staff decide | During the chat |
| The documents give no clear answer, or the hallucination check holds the answer back | 2: hard to check | Service staff answer | During the chat |
| A legal question, a formal complaint, or a request about the customer's personal data | 3: out of scope | Service staff | During the chat |
| The customer asks for a person | 3 | Service staff | During the chat |
| The return window for a lamp, the delivery charge on a sofa, assembly and care questions | None: answered by the documents | The assistant alone | Instant |

Phase 1 answers question 2 "yes" for everything: a service rep checks every answer, because nobody knows yet how often
the assistant is wrong. What service staff correct in phase 1 is the evidence for what the assistant may do alone in
phase 2.

## 3. Safeguards in layers

| Layer | What it does for the website assistant |
|---|---|
| Grounding | Answers only from Lindmoor's approved policy and product documents, each with an owner, and cites the document. The documents are cleaned and kept current first: an audit found about 1 in 5 out of date or contradicted by a newer one |
| Guardrails | Keeps the assistant away from topics it must avoid, such as legal or medical advice and anything unrelated to Lindmoor's products and policies; filters harmful language in customers' messages and in its answers; masks personal data a customer types, such as a card number |
| Hallucination detection | Checks each answer against the documents it came from and holds back answers they do not support |
| Escalation criteria | The rules in section 4 hand the chat to service staff |
| Review by people | Service staff read a sample of chats every week and every hand-over reason; the content owner fixes the documents behind wrong answers |

On AWS, Amazon Bedrock Guardrails offers the guardrail and hallucination-detection layers as configurable safeguards
(content filters, denied topics, sensitive information filters, and contextual grounding checks that test whether an
answer is supported by its source and relevant to the question). The technical team sets them up; the business
decides what they must catch.

## 4. Escalation criteria

| Trigger | Hands over to | What the person receives | Target time |
|---|---|---|---|
| The customer asks for a person | Service staff | The chat so far and the documents cited | During the chat |
| The answer would grant money, an exception or a promise outside the written policy | Service staff | The chat, the policy cited and what the customer asked for | During the chat |
| A safety issue or an injury is reported | Service staff, flagged urgent | The chat and the product named | Immediately |
| A complaint, a legal question or a request about personal data | Service staff | The chat | During the chat |
| The hallucination check holds an answer back, or the documents have no answer | Service staff | The chat, the draft that was held back and the documents it came from | During the chat |
| The topic is outside what the assistant may handle | Service staff, offered to the customer | The chat | During the chat |
| The customer asks the same question again unresolved | Service staff | The chat | During the chat |

The customer is always told that a person is taking over, so they never start again.

## 5. Review that is real

| Reviewers need | How the plan gives it |
|---|---|
| The source behind each output | Every answer and every hand-over shows the documents cited |
| Enough time | Hand-overs count as part of the service rep's work, not as an interruption to it |
| The authority to say no | Any service rep can correct an answer or flag a document; Jordan Blake's team acts on the flags |
| A way to fix the cause | Wrong answers go to the content owner, who corrects or retires the document |

## 6. Watching the plan work

| Measure | Watched by |
|---|---|
| Share of chats handed to service staff, and the reasons | Contact-center supervisors, weekly |
| Answers held back by the hallucination check | The technical team and the content owner, weekly |
| Accuracy of the reviewed sample | Contact-center supervisors, weekly |
| How often reviewers correct an answer | Contact-center supervisors, weekly |

**Decision:** the rules start strict at launch and are loosened only with evidence from the reviews, because an extra
hand-over costs a service rep a few minutes, while a wrong promise costs a customer's trust.

## 7. Sign-off

| Role | Name |
|---|---|
| Business owner | Jordan Blake, VP Customer Care |
| Legal review | Elena Novak, General Counsel |
| Prepared by | The AI program lead (you) |
| Next review | After the first weeks of the website pilot |
