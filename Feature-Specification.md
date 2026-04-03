Overview: 
ChurnScope is made up of five core pages. Each page is built for specific team, answers a specific question, and enables a specific decision.No page exists for the sake of showing data, every element on every page is there because it helps someone to take a decision.

Design Principles:
Every page in ChurnScope follows the same three rules:
1. Action over Information: Every night has a next step attached to it. The user never has to figure out what to do with what they are seeing.
2. Fresh every morning: no page ever shows stale data. The nightly pipeline ensures everything reflects what happened yesterday.
3. No technical knowledge required: no SQL filters that require understanding the data model, no exports to Excel to do further analysis. What the user sees is what they need.

# 4a. The Account Health
Purpose: The Account Health page is the first thing the customer success team opens every morning, and it tells them exactly which customers are at risk and what to do about it 

### The Core View
When a CS manager opens this page they see a ranked table of every paying customer sorted by churn risk score from highest to lowest. The most at-risk account sits at the top. Each row in the table shows:

### Account name — the company name
Risk score — a number from 0 to 100 where 100 means highest risk
Risk level — a simple label: Critical, High, Medium, or Low
Top reason — the single biggest factor driving the risk score in plain English
Days since last login — how long since anyone at that company logged in
Plan — which subscription plan they are on
Account age — how long they have been a customer

### The Risk Score
The risk score is produced by a machine learning model trained on historical customer behaviour. It is not a manual calculation or a rule based system. The model has learned from past customers who churned and identified the patterns that appeared in the weeks before they left.
The score updates every night so it always reflects the most recent behaviour.

### Why Is This Account at Risk — SHAP Explanations
Knowing a customer is at risk is not enough. The CS manager needs to know why so they can have a meaningful conversation. When a CS manager clicks on any account they see a breakdown of the top three factors driving that account's risk score in plain English. For example:
Login frequency has dropped 60% in the last 14 days
Only 1 out of 5 core features being used this month
Team size has shrunk from 8 users to 3 users
This is powered by SHAP values — a technique that explains what the model is seeing for each individual account. The CS manager does not need to know what SHAP is. They just see the reasons in plain English.
Filters
The CS manager can filter the table by:
Risk level — Critical, High, Medium, Low
Plan — Basic, Professional, Enterprise
Industry — HR Tech, Fintech, E-commerce, etc
Account age — less than 90 days, 90 to 365 days, over 1 year
The One Click Email
When a CS manager clicks on an at-risk account they see a button that says Draft Outreach Email. Clicking it triggers the AI layer which reads the account's risk reasons and generates a personalised email the CS manager can send directly. The email references the specific issues — it does not sound like a template.
The CS manager can edit the email before sending. ChurnScope drafts it, the human sends it.

### What This Page Does Not Do
It does not send emails automatically
It does not make decisions on behalf of the CS manager
It does not show customers who are on a free plan — that is the sales team's territory
It does not replace a CRM — it sits alongside one


# 4b. Lead Priotitisaion
Purpose
The Lead Prioritisation page exists to solve one of the most common problems in SaaS sales — wasted calls. Most sales reps treat every free user the same. This page makes sure they never do that again. It ranks every free user by their probability of converting to a paid plan so the sales team always knows exactly who to call first.

### Who It Is For
Sales Development Representatives and Account Executives at PulseBoard who are responsible for converting free users into paying customers.

### The Core View
When a sales rep opens this page they see a ranked table of every free user sorted by conversion propensity score from highest to lowest. The person most likely to convert sits at the top. Each row in the table shows:

User name — the individual's name
Company — the company they belong to
Propensity score — a number from 0 to 100 where 100 means most likely to convert
Readiness level — a simple label: Hot, Warm, or Cold
Feature milestones hit — which key product moments they have reached
Team size — how many people from their company are using the free plan
Days since signup — how long they have been on the free plan
Last activity — when they last logged in

### The Propensity Score
The propensity score is produced by a machine learning model trained on historical conversion data. It has learned the patterns of free users who eventually converted to paid — which features they used, how often they logged in, how quickly they invited teammates, how long they stayed on the free plan before converting.
A high score does not mean the person has said they want to buy. It means their behaviour looks like people who have bought in the past. The sales rep still needs to make the call — the model just tells them who is worth calling.
The score updates every night.

### Feature Milestones — The Aha Moments
One of the most powerful signals in the propensity model is whether a free user has hit certain feature milestones inside PulseBoard. These are the moments in the product where users typically realise the value — sometimes called aha moments.
For PulseBoard these milestones are:

