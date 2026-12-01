# Practice exam 1: 65 questions

**Checked on 28 November 2026.** Sit the questions first, timed: 130 minutes (2 minutes a question). Then mark your answers with the key and watch the review.
Run the four steps on every question: role and goal, constraint words, eliminate, choose.
65 questions is this course's own assumption for a full practice exam: AWS has not published the question count of the standard exam.

## Part 1: questions 1 to 13 (26 minutes)

**1.** A construction firm will use an AI tool that suggests which workers are offered overtime shifts, starting April 1. Fairness tests across age groups and crews are done in 2 of its 5 regions; the other 3 need 6 more weeks. The operations director wants to keep both the date and the tests. What should the director do?

- A. Launch in all 5 regions on April 1, and run the remaining fairness tests on live shift offers as they happen.
- B. Hold the launch in every region until the fairness tests in all 5 regions are finished, about 6 weeks late.
- C. Remove age from the tool's inputs, then launch in all 5 regions on April 1 without the remaining tests.
- D. Launch on April 1 in the 2 tested regions, and add each other region once its fairness tests pass.

**2.** A trucking company's AI council has the chief information officer and 3 data scientists. Its first proposal: in-cab cameras whose AI flags drowsy drivers, filming drivers' faces on every shift. The chief executive wants the council to approve or reject it within a month and answer for the result. Who should join the council before it decides?

- A. Two more data scientists, so the council can judge the camera model's accuracy before it approves anything.
- B. Legal and privacy, security, and the head of fleet operations, whose drivers and routes the cameras affect.
- C. A representative of the camera vendor, with a vote, so the council hears how the product really works.
- D. No one: the chief executive should decide alone, since one person can answer for the result faster.

**3.** An event venue operator's board approved $2 million for AI. The finance chief wants it to cut staffing costs, the marketing chief wants dynamic ticket prices, and the operations chief wants crowd safety. Ticketing data is clean and the platform is ready. Vendor demos start next week. What should the strategy lead recommend before money is committed?

- A. Split the $2 million three ways, so each chief funds a pilot for the priority that chief has named.
- B. Have the leadership team agree on the one or two business outcomes AI must serve this year, each with an owner.
- C. Run a full readiness review of data quality and the platform, and choose a use case once the scores are in.
- D. Let the vendor demos decide: fund the use case whose demo shows the biggest return, and align leaders afterward.

**4.** A grocery delivery service piloted AI that writes weekly recipes for its meal-kit boxes, and the pilot met its targets. Last month the board decided to close the meal-kit line within the year and put all growth into same-day grocery delivery. The pilot's vendor wants to sign a 2-year contract. What should the portfolio lead recommend?

- A. Scale the recipe tool to every meal-kit customer, since it met its targets and a good result deserves more funding.
- B. Pause the pilot and keep the vendor's offer open until the board says more about the meal-kit line's future.
- C. End the pilot now, keep its reusable parts and lessons, and move its team to work that serves same-day delivery.
- D. Sign the 2-year contract at a lower price, so the recipe tool can be reused if the meal-kit line ever returns.

**5.** An elevator maintenance company's technicians use an assistant built on a foundation model, with a knowledge base of its repair manuals. Spot checks show 96% of answers correct, cited and in the step-by-step format the prompt sets, against a 90% target. A vendor offers to fine-tune the model on the manuals for $80,000. What should the service director decide?

- A. Decline the fine-tuning, keep the current setup, and spend on keeping the manuals in the knowledge base current.
- B. Accept the fine-tuning, so the model holds the manuals itself and no longer needs to search the knowledge base.
- C. Accept the fine-tuning and remove the knowledge base, so the company stops paying to search the manuals.
- D. Decline the offer and train a custom model from scratch on every repair record the company has ever kept.

**6.** A car maker will launch an AI assistant next month that answers its dealerships' service advisors' questions about warranty coverage. A wrong answer can cost a customer a free repair or the car maker a claim it shouldn't pay. The program lead must set how the assistant is monitored once it is live. Which TWO mechanisms should the lead require? *(Select two.)*

- A. A weekly review of a sample of answers against the current warranty terms, with an error rate that alerts a named owner.
- B. A dashboard of uptime, response time and cost per answer, with alarms that go to the technical team only.
- C. One accuracy test on 500 questions before launch, repeated once a year when the warranty terms are renewed.
- D. A log of every conversation, kept for 10 years so that any answer can be traced if a dispute arises later.
- E. A one-click way for service advisors to flag a wrong answer, with flags read every week by the same owner.

**7.** A clinical laboratory wants a model that predicts which blood samples will arrive too damaged to test, so couriers can be rerouted. It has 4 years of pickup times, routes and temperatures, but it never recorded which samples were rejected on arrival. The lab director wants the model within 6 months. What should the director do first?

- A. Train the model on the 4 years of pickup, route and temperature records, and let it find which samples were damaged.
- B. Ask the technical team for the largest model available, since a larger model needs fewer records to learn from.
- C. Start recording, for every sample, whether it was rejected on arrival and why, so a model has outcomes to learn from.
- D. Have a generative AI tool fill in the missing rejection results in the old records, so training can start at once.

**8.** A restaurant chain's head office approved an AI tool for drafting supplier orders and staff schedules. Kitchen managers won't try it: in a business built on food-safety audits, they say, one AI mistake could fail an inspection. The operations chief wants managers trying it this quarter without raising audit risk. What should the chief do?

- A. Make the tool required for every order and schedule from next month, and track each manager's usage in reviews.
- B. Wait until the managers raise the idea themselves, since pushing a cautious culture only hardens it.
- C. Set clear rules for safe first uses: drafts a manager approves, no food-safety records, and light reviews for low risk.
- D. Let each kitchen use whatever AI tools its manager prefers, so managers try AI in their own way.

**9.** A health insurer's operations lead must tell finance how soon an AI tool that pre-checks claim forms pays back. Building it costs $300,000 and training staff $60,000, both once. Running it costs $15,000 a month. It saves $75,000 a month, banked by not renewing contract staff. What is the payback period?

- A. About 6 months: the $360,000 of one-time costs divided by the $60,000 a month the saving leaves after running costs.
- B. About 4.8 months: the $360,000 of one-time costs divided by the full $75,000 the tool saves each month.
- C. About 5 months: the $300,000 build cost divided by the $60,000 a month the saving leaves after running costs.
- D. About 24 months: the $360,000 of one-time costs divided by the $15,000 a month it costs to run the tool.

**10.** A chemical manufacturer is choosing an AI assistant for its plant engineers, who will paste process recipes into it. One vendor says its model learns from every chat, so it gets smarter each week. The plant director must keep the recipes confidential while saving engineers' time. What should the director conclude?

- A. Answering a chat doesn't change the model, so getting smarter means chats are kept for retraining: the recipes would become training data.
- B. The model updates itself during each chat and then forgets it, so the recipes are safe once each chat has ended.
- C. Every foundation model learns from the chats it receives, so any vendor's assistant puts the recipes at the same risk.
- D. The claim is only about accuracy, so the director should ask the vendor to prove the weekly gains before choosing.

**11.** A medical device maker sells infusion pumps to hospitals in a market of many small makers, none of which uses AI yet. It holds 12 years of usage and fault data from 40,000 pumps in service. The strategy director must decide where AI investment goes first, and the budget covers one major initiative. Which approach should the director choose?

- A. Wait until a rival launches AI features, then copy the one that customers respond to, since following is cheaper.
- B. Match whatever the largest rival does next, since in a crowded market the biggest player sets the pace.
- C. Move first with AI that predicts pump faults from its own fault data, a lead rivals without that data can't copy quickly.
- D. Launch AI features across all its products at once, so it holds the first place in every category before rivals act.

**12.** A brewery's AI forecast of orders from bars and stores keeps going wrong, because sales, billing and delivery each hold their own version of every customer account, with different names and addresses. The data science team cleaned the records once last year; the conflicts came back. The commercial director wants forecasts that stay reliable. What should come first?

- A. Have the data science team clean the three systems' records again before every retraining of the forecast.
- B. Train the forecast on all three versions of each account, so the model learns to work around the differences.
- C. Agree one master record per customer account, a business owner for customer data, and stewards who fix conflicts as they arise.
- D. Make IT the owner of the customer data, since it runs all three systems and can see every record.

**13.** A food processor's model predicts how many days each batch of chilled meals stays fresh. Whether a batch really spoiled early is known only 6 weeks after it ships. Suppliers and recipes change often. The quality director must plan how the model is monitored so a decline is caught early. Which TWO should the plan include? *(Select two.)*

- A. Retrain the model every night on the newest batches, whether or not anything about the batches has changed.
- B. Check every week whether incoming batch data, such as suppliers and ingredients, still looks like the data the model learned from.
- C. Compare each prediction with the batch's real shelf life once it is known, and retrain when the error passes an agreed level.
- D. Check the model's accuracy once a year, at the annual food-safety audit, and retrain it if the auditors ask for it.
- E. Watch the servers' uptime and response times, since a model that answers quickly is a model that is still working.

## Part 2: questions 14 to 26 (26 minutes)

**14.** A home-health agency will use a model to set how many weekly visit hours each patient gets. State rules require that every patient can be told the reasons for the hours assigned. Model 1 is 3 points more accurate but gives no reasons; Model 2 gives each decision's main reasons. Which should the care director choose?

- A. Model 1, and have care coordinators write a reason for each decision afterward, based on what the patient's file shows.
- B. Model 2, because the rules require reasons for every decision, and record the accuracy given up and why it was accepted.
- C. Model 1, and tell each patient that a model set the hours, which meets the duty to be open about AI's role.
- D. Neither, until a model can be found or built that is both the most accurate and able to give its reasons.

**15.** An advertising agency ran a 2-day AI hackathon on approved tools. Teams built 15 prototypes and staff loved it, but a month later almost nobody uses AI in client work. The managing director wants AI skills that stay in use across the agency this year. What should the director do next?

- A. Hold a hackathon every month, so the energy of the first one never has time to fade between events.
- B. Turn the strongest prototypes into proof-of-concept projects on real client work, with time set aside and expert help.
- C. Ask the technical team to choose a more advanced AI tool, since staff will use one that does more on its own.
- D. Give a prize for the best prototype, so staff see that leaders value the ideas the hackathon produced.

**16.** A shipping line's draft business case for an AI tool that plans container loading counts its build cost, its running cost and the fuel it saves. The finance lead asks for a complete ROI before approving it. The tool will be used by 200 port planners and needs a model owner after launch. Which TWO costs should the draft add? *(Select two.)*

- A. The $400,000 the line spent last year on a loading pilot it canceled, since it was spent on the same problem.
- B. The fuel the ships burn each year, since lowering that fuel bill is the reason the tool is being built.
- C. Training the 200 planners to use and check the tool, including the hours they spend away from their usual work.
- D. Monitoring the tool's plans after launch, with the owner's time and the retraining that monitoring will trigger.
- E. The planners' full salaries for the year, since every planner will use the tool in some part of their work.

**17.** A wind-energy developer blocked a public AI chatbot after engineers pasted turbine site data into it. Within 2 months, managers find engineers using the chatbot on personal phones, now out of sight. The chief information officer must protect site data while keeping the engineers' time savings. What should the chief information officer do?

- A. Extend the block to personal devices on site, and warn that using unapproved AI tools for work will lead to discipline.
- B. Lift the block, since engineers use the chatbot anyway, and remind them in writing not to paste site data into it.
- C. Offer an approved AI assistant that keeps company data inside the company, and publish which tools are approved or blocked.
- D. Keep the block until a full review of every AI tool on the market is complete, then approve the best one.

**18.** A tax advisory firm plans to launch a chat assistant that answers clients' tax questions in the US, Canada and Germany in the same week. Legal has reviewed only home-country rules. The chief operating officer wants all 3 markets live this quarter without breaking any country's law. What should the chief operating officer do?

- A. Launch in all three countries at once, since the same model gives the same answers wherever clients are.
- B. Have legal review each country's rules on AI, data protection and tax advice, and launch in each country once it passes.
- C. Add a note to every answer saying it isn't tax advice, then launch in all three countries in the same week.
- D. Ask the AI provider to confirm in writing that its model complies with the law in all three countries.

**19.** A school district wants a 3-month pilot of an AI assistant that helps 50 teachers draft lesson plans. IT proposes buying $250,000 of servers to run an open model on site. The superintendent wants to learn whether teachers find it useful before committing the district's limited budget. Which approach fits best?

- A. Buy the servers now, since owning the hardware will be cheaper over many years if the pilot succeeds.
- B. Delay the pilot to next year's budget, so the servers can be bought without cutting other spending.
- C. Buy half the servers for the pilot, and the rest only if the 50 teachers ask for more capacity.
- D. Pilot on a managed foundation model service paid per use, and decide on hardware only once its value is proven.

**20.** A software company runs 9 AI features in production across 4 product lines. All are built from shared components on one internal platform, one governance board applies the same review to every feature, and new teams use the patterns to launch in weeks. Which maturity level best describes the company?

- A. Experiment, because the company keeps adding new AI features, and each one still starts as a pilot.
- B. Launch, because several solutions are in production and measured, each one governed on its own terms.
- C. Scale, because AI runs across product lines on shared, reusable parts under one standard way of governing it.
- D. Envision, because each product line still decides for itself which AI use cases matter most to its customers.

**21.** A semiconductor maker gives its 300 firmware engineers an AI code assistant. Customers wait 10 weeks on average for a requested firmware feature, and the chief technology officer must show the board what the assistant is worth in business terms. Which outcome should the assistant be mapped to?

- A. The number of lines of code the assistant suggests each day, counted across all 300 engineers.
- B. The share of the engineers who open the assistant at least once a week, tracked from the first month.
- C. The assistant's score on a public coding benchmark, compared with the scores of rival code assistants.
- D. The time from an approved feature request to a firmware release customers can install, against today's 10 weeks.

**22.** A farming cooperative uses a model to set how much each member is advanced before harvest. It learned from 8 years of large valley farms. After a merger, it now also scores small hillside farms, which get far lower advances than their harvests later justify. The cooperative's manager must find where the bias entered. Where did it enter?

- A. In the labels, because the valley farms' past harvests were recorded wrongly in the years the model learned from.
- B. At deployment, because the model is now used on hillside farms, which are unlike the farms it learned from.
- C. In use, because the cooperative's staff override the model's advances more often for hillside members.
- D. In the design, because the model was built to predict harvests rather than to set advances directly.

**23.** A news publisher is buying an AI tool that drafts article summaries. The supplier points to its ISO/IEC 42001 certificate as proof the tool is safe to use. The editor-in-chief must decide which checks the publisher still needs before readers see any summary. What does the certificate tell the publisher?

