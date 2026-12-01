# Lesson 20 · Prompt engineering for business results — follow-along steps

Run the exact same business request twice — first as one vague line, then rebuilt in five parts — and judge both outputs against the same three checks. Both prompts use an illustrative oak side table with no company data (Lindmoor Home is a fictional retailer used for training).

Because foundation models vary wording slightly from run to run (controlled in developer tools by settings such as **temperature**), your exact sentences will differ slightly from what appears on screen.

---

## Primary path: Amazon Quick (Free plan)

Starts from the clean state left after lesson 9 (and lessons 17 / 61): Amazon Quick open on its **Free plan**, **Recents** empty, no Space attached, and **My context** empty.

1. **Confirm a clean start:** open **Amazon Quick**. Select your profile row (bottom left) > **My context** and confirm **Knowledge graph** and **Memories** have no leftover entries (delete any if present). Select **Chat** in the left sidebar.
2. **Set up a fair test:** inside the chat box, select **+**, switch **Web search** **OFF** (so Quick cannot pull other tables from the web), confirm **Spaces** has nothing attached, and press **Escape**.
3. **Run the weak prompt:** click the chat box, type the weak prompt below, and send:

```text
Write a product description for our oak side table.
```

   - If Quick pauses to ask clarifying questions (because it finds no product files), select **Skip** on the style question, select **No specifics needed** on the specs question, and select **Submit** to force a general draft.
4. **Judge the weak draft against the three checks:**
   - **True to the facts:** note any invented claim (such as claiming `"solid oak"` throughout when the real top is oak veneer on engineered wood) and every missing shopper fact (size, drawer, assembly).
   - **In our voice:** note generic catalog hype (`"understated elegance"`, `"timeless addition"`, and similar filler).
   - **Fits the page:** note long prose paragraphs with no scannable bullets.
5. **Start a fresh chat:** select **Chat** in the left sidebar so the first exchange does not carry over into the second run.
6. **Switch Web search off again:** select **+** in the new chat box, switch **Web search** **OFF** (a new chat turns it back on), and press **Escape**.
7. **Enter the five-part strong prompt:** click the chat box and enter all five parts using **`Shift+Enter`** between lines (paste the product facts line just as a team pulls attributes from a product master), then send:

```text
Role: You are a copywriter for Lindmoor Home, a US home-goods retailer.
Context: Product facts: oak veneer top on engineered wood; solid oak legs; 20 x 16 inches, 24 inches high; one drawer; ships flat, assembly required. Brand voice: warm, plain, short sentences, speaks to the customer as "you".
Task: Write a product description for our oak side table.
Constraints: Use only the product facts. No other claims about materials, safety or sustainability. No hype words like "luxurious" or "perfect".
Format: A headline of up to six words, two or three sentences, then three bullets: size, materials, assembly.
```

8. **Judge the strong draft against the same three checks:** confirm the materials match (`oak veneer top on engineered wood`, `solid oak legs`), the voice is warm and plain and speaks to `"you"`, and all three bullets (`Size`, `Materials`, `Assembly`) appear cleanly. Count the headline words and check for any unsupported phrase.
9. **Fix one broken rule (if needed):** if one rule missed (for example, a seven-word headline or an added claim like `"Made to Last"`), send one short follow-up targeting only that rule instead of rewriting the whole prompt:

```text
Shorten the headline to six words; drop "Made to Last".
```

   Check the revised reply to confirm all three checks now pass.
10. **Clean up:**
    - In the left sidebar under **Recents**, hover each of the two chats, select **⋮** > **Delete**, and confirm **Delete** in the dialog until **Recents** is empty.
    - Select your profile row (bottom left) > **My context**, open **Knowledge graph** and **Memories**, and delete any entry Quick saved from the session (`No saved memories.`).
    - Select **Chat** in the left sidebar to finish on a clean Chat home.

---

## Alternative path: Amazon Bedrock Chat / Text playground

If your AWS account has open model access in **Amazon Bedrock** (it did not return `ValidationException: Operation not allowed` in lesson 12), you can run the **exact same two prompts** there using **Amazon Nova Lite**:

1. Open the AWS Management Console, search `bedrock`, open **Amazon Bedrock**, select **Model catalog** > **Nova Lite** > **Open in playground** (Chat / Text).
2. Leave all inference settings (**temperature**, **top P**, **response length**) at their defaults so only the prompt changes between runs.
3. Paste the weak prompt into the ordinary prompt box and run it. Judge the output against the three checks.
4. Select **Clear** / **New chat** so the first exchange does not carry over, enter the five-part strong prompt in the ordinary prompt box (`Shift+Enter` between lines), and run it. (In a team's production setup or API, standing rules such as role, brand voice, and constraints move into the **system prompt**.)
5. Judge the second output against the same three checks and send a short targeted follow-up if one rule broke.
6. **Clean up:** nothing to delete — a Bedrock playground run creates no AWS resource.