Invited a teammate — added at least one other person to their workspace
Created their first workflow — built something meaningful inside the product
Returned three days in a row — showed habitual usage early on
Connected an integration — linked PulseBoard to another tool they use
Reached five active users — the team is genuinely using it together

Users who have hit three or more of these milestones have a significantly higher conversion probability. The page shows exactly which milestones each user has and has not hit — giving the sales rep a natural opening for the conversation.

Filters
The sales rep can filter the table by:

Readiness level — Hot, Warm, Cold
Team size — solo, small (2 to 5), medium (6 to 20), large (20 plus)
Industry — HR Tech, Fintech, E-commerce, etc
Days since signup — less than 30 days, 30 to 90 days, over 90 days
Milestones hit — filter by specific feature milestones

The One Click Pitch
When a sales rep clicks on any free user they see a button that says Draft Outreach Message. Clicking it triggers the AI layer which reads the user's propensity score, the milestones they have hit, their team size, and their industry — and generates a personalised outreach message the rep can send via email or LinkedIn.
The message is specific. It references what the user has already done inside the product and connects it to why upgrading makes sense for them right now. It does not sound like a mass email.
The sales rep edits and sends it. ChurnScope drafts it.

The Difference Between Hot, Warm and Cold
LabelWhat it meansWhat the rep should doHotScore above 75, multiple milestones hit, recent activityCall or email this weekWarmScore between 40 and 75, some milestones hitNurture with personalised contentColdScore below 40, low activity, few milestonesLeave for now, revisit in 30 days

### What This Page Does Not Do
It does not contact free users automatically
It does not replace the CRM — opportunities still get logged there
It does not show paying customers — that is the CS team's territory
It does not guarantee conversion — it improves the odds of the right conversation happening at the right time

# 4c. Revenue Forecast
Purpose
The Revenue Forecast page gives leadership a forward looking view of where Monthly Recurring Revenue is heading. It replaces gut feel and spreadsheet guesswork with a real forecasting model that updates every night and lets leadership stress test scenarios before walking into a board meeting.

### Who It Is For
The CEO, Head of Revenue, and any leadership team member at PulseBoard who is responsible for presenting or defending revenue projections.

### The Core View
When a leader opens this page they see a time series chart showing historical MRR and a 90 day forward projection. The projection is not a single line — it shows a confidence band around the forecast so leadership understands the range of outcomes, not just the most likely one.
Below the chart they see a set of key metrics:

Current MRR — what the business is generating right now
Projected MRR in 30 days — the model's best estimate
Projected MRR in 90 days — the longer term outlook
Net Revenue Retention — are existing customers growing or shrinking in value
Monthly churn rate — what percentage of MRR is being lost each month
Expansion MRR — revenue coming from existing customers upgrading

### The Forecasting Model
The forecast is built using Prophet, an open source forecasting library developed by Meta. Prophet is designed specifically for business time series data — it handles seasonality, trend changes, and irregular patterns that simpler models miss.
The model is trained on PulseBoard's historical MRR data and takes into account:

Long term growth trend
Monthly and quarterly seasonality patterns
The impact of marketing campaigns on new MRR
Historical churn patterns by cohort

The result is a forecast with an upper bound, a central prediction, and a lower bound. Leadership sees all three so they can plan for the optimistic case, the expected case, and the conservative case.

### The MRR Waterfall
Below the forecast chart is the MRR waterfall — a breakdown of what is driving MRR movement month by month. This is one of the most important views in any SaaS business and most companies only see it once a quarter when finance pulls it manually.
In ChurnScope it updates every night automatically.
The waterfall shows five MRR movements:

New MRR — revenue from brand new customers who signed up this month
Expansion MRR — revenue from existing customers who upgraded their plan
Contraction MRR — revenue lost from existing customers who downgraded
Churned MRR — revenue lost from customers who cancelled entirely
Reactivation MRR — revenue recovered from customers who previously cancelled and came back

These five numbers tell the complete story of how MRR moved from one month to the next. A business can be growing in new MRR but shrinking overall if churned MRR is too high. The waterfall makes that visible instantly.