- A. That every AI tool the supplier sells has been tested and certified as accurate and free of unfair bias.
- B. That an independent body audited how the supplier manages AI risks, not that this tool's summaries are accurate.
- C. That the publisher's own AI risks are covered by the supplier's system, so it needs no checks of its own.
- D. That the supplier describes its machine learning systems with the shared vocabulary that ISO/IEC 42001 defines.

**24.** A fashion retailer's merchandising director will present an AI plan to a board that uses AI, machine learning and generative AI as if they meant the same thing. The plan's budget lines are split by these terms, so the slides must use them correctly. Which TWO statements belong in the slides? *(Select two.)*

- A. Generative AI is a kind of machine learning: its models learn from data, then create new content such as text or images.
- B. A model that predicts next season's sales of each size is machine learning, even though it creates no new content.
- C. Generative AI is a separate field from machine learning, so its tools need no data to learn from.
- D. Any system that follows rules people wrote, such as a discount calculator, counts as machine learning.
- E. AI and machine learning mean the same thing, so the two budget lines can be merged into one.

**25.** A pet supply retailer gets about 30 claims a year from customers whose pets fell ill after eating a recalled food. Each claim needs a compensation decision and a careful conversation with a grieving owner. A vendor offers AI to decide the payouts. The customer care director must protect trust and keep someone answerable. What should the director do?

- A. Keep a trained person deciding every claim, with a written guideline for payouts and someone named to answer for each one.
- B. Let the AI decide each payout, and have a person review a decision only when the customer appeals it.
- C. Let the AI decide each payout and write the letter to the customer, with a person checking the tone before it goes.
- D. Train a model on the past claims first, and switch to it once it matches what staff decided in most cases.

**26.** A seed company sells seed to farmers once a season through dealers. Its AI already predicts the best planting dates and varieties for each field from soil and weather data. The board asks the strategy lead for an AI initiative that gives the company a new way to earn money. Which initiative should the strategy lead recommend?

- A. A planting service for farmers, priced as a share of the extra harvest each farm gets from following its advice.
- B. An AI forecast of seed demand by region, so the company produces the right amount of each variety every year.
- C. An AI assistant that answers dealers' questions about varieties, so they spend less time calling the sales team.
- D. AI that drafts the company's seasonal catalogs and dealer newsletters, so the marketing team publishes them faster.

## Part 3: questions 27 to 39 (26 minutes)

**27.** A city transit agency launched AI that predicts bus arrival times in its riders' app. The goal is 15% fewer complaints about waiting within a year. At week 4, the program director must tell the board whether the project is on track, long before a year of complaint data exists. Which TWO signals best predict success? *(Select two.)*

- A. The number of complaints about waiting received in the first 4 weeks, compared with the same weeks last year.
- B. The number of news stories about the new feature, since press attention shows public interest in it.
- C. The vendor's accuracy score on its own test data, measured before the agency signed the contract.
- D. The live location feeds from every bus connected on schedule, and passing the data checks agreed before launch.
- E. The share of riders who open the predicted arrival times each week, rising week by week since the launch.

**28.** An airport operator's concessions manager reviews a vendor tool for terminal shops. It reads shelf photos taken each hour, finds empty spaces, and writes a short restock note in plain words for each shop. The vendor calls the whole tool generative AI. The manager must budget each part under the right kind of AI. Which description is correct?

- A. All of it is generative AI, because the tool works with images and produces text that people read.
- B. All of it is rule-based automation, because it compares each shelf with a fixed layout the shops agreed on.
- C. Finding empty spaces in photos is machine learning; only writing the restock note is generative AI.
- D. Finding empty spaces is generative AI, and writing the restock note is a machine learning prediction.

**29.** A waste management company has 2 AI needs. Staff want meeting notes summarized, which many products already do. Operations wants routes planned from fill-level sensors in its 80,000 bins, data no rival has. The chief operating officer has one small data team and wants both running within a year. Which sourcing plan fits best?

- A. Build both with the small data team, so the company owns and controls every AI system it uses.
- B. Buy ready-made products for both, so the company runs nothing itself and the data team stays free.
- C. Buy a ready-made product for the meeting notes, and build the route planning on its own sensor data.
- D. Build the meeting-notes tool in-house, and buy the closest ready-made product for route planning.

**30.** An auto parts distributor generates product images and descriptions with an Amazon model through Amazon Bedrock, with the content filters on. The marketing director asks who owns the generated content and what protects the company if a rival claims an image copies its work. What should the director be told?

- A. AWS owns the output because its model made it, so the distributor needs a separate license to use the images.
- B. AI output belongs to no one, so rivals may reuse it freely and the distributor has no protection against claims.
- C. AWS's protection covers any claim, even for images made from a rival's photos that the team uploaded as inputs.
- D. Under AWS's terms the output is the distributor's content, and AWS defends claims against its listed models' output, within limits.

**31.** A membership association will buy an AI tool that recommends continuing-education courses to its 40,000 members. Procurement's draft request for proposal scores vendors on price and features only, and a responsible AI review is planned after the contract is signed. The program manager wants risks handled without delaying the purchase. What should the program manager do?

- A. Keep the draft as it is, and run the responsible AI review during onboarding, once the chosen vendor is under contract.
- B. Write fairness, privacy and explanation requirements into the request now, and score vendors on them with price and features.
- C. Run the responsible AI review just before launch, when the tool is set up with real member data.
- D. Wait for complaints after launch, and add responsible AI requirements only if members report a problem.

**32.** A hospital's patient-relations team of 12 handles 3,000 contacts a month: most ask about parking, visiting hours or bills, and about 150 are complaints about care. The director will add an AI assistant and wants each kind of contact handled where people or AI do it best. How should the director redesign the team's work?

- A. Let the AI handle every contact, complaints included, and reduce the team to a few people who audit its replies.
- B. Keep the team answering every contact as now, and use the AI only to suggest wording that staff may ignore.
- C. Let the AI answer complaints about care first, with staff checking the tone of each reply after it has gone out.
- D. Let the AI answer routine questions, and move staff to care complaints and to reviewing the AI's answers each week.

**33.** A payments processor's 40 dispute analysts each write their own prompts to have a foundation model summarize chargeback cases. The summaries vary in content and layout, and auditors can't compare them across analysts. The disputes manager wants consistent summaries next month without adding cost. Which approach should the manager choose?

- A. Move to a larger, more capable foundation model, which will write better summaries whatever prompt each analyst uses.
- B. Let each analyst keep refining their own prompt until their summaries improve, and compare the results in a month.
- C. Create one shared prompt template that sets the role, the case facts to include, the limits and a fixed summary layout.
- D. Fine-tune the model on 2 years of past summaries, so that it learns the layout the auditors want to see.

**34.** An elder-care provider has a capable data team, a modern data platform and an AI council that reviews every use. Yet after a year, its care managers' ideas, such as fewer night-time falls, never become projects: the data team doesn't know what to build, and care managers can't say what data would help. Which gap is holding the provider back?

- A. A people gap: no one who can turn care managers' problems into clear questions the data team can work on.
- B. A technology gap: the data platform needs more capacity before the data team can take on new projects.
- C. A governance gap: the AI council should review ideas earlier, before care managers bring them forward.
- D. A process gap: the provider needs a fixed form on which care managers must write each idea before review.

**35.** A public library system uses AI to catalog new books, cutting the time from delivery to shelf from 3 weeks to 2 days. The director must show the city council why the benefit will keep growing after the first year's time savings. Which argument should the director make?

- A. The cataloging tool is unique to the library, so other library systems can't match the service it provides.
- B. The staff hours saved in the first year can be cut from the budget, a saving the city keeps every year after.
- C. The tool's accuracy at launch will stay as high as it is today for as long as the library uses it.
- D. New books reach patrons sooner, borrowing data arrives sooner, and buying improves: each gain feeds the next.

**36.** A call-center outsourcer's AI program is sponsored by an IT manager who has no budget authority and no say over the service floors. After 4 months, team leads won't free staff time for training, and the program has stalled. The chief executive wants momentum back this quarter. Who should sponsor the program?

- A. The AI vendor's account manager, who knows the product best and is keen to see the program succeed.
- B. The most enthusiastic team lead, who already uses the tool every day and helps colleagues with it.
- C. The chief operating officer, who owns the service floors' results and the budget to free staff time.
- D. An outside consultant hired for the quarter, who can report on the program without taking sides.

**37.** A consulting firm vets every new client: fixed checks on sanctions lists, conflicts of interest and a minimum fee, plus a judgment about whether the client will pay late, which partners make from experience. The firm holds 8 years of billing records. The risk director wants faster, consistent vetting. Which approach should the director choose?

- A. Write every check as fixed rules, including late payment, using thresholds the partners agree on from experience.
- B. Train one model on past client decisions to handle every check, the sanctions and conflict checks included.
- C. Have a generative AI assistant interview each new client and decide on acceptance from the conversation.
- D. Apply the fixed checks as rules, and use a model trained on the billing records to score late-payment risk.

**38.** An eyewear retailer uses AI that scans customers' faces in its app to recommend frames. A data protection regulator has announced an audit of the app next year. The compliance lead must make sure the retailer can show how the AI was approved and how it handles face data. Which records should the compliance lead keep up to date?

- A. The vendor's ISO/IEC 42001 certificate, which covers the retailer's own obligations under data protection law.
- B. The face data's purpose and consent, the risk assessment, test results, and who approved each decision and when.
- C. A summary of the model's accuracy, written once the audit date is announced so that it reflects the latest results.
- D. Every face scan, kept with no time limit, so the auditor can check any recommendation the app has ever made.

**39.** An online learning company's course assistant runs on one provider's foundation model. Another provider's model costs 40% less. The product director wants to switch next quarter without hurting the 2 million learners who use the assistant each month. Which TWO steps should the switch plan include? *(Select two.)*

- A. Run the current test set of real learner questions on the new model, and compare answer quality, cost per answer and speed.
- B. Move all traffic on a fixed date, since the new model scores higher on the provider's own published benchmarks.
- C. Train a model of the company's own from scratch on its course content, so its answers match the current model's.
- D. End the current provider's contract before the switch, so the company stops paying for two models at once.
- E. Keep the current model available during the switch, with an agreed signal for moving learners back if quality drops.

## Part 4: questions 40 to 52 (26 minutes)

**40.** A pharmaceutical company's regulatory team uses a foundation model on Amazon Bedrock, at on-demand rates, to summarize about 200,000 archived study documents every weekend. The summaries are needed by Monday morning. The finance lead wants this job's bill cut without dropping any documents. Which change should the finance lead propose?

- A. Buy a one-year Savings Plan that commits to a steady amount of Amazon Bedrock token use, in exchange for a lower rate.
- B. Move the weekend job to a priority service tier, so the documents are processed sooner and the job ends earlier.
- C. Summarize only the newest half of the documents each weekend, so the job sends half as many tokens to the model.
- D. Send the weekend job as batch inference, which costs about half the on-demand price, since results are needed only by Monday.

**41.** A cruise line's strategy is to grow onboard spending with personalized offers. Its AI work is at the experiment level: 3 pilots ran on sample data. Guest data sits in 4 unjoined systems for bookings, onboard purchases, loyalty and surveys. The strategy chief can fund one investment this year. Which should come first?

- A. An AI center of excellence to roll AI out across every ship and department, ready for enterprise scale.
- B. A second round of pilots in other areas, such as crew scheduling, to widen what the company has tried.
- C. A premium personalization product, bought now and connected to whichever guest systems it can reach.
- D. Joining guest data from the 4 systems into one governed source that the personalization goal needs.

**42.** A bicycle maker's model predicts which dealers will run out of its best-selling bikes in spring. The data team reports 92% forecast accuracy, and the finance chief asks how that number moves revenue. The program manager must show the link in a KPI tree. Which chain should the tree show?

- A. Forecast accuracy, then fewer stockouts of top models at dealers, then more bikes sold in season, then revenue.
- B. Forecast accuracy, then the company's share price, since investors reward companies that use AI well.
- C. Forecast accuracy, then the number of forecasts made each week, then how often dealers open the forecast.
- D. Revenue alone, reported every month, since revenue is the only number the finance chief asked about.

**43.** A nonprofit charity's assistant drafts grant proposals from its program reports, and each draft cites the report behind every figure. Reviewers found 2 drafts citing reports the charity never wrote. The charity has 12 proposals due to funders this month, and the development director can't let one false citation reach a funder. What should the director require?

- A. Connect the assistant to the charity's program reports, so that its drafts draw their figures from the real reports.
- B. Fine-tune the assistant on 10 years of the charity's past proposals, so it learns how the charity cites its sources.
- C. Check every citation in each draft against the report it names before sending, and remove any figure with no real source.
- D. Remove the citations from the drafts, so that funders read the figures without links that might turn out to be wrong.

**44.** A bookstore chain gets 600 messages a week about damaged deliveries. Staff check the order, check stock, send a replacement or refund, and email the customer, across 3 systems. The customer service director wants most cases done without staff while refunds stay under human control. Which kind of AI solution fits?

- A. A chat assistant on the website that explains the damaged-delivery policy and tells customers how to contact staff.
- B. An AI agent that checks the order and stock, arranges the replacement, emails the customer, and sends refunds to staff to approve.
- C. A set of email rules that replies to every damaged-delivery message with the same form for customers to fill in.
- D. A machine learning model that predicts which deliveries are likely to arrive damaged, so packing can be improved.

**45.** A streaming service's leaders have finished envisioning: they chose AI-written show descriptions in 6 languages to raise viewing outside the US, with an owner and a business goal. The board asks the program director what comes next and how they'll know it worked before spending more. What should the director propose?

- A. Experiment: a pilot in a few languages with real viewers, for a set time, against a target agreed before it starts.
- B. Launch: put the descriptions live in all 6 languages at once, since the use case and its owner are already chosen.
- C. Scale: roll AI-written descriptions out across every country and every kind of content on the service.
- D. Envision again: hold more workshops to collect use cases, so the board can compare more options first.

**46.** A water utility's AI pilot predicts pipe leaks. The data science lead built the model; the head of network operations decides where repair crews go and is measured on water lost. Both say they are accountable for whether the pilot meets its goal. The program director must settle it. What should the director set?

- A. The head of network operations is accountable for the result; the data science lead is responsible for the model.
- B. The data science lead is accountable for the result, since the model is the part of the pilot that is new.
- C. Both are accountable together, so each has a reason to make sure the pilot meets its goal.
- D. IT is accountable for the result, since it runs the platform that the leak model works on.

**47.** A coffee chain is considering AI that recognizes regular customers' faces at the counter so they can pay and order without a card. Few chains have tried it, no rival has announced plans, and the rules on face data are unclear and changing. The finance director must set next year's investment. Which level fits?

- A. A large investment now in every store, so the chain is first and sets the standard before rivals act.
- B. No investment and no further look at the idea, since the rules on face data may never become clear.
- C. A full rollout as soon as a vendor offers the system at a low price, whatever the rules say by then.
- D. A small, capped trial in a few stores where the rules are clear, with more money only as results and rules allow.

