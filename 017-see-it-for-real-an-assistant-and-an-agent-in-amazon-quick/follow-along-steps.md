# Follow-along steps: an assistant and an agent in Amazon Quick

Lesson 17 · Domain 1 · Task 1.2

You use Amazon Quick twice. First as an **assistant**: you ask one question and get one answer from your own
document, with its sources, and you decide what to do with it. Then as an **agent**: you describe a small agent in
plain words, give it a job, and watch it choose its steps, use its tools and hand back a finished file. At the end
you delete everything you made. It takes about 20 minutes, most of it waiting for Quick.

What you need from this kit: the file **Lindmoor customer policies.docx** (Lindmoor Home is the course's
fictional company; the file is a sample) and the two texts under "Texts to paste" below.

Screens and wording were checked on 27 November 2026. Quick changes often, so a button may have moved or been
renamed by the time you follow along.

## Before you start

- [ ] Lesson 9 is done: Amazon Quick is open in your browser, signed in with your AWS Builder ID.
- [ ] You know which plan you are on (lesson 9). A new account starts with a 30-day free trial (Quick's Plan and
      billing page calls it "Free Trial"), and the demo account was in that trial. The steps use features that
      Quick's pricing page lists for the Free plan: chat, personal spaces, custom chat agents and deliverables such
      as a spreadsheet. If your agent ever cannot create the Excel file (for example after a usage limit), ask it
      for the same four columns as a table in the chat; the other steps stay the same.
- [ ] Save **Lindmoor customer policies.docx** from this kit somewhere you can find it, such as your Documents
      folder.

## Part 1: the assistant

1. [ ] **Get to the chat.** On Quick's welcome screen, select **Skip to start chatting**. If a panel says "Quick
       just got a major upgrade", select **Get started**. You are on the chat home.
2. [ ] **Leave the connect cards alone.** The chat home offers to connect email, messaging and files. Each one signs
       Quick in to another account. This lesson needs none of them.
3. [ ] **Make a space.** In the menu on the left select **Spaces**, then **Create**.
       - Name: `Lindmoor policies`
       - Description: `Customer policies for service staff`
       - Select **Create**. The new space opens, empty.
4. [ ] **Add the file.** In the space select **Add**, then **Upload files**. Choose
       **Lindmoor customer policies.docx** and select **Open**. Wait until the row says **Ready** (ours took about
       20 seconds; a message says all files were processed).
5. [ ] **Open a new chat and set what Quick may use.** Select **Chat**. In the chat box select **+**:
       - switch **Web search** off (it is on by default), because the answer should come from the file;
       - select **Spaces**, tick **Lindmoor policies**, select **Apply**.
6. [ ] **Ask one question.** Type: `Can a customer return a lamp bought online 6 weeks ago?` and send it. Quick
       shows that it is searching files; the answer arrives in about ten seconds, with a source chip on each line.
7. [ ] **Check the source.** Select a source chip. It leads to the space; open the file and read section
       **1. Returns**. Compare it with the answer. In our run, one line of the answer said the customer "gets a full
       refund": the file does not say that. Read the source before you repeat an answer.

What you just saw: an **assistant**. One question, one answer from your document, with its sources. What happens
next is up to you.

## Part 2: the agent

8. [ ] **Start an agent.** Select **Customize**, then the **Agents** tab. The only agent listed is Quick itself,
       the default (AWS calls it the system agent). Select **Create**, then **From chat**.
9. [ ] **Describe it.** Paste the agent description (below) into the box and send it. Quick drafts the agent in
       under half a minute: name, description, knowledge, connectors, web search and instructions.
10. [ ] **Read the draft.** Check three things: the knowledge is the **Lindmoor policies** space only; connectors
        are **none**; web search is **off**. Read the instructions too: if no policy covers a request, the agent
        marks it **Needs review** instead of guessing.
11. [ ] **Answer Quick's one question.** It asks what the decision column should allow. Choose the first option
        (Allowed / Not allowed / Needs review). About 20 seconds later the agent exists as a **Draft**.
12. [ ] **Read Quick's caution.** It may say it could not see items in the space and that you should try the agent
        on a sample before relying on it. That is what the next step does.
13. [ ] **Optional: look at its tools.** In the agent editor select **Capabilities**: web search off, no
        connections added, and one space, Lindmoor policies.
14. [ ] **Give it the job.** Select **Chat with draft**. The chat box now shows **Returns desk helper (Draft)**.
        Paste the job (below) and send it. Do not publish the agent.