### Scenario Planning
This is the feature that makes the Revenue Forecast page genuinely useful in board meetings rather than just informative.
Leadership can move three sliders to simulate different business scenarios:
Churn rate slider — what happens to the 90 day forecast if monthly churn increases or decreases by a given percentage?
Expansion rate slider — what happens if upsell performance improves or declines?
New customer growth slider — what happens if new MRR acquisition accelerates or slows down?
As the sliders move the forecast chart updates in real time showing the new projected outcome. Leadership can walk into a board meeting and answer "what if churn goes up two percent" on the spot without going back to the finance team.

Filters
Leadership can filter the forecast view by:

Time horizon — 30 days, 60 days, or 90 days
Plan tier — view MRR breakdown by Basic, Professional, and Enterprise separately
Cohort — view retention and expansion patterns by signup month

### What This Page Does Not Do
It does not replace a full financial model — it is a revenue intelligence view not an accounting system
It does not account for one off payments or annual contracts in its base model
It does not guarantee forecast accuracy — all projections carry uncertainty and the confidence bands reflect that
It does not connect to live billing systems — it runs on the curated project dataset

# 4d. Campaign Attribution

### Purpose
The Campaign Attribution page exists to answer the one question every marketing manager wants answered but rarely can — which campaigns actually made someone pay? Not which ones got clicked, not which ones got opened, but which ones led to a free user becoming a paying customer. This page connects marketing activity to revenue outcome for the first time.

### Who It Is For
Marketing Managers and Growth Managers at PulseBoard who are responsible for planning campaigns, allocating budget, and reporting on marketing performance.

### The Core View
When a marketing manager opens this page they see a summary table of every campaign that has run, ranked by conversion rate. Each row shows:
Campaign name — what the campaign was called
Channel — where it ran, email, LinkedIn, content, paid search, organic
Users reached — how many free users were touched by this campaign
Conversions driven — how many of those users converted to paid
Conversion rate — the percentage that converted
Average time to convert — how many days on average between campaign touch and paid conversion
Revenue attributed — total MRR generated from conversions driven by this campaign
Cost per acquisition — how much was spent to acquire each converted customer

### How Attribution Works
Attribution is one of the hardest problems in marketing analytics. The challenge is that a user rarely converts because of a single campaign — they might have seen a LinkedIn ad, then received an email sequence, then read a blog post, and then converted three weeks later. Which campaign gets the credit?
ChurnScope uses a last touch attribution model as its default. This means the campaign that the user interacted with most recently before converting gets the credit for that conversion. It is not a perfect model but it is the most widely used and easiest to act on.
The page also shows a first touch view as a secondary option — which campaign first brought the user into the funnel. This helps marketing understand which channels are best at acquiring new free users versus which ones are best at pushing them toward conversion.

### Cohort Retention View
One of the most powerful views on this page is the cohort retention table. It answers a different but equally important question — not just which campaigns converted users, but which campaigns brought in users who actually stayed.
A campaign that converts fifty users but half of them churn within sixty days is not a good campaign. A campaign that converts twenty users and ninety percent are still paying six months later is a great one.
The cohort retention view shows every signup cohort by month and tracks what percentage of those users are still paying at 30 days, 60 days, 90 days, and 6 months. Marketing can see at a glance which acquisition channels bring in customers who stay versus customers who churn quickly.

Channel Breakdown
The page includes a visual breakdown of performance by channel showing:
Email — open rate, click rate, conversion rate, revenue attributed
LinkedIn — impressions, clicks, conversion rate, cost per acquisition
Content and SEO — organic visits, free signups, conversion rate
Paid Search — spend, clicks, conversion rate, cost per acquisition
Product Led Growth — viral invites, referrals, conversion rate
This gives marketing a single view across every channel rather than logging into five different platforms to pull five different reports.

Filters
The marketing manager can filter the page by:

Date range — last 30 days, last 90 days, last 6 months, custom range
Channel — filter to a specific marketing channel
Plan tier — see which campaigns converted users to Basic versus Professional versus Enterprise
Industry — see which campaigns performed best with specific industries

### The Budget Recommendation
At the top of the page ChurnScope shows a simple recommendation based on the data — a ranked list of the top three channels by revenue attributed per pound spent. This is not a rigid instruction. It is a starting point for the marketing manager's budget conversation based on what the data actually shows rather than what feels right.

### What This Page Does Not Do
It does not connect to live ad platforms — campaign data is pulled from the curated dataset
It does not support multi touch attribution in its base version — last touch and first touch are the two models available
It does not track offline campaigns or sales assisted conversions
It does not replace a dedicated marketing analytics tool for deep campaign analysis — it gives the signal, the marketing team does the deeper investigation