**48.** An engineering consultancy will put an AI assistant on its public website to answer questions about its services. Visitors sometimes ask whether a crack or a sagging beam in their building is safe, and only a licensed engineer who inspects it may answer that. The public will type anything. Which TWO safeguards should the marketing director require? *(Select two.)*

- A. Rely on the foundation model's built-in refusals, since such models already decline most engineering safety questions.
- B. A denied topic that blocks requests for structural or safety advice and points visitors to a licensed engineer.
- C. A notice under every answer saying it isn't engineering advice, with no block on questions about building safety.
- D. Content filters that block hateful, insulting, sexual or violent language in visitors' messages and in the answers.
- E. A grounding check against the service pages, which by itself stops the assistant from answering safety questions.

**49.** A mortgage lender is building an assistant for its loan officers on Amazon Bedrock, in its own AWS account. It will draw on applicants' files. The lender's risk committee is told that the AWS shared responsibility model makes AWS responsible for the assistant's security. Which TWO responsibilities stay with the lender? *(Select two.)*

- A. Securing the buildings of the data centers where the model's hardware runs, and controlling who may enter them.
- B. Updating the software on the servers that run the managed foundation model service underneath the assistant.
- C. Deciding which employees may use the assistant, and giving each only the access to applicants' files that the job needs.
- D. Choosing which applicant data goes into requests to the model, and how long the conversation records are kept.
- E. Keeping the foundation model service itself running and available across AWS's own infrastructure.

**50.** A freight forwarder's customs assistant sends its full 120-page tariff guide with every question, so answers can draw on it. As questions grew, the monthly bill tripled and answers now take 20 seconds. The operations director wants lower cost and faster answers without losing accuracy. Which change should the director make?

- A. Raise the limit on how long each answer may be, so the model has room to give complete answers faster.
- B. Switch to a larger model with a bigger context window, so the whole tariff guide fits more comfortably.
- C. Send only the guide sections that match each question, since every token sent is billed and must be read.
- D. Ask staff to write shorter questions, since long questions are what makes each request expensive and slow.

**51.** A video game studio must approve a voice-chat moderation tool within 6 weeks. The product is sold directly by its maker and through AWS Marketplace, where the listing offers the Standard Contract for AWS Marketplace. The studio already pays AWS monthly. The head of procurement wants the route legal and finance will accept fastest. Which route fits best?

- A. Buy through AWS Marketplace, since AWS checks and certifies every seller's security and compliance claims.
- B. Buy through AWS Marketplace on the Standard Contract, so legal reviews familiar terms and the charge comes on the AWS bill.
- C. Buy through AWS Marketplace, since AWS becomes a party to the contract and answers for how the tool performs.
- D. Buy directly from the maker, since products in AWS Marketplace can only be bought on the listing's fixed terms.

**52.** An airline's finance team wants to analyze 3 years of fuel invoices in its cost model. The invoices are scanned files from 60 airports, each supplier with its own layout. The finance director wants the analysis within 2 months, without adding staff. What should the director do first?

- A. Load the scanned files straight into the cost model, since the model can read prices from any file it is given.
- B. Treat the invoices as structured data, since every invoice contains the same fields such as date, liters and price.
- C. Have the current team retype every invoice from the past 3 years into a spreadsheet by hand.
- D. Use a document extraction service to turn each scanned invoice into fields such as supplier, date, liters and price.

## Part 5: questions 53 to 65 (26 minutes)

**53.** A sports league's media team builds an AI system for game days. One agent receives the request for a game package, gives the statistics to one agent, the match report to a second and the social posts to a third, then combines their work. The media director must explain the design to the board. What is this capability called?

- A. Orchestration: a coordinating agent splits the work, hands each part to a specialist agent and combines the results.
- B. Fine-tuning: one model is trained again on statistics, reports and posts, so that it can handle all three by itself.
- C. Retrieval: the system searches a knowledge base of past game packages and copies the closest one for each game.
- D. Rule-based automation: a fixed script runs the same three steps in the same order for every game, without AI.

**54.** An online marketplace's AI tool that writes product listings for sellers passed its pilot with 200 sellers. Leaders want it open to all 50,000 sellers next quarter. The product lead must say what makes it production-grade before the switch. Which TWO requirements should the product lead set? *(Select two.)*

- A. Agreed service levels for response time and availability, with an owner who answers when they are missed.
- B. A larger model for the launch, so the listings read better in the demonstration for the leadership team.
- C. Another 6 months of the pilot with the same 200 sellers, with no new criteria for what would end it.
- D. A press release announcing the tool to all sellers, timed for the first day of the next quarter.
- E. A security review of what seller data the tool reads and who can reach it, signed off before the launch.

**55.** An accounting firm's model predicts which business clients will leave next year. After several mergers, many clients appear in its records 2 or 3 times under different spellings, so one large client looks like several small ones. The model badly misjudges large clients. The client services director wants reliable predictions. What should come first?

- A. Merge the duplicates into one record per client, and add a check that stops new duplicates, before retraining.
- B. Add 5 more years of records to the training data, so the model has more examples of clients who left.
- C. Remove clients with small billings from the training data, so the model learns mainly from large clients.
- D. Ask the technical team to try a more advanced model that can spot the same client under different spellings.

**56.** An architecture firm manages 300 client buildings and receives about 400 defect reports a month, from loose tiles to new cracks in walls. It wants AI to sort the reports faster. A report wrongly rated as minor could leave a structural danger unchecked. How should the head of building services use the AI?

- A. Let the AI rate and route every report, and have engineers audit a sample of its ratings each month.
- B. Let the AI sort, summarize and suggest an urgency, and have a licensed engineer decide every rating that could affect safety.
- C. Let the AI rate every report, and have an engineer look only at the reports that it rates as most urgent.
- D. Keep engineers reading all 400 reports in full, since any use of AI here puts building safety at risk.

**57.** An aerospace supplier's HR assistant answers staff questions from HR records. Asked who lives near the main plant for carpooling, it listed colleagues' names and home addresses. Its answers are otherwise accurate, and staff value it. The HR director wants it kept running. Which responsible AI dimension is at stake, and what should the director do?

- A. Privacy: limit the assistant to the data its job needs, and mask personal details such as home addresses in its answers.
- B. Fairness: test whether the assistant gives different answers to staff in different groups, and correct any gap found.
- C. Transparency: tell staff at the start of each chat that they are talking to an AI assistant, not to HR staff.
- D. Robustness: retrain the assistant on more HR questions, so it answers carpooling questions more accurately.

**58.** A cosmetics brand wants an assistant for its store staff that answers questions on returns, allergens and promotions. The 300 policies change every month, and each answer must cite the current policy it comes from so staff can check it. The retail director wants it live in 2 months. Which approach fits best?

- A. Retrieval: connect the assistant to a knowledge base of the current policies, so answers come from them and cite each one.
- B. Fine-tuning: train the model on the 300 policies, and train it again each month after the policies change.
- C. A custom model: train a new model from scratch on the brand's policies and on its past questions from staff.
- D. A longer prompt: paste all 300 policies into every request, so the model always has every policy in front of it.

**59.** A solar installer will introduce AI that drafts installation designs, a task its 25 designers now do by hand. Rumors are spreading, and the chief executive will speak to the designers on Monday. The chief executive wants to address their concerns honestly. Which THREE topics should the talk cover? *(Select three.)*

- A. When the AI arrives and the steps of the rollout, from a pilot with a few designers to the whole team.
- B. What the company expects the AI to achieve, and how it will be judged in its first months of use.
- C. How the designers' work will change: reviewing and finishing AI drafts, and handling complex roofs.
- D. A promise that no designer's job will change in any way, now or in the years after the rollout.
- E. The model's technical details, such as how it was trained and which algorithms it uses to draw designs.

**60.** A museum group's AI project to predict daily visitor numbers depends on ticket data from a new ticketing system. The system's rollout slipped 5 months, and the old system's data is incomplete. The forecast still serves this year's staffing goal. The portfolio lead must decide the project's future. What should the lead recommend?

- A. Terminate the project, record what it learned, and move its budget to initiatives that don't depend on new data.
- B. Continue on the old system's incomplete data, so the project keeps its schedule while the new system is late.
- C. Pause it, move its people to ready work, and restart once the new system's data passes agreed checks.
- D. Scale the project to every museum now, so the forecast is ready the moment the new ticket data arrives.

**61.** A regional bank's model to spot customers likely to leave needs the notes from service calls, which are held in a vendor's contact-center system with no way to export them. The vendor contract is up for renewal in 4 months. The head of retail wants the model this year without breaking any contract. What should the head of retail do?

- A. Build the model without the call notes, since the bank's own account data is complete and easier to reach.
- B. Make access to the call notes, by export or a connection, a condition of renewing the vendor contract.
- C. Have staff copy the call notes out of the vendor's screens with a script, without asking the vendor.
- D. Replace the contact-center system at once with one that exports data, before the current contract ends.

**62.** A real estate brokerage will launch an AI tool that drafts listing descriptions in 2 weeks. The managing broker must show the owners, after 3 months, how much time it saves each sales associate. Nobody has ever recorded how long writing a listing takes. What should the managing broker do?

- A. Launch in 2 weeks as planned, and ask associates after 3 months how much time they think the tool has saved them.
- B. Launch in 2 weeks, and use the tool's own count of drafts written as the measure of the time it saves.
- C. Launch in 2 weeks, and estimate the time each listing used to take from an industry average found online.
- D. Move the launch back 4 weeks and time listing writing in every office the way it will be timed after launch.

**63.** A national park service's model predicts daily visitors at each trailhead to staff rangers. It was accurate at launch, but over 18 months its errors grew steadily after a new shuttle changed where visitors start. Its input data arrives complete and correctly formatted. The operations chief must name the reliability risk and its mitigation. Which is it?

- A. Hallucination: connect the model to the park's published trail guides, so each prediction is grounded in a source.
- B. Model drift: compare predictions with actual counts each month, and retrain on recent data when errors pass an agreed level.
- C. Data quality degradation: add checks on the incoming visitor data, with alerts when a feed arrives broken.
- D. Bias: review whether the model treats visitors from different groups unfairly, and correct the gap before it grows.

**64.** A mining company runs 2 AI projects in one AWS account: an ore-grade model on Amazon SageMaker AI and a report assistant on Amazon Bedrock. The AI bill rose 60% in 2 months. The finance director must learn which project drove the rise before deciding where to cut. What should the finance director do?

- A. Re-estimate both projects in AWS Pricing Calculator, and compare the two estimates with last quarter's budget.
- B. Set an AWS Budgets alert at today's level, so the finance team hears at once if the AI bill rises again.
- C. Buy a Savings Plan for the account's AI usage, so the rates fall before anyone decides where to cut.
- D. Open AWS Cost Explorer and break the past months' actual costs down by service, which separates the two projects.

**65.** A facility services company is writing its AI risk process. The draft classifies each AI use case once, when it is proposed, and sets its controls from that tier for good. The risk lead must fix the draft before the first 10 proposals arrive. Which rule should the risk lead add?

- A. Classify each use case again before launch, at every major change and at each scheduled review, recording every tier.
- B. Classify each use case once, more carefully, with a longer review at the proposal stage by more experts.
- C. Skip classification at the proposal stage, and classify each use case only once it has been running in production.
- D. Classify a use case again only after an incident shows that its original tier was set too low.

---

## Answer key, with every option explained

### 1. Answer: D

*Domain 3 · AI Governance · Task 3.1 · Lessons to revisit: 048*

- **A.** Wrong. It keeps the date but drops the tests where they matter: unfair overtime offers in 3 regions would reach workers before anyone checked them, and the tests would only find harm after it happened.
- **B.** Wrong. It keeps the tests but gives up the date for all 5 regions, including the 2 where the tests are already done. The director asked to keep both, and this keeps only one.
- **C.** Wrong. Removing age is a technical fix that doesn't prove the tool is fair: other inputs, such as years on the crew, can stand in for age, and only the tests can show whether the offers are fair. It also drops the tests the director wants kept.
- **D.** Right. Narrowing the launch to the 2 regions whose tests passed keeps the April 1 date there, and each remaining region joins only when its tests pass. Both of the director's goals hold: the date and the fairness tests.

**Takeaway:** When a deadline and a responsible AI check collide, look for the option that keeps both, often by narrowing the first release to where the check has already passed.

### 2. Answer: B

*Domain 3 · AI Governance · Task 3.2 · Lessons to revisit: 053*

- **A.** Wrong. The council already has the technical view three times over. Accuracy matters, but the open questions are about filming people, the law and the drivers' work, and more data scientists answer none of them.
- **B.** Right. Filming drivers' faces raises privacy and labor-law questions (legal and privacy), stores sensitive video (security), and changes how drivers work (the fleet operations head, who answers for the business). A council that decides needs every function that sees a different risk.
- **C.** Wrong. The vendor wants the sale, so giving it a vote puts a conflict of interest inside the council. The council can hear the vendor without letting it decide.
- **D.** Wrong. One person can answer for a decision, but deciding alone skips the legal, security and business views the proposal needs. Clear accountability and cross-functional review go together; one doesn't replace the other.

**Takeaway:** A governance body needs a seat for every function that sees a different risk, legal, privacy, security and the business that lives with the result, plus one person who answers for the decision.

### 3. Answer: B

*Domain 4 · AI Transformation · Task 4.1 · Lessons to revisit: 065, 069*

- **A.** Wrong. Splitting the money avoids the disagreement instead of settling it: three small pilots pull in three directions, none gets enough to prove much, and leaders still don't share a goal to judge them against.
- **B.** Right. The weak dimension here is leadership alignment: three chiefs want three different things from the same money. Agreeing the outcomes first, each with an owner, gives the demos, the budget and later results one goal to be judged against.
- **C.** Wrong. Data quality and the platform are the dimensions the scenario says are already in place, so a review of them spends time on what isn't holding things back. The gap is that leaders disagree on what AI is for.
- **D.** Wrong. A demo shows what a vendor sells best, not what the business needs. Choosing by demo and aligning afterward lets the vendor set the strategy and leaves two chiefs opposed to the result.

**Takeaway:** Readiness has several dimensions; read the scenario for the one that is weak. When leaders want different things from the same money, alignment on outcomes comes before vendors and budgets.

### 4. Answer: C

*Domain 2 · AI Strategy · Task 2.1 · Lessons to revisit: 029, 030*

- **A.** Wrong. Meeting targets is one lens of four. The pilot serves a line the board is closing, so scaling it spends money on a strategy the company has left: strong value on paper, no strategic alignment.
- **B.** Wrong. Pausing fits an initiative waiting for a condition that may still arrive. Here the board has already decided, so there is nothing to wait for, and a pause only keeps people and money tied up.
- **C.** Right. The pilot lost its strategic alignment when the board closed the meal-kit line. Ending it now, keeping what can be reused and what it taught, frees the team for same-day delivery, where the strategy now points.
- **D.** Wrong. A 2-year contract commits money to a product line that is closing, on the chance it returns. A lower price doesn't change that the spend serves no current goal.

