# Data readiness checklist: Lindmoor Home

A worked example for the case company used throughout the course. Lindmoor Home, its people and its numbers are
fictional. A blank copy of this checklist is in `data-readiness-checklist-blank.md`.

## How to use it

1. Write down the initiative and the data it needs.
2. Map where each source lives and what connects it to the others.
3. Run the six checks and write the evidence for each.
4. Give a verdict and name the gap to close first.

Readiness belongs to one initiative. Lindmoor's readiness assessment scored its data quality 2 out of 5 overall,
yet below, one initiative is ready now and another is not ready at all.

## Lindmoor's data map

| Source | What it holds | Where it lives | Joins to |
|---|---|---|---|
| Store till system | Store sales and store returns, 7 years; return reasons typed as free text | Lindmoor's own data center | Reaches the data warehouse weekly; no customer ID shared with online |
| E-commerce platform | Online orders, returns, browsing, product pages; 4 years in the current platform | AWS | Reaches the data warehouse nightly; older history archived in another format |
| ERP | Purchasing, inventory, suppliers, finance, the product master (38,000 products) | Lindmoor's own data center | Extracts reach the data warehouse nightly |
| Warehouse management | Stock movements, deliveries | Three distribution centers | Not joined to store data |
| Contact-center platform | Calls, chats, e-mails, case notes; transcripts with personal data | Run by its vendor | Not loaded into the data warehouse |
| Loyalty and marketing platform | 3.1 million members, purchase history, e-mail consent | Run by its vendor | The only link between some store and online customers (about 55 % match) |
| Policy and product documents | About 1,400 documents | A shared drive and a wiki | Not applicable (documents) |
| Pricing spreadsheets | Weekly prices from 22 category managers | Spreadsheets, uploaded to the ERP | Through the ERP |
| Promotions history | The last 2 years, incomplete | Spreadsheets | Nothing |

**The silo in one line:** a store customer and an online customer are linked only through the loyalty number, which
matches about 55 % of customers. There is no single customer view.

## Worked check 1: demand forecasting

**What it does:** forecasts units by product, store and week, for 22 category managers and 6 replenishment planners.
**Data it needs:** store sales, online orders, promotions, prices, inventory, season and holidays, local weather.

| # | Check | Evidence | Mark |
|---|---|---|---|
| 1 | Available | 7 years of store sales and 4 years of online orders exist, but the promotions history covers only the last 2 years | Fail |
| 2 | Accessible | Store sales, online orders and ERP extracts reach the data warehouse; the promotions spreadsheets do not | Partial |
| 3 | Joined up | Store sales and online orders sit in separate systems and are not joined | Fail |
| 4 | Good enough | Store sales are clean, but the pandemic years distort demand (representativeness); promotions are incomplete (completeness); weeks when a product was out of stock show less demand than there was | Partial |
| 5 | Permitted | Sales by product, store and week need no personal data | Pass |
| 6 | Owned | The joined sales and promotions data does not exist yet, so nobody owns it; settle this with the data strategy | Open |

**Verdict: Not ready.** The forecast waits for the shared data foundation in the year-one plan (about $750,000:
one customer ID, the promotions history, and contact-center data in the warehouse). The data work starts now; the
forecast goes live in wave two, once the foundation is in place. A smarter model cannot learn from sales that were
never joined.

## Worked check 2: customer support assistant

**What it does:** answers service staff's questions from the company's policy and product documents, with
citations; a person checks every answer in phase one.
**Data it needs:** the policy and product documents, and the contact reasons; no customer data for policy questions.

| # | Check | Evidence | Mark |
|---|---|---|---|
| 1 | Available | About 1,400 documents exist: policies, product guides, care and assembly guides | Pass |
| 2 | Accessible | They sit in a shared drive and a wiki the team can reach | Pass |
| 3 | Joined up | One kind of source, and no customer records to link | Not needed |
| 4 | Good enough | An audit found about 1 in 5 documents out of date or contradicted by a newer one (accuracy, timeliness); contact reasons are tagged inconsistently (consistency) | Fail |
| 5 | Permitted | No customer data is needed; chat transcripts, which hold personal data, stay out | Pass |
| 6 | Owned | Owners are unclear for many documents | Fail |

**Verdict: Ready after fixes.** Clean the documents, name their owner and confirm each policy with the team that sets it before the pilot; the assistant's
running cost already includes one content owner to keep them current.

## Worked check 3: marketing content

**What it does:** drafts product descriptions and e-mail variants; a copywriter reviews and approves every text.
**Data it needs:** product attributes from the product master, the brand voice guide, past approved copy.

| # | Check | Evidence | Mark |
|---|---|---|---|
| 1 | Available | The product master, the brand voice guide and past approved copy exist | Pass |
| 2 | Accessible | The product master is in the ERP, whose extracts reach the warehouse nightly | Pass |
| 3 | Joined up | One main source per product | Not needed |
| 4 | Good enough | Attributes are incomplete for about 30 % of products, so some drafts need facts added by hand | Partial |
| 5 | Permitted | No customer data for product pages | Pass |
| 6 | Owned | Not stated in the case: confirm who keeps the product master and the brand voice guide current | Check |

**Verdict: Ready now.** The gaps are closed inside the work: facts are added by hand where attributes are missing,
and every draft is reviewed before it is published.

## Try it yourself: returns fraud detection

Run the six checks on the returns fraud model before you read the answer below.

**Data it needs:** store and online returns, ID scans at the desk, the 2,300 confirmed fraud cases of the last 3 years.

<details>
<summary>One way to fill it in</summary>

| # | Check | Evidence | Mark |
|---|---|---|---|
| 1 | Available | 7 years of store returns, online returns, ID scans; only about 2,300 confirmed fraud cases, a small labeled set | Partial |
| 2 | Accessible | Store returns reach the data warehouse weekly with store sales, online returns nightly with online orders; the ID scans stay in the till system | Partial |
| 3 | Joined up | No shared customer ID: a customer who returns in a store and online can look like two different people | Fail |
| 4 | Good enough | Return reasons are free text typed at the desk; confirmed cases show where investigators looked as well as where fraud was | Partial |
| 5 | Permitted | ID scans are personal data: security and legal approval, and a fairness assessment, before any model | Check |
| 6 | Owned | Not stated in the case | Check |

**Verdict: Not ready for a model.** Start with rules: enforce the existing receipt-less return rule in the till
system, which is cheap, quick and explainable, and bring the model later, after the shared data foundation and a
fairness review.

</details>

## Three things to remember

- Ask "ready for what?" first. The same data can be ready for one initiative and not for another.
- Clean data in a silo is still not ready: quality is judged inside one system, readiness against everything the
  initiative needs.
- When a model underperforms, check what data it could see before you blame the data's quality or the algorithm.
