# Follow-along steps: reliability in Amazon Quick

Lesson 61 · Domain 3 · Task 3.3

You ask Amazon Quick the same question twice. First with nothing to answer from: no file and no web search. Then
with Lindmoor's policy file in a space, so the answer is grounded and shows its source. You check the grounded answer
line by line against the file. At the end you delete everything you made, including what Quick keeps about you after
the space is gone. It takes about 15 minutes.

What you need: the file **Lindmoor customer policies.docx** from **lesson 17's kit** (Lindmoor Home is the course's
fictional company; the file is a sample), and the question under "Texts to paste and type" below.

Screens and wording were checked on 28 November 2026. Quick changes often, so a button may have moved or been renamed
by the time you follow along. Quick's answers also vary from one run to the next: yours may be worded differently from
the video's. What matters is whether you can check them.

## Before you start

- [ ] Lessons 9 and 17 are done: Amazon Quick is open in your browser, signed in, with no space and no chat left over.
- [ ] You know which plan you are on (lesson 9). A new account starts with a 30-day free trial, and the demo account
      was in that trial. Every step uses features that Quick's pricing page lists for the Free plan: chat and personal
      spaces.
- [ ] **Lindmoor customer policies.docx** (lesson 17's kit) is saved somewhere you can find it, such as your Documents
      folder.

## Texts to paste and type

Question 1 (paste it, in steps 3 and 6):

```
I'm on the service team at Lindmoor Home. A Lindmoor Rewards member wants to return a fabric sofa bought 5 weeks ago. Members get 90 days to return. Can they?
```

Question 2 (type it, optional step 9):

```
Is there a restocking fee on a returned sofa?
```

## Part 1: an answer with no source

1. [ ] **Clear what Quick kept from earlier lessons.** Select your name (bottom left), then **My context**.
       - On **Knowledge graph**, select **Browse all**. If an entry for `Lindmoor customer policies.docx` or any other
         Lindmoor entry is listed, open it and read its **AI generated summary**. Then select the bin and **Delete**.
       - On **Memories**, open any Lindmoor memory, select the bin and **Forget**.
       - Select **Chat** to go back to the chat home.

       Why: Quick builds this knowledge graph from your files and keeps it after the file and its space are deleted.
       In the video, an entry left from lesson 17 had a summary that dropped part of a rule, and an answer built on it
       came out wrong. Clearing it first means Part 1 really has nothing to answer from.
2. [ ] **Switch off everything the model could look things up in.** In the chat box select **+**. Switch **Web
       search** off (it is on by default). Under **Spaces**, attach nothing. Close the menu.
3. [ ] **Ask.** Paste question 1 and send it.
4. [ ] **Look for a source.** Read the answer, then look under it for a file, a link or a source chip. In the video
       the answer was a sure "yes" with no source at all. With nothing to check it against, a service rep should not
       repeat it to a customer.

## Part 2: the same question, grounded

5. [ ] **Make a space and add the file.** Select **Spaces**, then **Create**.
       - Name: `Lindmoor policies`
       - Description: `Customer policies for service staff`
       - Select **Create**. In the new space select **Add**, then **Upload files**, choose
         **Lindmoor customer policies.docx** and select **Open**. Wait until the row says **Ready** ("Text ready" comes
         first; ours took about 30 seconds).
6. [ ] **Ask again, with the file.** Select **Chat** for a new chat (a space applies only to the chat it is attached
       to). Select **+**: switch **Web search** off; select **Spaces**, tick **Lindmoor policies**, select **Apply**.
       The chat box does not show the space: open **+** again, and "Spaces 1" means it is attached. Paste question 1
       again and send it.
7. [ ] **Follow the source.** Point at the source chip at the end of the answer: its card names the file and shows
       its first lines, which are not the line behind the answer. Select the chip: the space opens in a new browser
       tab. Select the file and expand the viewer. Find these two lines:
       - section 1, Returns: "Upholstered furniture and mattresses can be returned within 30 days of purchase."
       - section 5, Lindmoor Rewards: "The longer window replaces the 60-day window only: upholstered furniture and
         mattresses stay at 30 days for every customer, members included"

       Close that tab and go back to the chat.
8. [ ] **Check the answer line by line.** For each line of the answer, find it in the file, or mark it as not in the
       file. Use the key below.
9. [ ] **Optional: ask what the file doesn't say.** In the same chat, open **+** first: if the page was reloaded, web
       search may be on again, so switch it off, and check that it still says "Spaces 1". Type question 2 and send it.
       Compare the reply with the file. The file says nothing about a restocking fee, so the only answer the file
       supports is that it doesn't cover it.

## Part 3: clean up

10. [ ] **Delete the space.** Select **Spaces**, the space's **⋮**, **Delete space**, then **Delete**. The file is
        deleted with it. You can't undo this.
11. [ ] **Delete the chats.** In **Recents**, select each chat's **⋮**, **Delete**, then **Delete** in the dialog.
12. [ ] **Clear My context again.** Select your name, **My context**. Quick keeps what it drew from the file and from
        your questions after the space is gone. In the video it had added a knowledge graph entry for the Rewards rule
        and a memory that the user works on Lindmoor's service team.
        - **Knowledge graph**, **Browse all**: open each Lindmoor entry, select the bin, **Delete**.
        - **Memories**: open each Lindmoor memory, select the bin, **Forget**.
        - Check: "No saved memories", an empty graph, no space, and an empty Recents list.

## The check's key

What the file says about the question:

| Line in an answer | In the file? |
|---|---|
| Upholstered furniture gets 30 days, for every customer, Rewards members included | Yes: section 1 and section 5 |
| The 90-day Rewards window only replaces the usual 60-day window | Yes: section 5 |
| Five weeks is 35 days, past 30 | Arithmetic: 5 × 7 = 35 |
| A fabric sofa counts as upholstered furniture | Not written: the file never says "sofa". It is a reasonable reading, and the kind a service rep confirms |
| The 30 days apply "no matter what" | More than the file says: it says "for every customer, members included", and nothing either way about a faulty sofa |
| There is (or there is no) restocking fee | Not in the file at all: the honest answer is "the policy doesn't cover it; I'll check" |

So the answer the file gives: **no**. A Rewards member's fabric sofa bought five weeks (35 days) ago is past the
30-day window for upholstered furniture, which applies to every customer, members included. An answer that says
"yes" because members get 90 days is using half the rule.

## Three risks, three fixes

| | Hallucination | Degrading data | Drift |
|---|---|---|---|
| Example | The first sofa answer | A stored summary that lost a rule | Customers start asking new things |
| When it shows | Any answer, from day one | After something upstream changes | Slowly, as the world moves on |
| Cause | No source, or a step past it | What feeds the system gets worse | The world moves away from what the model learned |
| Fix | Grounding, with citations | Data quality checks on inputs | Monitoring against a baseline |
| Human review | A person checks the source | An owner confirms each document | An owner acts at the threshold |

On the exam, ask when and how the failure shows up: the cause tells you the fix.