**Takeaway:** An initiative can hit its targets and still be stopped: when the strategy it served is gone, terminate it, keep what it taught, and move its people to work that serves the new strategy.

### 5. Answer: A

*Domain 1 · AI Fundamentals · Task 1.3 · Lessons to revisit: 022, 023*

- **A.** Right. Prompting and retrieval already beat the target, so fine-tuning would add cost for no stated gain. The answers depend on the manuals being current, so the money that matters goes to keeping the knowledge base up to date.
- **B.** Wrong. Fine-tuning teaches style and tasks, and the format is already right. Manuals change, and a fine-tuned model holds only what it saw at training time, so it would still need retraining with every new manual.
- **C.** Wrong. Removing the knowledge base also removes the citations that let technicians check an answer, and the current manuals the answers come from. It saves a small search cost and loses what makes the answers right.
- **D.** Wrong. Training a model from scratch is the most expensive option of all, for a need the current assistant already meets above target.

**Takeaway:** Move to a costlier adaptation technique only when the cheaper one has failed: if prompting and retrieval already meet the target, fine-tuning adds cost and no benefit.

### 6. Answer: A and E

*Domain 3 · AI Governance · Task 3.3 · Lessons to revisit: 058*

- **A.** Right. Sampling answers against the current terms measures what the business cares about, whether answers are right, and the error rate gives a threshold that alerts someone who can act.
- **B.** Wrong. Uptime, speed and cost show whether the assistant runs, not whether its answers are right, and alarms to the technical team alone leave the business owner unaware when answers go wrong.
- **C.** Wrong. A test before launch is a release check, not monitoring. Once a year is far too rarely: wrong answers could run for months before the next test.
- **D.** Wrong. Logs let you investigate after a dispute, but nobody reads them, so nothing is detected while it happens. Keeping every conversation for 10 years also holds far more data than the job needs.
- **E.** Right. The advisors see every answer in daily use, so their flags catch problems a sample can miss, and a weekly read by the owner turns the flags into fixes.

**Takeaway:** Monitoring an AI system in production means watching the quality of its outputs, not only its uptime: sampled reviews with an alert threshold, plus a feedback channel from users, both read by a named owner.

### 7. Answer: C

*Domain 1 · AI Fundamentals · Task 1.1 · Lessons to revisit: 011*

- **A.** Wrong. A model learns to predict an outcome from examples where the outcome is known. The records hold the inputs but never say which samples were rejected, so there is nothing for the model to learn to predict.
- **B.** Wrong. A larger model is a technical fix for a data problem. No model, of any size, can learn an outcome that was never recorded.
- **C.** Right. Training needs historical examples with the answer attached. Recording every rejection, and its reason, from now on creates the outcomes the model must learn from. Months of records are needed, so starting first fits the 6-month aim best.
- **D.** Wrong. Filled-in results would be invented, not observed, and a model trained on invented outcomes learns the tool's guesses instead of what really happened to the samples.

**Takeaway:** A model learns from historical examples with the outcome attached. If the outcome was never recorded, the first step is to start recording it.

### 8. Answer: C

*Domain 4 · AI Transformation · Task 4.3 · Lessons to revisit: 076*

- **A.** Wrong. An order and a usage score add pressure to people who are already afraid of a mistake. It may raise logins while the fear stays, and it raises audit risk by forcing the tool into every task at once.
- **B.** Wrong. Waiting gives up the quarter, and a cautious culture rarely changes by itself. Leaders have to act on the barrier, not wait it out.
- **C.** Right. The barrier is risk aversion: managers fear a mistake that fails an audit. Clear rules about what is safe to try, drafts a person approves and nothing that touches food-safety records, let low-risk uses start now without adding audit risk.
- **D.** Wrong. Unapproved tools create the very compliance risk the managers fear, and they put the chain's data where nobody controls it. Freedom without rules isn't a safe place to start.

**Takeaway:** Risk aversion is answered with clear rules that let safe uses go ahead: say what is allowed, keep people approving the output, and size the review to the risk.

### 9. Answer: A

*Domain 2 · AI Strategy · Task 2.2 · Lessons to revisit: 036*

- **A.** Right. Payback asks how long until the one-time money comes back. The one-time costs are the build and the training, $360,000. Each month the tool saves $75,000 and costs $15,000 to run, leaving $60,000. $360,000 divided by $60,000 is 6 months.
- **B.** Wrong. This leaves out the running cost. The tool costs $15,000 a month to run, so only $60,000 of each month's saving pays back the one-time money, not $75,000.
- **C.** Wrong. This leaves out the training cost. Training staff is a one-time cost of the initiative just like the build, so the money to pay back is $360,000, not $300,000.
- **D.** Wrong. This divides by the running cost instead of by what the saving leaves after it. The running cost reduces the monthly gain; it is not the gain.

**Takeaway:** Payback period = one-time costs divided by the benefit left each period after running costs. Count every one-time cost, training included, and take running costs off the benefit.

### 10. Answer: A

*Domain 1 · AI Fundamentals · Task 1.1 · Lessons to revisit: 011, 012*

- **A.** Right. Using a model to answer is inference, and inference doesn't change the model. A model only improves when it is trained again, so a model that gets smarter from chats means the chats are stored and used as training data, and the recipes would go with them.
- **B.** Wrong. Models don't update themselves while they answer, and the claim of weekly gains only makes sense if chats are kept. Treating them as forgotten would expose the recipes.
- **C.** Wrong. Learning from customers' chats is a choice a provider makes, not how every model works. Managed services such as Amazon Bedrock state that customer content is not used to improve the base models, so the risk differs by vendor.
- **D.** Wrong. Accuracy isn't the director's problem; confidentiality is. Proof of weekly gains would answer a question nobody asked and leave the recipes' fate open.

**Takeaway:** Training changes a model; inference uses it. A claim that a model learns from use means your inputs are kept and become training data, which matters whenever they are confidential.

### 11. Answer: C

*Domain 2 · AI Strategy · Task 2.3 · Lessons to revisit: 040*

- **A.** Wrong. Following makes sense where a company has no advantage to build on. This maker holds data no rival has, so waiting gives away a lead it could take now.
- **B.** Wrong. The scenario describes many small makers and none using AI, so there is no leader to match. Copying a rival also builds nothing that sets the maker apart.
- **C.** Right. Rivals aren't using AI yet, and the maker has an asset they lack: 12 years of fault data from 40,000 pumps. AI built on that data is a lead rivals can't buy or copy quickly, and one focused initiative fits the budget.
- **D.** Wrong. Moving first everywhere at once overruns a budget that covers one major initiative, and spreads money over products where the maker has no data advantage.

**Takeaway:** Assess the landscape against your own capability: where rivals don't use AI yet and you hold an asset they lack, moving first builds an advantage that is hard to copy.

### 12. Answer: C

*Domain 4 · AI Transformation · Task 4.2 · Lessons to revisit: 071*

- **A.** Wrong. A one-off clean already failed: the conflicts came back because nothing changed in how records are created. Repeating it before every retraining treats the symptom each time, at a cost each time.
- **B.** Wrong. Feeding conflicting records into the model is a technical fix that hides the problem. The model can't know which version is true, so the forecast keeps inheriting the conflicts.
- **C.** Right. The conflicts return because no one owns the customer data. One master record, a business owner who decides what is right, and stewards who fix conflicts day to day keep the data reliable, and the forecast with it.
- **D.** Wrong. IT runs the systems, which makes it the custodian, not the owner. The business knows what a correct customer record is, so ownership belongs there.

**Takeaway:** Data that keeps going bad needs ownership, not another clean-up: one source of truth, a business data owner, and stewards who keep it right day to day.

### 13. Answer: B and C

*Domain 1 · AI Fundamentals · Task 1.2 · Lessons to revisit: 018*

- **A.** Wrong. Retraining on a fixed schedule, without checking whether anything changed, spends money every night and can still miss what matters, because spoilage results arrive 6 weeks late and the newest batches have no results yet.
- **B.** Right. Results lag by 6 weeks, so the earliest warning comes from the inputs. If new suppliers or recipes make incoming data look unlike the training data, the model may be drifting before any spoilage result can show it.
- **C.** Right. Once real shelf lives are known, comparing them with the predictions shows whether accuracy has fallen, and an agreed error level turns that into a decision to retrain.
- **D.** Wrong. Once a year is far too slow for a product line whose suppliers and recipes change often, and leaving the trigger to auditors puts the decision outside the business.
- **E.** Wrong. Speed and uptime show that the system runs, not that its predictions are still right. A fast model can be drifting.

**Takeaway:** When real outcomes arrive late, monitor the inputs for drift as the early warning, and compare predictions with outcomes once they arrive, with an agreed trigger for retraining.

### 14. Answer: B

*Domain 3 · AI Governance · Task 3.1 · Lessons to revisit: 048*

- **A.** Wrong. Reasons written afterward by a person are a guess at why the model decided, not its reasons. They could mislead patients and wouldn't meet a rule that asks for the real reasons behind each decision.
- **B.** Right. Explainability is a requirement here, not a preference: the state rules demand reasons. Giving up 3 points of accuracy to meet it is the trade-off, and writing down what was given up and why makes the choice open to review.
- **C.** Wrong. Saying that a model decided is transparency, but it isn't an explanation. The rule asks for the reasons behind each patient's hours, which Model 1 can't give.
- **D.** Wrong. Waiting for a perfect model drops the goal of using AI at all. A sound trade-off can be made now: one model meets the rule and the other doesn't.

**Takeaway:** When a rule makes a responsible AI dimension a requirement, it outranks a small gain elsewhere: choose the option that meets it, and record the trade-off you accepted.

### 15. Answer: B

*Domain 4 · AI Transformation · Task 4.3 · Lessons to revisit: 077*

- **A.** Wrong. Hackathons bring energy and ideas but little lasting skill, so more of them repeats the part that already worked and skips the part that's missing: practice on real work.
- **B.** Right. Lasting literacy comes from using AI on the work people actually do. Proof-of-concept projects on real client work, with protected time and expert help, turn the hackathon's ideas into skills that stay.
- **C.** Wrong. Nothing suggests the tools fall short; the gap is in people's skills and habits. A different tool is a technical fix for a learning problem.
- **D.** Wrong. A prize recognizes ideas, which is pleasant, but it builds no skill and changes nothing in how staff work with clients.

**Takeaway:** Hackathons spark interest; lasting AI literacy comes from structured practice on real work, such as proof-of-concept projects with time and expert support.

### 16. Answer: C and D

*Domain 2 · AI Strategy · Task 2.2 · Lessons to revisit: 036*

- **A.** Wrong. Money spent on a canceled pilot is gone whatever the line decides now, so it doesn't belong in this tool's ROI. Only the costs this decision causes count.
- **B.** Wrong. The fuel bill is what the tool aims to reduce. The saving belongs on the benefit side; the bill itself is not a cost of the tool.
- **C.** Right. Training 200 planners, and the hours they spend away from their work while they learn, is a real cost of the change. A complete ROI counts the cost of changing how people work, not only the technology.
- **D.** Right. A tool that runs for years needs someone to watch its plans and retrain it when they slip. Monitoring and the retraining it triggers are ongoing costs the draft leaves out.
- **E.** Wrong. The planners are paid whether or not the tool exists. Only the extra time the tool takes from them, such as training, is a cost of the tool.

**Takeaway:** A complete AI ROI counts every cost the initiative causes, build, run, the change for people and ongoing monitoring, and leaves out money already spent and costs that exist anyway.

### 17. Answer: C

*Domain 1 · AI Fundamentals · Task 1.2 · Lessons to revisit: 019*

- **A.** Wrong. The block already pushed use out of sight. More enforcement drives it further underground and still leaves engineers without a safe way to get the time savings.
- **B.** Wrong. Lifting the block gives up the goal of protecting site data: a written reminder is what engineers already ignored when they pasted the data the first time.
- **C.** Right. A ban with no approved alternative drives use underground. An approved assistant that keeps data inside the company gives engineers a safe path to the same savings, and a published list of what is approved or blocked makes the rules clear.
- **D.** Wrong. A long review with nothing approved in the meantime is the slow adoption that pushes staff to consumer tools. The savings wait, and the hidden use continues.

**Takeaway:** Blocking a tool without an approved alternative drives use underground; the remedy is a safe, approved path and a clear, published classification of tools.

### 18. Answer: B

*Domain 3 · AI Governance · Task 3.2 · Lessons to revisit: 054*

- **A.** Wrong. The model may be the same, but the laws aren't: rules on data protection, AI and who may give tax advice differ by country, and a home-country review covers only one of them.
- **B.** Right. Each market brings its own rules, so each needs its own review before launch. Launching country by country as each passes keeps the quarter's goal within reach without breaking any country's law.
- **C.** Wrong. A note doesn't make an answer lawful. Where rules govern data or advice, a disclaimer leaves the firm exposed in the two countries nobody reviewed.
- **D.** Wrong. Compliance with the laws that apply to the firm's use of AI stays with the firm. A provider can't confirm how the firm uses the model with its clients in each country.

**Takeaway:** A customer-facing AI launched in several countries meets several sets of rules: review each country's rules before launch there, and keep compliance as your own responsibility.

### 19. Answer: D

*Domain 4 · AI Transformation · Task 4.2 · Lessons to revisit: 072*

- **A.** Wrong. Owning hardware may pay off over years, but only if the assistant proves useful, which is what the pilot is for. Buying first commits the budget before the question is answered.
- **B.** Wrong. Delaying gives up the goal of learning this year, and still assumes the servers are needed before anyone knows whether teachers want the tool.
- **C.** Wrong. Half the servers is still a large commitment made before the pilot proves anything, and it adds work to run them on site for a 3-month test.
- **D.** Right. A managed service needs no hardware and charges for what the pilot uses, so 3 months with 50 teachers costs little. The district learns whether the tool helps before deciding whether any larger investment makes sense.

**Takeaway:** For a pilot, choose infrastructure that matches the question it must answer: a managed service paid per use avoids a large commitment before value is proven.

### 20. Answer: C

*Domain 4 · AI Transformation · Task 4.1 · Lessons to revisit: 066*

- **A.** Wrong. Experiment is a level of pilots and proofs of concept with little in production. This company has 9 features in production, so it is well past that, even though new features begin small.
- **B.** Wrong. Launch describes a few proven solutions in production. This company has gone further: shared components, standard governance for every feature, and new teams launching in weeks on common patterns.
- **C.** Right. Scale is the level where AI moves beyond individual deployments to reusable components, standardized patterns and one way of governing across departments. Every sign in the scenario points there.
- **D.** Wrong. Envision is the starting level, of exploring and choosing use cases. Product lines choosing their own priorities is normal at any level and doesn't outweigh 9 features in production.

