# Follow-along steps: evaluating options in AWS Marketplace

Lesson 32 · Domain 2 · Task 2.1

You read AWS Marketplace the way a buyer does. You search for a business need, read one product listing from top
to bottom, search its contract for the words your rules care about, look at a different kind of offer for the
same need, and write down what the page cannot tell you. It takes about 20 minutes.

What you need: a web browser. You don't need an AWS account, and you don't sign in. You only read, so nothing is
bought, nothing is created and there is nothing to delete at the end.

Screens and wording were checked on 28 November 2026. Listings change often: prices, positions in the results and
even whole listings can be different when you follow along. If a listing from the lesson is gone, pick any
meeting-notes product with a public price and any professional-services listing for the same need. The steps stay
the same.

## Before you start

- [ ] Open a new browser window. You don't need to sign in anywhere.
- [ ] Have something to write on: a notes file or the table at the end of this sheet.
- [ ] One rule for the whole exercise: never choose **View purchase options**, **Request private offer**,
      **View Trust Center**, **Ask agent mode** or any other button that subscribes, asks for a quote or contacts a
      seller. This exercise only reads.

## Part 1: search for the need

1. [ ] **Open AWS Marketplace.** Go to `aws.amazon.com/marketplace`. The header offers **Sign in**; you don't need it
       to read listings.
2. [ ] **Search for the need.** Click in the search box at the top, type `meeting notes` and press Enter. The
       results open in the same tab.
3. [ ] **Skip the summary at the top.** The results page may open with a generated overview of a few listings. It
       is a summary, and none of it is a seller's terms, so go to the results themselves.
4. [ ] **Read the filters as questions.** Under **Refine results**, open **Delivery methods**. It only lists the
       methods; nothing is filtered. Note four of them:
       - **SaaS** (software as a service): the seller runs the software in its environment and you use it.
       - **Amazon Machine Image** and **Container Image**: software that runs in your own AWS account.
       - **Professional Services**: firms that do the work with you.
       Further down, note the headings **Pricing model**, **Free trial** and **Contract type**: the other questions a
       buyer asks first. Don't click them.
5. [ ] **Read a result card before you open it.** Each card shows the product's name, who sells it ("By ..."),
       badges such as **Deployed on AWS**, and a one-line claim. Pick a meeting-notes product with a public price
       (in the lesson it was the second result, a software-as-a-service product).
6. [ ] **Make a guess.** Before you open the listing, write down what you think its page will tell you about
       recording confidential meetings.

## Part 2: read the listing

7. [ ] **Open the listing.** Click the card's title. The listing opens in the same tab.
8. [ ] **The header.** Read **Sold by** (who you would sign the agreement with), the badges, the one-line claim
       and the number of ratings. The tabs (Overview, Features, Pricing, Legal, Usage, Support, Similar products,
       Reviews) are a good reading order. You can click them or scroll; the lesson scrolls.
9. [ ] **Overview: find the claim.** Read the overview and mark the sentence that makes a promise about your data.
       It is the seller's claim, check 1 below.
10. [ ] **Details: the delivery method.** In the **Details** box, read **Delivery method** and **Deployed on AWS**.
        "Deployed on AWS" is AWS's badge for a product that runs entirely on AWS infrastructure.
11. [ ] **Open the full overview.** Choose **Show more**. Read the vendor's own text for anything about extra costs
        and about recording consent. In the lesson, the text said the product puts AWS resources into the buyer's
        own account, at an estimated $1-2 per one-hour meeting, and that the buyer is responsible for complying
        with recording consent laws.
12. [ ] **Pricing.** Read the first sentence: it names the pricing model (in the lesson, usage-based: you pay for
        what you use, no end date, cancel any time). Read the line under it about AWS infrastructure costs. Then
        read the price table. Note what it doesn't say, for example whether a price is per person or per account.
13. [ ] **Refund policy.** Read the seller's refund policy, just below the price.
14. [ ] **Legal.** Read **Vendor terms and conditions**: subscribing means accepting the vendor's End User License
        Agreement (EULA). Then read the **Content disclaimer**: vendors are responsible for their descriptions, and
        AWS does not warrant that they are accurate.
15. [ ] **Support.** Read what the seller offers: in the lesson, an email address and documentation, with no
        response times.
16. [ ] **Reviews.** Scroll to **Ratings and reviews** and note the number of ratings. In the lesson there were
        none yet.
17. [ ] **Check your guess.** Did anything on the page speak about confidential meetings? In the lesson, nothing
        did.

## Part 3: search the contract

18. [ ] **Open the EULA.** In the **Legal** section, choose the link to the End User License Agreement. It opens in
        a new tab. In the lesson it was the **Standard Contract for AWS Marketplace** (25 pages), a standard EULA that
        many sellers use, so a legal team can review it once.
19. [ ] **Search it.** Press Ctrl+F (Cmd+F on a Mac) and type `consent`. Read where it lands. In the lesson it
        landed on section 7.2.2: the buyer obtains the consents and gives the notices. Read 7.2.3 just below it too:
        the seller may use buyer data only to provide the product.
20. [ ] **Search for a second word.** Select the search text, type `machine learning` and note the count. In the
        lesson it was 0 of 0: the contract never names AI or model training.
21. [ ] **Close the contract.** Press Escape, then close the tab (Ctrl+W, or Cmd+W on a Mac). Don't download it.

## Part 4: a different kind of offer

22. [ ] **Back to the results.** Use the browser's back button until you are on the results for `meeting notes`.
23. [ ] **Open a professional-services listing.** Pick a result whose card offers services for the same need (in
        the lesson it was the third result: a firm that sets up a meeting assistant with you, in your own AWS
        account).
24. [ ] **Read three things.** **Delivery method** in Details (Professional services); **Pricing** ("Custom pricing
        options": there is no public price, and you get one by requesting a private offer, pricing and terms the
        seller negotiates with you); and, if the listing has one, the **Compliance** section, which points to the
        seller's trust center. AWS doesn't audit, certify or verify those compliance claims.

## Part 5: what the page can't tell you

25. [ ] **Fill in the table.** For each of the four checks for a vendor proposal, write what the listing showed
        and what you still have to ask. The lesson's answers are in the second table.

| Check | What the listing showed | What to ask before signing |
|---|---|---|
| The claim | | |
| The full price | | |
| Your data | | |
| Service and exit | | |

The lesson's answers, for the listing it read:

| Check | What the listing showed | What to ask before signing |
|---|---|---|
| The claim | The vendor's own words; no reviews | A reference customer like us |
| The full price | A usage price, plus AWS infrastructure costs in your account | The price for your volume, all in; what changes at renewal |
| Your data | Standard terms limit its use to providing the product; training is not named | Where recordings are kept; no training on them, in writing |
| Service and exit | Email support; no refunds; cancel any time | Support commitments; how you leave with your data |

Add the conditions of your own organization. For a meeting-notes tool they include: everyone in a meeting knows
and agrees before anything is recorded, confidential meetings are not recorded, and the seats actually used are
tracked.

26. [ ] **Decide what happens next.** The questions go to the seller in writing, and the answers go into the
        contract (or into a private offer) before anything is signed.

## Clean-up

Nothing to clean up: you only read. Close the browser tabs you opened.