15. [ ] **Watch the steps.** Open the steps while it works: a search of the space with search words the agent chose
        itself, one result (your file), then "Building the decision sheet". Ours took about a minute and a half.
16. [ ] **Read the result.** The chat sums up what it did (a search, one file, one background step) and gives the
        verdict. Open **returns_decision_sheet.xlsx**, expand it, and scroll right to the last column.

What you just saw: an **agent**. You gave it a goal; it chose its steps (autonomy), used tools to search the space
and build a file (tool use) and handed back finished work. A person still reads the sheet before anyone calls a
customer.

## Check your result

| Request | Decision | Rule in the file |
|---|---|---|
| Lamp ordered online 6 weeks ago, receipt, mailed back | Allowed | 1. Returns: 60 days with a receipt; online orders free in any store or $15 by mail |
| Mattress bought in a store 45 days ago, receipt | Not allowed | 1. Returns: upholstered furniture and mattresses, 30 days |
| Made-to-order dining table, 10 days, not faulty | Not allowed | 1. Returns: made-to-order products only when faulty |

The wording of your sheet will differ from ours; the decisions should not. If a decision differs, open the file
and check which rule the agent cited.

## Part 3: clean up

17. [ ] **Delete the agent.** **Customize**, **Agents**, the agent's **⋮** menu, **Discard draft**. It goes at
        once, with no confirmation.
18. [ ] **Delete the space.** **Spaces**, the space's **⋮** menu, **Delete space**, then **Delete**. The file goes
        with it, and this cannot be undone.
19. [ ] **Delete both chats.** Under **Recents**, each chat's **⋮** menu, **Delete**, then **Delete** again. The
        decision sheet lives inside the agent's chat and goes with it.
20. [ ] **Clear My context.** Select your name (bottom left), then **My context**. Quick keeps what it drew from the
        file and from your questions after the space is gone, in a knowledge graph and in memories.
        - **Knowledge graph**, **Browse all**: open each Lindmoor entry, select the bin, **Delete**.
        - **Memories**: open each Lindmoor memory, select the bin, **Forget**.
        The video doesn't show this step; lesson 61 does, and it starts by clearing anything left from here.
21. [ ] **Check.** Select **Library**, then **Owned by you**: it should say no content was found. The sample flows
        listed under all items belong to others and are not yours to delete. In **My context**: "No saved memories"
        and an empty graph.

## Texts to paste

**The agent description (step 9):**

```
Create an agent called Returns desk helper for Lindmoor service staff. Given one or more return requests, it checks each one against the Lindmoor customer policies in the Lindmoor policies space, decides whether the return is allowed, and produces a decision sheet as an Excel file with these columns: request, rule that applies, decision, what to tell the customer. Use only the Lindmoor policies space, no web search.
```

**The job (step 14):**

```
Check these three return requests:
1. A lamp ordered online 6 weeks ago. The customer has the receipt and wants to mail it back.
2. A mattress bought in a store 45 days ago, with the receipt.
3. A made-to-order dining table delivered 10 days ago. It is not faulty; the customer changed their mind.
```

## Assistant or agent: the test

Ask what the tool did, whatever it is called.

| | Assistant | Agent |
|---|---|---|
| You give it | One question | A job (a goal) |
| It does | Searches, then answers with sources | Chooses its own steps, uses tools |
| You get back | An answer | Finished work (here, a file) |
| Then | You decide and act | A person checks the work |

## Sources (checked 27 November 2026)

- AWS Certified AI Business Strategist exam guide, skill 1.2.2: distinguish AI agents from other AI solutions;
  core capabilities such as autonomy and tool use. Amazon Quick is listed as "AI-powered business assistants".
- AWS Quick User Guide: agents in Quick (Quick is the system agent; custom agents),
  https://docs.aws.amazon.com/quick/latest/userguide/working-with-agents.html and
  https://docs.aws.amazon.com/quick/latest/userguide/custom-agents.html
- AWS Quick User Guide: spaces, https://docs.aws.amazon.com/quick/latest/userguide/working-with-spaces.html
- AWS Quick User Guide: chat, https://docs.aws.amazon.com/quick/latest/userguide/using-quick-chat.html
- AWS Quick User Guide: plans, https://docs.aws.amazon.com/quick/latest/userguide/standalone-plans.html
- Amazon Quick pricing, https://aws.amazon.com/quick/pricing/