**Takeaway:** Place an organization on a maturity model by its evidence: many production uses built on reusable, standardized components and governance across units point to Scale.

### 21. Answer: D

*Domain 2 · AI Strategy · Task 2.1 · Lessons to revisit: 027*

- **A.** Wrong. Lines suggested is an activity count. It rises whether or not features reach customers sooner, so it can't show the board business value.
- **B.** Wrong. Weekly use is a useful early sign, but it is adoption, not the outcome. Engineers can use the assistant every week while customers still wait 10 weeks.
- **C.** Wrong. A benchmark score measures the tool, not the business. It says nothing about how fast this company's customers get their features.
- **D.** Right. Delivery time is the business outcome the assistant should move: customers wait 10 weeks today. Mapping the code assistant to that number, against today's baseline, shows the board its value in terms it cares about.

**Takeaway:** Map an AI capability to the business outcome it should change, stated as a number the business already tracks, not to activity, adoption or technical scores.

### 22. Answer: B

*Domain 3 · AI Governance · Task 3.3 · Lessons to revisit: 059*

- **A.** Wrong. Nothing suggests the valley records are wrong; the model worked for those farms. The problem appears only on farms it never saw.
- **B.** Right. Bias can enter at deployment, when a model is used on a population unlike the one it learned from. Small hillside farms were never in the 8 years of valley data, so the model misjudges them.
- **C.** Wrong. The scenario says nothing about staff overriding the model. The low advances come from the model's own scores for hillside farms.
- **D.** Wrong. Predicting the harvest to set an advance is a reasonable design, and it works for valley farms. The bias appears where the model is used, not in what it was built to predict.

**Takeaway:** Bias can enter at every stage of the lifecycle; when a fair model is used on a population unlike its training data, the bias enters at deployment.

### 23. Answer: B

*Domain 1 · AI Fundamentals · Task 1.1 · Lessons to revisit: 014*

- **A.** Wrong. ISO/IEC 42001 certifies an organization's AI management system, not the accuracy or fairness of each product, so the certificate makes no such claim about this tool.
- **B.** Right. A 42001 certificate means an independent third party has checked how the supplier manages the risks of AI. It is useful evidence about the supplier, but the publisher still has to test whether this tool's summaries are accurate enough for readers.
- **C.** Wrong. The supplier's management system covers the supplier. How the publisher uses the tool, and what its readers see, remains the publisher's risk to manage.
- **D.** Wrong. The shared vocabulary for describing machine learning systems comes from ISO/IEC 23053. ISO/IEC 42001 is about managing AI responsibly in an organization.

**Takeaway:** ISO/IEC 42001 certifies an organization's AI management system; it is evidence about how a supplier manages AI, not proof that a particular tool's outputs are right for your use.

### 24. Answer: A and B

*Domain 1 · AI Fundamentals · Task 1.1 · Lessons to revisit: 010*

- **A.** Right. Generative AI sits inside machine learning: its foundation models learn from very large amounts of data, and what sets them apart is that they create new content.
- **B.** Right. Machine learning learns patterns from historical data to predict, and a sales forecast does exactly that. Creating nothing new doesn't make it any less machine learning.
- **C.** Wrong. Generative AI is part of machine learning, and its models learn from vast amounts of data before they can create anything.
- **D.** Wrong. A system that follows rules people wrote is rule-based automation. It may fall under the broad word AI, but it learns nothing from data, so it isn't machine learning.
- **E.** Wrong. AI is the whole field; machine learning is one part of it, the part that learns from data. Merging the lines would hide which money goes to what.

**Takeaway:** AI is the whole field, machine learning is the part that learns from data, and generative AI is the part of machine learning that creates new content.

### 25. Answer: A

*Domain 2 · AI Strategy · Task 2.1 · Lessons to revisit: 028*

- **A.** Right. Thirty cases a year is too few for AI to save much, and each one needs empathy with a grieving customer and a person who answers for the outcome. A trained person with a written guideline gives consistency without AI.
- **B.** Wrong. Putting a machine in front of a grieving customer, with a person only on appeal, removes the empathy and accountability these cases need, to save very little at 30 cases a year.
- **C.** Wrong. Checking the tone of a letter doesn't put a person in charge of the decision. The payout, the part customers care about most, would still be decided by a machine.
- **D.** Wrong. A few dozen cases a year give a model very little to learn from, and matching past decisions doesn't add the empathy or accountability the director wants to keep.

**Takeaway:** AI is not the answer when volumes are low and each decision needs empathy and a person who answers for it; a trained person with a clear guideline serves better.

### 26. Answer: A

*Domain 2 · AI Strategy · Task 2.3 · Lessons to revisit: 041*

- **A.** Right. Selling advice as a service, paid by the results it brings, changes what the company sells and how it gets paid: from seed once a season to a share of the extra harvest. That is a business model change built on the AI it already has.
- **B.** Wrong. A better demand forecast improves operations: less waste, better stock. The company still earns money the same way, by selling seed.
- **C.** Wrong. Faster answers for dealers make the sales channel more efficient, but the company sells the same product to the same buyers in the same way.
- **D.** Wrong. Faster catalogs save marketing time, an operational gain. Nothing changes in what the company sells or how it is paid.

**Takeaway:** A business model transformation changes what a company sells, who pays or how it is paid; making today's operations faster or cheaper is an operational improvement.

### 27. Answer: D and E

*Domain 2 · AI Strategy · Task 2.2 · Lessons to revisit: 037*

- **A.** Wrong. Complaints are the result the project is judged on, a lagging measure. Four weeks of them is too little and too early to show whether the year's goal will be met.
- **B.** Wrong. Press attention can come and go for reasons unrelated to riders' waits, so it predicts little about fewer complaints.
- **C.** Wrong. A score measured on the vendor's own data before the contract says nothing about how the predictions work with this agency's buses now.
- **D.** Right. Predictions are only as good as the live data behind them. Every bus feeding data on schedule, and passing the agreed checks, is an early sign that the predictions can be right.
- **E.** Right. Riders can only wait less painfully if they use the predictions. Rising weekly use in the first weeks is an early sign that the feature will reach enough riders to move complaints.

**Takeaway:** Leading indicators show early whether an AI project is on track: data milestones met and adoption rising, long before the business result can be measured.

### 28. Answer: C

*Domain 1 · AI Fundamentals · Task 1.1 · Lessons to revisit: 010*

- **A.** Wrong. Working with images doesn't make a task generative. Spotting empty spaces creates nothing new; it recognizes what is in a photo, a machine learning task.
- **B.** Wrong. Recognizing empty spaces in varied photos, under changing light and angles, needs a model that learned from examples. It isn't a set of fixed rules.
- **C.** Right. Finding gaps in photos is computer vision: machine learning that learned from labeled images to recognize what it sees. Writing a new note in plain words creates content, which is generative AI. One tool can hold both.
- **D.** Wrong. This reverses the two. Recognizing gaps is the machine learning part, and writing a new note is the generative part.

**Takeaway:** Classify each task by what it does, not by the label a vendor uses: recognizing or predicting is machine learning; creating new content is generative AI.

### 29. Answer: C

*Domain 2 · AI Strategy · Task 2.1 · Lessons to revisit: 031, 032*

- **A.** Wrong. Building a meeting-notes tool that many products already offer uses the small team's time on something with no advantage, and puts the year's deadline at risk for the need that matters.
- **B.** Wrong. A ready-made route planner can't use the company's own sensor data the way a built one can, so buying it gives up the advantage that data offers.
- **C.** Right. Meeting notes are a common need: buying is fast and cheap. Route planning on its own sensor data is where the company can stand apart, so that is where the small team's effort belongs.
- **D.** Wrong. This is the reverse: it spends the team on the common need and buys the one that could set the company apart.

**Takeaway:** Buy where the need is common and products already exist; build, alone or with a partner, where your own data or process sets you apart.

### 30. Answer: D

*Domain 3 · AI Governance · Task 3.3 · Lessons to revisit: 060*

- **A.** Wrong. AWS's service terms say the opposite: output you generate with its AI services is your content.
- **B.** Wrong. Under AWS's terms the output is the distributor's content, and for listed Amazon models AWS offers to defend third-party IP claims. The distributor isn't left without protection.
- **C.** Wrong. The protection has limits. It excludes claims that arise from inputs that infringe someone else's rights, such as a rival's photos uploaded by the team, and cases where the filters are turned off.
- **D.** Right. AWS's terms treat the output as the customer's content, and AWS will defend claims that output from its listed Amazon models infringes someone's IP, provided the customer keeps the filters on and uses no infringing inputs.

**Takeaway:** Check two things for generated content: who owns the output under the provider's terms, and what IP protection the provider offers and on which conditions.

### 31. Answer: B

*Domain 3 · AI Governance · Task 3.1 · Lessons to revisit: 049*

- **A.** Wrong. After signing, the association has lost its strongest leverage: a vendor that can't meet a requirement is already chosen, and changes become costly extras or cancellations.
- **B.** Right. The request for proposal is the earliest and cheapest point to build responsible AI in: vendors answer the requirements before they are chosen, and scoring them alongside price keeps the purchase on time.
- **C.** Wrong. Just before launch is later still: any gap found then means renegotiating or delaying, which is what the program manager wants to avoid.
- **D.** Wrong. Waiting for complaints lets harm reach members first. Governance by design means the requirements come before the tool is chosen, not after something goes wrong.

**Takeaway:** Governance by design puts responsible AI requirements in at the start: for a purchase, that means in the request for proposal, scored like price and features.

### 32. Answer: D

*Domain 4 · AI Transformation · Task 4.3 · Lessons to revisit: 078*

- **A.** Wrong. Complaints about care need empathy and judgment from a person. Handing them to AI, with people only auditing replies, puts a machine where patients most need a human.
- **B.** Wrong. Keeping people on 2,850 routine contacts a month wastes the time the AI could free for the complaints that need them, so the redesign changes almost nothing.
- **C.** Wrong. This gives AI the hardest, most sensitive contacts and checks them only after patients have read them, the reverse of where people add the most.
- **D.** Right. Routine questions suit AI. Care complaints need empathy and judgment, which people do best, and the team also shifts toward overseeing the AI by reviewing its answers each week.

**Takeaway:** Redesign roles so AI takes routine work and people move to what needs human strengths, such as empathy and judgment, and to overseeing the AI.

### 33. Answer: C

*Domain 1 · AI Fundamentals · Task 1.3 · Lessons to revisit: 020*

- **A.** Wrong. A larger model costs more per request and still follows whatever each analyst asks. Forty different prompts would still produce forty different kinds of summary.
- **B.** Wrong. Each analyst refining a personal prompt makes the summaries better one by one but keeps them different from each other, which is the auditors' problem.
- **C.** Right. Inconsistent prompts cause inconsistent summaries. One shared template, with the role, the context to include, the constraints and a fixed output format, makes every analyst's summary follow the same structure, at no extra cost.
- **D.** Wrong. Fine-tuning adds a training cost and takes time, for a need a prompt can meet. The past summaries also vary, so they would teach the model the same inconsistency.

**Takeaway:** For consistent outputs across many users, standardize the prompt: a shared template that fixes the role, the context, the constraints and the output format.

### 34. Answer: A

*Domain 4 · AI Transformation · Task 4.1 · Lessons to revisit: 067*

- **A.** Right. The capability missing is a skill: someone who understands both care work and what data can do, and can turn a problem like night-time falls into a question the data team can build for. That is a people gap.
- **B.** Wrong. The scenario calls the platform modern and nothing says it is short of capacity. More technology won't help a team that doesn't know what to build.
- **C.** Wrong. The council already reviews every use. Ideas never reach it as projects, so earlier review has nothing to review.
- **D.** Wrong. A form records ideas but doesn't supply the skill to translate them. Care managers who can't say what data would help still can't fill it in usefully.

**Takeaway:** Name the capability gap from the evidence: when tools, platform and governance are in place but nobody can translate business problems into AI work, the gap is in people's skills.

### 35. Answer: D

*Domain 2 · AI Strategy · Task 2.3 · Lessons to revisit: 042*

- **A.** Wrong. The vendor sells the same tool to any library, so it isn't unique. An advantage anyone can buy doesn't last.
- **B.** Wrong. Cutting staff hours is a one-time saving that stays the same size. It doesn't show a benefit that keeps growing.
- **C.** Wrong. Accuracy that holds steady is at best a benefit that stays level, and without monitoring it can fall. It doesn't explain growth.
- **D.** Right. A faster cycle compounds: books on shelves sooner mean earlier borrowing data, which lets the library buy what patrons want, which draws more borrowing. Gains that feed each other keep growing after year one.

**Takeaway:** AI creates lasting operational advantage when its gains compound: a faster cycle produces better data sooner, which improves the next decision, which feeds the cycle again.

### 36. Answer: C

*Domain 4 · AI Transformation · Task 4.3 · Lessons to revisit: 073*

- **A.** Wrong. A vendor can support the program but can't direct the outsourcer's staff or budget, and its interest is the sale.
- **B.** Wrong. An enthusiastic team lead makes a good champion, helping peers on the floor, but has no authority over other teams' time or the budget.
- **C.** Right. The program stalled because its sponsor couldn't release staff time. The chief operating officer owns the floors' results and the budget, so can make room for training and keep the program visible.
- **D.** Wrong. A consultant can advise but holds no authority inside the company, so the team leads' refusal stays where it is.

**Takeaway:** An executive sponsor needs authority over the budget and the people the initiative depends on; champions help peers, but they can't replace a sponsor.

### 37. Answer: D

*Domain 1 · AI Fundamentals · Task 1.2 · Lessons to revisit: 015*

- **A.** Wrong. Late payment depends on patterns across many factors, which fixed thresholds capture poorly. Rules fit the checks that are already fixed, not the judgment the partners make.
- **B.** Wrong. Sanctions and conflict checks must give the same, exact answer every time. A model's answers are probabilities, so using one where a rule is exact adds risk for no gain.
- **C.** Wrong. A conversation with an AI assistant is neither a fixed check nor a prediction learned from the billing history. It adds uncertainty to both parts of the job.
- **D.** Right. The fixed checks have exact answers, so rules do them reliably. Late payment is a pattern in 8 years of billing records, which a learned model can score. A hybrid puts each part where it fits.

**Takeaway:** Use rules where the logic is fixed and must be exact, and AI where the answer is a pattern in data; many processes need both, as a hybrid.

### 38. Answer: B

*Domain 3 · AI Governance · Task 3.2 · Lessons to revisit: 054*