# 4e. AI Chat
### Purpose
The AI Chat page is the equaliser inside ChurnScope. Every other page is built for a specific team answering a specific question. The AI Chat is for everyone — any team member can type a question in plain English and get an answer from live data instantly without knowing SQL, without asking the data team, and without waiting for a report to be pulled.

### Who It Is For
All four internal teams — Customer Success, Sales, Marketing, and Leadership. Any team member who has a question about customers, revenue, or campaign performance that is not already answered by the other four pages.

### How It Works
The AI Chat combines two technologies working together:
Text to SQL handles questions about live data. When a user types a question the system converts it into a SQL query, runs it against the PostgreSQL database, and returns the answer in plain English. The user never sees the SQL. They just see the answer.
RAG — Retrieval Augmented Generation handles questions about documents and internal knowledge. ChurnScope maintains a small knowledge base of internal documents — customer success playbooks, escalation processes, product documentation, onboarding guides. When a user asks a question that requires context from these documents the system retrieves the relevant sections and uses them to form the answer.
The system automatically routes each question to the right source. A question about specific customer data goes to the database. A question about internal process goes to the knowledge base. A question that needs both gets both.

What Each Team Uses It For
Customer Success asks:

"Which enterprise accounts have not logged in for more than two weeks?"
"Show me all customers on the Basic plan whose usage has dropped this month"
"Which accounts are at critical risk and have not been contacted yet?"
"Summarise the top five at risk accounts this week"

Sales asks:

"Show me free users with more than ten team members who have not converted yet"
"Which hot leads signed up more than 60 days ago and still have not converted?"
"List free users in the fintech industry who have hit at least three feature milestones"
"How many free users moved from warm to hot this week?"

Marketing asks:

"Which campaign had the highest conversion rate last month?"
"How many users came from LinkedIn in the last 90 days and how many converted?"
"Which signup cohort has the best six month retention?"
"What is the average time from first campaign touch to paid conversion?"

Leadership asks:

"What is our current net revenue retention?"
"How much MRR did we lose to churn last month?"
"Which plan tier has the highest expansion MRR this quarter?"
"Summarise the overall health of the business this week in three bullet points"


The Knowledge Base
The RAG component is powered by a knowledge base of internal documents stored as vector embeddings in ChromaDB. The documents included are:

Customer Success Playbook — how to handle at risk accounts, escalation processes, outreach templates
Sales Qualification Guide — how to qualify a free user, objection handling, pricing guidance
Product Documentation — what each feature does, how onboarding works, integration guides
Onboarding Checklist — the steps a new customer should complete in their first 30 days

When a user asks a process question like "what is our escalation process for an enterprise account that has gone silent" the system retrieves the relevant section from the Customer Success Playbook and uses it to answer. The answer is grounded in the actual document — not hallucinated by the model.

What Good Looks Like
A good AI Chat interaction looks like this:
User types: "Which customers on the Enterprise plan have not logged in for more than 14 days and have a risk score above 70?"
ChurnScope responds: "There are three Enterprise accounts matching that criteria: Acme Corp (risk score 84, last login 18 days ago), Brightwave Ltd (risk score 76, last login 21 days ago), and Nexus Group (risk score 71, last login 15 days ago). Would you like me to draft outreach emails for these accounts?"
The answer is specific, grounded in live data, and offers a next action. That is the standard every response is held to.

Guardrails
The AI Chat is not a general purpose chatbot. It is scoped specifically to ChurnScope data and internal documents. It will not answer questions unrelated to the business. If a user asks something outside its scope it says so clearly and suggests which page of ChurnScope might help instead.
It also never presents a confident answer when the data is unclear. If a question is ambiguous or the data does not support a clean answer it says that rather than guessing.

Technology Behind It
ComponentTechnologyLanguage modelOllama running Llama 3 locally or OpenAI GPT via APIText to SQLLangChain SQL Agent connected to PostgreSQLVector databaseChromaDB for document embeddingsDocument processingLangChain document loaders and text splittersOrchestrationLangChain routing logic to direct queries to the right source

What This Page Does Not Do

It does not take actions on behalf of the user — it answers questions and drafts content, humans execute
It does not have memory between sessions — each conversation starts fresh
It does not answer questions outside the scope of ChurnScope data and documents
It does not guarantee perfect accuracy — all answers should be verified for high stakes decisions