# AI tool register: how to use it

Lesson 19 · Shadow AI: approved, blocked, under evaluation

`AI tool register.ods` is the register built in the lesson, filled in for Lindmoor Home, the course's case company.
Lindmoor, its people and its tools are fictional. The file opens in LibreOffice Calc (free), and in Microsoft Excel
or Google Sheets. It has two sheets:

- **Register**: the finished register, with seven tools in three classes.
- **Stock-take**: the list of AI in use or planned, gathered before anything was classified.

## Why the order matters

1. **Take stock first.** Shadow AI means AI tools used for work without the company's approval. Before you sort any
   tool, find out which tools are in use or planned, who uses each one, for what work and with what data. Ask without
   blame: the reason someone reached for a tool is the need the approved alternative has to meet. Look inside
   software you already bought too, because AI features arrive in routine updates.
2. **Then classify.** Every tool gets exactly one class:
   | Class | What it allows |
   |---|---|
   | Approved | Use by the people, for the work and with the data the register lists |
   | Under evaluation | Use by the pilot team only, until a decision on a set date |
   | Blocked | No company work and no company data; the register names what to use instead |
3. **Then give every block a way out.** Write the alternative before the block is announced. A block with nowhere to
   go works like a ban, and people work around bans, often on personal devices where nobody can see the risk.

## The four risks the stock-take showed

- Data leaves approved systems (customer e-mail addresses pasted into a free tool).
- Personal accounts run on terms the company never agreed to, for example whether the tool keeps what is pasted.
- Nothing records what the tools produced.
- Nothing makes anyone check the output before it is used.

## Follow along: build your own register

Any spreadsheet app works. The menu names below are LibreOffice Calc's; other apps have the same features under
similar names.

- [ ] 1. Open a new spreadsheet. Name the first sheet `Register`. Type a title in A1 and an owner line in A2 (the
      person who owns the list, and who they consult, for example security and legal).
- [ ] 2. In row 4, type the five headers, pressing Tab between cells: `Tool`, `Who uses it`, `Data it touches`,
      `Class`, `Instead, or next step`. Press Enter at the end.
- [ ] 3. Add a second sheet named `Stock-take`. List one row per AI tool in use or planned, with who uses it and
      what data it touches.
- [ ] 4. Select those rows (drag over them), copy them (Ctrl+C), go back to `Register`, click the first empty row
      under the headers and paste (Ctrl+V).
- [ ] 5. Make the Class column a closed list: select its cells, then Data > Validity, Allow: List, entries
      `Approved`, `Under evaluation`, `Blocked` (in Excel and Google Sheets: data validation, list). Optional
      colors: Format > Conditional > Condition, cell value equal to each class, with the styles Good, Neutral and
      Bad. In Calc the list opens from the small button at the cell's lower right corner.
- [ ] 6. Give every row a class, from the list or by typing the word.
- [ ] 7. For every Blocked row, write what to use instead. For every Under evaluation row, write the next step and
      the decision date. For every Approved row, write its condition or next step.
- [ ] 8. Under the table, add one line for anything the register does not list: `Not on the list? Ask first.`
- [ ] 9. Publish it where everyone can read it, with the owner's name. Review it whenever a tool, or a tool's AI
      features, change: a tool that adds an AI feature gets classified again.

**Clean-up:** nothing was created on any account. Keep your file, or delete it.

## Making it one that people follow

- Published where everyone can read it, with the owner named.
- Every class has its reason, and every block names an alternative.
- Every evaluation ends in a decision on a set date, so "not yet" never becomes a silent "no".
- One rule covers everything not listed: ask first.
- Changes to the list go to the body that decides on AI use (later in the course: an AI governance council).

## Sources (checked on 2026-11-27)

- AWS Certified AI Business Strategist (AIB-C01) exam guide, Domain 1, skill 1.2.4:
  https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01-domain1.html
- AWS whitepaper, "Navigating the security landscape of generative AI", section "Shadow generative AI" (outright bans
  or slow adoption push people toward consumer apps; approved tools reduce shadow AI and show how AI is used):
  https://docs.aws.amazon.com/whitepapers/latest/navigating-security-landscape-genai/shadow-generative-ai.html
- AWS blog post, "Govern AI Adoption Before It Governs You" (discovery first, including AI inside software already
  approved; block the highest-risk tools only after the approved alternative is live):
  https://aws.amazon.com/blogs/migration-and-modernization/govern-ai-adoption-before-it-governs-you/
