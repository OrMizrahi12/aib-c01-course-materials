# Human oversight and escalation plan (blank)

Use this plan for any AI system that produces answers, scores or decisions that reach people. Fill it in before
launch, with the business owner, and review it after the first weeks of real use. A worked example for the course's
case company is in `human-oversight-and-escalation-plan-lindmoor.md`.

## 1. The system

| Question | Your answer |
|---|---|
| What does the system do? | |
| Who sees or acts on its output? (staff, customers, both) | |
| What happens today if its output is wrong? | |
| Business owner (accountable for the plan) | |
| Who reviews the plan before launch? (legal, risk, security) | |

## 2. When must a person decide? (the three questions)

Ask the questions in order for each kind of request or output. The first yes decides.

| # | Question | If yes |
|---|---|---|
| 1 | Is a wrong answer costly or hard to undo? (money, safety, someone's rights, the law) | **A person decides.** The AI may draft or advise only. |
| 2 | Is the output hard to check, or is the AI unsure? | **A person checks first,** before the output reaches anyone. |
| 3 | Is the request out of scope, or does someone ask for a person? | **Escalate** to a person, with the whole context. |
| | None of these | **The AI may act alone,** with its safeguards on and samples reviewed by people. |

Now list the real situations your system will meet and place each one:

| Situation | Question that catches it (1, 2, 3 or none) | Who acts | How fast |
|---|---|---|---|
| | | | |
| | | | |
| | | | |
| | | | |

Tip: a new system with no track record often starts with question 2 answered "yes" for everything: a person checks
every output until the evidence shows how often it is wrong.

## 3. Safeguards in layers

No single safeguard catches everything. Write what each layer does for your system, or why it is not needed.

| Layer | What it does | For your system |
|---|---|---|
| Grounding | The AI answers only from approved sources and cites them | |
| Guardrails | Rules that block topics the AI must avoid, filter harmful content in questions and answers, and mask personal data | |
| Hallucination detection | Each answer is checked against the source it came from; unsupported answers are held back | |
| Escalation criteria | Written rules that hand a case to a person (section 4) | |
| Review by people | People read a sample of outputs and every hand-over reason, and fix the cause | |

## 4. Escalation criteria

Each criterion is a trigger someone can check, not a feeling.

| Trigger | Hands over to | What the person receives | Target time |
|---|---|---|---|
| Someone asks for a person | | | |
| The answer would commit money, an exception or a promise outside the written policy | | | |
| A safety issue or possible harm to someone | | | |
| A complaint, legal question or request about personal data | | | |
| Hallucination detection holds an answer back, or the sources have no answer | | | |
| The request is outside the system's scope | | | |
| The same question comes back unresolved | | | |

What the person on the other side always receives: the conversation or case so far, the sources the AI used, and the
reason it stopped. The customer or user is told that a person is taking over.

## 5. Review that is real

A person in the loop helps only if the review is real. People who approve many good outputs in a row start
approving without reading.

| Reviewers need | How the plan gives it |
|---|---|
| The source behind each output | |
| Enough time for each review | |
| The authority to say no, and no penalty for using it | |
| A way to report a wrong output so its cause is fixed | |

## 6. Watching the plan work

| Measure | Why it matters | Who watches, how often |
|---|---|---|
| Share of cases handed to a person, and the reasons | Too many: the AI adds little value. Too few: check the triggers still fire | |
| Answers held back by hallucination detection | Points to gaps or errors in the sources | |
| Accuracy of a reviewed sample | Shows whether the AI may do more on its own | |
| How often reviewers reject or correct an output | Close to never can mean rubber-stamping | |

Start strict. Loosen a rule only when the measures above show it is safe to.

## 7. Sign-off

| Role | Name | Date |
|---|---|---|
| Business owner | | |
| Reviewer (legal, risk) | | |
| Next review | | |