- **A.** Wrong. A vendor's certificate is evidence about the vendor's management system. It doesn't record the retailer's own decisions, consent or use of face data, which is what the audit examines.
- **B.** Right. An auditor asks what data is used and on what basis, what risks were assessed, what tests showed, and who approved what and when. Keeping these records current shows how the AI was approved and how it handles face data.
- **C.** Wrong. A summary written for the audit shows today's accuracy, not how the AI was approved or how face data is handled. Records made after the fact also carry less weight than records kept as decisions were made.
- **D.** Wrong. Keeping every face scan forever breaks the principle of keeping only the data a task needs, and creates a new compliance risk with highly sensitive data.

**Takeaway:** Compliance rests on records kept as decisions are made: the data's purpose and consent, the risk assessment, test results and approvals, with who decided and when.

### 39. Answer: A and E

*Domain 2 · AI Strategy · Task 2.1 · Lessons to revisit: 033*

- **A.** Right. The cheaper model must answer the company's own learners as well as the current one. Rerunning the same test set of real questions compares quality, cost and speed on the work that matters, before anyone switches.
- **B.** Wrong. A provider's own benchmarks measure general tasks, not this company's learner questions. A fixed-date switch with no check of its own risks 2 million learners on a number the company didn't measure.
- **C.** Wrong. Training a model from scratch is a huge cost and effort that would erase the saving. Comparing the two models on the company's own questions is what the switch needs.
- **D.** Wrong. Ending the old contract first removes any way back. If the new model fails in live use, learners lose the service, which is what the director must avoid.
- **E.** Right. A fallback protects continuity: if quality drops after the switch, learners can be moved back at once on a signal agreed in advance.

**Takeaway:** Before moving between AI platforms, test the new one on your own evaluation set for quality, cost and speed, and keep the old one ready with an agreed trigger to switch back.

### 40. Answer: D

*Domain 2 · AI Strategy · Task 2.2 · Lessons to revisit: 038, 039*

- **A.** Wrong. Savings Plans give lower rates for committed compute usage, such as EC2 and SageMaker AI instances. AWS's Savings Plans page lists no plan for Amazon Bedrock token use, so this control doesn't fit the bill described.
- **B.** Wrong. A priority tier buys speed at a higher price. Nobody needs the summaries before Monday, so paying more for speed raises the bill instead of cutting it.
- **C.** Wrong. Halving the documents halves the cost by dropping half the work, which the finance lead ruled out.
- **D.** Right. The job is large and not urgent: nothing is needed before Monday. Batch inference sends many requests at once and returns the results later, and AWS prices it at about half the on-demand rate for the models that support it.

**Takeaway:** Match the cost control to the overspend: large work that can wait goes to batch processing at a lower price, instead of paying on-demand rates for speed nobody needs.

### 41. Answer: D

*Domain 4 · AI Transformation · Task 4.1 · Lessons to revisit: 068*

- **A.** Wrong. A center of excellence for enterprise scale is a later step. At the experiment level, with nothing yet in production, it would coordinate scaling that isn't possible until the data works.
- **B.** Wrong. More pilots in unrelated areas add experiments but don't move the strategy, and they would hit the same data problem.
- **C.** Wrong. A product connected to some of the systems would see only part of each guest, so its offers would be weak. Buying before the data is joined puts the money ahead of the foundation.
- **D.** Right. The strategy needs a full view of each guest, and the maturity level shows the work stalls at sample data. Joining the 4 systems into one governed source is the enabling investment every personalized offer depends on.

**Takeaway:** Choose the next investment from both the strategy and the current maturity level: when pilots stall on scattered data, the enabling data foundation comes before scaling or buying more.

### 42. Answer: A

*Domain 2 · AI Strategy · Task 2.2 · Lessons to revisit: 034*

- **A.** Right. A KPI tree links the model's measure to the business KPI through the steps in between: better forecasts mean fewer stockouts, fewer stockouts mean more bikes sold in season, and those sales are revenue. Each link can be measured.
- **B.** Wrong. The share price moves for many reasons, so no one could measure the forecast's part in it. The tree needs steps the business can see and count.
- **C.** Wrong. These are activity and usage measures. They never reach revenue, which is the link the finance chief asked for.
- **D.** Wrong. Revenue alone has no link to the model. Without the steps in between, nobody can tell whether the forecast moved it.

**Takeaway:** A KPI tree links a model's measure to the business KPI through measurable steps in between, so a technical number can be read as business value.

### 43. Answer: C

*Domain 3 · AI Governance · Task 3.3 · Lessons to revisit: 061*

- **A.** Wrong. The assistant already drafts from the program reports; the scenario says so. A connection that exists can't stop the citations it has already produced.
- **B.** Wrong. Fine-tuning teaches style, not facts, and it doesn't stop a model from producing a plausible citation that doesn't exist. It also takes longer than this month's deadline allows.
- **C.** Right. A citation is only useful if someone checks it. Checking each one against the report it names, before a draft goes out, catches the invented ones, and a figure with no real source comes out. That protects the twelve proposals this month.
- **D.** Wrong. Removing citations hides the problem without fixing it: invented figures would still reach funders, now with nothing to check them against.

**Takeaway:** Grounding lowers the risk of hallucination but doesn't remove it: when a false citation would do real harm, check every citation against its source before the output leaves.

### 44. Answer: B

*Domain 1 · AI Fundamentals · Task 1.2 · Lessons to revisit: 016, 017*

- **A.** Wrong. An assistant that answers questions can't act in the order, stock and email systems, so staff would still do every step of every case.
- **B.** Right. The work needs actions across several systems in an order that depends on each case, which is what an AI agent does: it chooses its steps and uses tools. Sending refunds to staff for approval keeps money under human control.
- **C.** Wrong. A fixed reply with a form moves the work to customers and back to staff. It decides nothing and completes no case.
- **D.** Wrong. Predicting damage could help packing later, but it does nothing for the 600 messages a week that already need handling.

**Takeaway:** Choose an AI agent when the work needs actions across systems, with steps that depend on each case; keep a person's approval on actions such as payments.

### 45. Answer: A

*Domain 4 · AI Transformation · Task 4.4 · Lessons to revisit: 079*

- **A.** Right. After envisioning comes experimenting: prove the value small, with real users, a set time and a target agreed in advance. Meeting that target is how the board will know it worked before spending more.
- **B.** Wrong. Launch puts proven work into production. Nothing has been proven yet, so going live in 6 languages skips the test the board is asking for.
- **C.** Wrong. Scale extends value already proven in production. Jumping there spends the most money with no evidence at all.
- **D.** Wrong. Envisioning is done: the use case, the owner and the goal are chosen. Going back to it delays the evidence the board wants.

**Takeaway:** Transformation moves through phases with a test at each exit: after envision comes a time-boxed experiment against a target agreed in advance, and only proof moves the work on.

### 46. Answer: A

*Domain 4 · AI Transformation · Task 4.3 · Lessons to revisit: 074*

- **A.** Right. Accountability sits with one person: the one who owns the business result. The head of network operations decides where crews go and is measured on water lost, so owns the goal. The data science lead is responsible for building and running the model.
- **B.** Wrong. Building the new part makes the data science lead responsible for the model, but the pilot's goal is less water lost, a result decided by how crews are sent.
- **C.** Wrong. Shared accountability means no one in particular answers when the goal is missed. Accountability needs one name.
- **D.** Wrong. Running the platform is a supporting role. IT doesn't decide where crews go and isn't measured on water lost.

**Takeaway:** In a cross-functional team, one person is accountable for the business result, usually the business owner, while others are responsible for their parts of the work.

### 47. Answer: D

*Domain 2 · AI Strategy · Task 2.3 · Lessons to revisit: 043*

- **A.** Wrong. Spending heavily on an unproven use, while the rules may change, risks paying to lead a race nobody is running and building something the rules later forbid.
- **B.** Wrong. Ruling the idea out for good spends nothing but learns nothing. A young use with no pressure from rivals calls for cheap exploration, not a closed door.
- **C.** Wrong. A low price doesn't settle unclear rules. Rolling out regardless of the law puts the whole chain at risk.
- **D.** Right. A young use, no rival moving and unclear rules call for exploring with small, capped pilots. Keeping the trial where the rules are clear limits the risk, and more money follows only when results and rules allow.

**Takeaway:** Match the investment to the industry's maturity and rivals' pressure: a young use with no rival moving and unclear rules calls for small, capped exploration.

### 48. Answer: B and D

*Domain 3 · AI Governance · Task 3.1 · Lessons to revisit: 050, 051*

- **A.** Wrong. Built-in refusals vary and can't be relied on for a rule this important. The consultancy needs a control it sets and can check, not a model's habits.
- **B.** Right. A denied topic blocks a subject however it is asked, before the model answers, and the message can point visitors to a licensed engineer. That enforces the rule that only an engineer who inspects may answer.
- **C.** Wrong. A notice still lets the assistant answer the safety question, and a visitor may act on the answer anyway. The rule needs a block, not a warning.
- **D.** Right. A public assistant where anyone can type anything needs content filters for harmful language, in what visitors write and in what the assistant answers, to protect visitors and the brand.
- **E.** Wrong. A grounding check compares an answer with its source; it doesn't judge the subject of a question. An answer about a crack could still be drawn from the service pages, so it wouldn't stop advice.

**Takeaway:** Pick each safeguard by what it examines: denied topics block a subject, content filters block harmful language, and grounding checks compare an answer with its source.

### 49. Answer: C and D

*Domain 3 · AI Governance · Task 3.2 · Lessons to revisit: 056, 057*

- **A.** Wrong. Physical security of the data centers is security of the cloud, which AWS handles.
- **B.** Wrong. In a managed service, AWS runs and updates the infrastructure and software underneath it. The customer doesn't patch those servers.
- **C.** Right. Security in the cloud is the customer's: who may use the assistant and what each person may reach in applicants' files is the lender's decision, and least privilege is the lender's to apply.
- **D.** Right. The lender controls its own data: what goes into each request and how long records are kept are the lender's choices, and the lender answers for them.
- **E.** Wrong. Running and maintaining the managed service across AWS's infrastructure is part of what AWS provides, not something the lender operates.

**Takeaway:** Under the shared responsibility model, AWS secures the cloud itself; the customer secures what it puts in the cloud: its data, its users' access, and how its application uses the model.

### 50. Answer: C

*Domain 1 · AI Fundamentals · Task 1.3 · Lessons to revisit: 021*

- **A.** Wrong. A longer answer limit adds output tokens, which cost more and take longer. It doesn't touch the 120 pages sent with every question.
- **B.** Wrong. A bigger window lets even more fit, but the guide is still sent and billed with every request, and larger models usually cost more per token. Cost and speed would get worse.
- **C.** Right. Input is billed by the token, and the model has to read every token it is sent. Sending only the sections that match each question, retrieval, cuts both the bill and the wait while the answers still draw on the guide.
- **D.** Wrong. A question is a few dozen tokens; the 120-page guide is tens of thousands. Shorter questions would barely change the bill or the wait.

**Takeaway:** Tokens drive both the cost and the speed of a generative AI request: long prompts, such as a whole document sent every time, cost more and answer slower than sending only what each question needs.

### 51. Answer: B

*Domain 2 · AI Strategy · Task 2.1 · Lessons to revisit: 031, 032*

- **A.** Wrong. AWS doesn't audit or certify a seller's compliance claims. The studio still has to check the tool itself; Marketplace doesn't do that for it.
- **B.** Right. The Standard Contract for AWS Marketplace is a set of terms written with buyers and sellers, so legal reviews a contract it can reuse instead of new terms. The charge becomes part of the AWS bill the studio already pays, which suits finance.
- **C.** Wrong. The contract is between the buyer and the seller; AWS is not a party to it, and AWS doesn't answer for the tool's performance.
- **D.** Wrong. Marketplace also supports offers negotiated with the seller, so the fixed listing terms aren't the only option, and buying direct would mean new terms and a new supplier for finance.

**Takeaway:** AWS Marketplace can speed procurement with standard contract terms and billing through the AWS bill, but the contract is between buyer and seller and the buyer still checks the product.

### 52. Answer: D

*Domain 1 · AI Fundamentals · Task 1.1 · Lessons to revisit: 013*

- **A.** Wrong. A cost model works on rows and columns. Scanned files in 60 layouts are images of documents, with no fields the model can read until they are extracted.
- **B.** Wrong. Having similar information doesn't make data structured. Structured data sits in fixed fields; these invoices are scanned pages in many layouts, which is unstructured data.
- **C.** Wrong. Retyping 3 years of invoices by hand, without more staff, wouldn't fit 2 months and invites typing errors.
- **D.** Right. Scanned invoices are unstructured data. A document extraction service reads them and turns each one into structured fields, which the cost model can then use, without retyping and within the time.

**Takeaway:** Unstructured data such as scanned documents must be turned into structured fields before most analysis tools can use it; document extraction does that at scale.

### 53. Answer: A

*Domain 1 · AI Fundamentals · Task 1.2 · Lessons to revisit: 016, 017*

- **A.** Right. A coordinating agent that divides a task among specialist agents and combines their output is orchestration, one of the core capabilities that set AI agents apart, with agents passing work to one another.
- **B.** Wrong. Fine-tuning adapts one model to a style or task. The design described uses several agents that hand work to each other, which fine-tuning doesn't describe.
- **C.** Wrong. Retrieval finds passages to ground an answer. Nothing in the design searches past packages; it divides new work among agents.
- **D.** Wrong. The parts are done by AI agents, and the coordinating agent decides how to split the request. A fixed script with no AI isn't what the team built.

**Takeaway:** Orchestration is a coordinating agent dividing a task among specialist agents and combining their results; it relies on agents passing work to one another.

### 54. Answer: A and E

*Domain 4 · AI Transformation · Task 4.4 · Lessons to revisit: 083*

- **A.** Right. In production, 50,000 sellers depend on the tool, so it needs promised levels of speed and availability, and an owner who answers when they slip. Pilots rarely have either.
- **B.** Wrong. A better demonstration isn't a production requirement. The pilot already passed; what's missing is how the tool will be run, not how it reads.
- **C.** Wrong. More pilot time with no new criteria delays the decision without adding anything production needs.
- **D.** Wrong. Announcing the tool is communication, not readiness. It does nothing to make the tool safe to run for 50,000 sellers.
- **E.** Right. Opening the tool to every seller widens what data it reads and who can reach it. A security review signed off before launch is a governance requirement of production that a small pilot could skip.

**Takeaway:** Production-grade adds what a pilot can skip: agreed service levels with an owner, security and governance sign-off, monitoring and support for everyone who will depend on it.

### 55. Answer: A

*Domain 1 · AI Fundamentals · Task 1.1 · Lessons to revisit: 013*

- **A.** Right. Duplicate records split one client's history into pieces, so the model never sees what a large client really looks like. One record per client fixes the data, and a check at entry keeps it fixed, so retraining learns from the truth.
- **B.** Wrong. More years of the same records bring more of the same duplicates. The data gets larger without getting more correct.
- **C.** Wrong. Many of the small clients are really pieces of large ones, so removing them throws away part of the large clients' history and leaves the real small clients unserved.
- **D.** Wrong. A model that guesses which records belong together is a technical fix for a data problem. Fixing the records once, with a check that keeps them clean, is surer and cheaper.

**Takeaway:** A model learns whatever its data says: duplicate records give it a false picture, so fix the data quality, and keep it fixed, before training again.

### 56. Answer: B

*Domain 3 · AI Governance · Task 3.1 · Lessons to revisit: 050, 051*

- **A.** Wrong. A monthly sample finds a wrong rating weeks after it happened. With structural danger at stake, a missed crack can't wait for the audit.
- **B.** Right. The AI does the sorting work and saves time, while a licensed engineer makes every decision where a wrong call could leave a danger unchecked. Human oversight goes exactly where the stakes are high.
- **C.** Wrong. The risk the scenario names is a report wrongly rated minor, and those are the ones this plan never shows to an engineer.
- **D.** Wrong. Refusing AI gives up the goal of sorting faster, though AI can safely take the sorting while engineers keep the safety decisions.

**Takeaway:** Where a wrong output could cause serious harm, AI assists and a qualified person decides: put human oversight on the decisions where the stakes are high.

### 57. Answer: A

*Domain 3 · AI Governance · Task 3.1 · Lessons to revisit: 047, 052*

- **A.** Right. Colleagues' home addresses were disclosed to someone with no need to know them: a privacy failure. Giving the assistant only the data its job needs, and masking personal details in its answers, protects people while the useful service keeps running.
- **B.** Wrong. Nothing suggests the assistant treats groups differently. A fairness test is useful elsewhere, but it wouldn't stop addresses from being disclosed.
- **C.** Wrong. Telling staff they are talking to AI is transparency, which is good practice, but the addresses would still be disclosed.
- **D.** Wrong. The answer was accurate, which is the problem: it accurately disclosed data it should never have shared. More training makes it no less likely to do so.

**Takeaway:** Name the responsible AI dimension from the harm: disclosing personal data is a privacy failure, answered by data minimization and masking personal details.

### 58. Answer: A

*Domain 1 · AI Fundamentals · Task 1.3 · Lessons to revisit: 022, 023*

- **A.** Right. Answers must come from current documents and cite them. Retrieval finds the matching policy at question time and points to it, and a monthly change only means updating the documents in the knowledge base.
- **B.** Wrong. Fine-tuning shapes style and tasks; it doesn't let the model cite a source. Retraining every month also costs time and money, and answers would lag behind each change.
- **C.** Wrong. Training a model from scratch is the costliest option by far and can't be done in 2 months. It would still not cite the current policy.
- **D.** Wrong. 300 policies in every request would cost a great deal in tokens, slow every answer, and may not fit the model's context window at all.

**Takeaway:** When answers must come from your own current documents and cite them, retrieval (RAG) fits; updating the documents keeps the answers current without retraining.

### 59. Answer: A and B and C

*Domain 4 · AI Transformation · Task 4.3 · Lessons to revisit: 075*

- **A.** Right. A clear timeline answers the first question rumors raise: when does this happen to me? Telling people the steps of the rollout replaces guesses with facts.
- **B.** Right. Saying what the AI is expected to achieve, and how it will be judged, sets realistic expectations and shows the decision rests on goals people can follow.
- **C.** Right. People most want to know how their own role changes. Being specific, reviewing drafts and handling the hard cases, addresses the concern directly.
- **D.** Wrong. Designers' work will change, so a promise that nothing changes is untrue and would destroy trust the moment the rollout begins.
- **E.** Wrong. Technical details of the model don't answer what designers are worried about: their timeline, the goals and their own work.

**Takeaway:** A transparent message about AI covers the timeline, the expected outcomes and what changes in people's roles, and never promises what isn't true.

### 60. Answer: C

*Domain 2 · AI Strategy · Task 2.1 · Lessons to revisit: 029, 030*

- **A.** Wrong. Termination fits an initiative that has lost its value or alignment. This one still serves this year's staffing goal; only its data is late.
- **B.** Wrong. Training on incomplete data would produce forecasts nobody can trust. Keeping the schedule this way delivers a worse forecast on time.
- **C.** Right. The value and the alignment remain; the dependency isn't ready. A pause frees people for ready work, and a clear restart condition, the new system's data passing agreed checks, keeps the project from drifting.
- **D.** Wrong. Scaling something that can't run yet spends money ahead of the data it depends on.

**Takeaway:** Pause, don't stop, an initiative that still has value but waits on a dependency, and set the condition that restarts it.

### 61. Answer: B

*Domain 4 · AI Transformation · Task 4.2 · Lessons to revisit: 070*

- **A.** Wrong. Complaints in service calls are often the clearest sign a customer may leave. A model built without them misses that signal, however complete the account data is.
- **B.** Right. The data is locked in a silo by the vendor's terms, and the renewal is the bank's strongest leverage. Making access a condition of renewal opens the data the model needs, within the contract and in time for this year.
- **C.** Wrong. Copying data out of a vendor's system without permission may break the contract the head of retail must respect, and it creates an unmanaged copy of customer data.
- **D.** Wrong. Replacing a contact-center system mid-contract is a large, costly change for one model's data, and it risks the service customers depend on.

**Takeaway:** Data readiness includes access: when the data an AI initiative needs is locked in a silo, fix the access, through ownership, agreements or contracts, before building around the gap.

### 62. Answer: D

*Domain 2 · AI Strategy · Task 2.2 · Lessons to revisit: 035*

- **A.** Wrong. Associates' memories of how long writing used to take are guesses, collected after the fact. They can't show the owners a measured saving.
- **B.** Wrong. A count of drafts shows how much the tool is used, not how much time it saves. Without a measured before, there is nothing to compare with.
- **C.** Wrong. An industry average describes other firms, measured in other ways. It isn't this brokerage's baseline and can't prove this tool's effect.
- **D.** Right. With no data at all, the baseline has to be measured before launch, and once the tool is live the before can't be collected. A short delay to time the work, the way it will be timed afterward, makes the 3-month comparison real.

**Takeaway:** If no baseline exists, measure one before launch, the same way the result will be measured, even if that means a short delay: the before can't be collected afterward.

### 63. Answer: B

*Domain 3 · AI Governance · Task 3.3 · Lessons to revisit: 061*

- **A.** Wrong. Hallucination is a generative model inventing content. This model predicts numbers, and the errors come from a real change in visitor patterns, not from invented facts.
- **B.** Right. The model was accurate, then grew steadily worse as the pattern it learned changed: that is drift. Comparing predictions with actual counts shows it, and retraining on recent data when errors pass an agreed level corrects it.
- **C.** Wrong. The scenario says the inputs arrive complete and correctly formatted. The data is fine; the world it describes has changed.
- **D.** Wrong. Nothing in the scenario concerns treating groups of people differently. The errors come from a change in where visitors start.

**Takeaway:** Tell reliability risks apart by their cause: invented content is hallucination, broken inputs are data quality degradation, and a steady decline as the world changes is drift, answered by monitoring and retraining.

### 64. Answer: D

*Domain 2 · AI Strategy · Task 2.2 · Lessons to revisit: 038, 039*

- **A.** Wrong. AWS Pricing Calculator estimates what something should cost before it runs. It can't show what the two projects actually spent.
- **B.** Wrong. A budget alert warns about future spending. It is a good control, but it says nothing about which project caused the rise that already happened.
- **C.** Wrong. A commitment can lower rates for steady usage, but it explains nothing about the rise, and committing before knowing the cause could lock in spending on the wrong project.
- **D.** Right. Cost Explorer shows actual costs over time and breaks them down by service. Here each project runs on its own service, SageMaker AI or Bedrock, so the breakdown shows which one drove the rise.

**Takeaway:** Use each cost tool for its job: Pricing Calculator estimates before, Cost Explorer reads actual spending after and breaks it down, budgets warn, and commitments lower rates for steady use.

### 65. Answer: A

*Domain 3 · AI Governance · Task 3.2 · Lessons to revisit: 055*

- **A.** Right. Risk changes across the lifecycle: test results arrive before launch, users and data change, and models are updated. Classifying again at each of those points, and recording the tier, keeps the controls matched to the risk as it is now.
- **B.** Wrong. A more careful first classification is still a single classification. It can't see the changes that come later in the lifecycle.
- **C.** Wrong. Waiting until production gives up governance by design: controls a high-risk use case needs would arrive after it is already live.
- **D.** Wrong. Waiting for an incident lets harm happen first. Classification should anticipate change, not react to it.

**Takeaway:** AI risk classification is repeated across the lifecycle, at design, before launch, at every major change and at scheduled reviews, so controls keep matching the risk.

---

## Score sheet

| Task | Questions | Your right answers | Lessons to revisit for a miss |
|---|---|---|---|
| Task 1.1: Describe core AI concepts and define terminology | 7, 10, 23, 24, 28, 52, 55 | ___ of 7 | 010, 011, 012, 013, 014 |
| Task 1.2: Identify and select appropriate AI solution types | 13, 17, 37, 44, 53 | ___ of 5 | 015, 016, 017, 018, 019 |
| Task 1.3: Apply GenAI concepts and techniques | 5, 33, 50, 58 | ___ of 4 | 020, 021, 022, 023 |
| Task 2.1: Develop AI strategies that align with business objectives | 4, 21, 25, 29, 39, 51, 60 | ___ of 7 | 027, 028, 029, 030, 031, 032, 033 |
| Task 2.2: Measure and demonstrate AI business value | 9, 16, 27, 40, 42, 62, 64 | ___ of 7 | 034, 035, 036, 037, 038, 039 |
| Task 2.3: Position AI for competitive advantage | 11, 26, 35, 47 | ___ of 4 | 040, 041, 042, 043 |
| Task 3.1: Apply responsible AI principles to business decisions | 1, 14, 31, 48, 56, 57 | ___ of 6 | 047, 048, 049, 050, 051, 052 |
| Task 3.2: Establish AI governance structures and ensure regulatory compliance | 2, 18, 38, 49, 65 | ___ of 5 | 053, 054, 055, 056, 057 |
| Task 3.3: Identify enterprise AI risks and direct mitigation strategies | 6, 22, 30, 43, 63 | ___ of 5 | 058, 059, 060, 061 |
| Task 4.1: Assess AI business readiness and maturity | 3, 20, 34, 41 | ___ of 4 | 065, 066, 067, 068, 069 |
| Task 4.2: Establish data and infrastructure foundations for AI | 12, 19, 61 | ___ of 3 | 070, 071, 072 |
| Task 4.3: Lead enterprise-wide change and build AI-ready workforce capabilities | 8, 15, 32, 36, 46, 59 | ___ of 6 | 073, 074, 075, 076, 077, 078 |
| Task 4.4: Scale AI from pilots to enterprise-wide deployments | 45, 54 | ___ of 2 | 079, 083 |
| **Total** | 1 to 65 | **___ of 65** | Revisit the rows with misses first |

This course's own rule of thumb, never AWS's: about three in four right, 49 of 65, before you book. AWS reports a scaled score from 100 to 1,000 (700 to pass) and publishes no number of right answers that passes.

A multiple-response question counts only when every correct option is selected.

## Sources

- AWS Certified AI Business Strategist (AIB-C01) exam guide, Domain 3, skills 3.1.1, 3.1.2, 3.1.3, 3.1.4, 3.2.1, 3.2.2, 3.2.3, 3.2.4, 3.3.1, 3.3.2, 3.3.3 and 3.3.4: https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01-domain3.html
- AWS Well-Architected Responsible AI Lens, RAIBR04-BP01 Narrow the use case (to a specific domain, geography or user segment, reducing risk while keeping business value): https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raibr04-bp01.html
- AWS Well-Architected Responsible AI Lens, RAIBR04-BP02 Weigh trade-offs across competing use case objectives (explicit trade-off criteria): https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raibr04-bp02.html
- AWS Well-Architected Responsible AI Lens, RAIUC05-BP01 Engage your organization in approving your use case (consult legal to identify applicable laws; designate responsible reviewers): https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raiuc05-bp01.html
- AWS Enterprise Strategy Blog, Responsible AI: From Principles to Production (clear executive accountability and cross-functional review boards): https://aws.amazon.com/blogs/enterprise-strategy/responsible-ai-from-principles-to-production/
- AWS Certified AI Business Strategist (AIB-C01) exam guide, Domain 4, skills 4.1.1, 4.1.2, 4.1.3, 4.1.4, 4.2.1, 4.2.2, 4.2.3, 4.3.1, 4.3.2, 4.3.3, 4.3.4, 4.3.5, 4.3.6, 4.4.1 and 4.4.5: https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01-domain4.html
- AWS Prescriptive Guidance, Maturity model for adopting generative AI on AWS, Level 1: Envision (align use cases with business goals; executives understand AI's strategic potential; prioritize by feasibility and value): https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-gen-ai-maturity-model/level-1.html
- An Overview of the AWS Cloud Adoption Framework, People perspective (transformational leadership and active, visible executive sponsorship; culture evolution: minimize excessive approvals; workforce transformation; change acceleration): https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/people-perspective.html
- AWS Certified AI Business Strategist (AIB-C01) exam guide, Domain 2, skills 2.1.1, 2.1.2, 2.1.3, 2.1.4, 2.1.5, 2.2.1, 2.2.2, 2.2.3, 2.2.4, 2.2.5, 2.3.1, 2.3.2, 2.3.3 and 2.3.4: https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01-domain2.html
- AWS Prescriptive Guidance, Generative AI Lifecycle Operational Excellence, Advancing a generative AI PoC to preproduction (decision gate on KPIs and strategic fit): https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/dev-advancing.html
- An Overview of the AWS Cloud Adoption Framework, Business perspective (portfolio management; data monetization; new business models): https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/business-perspective.html
- AWS Certified AI Business Strategist (AIB-C01) exam guide, Domain 1, skills 1.1.1, 1.1.2, 1.1.3, 1.1.4, 1.1.5, 1.1.6, 1.2.1, 1.2.2, 1.2.3, 1.2.4, 1.3.1, 1.3.2 and 1.3.3: https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01-domain1.html
- AWS Prescriptive Guidance, Comparing Retrieval Augmented Generation and fine-tuning (RAG for current, changing information with sources; fine-tuning for style and task, at a training cost): https://docs.aws.amazon.com/prescriptive-guidance/latest/retrieval-augmented-generation-options/rag-vs-fine-tuning.html
- Amazon Bedrock User Guide, Knowledge bases (retrieve relevant information from your data sources at query time and cite the sources): https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html
- AWS Well-Architected Responsible AI Lens, RAIMON01 Monitoring for deviations (from release criteria in operation, with baselines for drift): https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raimon01.html
- AWS Well-Architected Responsible AI Lens, RAIMON02-BP01 Create feedback loops to apply monitoring results to system improvement (user feedback; regular reviews): https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raimon02-bp01.html
- Amazon SageMaker AI Developer Guide, Overview of machine learning with Amazon SageMaker AI (a model is trained with an algorithm and example data, then used to generate inferences): https://docs.aws.amazon.com/sagemaker/latest/dg/how-it-works-mlconcepts.html
- AWS Well-Architected Machine Learning Lens, Data processing (the data, inputs and corresponding desired outputs, defines the goal and trains the algorithm): https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/data-processing.html
- AWS Prescriptive Guidance, Maturity model for adopting generative AI on AWS, Level 2: Experiment (structured, carefully controlled pilots; hands-on proofs of concept; training programs): https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-gen-ai-maturity-model/level-2.html
- AWS Well-Architected Machine Learning Lens, MLCOST06-BP02 Monitor return on investment for ML models (include all costs; anti-pattern: technical metrics without business impact): https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/mlcost06-bp02.html
- AWS Prescriptive Guidance, Generative AI Lifecycle Operational Excellence, Delivering and sustaining the value of a generative AI application (track business KPIs and every cost): https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/prod-value.html
- Amazon Bedrock FAQs (your content is not used to improve the base models and is not shared with any model providers): https://aws.amazon.com/bedrock/faqs/
- AWS Big Data Blog, Unlocking the value of data as your differentiator (everyone has access to the same models; your data creates the real value): https://aws.amazon.com/blogs/big-data/unlocking-the-value-of-data-as-your-differentiator/
- An Overview of the AWS Cloud Adoption Framework, Governance perspective (data governance: data owners, stewards and custodians; benefits management): https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/governance-perspective.html
- AWS, What is data governance? (data owners, data stewards; one trusted view of the data): https://aws.amazon.com/what-is/data-governance/
- AWS Well-Architected Machine Learning Lens, MLPERF06-BP03 Evaluate data drift (compare incoming data with the training data; anti-pattern: retraining on fixed schedules without considering actual drift): https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/mlperf06-bp03.html
- AWS Well-Architected Machine Learning Lens, MLPERF06-BP04 Monitor, detect, and handle model performance degradation: https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/mlperf06-bp04.html
- AWS, Responsible AI (core dimensions: fairness, explainability, privacy and security, safety, controllability, veracity and robustness, governance, transparency): https://aws.amazon.com/ai/responsible-ai/
- AWS Whitepaper, Navigating the security landscape of generative AI: Shadow generative AI (outright bans or slow adoption push employees to consumer apps; provide approved tooling): https://docs.aws.amazon.com/whitepapers/latest/navigating-security-landscape-genai/shadow-generative-ai.html
- AWS Responsible AI Policy (customers are responsible for complying with the laws that apply to their use of AI; consequential decisions need appropriate human oversight): https://aws.amazon.com/ai/responsible-ai/policy/
- Amazon Bedrock User Guide, What is Amazon Bedrock? (a fully managed service offering foundation models through a single API): https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html
- AWS Decision Guide, Choosing a generative AI service (begin with the most managed option that meets your requirements): https://docs.aws.amazon.com/decision-guides/latest/decision-guides/genai-guide.html
- AWS Prescriptive Guidance, Maturity model for adopting generative AI on AWS, Levels (Envision, Experiment, Launch, Scale): https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-gen-ai-maturity-model/overview-levels.html
- AWS Prescriptive Guidance, Maturity model for adopting generative AI on AWS, Level 4: Scale (beyond individual deployments to reusable components, standardized patterns and governance across departments): https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-gen-ai-maturity-model/level-4.html
- AWS Prescriptive Guidance, Accelerating the software development lifecycle with generative AI, Measuring the success of generative AI in software development (time to market: the reduction in time from idea to production deployment; business impact): https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-accelerate-software-dev-lifecycle-gen-ai/measuring-success.html
- AWS Well-Architected Machine Learning Lens, Business goal identification (measure business value against specific business objectives): https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/business-goal-identification.html
- AWS Well-Architected Responsible AI Lens, RAIBR02-BP01 Identify potential harmful events impacting fairness (across the whole lifecycle, including where and on whom the system is used): https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raibr02-bp01.html
- AWS Well-Architected Responsible AI Lens, RAIDP02-BP01 Validate the representativeness of datasets for the use case: https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raidp02-bp01.html
- AWS Compliance, ISO/IEC 42001 FAQs (certification means an independent third party has validated how an organization manages the risks and opportunities of AI): https://aws.amazon.com/compliance/iso-42001-faqs/
- AWS, What is generative AI? (a type of AI that creates new content such as conversations, stories, images, videos and music; powered by foundation models, a kind of machine learning model): https://aws.amazon.com/what-is/generative-ai/
- AWS, What is machine learning? (learns from historical data to find patterns and predict; data quality and representativeness are challenges): https://aws.amazon.com/what-is/machine-learning/
- AWS Well-Architected Machine Learning Lens, MLCOST02-BP01 Identify if machine learning is the right solution: https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/mlcost02-bp01.html
- AWS Well-Architected Responsible AI Lens, RAIUC04-BP02 Identify human oversight opportunities (human review where errors could have significant consequences): https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raiuc04-bp02.html
- AWS Prescriptive Guidance, Economics for agentic AI on AWS, Outcome-based pricing (payment tied to measurable business results): https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-economics/outcome-pricing.html
- AWS Machine Learning Blog, Build a proactive AI cost management system for Amazon Bedrock, Part 1 (leading indicators are predictive signals; trailing indicators report after the fact): https://aws.amazon.com/blogs/machine-learning/build-a-proactive-ai-cost-management-system-for-amazon-bedrock-part-1/
- AWS, What is computer vision? (machine learning that identifies and classifies objects in images): https://aws.amazon.com/what-is/computer-vision/
- AWS Service Terms, section 50.2 (output generated with AI Services is Your Content) and 50.10 (AWS defends claims that output of an Indemnified Generative AI Service infringes IP; exclusions such as infringing inputs or disabled filters): https://aws.amazon.com/service-terms/
- AWS Well-Architected Responsible AI Lens, Design principles (responsible by design, from the start of the AI lifecycle): https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/design-principles.html
- AWS Prescriptive Guidance, Transforming the application development operating model with generative AI, Organization structure layer (roles balance AI recommendations with human judgment; guidelines for reviewing AI-generated work): https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-transform-adm-operating-model-gen-ai/org-structure-layer.html
- Amazon Bedrock User Guide, Prompt engineering guidelines (clear instructions, context, output format, examples): https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-engineering-guidelines.html
- Amazon Bedrock User Guide, Prompt management (create, save and reuse prompts as templates with variables across an organization): https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-management.html
- An Overview of the AWS Cloud Adoption Framework, Foundational capabilities (six perspectives: business, people, governance, platform, security, operations): https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/foundational-capabilities.html
- AWS Prescriptive Guidance, Economics for agentic AI on AWS, Measuring success (learning systems that improve with use and human feedback): https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-economics/measuring-success.html
- AWS Well-Architected Machine Learning Lens, ML problem framing (some problems need only business rules; evaluate whether ML is the right approach): https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/ml-problem-framing.html
- AWS Well-Architected Responsible AI Lens, RAIUC01-BP02 Verify that AI is required to solve the problem: https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raiuc01-bp02.html
- AWS Well-Architected Responsible AI Lens, RAIER02-BP02 Summarize critical information and review with appropriate internal stakeholders: https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raier02-bp02.html
- AWS Well-Architected Responsible AI Lens, RAIER01-BP03 For each system update, re-run the evaluation and update the system registry: https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raier01-bp03.html
- Amazon Bedrock User Guide, Evaluate the performance of Amazon Bedrock resources (evaluate and compare models, automatically or with human reviewers): https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation.html
- AWS Well-Architected Machine Learning Lens, MLREL04-BP02 Use an appropriate deployment and testing strategy (anti-pattern: failing to plan for rollbacks): https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/mlrel04-bp02.html
- Amazon Bedrock pricing (on-demand inference billed by input and output tokens; select models offered for batch inference at a 50% lower price than on-demand): https://aws.amazon.com/bedrock/pricing/
- Amazon Bedrock User Guide, Process multiple prompts with batch inference (submit many prompts at once and collect the responses asynchronously): https://docs.aws.amazon.com/bedrock/latest/userguide/batch-inference.html
- AWS Savings Plans User Guide, What are Savings Plans? (a one- or three-year commitment to compute usage per hour; Compute Savings Plans for EC2, Fargate and Lambda; SageMaker AI Savings Plans for SageMaker AI instance usage): https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html
- AWS Prescriptive Guidance, Maturity model for adopting generative AI on AWS (each level's transformation strategy sets the investments for the next): https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-gen-ai-maturity-model/introduction.html
- AWS Prescriptive Guidance, Generative AI Lifecycle Operational Excellence, Architecting a successful generative AI proof of concept (assess whether the required data is available and ready): https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/dev-architecting.html
- AWS Well-Architected Machine Learning Lens, MLPERF01-BP01 Determine key performance indicators (tie model metrics to business KPIs; establish baseline metrics before implementing): https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/mlperf01-bp01.html
- Amazon Bedrock User Guide, Use contextual grounding check to filter hallucinations in responses (a response is checked against the reference source): https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-contextual-grounding-check.html
- AWS Well-Architected Responsible AI Lens, RAISP03-BP03 Implement output filtering to catch unsafe content before it reaches users (screening systems that flag suspicious outputs for human review before they reach users): https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raisp03-bp03.html
- AWS, What are AI agents? (agents choose their own actions toward a goal and use tools; an orchestrator agent coordinates specialist agents): https://aws.amazon.com/what-is/ai-agents/
- AWS Well-Architected Generative AI Lens, GENSEC05-BP01 Implement least privilege access and permissions boundaries for agentic workflows (human approval for sensitive actions): https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/gensec05-bp01.html
- An Overview of the AWS Cloud Adoption Framework, Your cloud transformation journey (Envision, Align, Launch, Scale; pilots show value incrementally; learn from pilots): https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/your-cloud-transformation-journey.html
- AWS Well-Architected Machine Learning Lens, MLOPS02-BP01 Establish ML roles and responsibilities (cross-functional teams; clear ownership): https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/mlops02-bp01.html
- AWS Enterprise Strategy Blog, Navigating the generative AI landscape: a strategic blueprint for CEOs and CIOs (focused, time-limited pilots before large commitments): https://aws.amazon.com/blogs/enterprise-strategy/navigating-the-generative-ai-landscape-a-strategic-blueprint-for-ceos-and-cios/
- Amazon Bedrock User Guide, Block denied topics to help remove harmful content (topics the application should not discuss, blocked in user inputs and model responses): https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-denied-topics.html
- Amazon Bedrock User Guide, Block harmful words and conversations with content filters (hate, insults, sexual, violence, misconduct, prompt attacks): https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-content-filters.html
- AWS, Shared Responsibility Model (AWS: security of the cloud; customer: security in the cloud, including data and access): https://aws.amazon.com/compliance/shared-responsibility-model/
- Amazon Bedrock User Guide, Security (security of the cloud is AWS's job; security in the cloud is the customer's): https://docs.aws.amazon.com/bedrock/latest/userguide/security.html
- Amazon Bedrock User Guide, Data protection (shared responsibility model; give each user only the permissions their job needs): https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html
- Amazon Bedrock User Guide, Key definitions (token: a unit a model reads or predicts; inference; prompt): https://docs.aws.amazon.com/bedrock/latest/userguide/key-definitions.html
- AWS Marketplace Buyer Guide, What is AWS Marketplace? (charges become part of your AWS bill; AWS handles billing and payments): https://docs.aws.amazon.com/marketplace/latest/buyerguide/what-is-marketplace.html
- AWS Marketplace Buyer Guide, Contracts for products sold in AWS Marketplace (agreements are between buyers and sellers; AWS is not a party; Standard Contract for AWS Marketplace): https://docs.aws.amazon.com/marketplace/latest/buyerguide/contract-structure.html
- AWS Marketplace, Standardized contracts (pre-negotiated contract templates developed with buyer and seller communities): https://aws.amazon.com/marketplace/features/standardized-contracts
- AWS, The difference between structured and unstructured data (unstructured data such as documents and images has no predefined data model): https://aws.amazon.com/compare/the-difference-between-structured-data-and-unstructured-data/
- AWS, What is intelligent document processing? (extracts data from unstructured documents such as invoices into structured fields): https://aws.amazon.com/what-is/intelligent-document-processing/
- AWS, What is agentic AI? (single-agent and multi-agent systems; agents act on goals with tools): https://aws.amazon.com/what-is/agentic-ai/
- AWS Prescriptive Guidance, Generative AI Lifecycle Operational Excellence framework, Understanding the GLOE framework (from proof of concept to production: governance, operations, ownership): https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/understanding-gloe.html
- An Overview of the AWS Cloud Adoption Framework, Operations perspective (observability; incident and problem management; performance and capacity management: agree objectives and metrics, review performance against targets): https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/operations-perspective.html
- AWS Prescriptive Guidance, Maturity model for adopting generative AI on AWS, Level 3: Launch (proven solutions in production with governance, monitoring and measured business value): https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-gen-ai-maturity-model/level-3.html
- AWS, What is data cleansing? (duplicate and inconsistent records degrade analytics and machine learning; standardize and deduplicate): https://aws.amazon.com/what-is/data-cleansing/
- Amazon Bedrock User Guide, Remove PII from conversations by using sensitive information filters (block or mask personal information in inputs and responses): https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-sensitive-filters.html
- AWS Prescriptive Guidance, Operationalizing agentic AI, Preparing the business (communicate transparently about capabilities and limitations to set realistic expectations; position AI as a teammate, not a replacement): https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-operationalizing-agentic-ai/preparing-business.html
- AWS, What are data silos? (data held where the rest of the organization can't reach it limits analytics and AI): https://aws.amazon.com/what-is/data-silos/
- AWS, What is data sharing? (technologies, practices and legal agreements for secure access to data): https://aws.amazon.com/what-is/data-sharing/
- AWS Well-Architected Responsible AI Lens, RAIMON01-BP02 Set operational performance baselines and apply methods for drift detection: https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raimon01-bp02.html
- AWS Cost Management User Guide, Analyzing your costs and usage with AWS Cost Explorer (view and analyze actual costs and usage over time, by service and other dimensions; forecast): https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html
- AWS Cost Management User Guide, Filtering data in Cost Explorer (filter and group by Service among other dimensions; see which service you use the most): https://docs.aws.amazon.com/cost-management/latest/userguide/ce-filtering.html
- AWS Well-Architected Responsible AI Lens, RAIBR03 Assess risks (risk level from likelihood and severity; one methodology for every use case): https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raibr03.html

*This course prepares you for the AWS Certified AI Business Strategist exam. It is independent and is not
affiliated with, sponsored by or endorsed by Amazon Web Services.*
