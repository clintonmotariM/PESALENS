# PesaLens: KEPRO Context-Call Questions

Prepared 2 December 2026 for the team's briefing with KEPRO (Utilization of Funds brief). Each question has a reason, the impact its answer has on our solution, and a fallback if KEPRO cannot answer.

**Priority tags:** [Must] ask even if time is short. [Should] ask if possible. [If time] nice to have.

## 1. Why this call matters

We have a draft direction but few validated facts. The call is our one chance to test assumptions with the people who have the problem, before we commit to a solution and write the proposal. A good call changes what we build. A weak call leaves us guessing.

### Hypotheses we are testing

1. **H1:** The real gap is linking money (fees, incentives, programme spend) to verified outcomes (tonnes), not collecting the activity data, which TakaTrace already does.
2. **H2:** Payouts are still manual (approved in the system, marked paid by hand), so reconciling verified activity, approved payment and money received is a real gap.
3. **H3:** KEPRO can give us read-only API access or anonymised exports.
4. **H4:** KEPRO does not yet compute cost per verified tonne by programme.
5. **H5:** TakaTrace's risk engine covers activity fraud, but not money-side checks.

These come from our desk research, including TakaTrace's September 2026 review-edition admin guide. They are hypotheses, not facts.

## 2. Before the call (preparation)

- Read the team proposal page and its questions. Mark which of our questions they already answer.
- Agree who speaks, who takes notes, and who watches the clock.
- Agree the top five questions in advance so the call does not drift.
- Prepare a 30-second introduction: who we are, what we have read (the KEPRO site, the EPR Regulations, TakaTrace's public guide), and what we are trying to understand.
- Do not ask what we can read ourselves, such as what EPR is, what TakaTrace's roles are, or what the law requires. Asking shows we did not do our homework.
- Other teams may be on the same brief, so a good follow-up matters as much as the call.

## 3. Questions

### A. The problem and who it is for

**Q1. [Must] In your own words, what is the biggest gap today between money spent and impact you can show?**

- **Why we ask:** An open question lets KEPRO define the problem in its own terms, so we do not impose ours.
- **What it changes:** It sets the problem statement. We should reuse their wording in the proposal.
- **If they can't answer:** Ask for a recent example where the gap caused a real difficulty.

**Q2. [Must] Who feels this pain most: KEPRO management, producer members, NEMA, or funders? And who would use a tool like this day to day?**

- **Why we ask:** An open question. It tells us who our real customer and user are.
- **What it changes:** User roles, the main screens, and the language of the outputs.
- **If they can't answer:** Ask who asked for this brief and what they will do with the results.

**Q3. [Should] Which decisions would better insight change in the next 12 months?** For example which collectors or programmes to fund, payment holds, or fee setting.

- **Why we ask:** A tool is useful only if it supports a decision.
- **What it changes:** Defines our outputs (rankings, alerts, reports) instead of building dashboards nobody uses.
- **If they can't answer:** Offer two or three example decisions and ask which matters most.

### B. The money

**Q4. [Must] When you say "funds", which flows are in scope: producer EPR fees, incentive payments to collectors, aggregators and recyclers, programme budgets such as campaigns and capacity building, or donor grants?**

- **Why we ask:** The brief says "utilization of funds" but the law and KEPRO's model have several money flows.
- **What it changes:** The scope of our data model and which numbers we must reconcile.
- **If they can't answer:** Ask for the largest flow by value, and start with that one.

**Q5. [Should] Roughly how does money move from producers to payees: who approves, how often, and what proof is needed before payout?**

- **Why we ask:** We want to validate our reading of TakaTrace's approval and payment workflow.
- **What it changes:** Shows where our system can place checks and what "verified" has to mean before a payment.
- **If they can't answer:** Ask for the typical payout cycle and who signs off.

**Q6. [Must] How are payouts actually made and confirmed today (manual, M-Pesa, bank)? Is a payment gateway planned, and when?**

- **Why we ask:** Our current best idea depends on payments being recorded manually. TakaTrace's guide describes an approval step followed by manual "mark as paid".
- **What it changes:** If payouts are manual, a reconciliation layer has value. If a gateway is arriving soon, we need a different angle.
- **If they can't answer:** Ask who in finance would know, and whether we can speak to them.

**Q7. [Must] Where do programme budgets and spend live: inside TakaTrace, or in separate finance systems?**

- **Why we ask:** Cost per verified tonne needs spend by programme, not just verified weight.
- **What it changes:** Decides whether we can build the headline metric from API data or must request finance data too.
- **If they can't answer:** Ask whether finance data could be shared as a spreadsheet extract.

**Q8. [Should] How do you calculate or report cost per tonne or value for money today, if at all?**

- **Why we ask:** We need a baseline before claiming improvement.
- **What it changes:** Defines "underperforming" and the metric formula we must match.
- **If they can't answer:** Treat it as an open gap and propose a definition for them to approve.

### C. Data and access

**Q9. [Must] Can our team get read-only API access (a sandbox key and API specification), and which scopes would we have? If not, can you share anonymised exports?**

- **Why we ask:** TakaTrace's guide describes read-only API keys with scopes and rate limits, but there is no public documentation.
- **What it changes:** Decides our data path: A (real API), B (partial exports) or C (synthetic only).
- **If they can't answer:** Ask who can decide on access and by when, and request a data dictionary in the meantime.

**Q10. [Must] Can you share a data dictionary or sample records for payments, transactions, verification status, incentives and programmes?**

- **Why we ask:** We need field names, states and relationships to design our schema and our synthetic data.
- **What it changes:** Lets us shape the prototype to real data, so it can connect later.
- **If they can't answer:** Ask for screenshots of key screens or a sample CSV export with sensitive fields removed.

**Q11. [Must] Are we allowed to use this data in a public hackathon prototype? Are there restrictions on personal data, location, or retention?**

- **Why we ask:** The Data Protection Act applies, and the auditor portal already pseudonymises parties and limits location to county level.
- **What it changes:** Our privacy design, what we can show in the demo, and what we must keep out of public repositories.
- **If they can't answer:** Assume pseudonymised, county-level data only, and say so in the proposal.

**Q12. [Should] How live is TakaTrace: how many actors are onboarded, roughly how many transactions per month, and since when? Would we see real data or training data?**

- **Why we ask:** The guide's screenshots use training data and the guide notes outstanding defects, so deployment status is unclear.
- **What it changes:** Realism of our volumes, and whether the proposal must lean on synthetic data.
- **If they can't answer:** Ask for rough orders of magnitude (tens, hundreds or thousands).

### D. Verification and risk

**Q13. [Should] Where do you see problems today: fraud, double counting, delayed verification, disputed weights, unpaid claims? Can you give examples?**

- **Why we ask:** We want realistic cases to seed in our synthetic data and demo.
- **What it changes:** The anomaly types we detect, ranked by what actually hurts KEPRO.
- **If they can't answer:** Ask which of the five would cost the most if left unnoticed.

**Q14. [Must] TakaTrace already has a rule-based risk engine. Which rules work well, which create false alarms or gaps, and what do reviewers still do by hand?**

- **Why we ask:** Most of what we could build on the activity side may already exist.
- **What it changes:** Keeps us from duplicating it, and points us to the money-side checks it lacks.
- **If they can't answer:** Ask what a reviewer spends the most time on each week.

### E. Constraints and adoption

**Q15. [Should] What would make a new tool hard to adopt: IT approvals, staff capacity, the platform vendor, or hosting and data location?**

- **Why we ask:** A good solution that cannot be deployed does not win.
- **What it changes:** Our architecture (separate app reading via API vs inside their platform) and our roadmap.
- **If they can't answer:** Ask who the platform vendor is and whether they would be involved in any pilot.

**Q16. [Should] May we build on TakaTrace's code, or only integrate through its API? Is any of it open source?**

- **Why we ask:** A teammate assumed the platform is open source, and we have not found evidence of that.
- **What it changes:** Whether we build a separate application that consumes the API or contribute code.
- **If they can't answer:** Plan for a separate application using the API only.

### F. Success

**Q17. [Must] What would a win look like for this brief, and what would make you pilot a solution? Is there anything you would prefer we do not build?**

- **Why we ask:** Our team wants to avoid over-engineering. This tells us what "simple and usable" means to them.
- **What it changes:** Our scope, how we pitch, and what we leave out.
- **If they can't answer:** Ask what disappointed them in similar tools.

**Q18. [If time] Is there a route to a pilot or follow-on work after the challenge?**

- **Why we ask:** Shapes our roadmap and how seriously to treat adoption.
- **What it changes:** The final slides of the proposal, and the team's motivation.
- **If they can't answer:** Ask who we should keep in touch with.

## 4. If time is short: the top eight

Q1, Q2, Q4, Q6, Q7, Q9, Q11, Q17. Between them they define the problem, the customer, the money flows, the key assumption, the data path, the rules of use and the definition of success.

## 5. Suggested order and timing (45 minutes)

1. **5 min:** introductions and the 30-second summary of what we have read.
2. **10 min:** the problem and the money (Q1, Q2, Q4, Q6, Q7).
3. **10 min:** data and access (Q9, Q10, Q11).
4. **10 min:** verification and constraints (Q14, plus Q12, Q15 or Q16 as time allows).
5. **5 min:** success and wrap-up (Q17).
6. **5 min:** closing asks (below).

## 6. Closing asks (do not leave without these)

- Who is our contact for follow-up questions, and how do we reach them?
- Can we get the API sandbox key or sample exports, and by when?
- Can we send a short written list of follow-up questions?
- When is the proposal deadline, and may we share a draft for feedback?

## 7. How to ask

- Start open ("how does this work today?") before narrowing with yes/no questions.
- Avoid leading questions. Ask "how are payouts confirmed?", not "payouts are manual, right?"
- Save our own idea for the last ten minutes, and test it with one sentence: "We are thinking of a layer that joins payments to verified activity and shows cost per verified tonne. Does that match a real need?"
- Write down their exact words for the proposal.

## 8. Note-capture template

For each question record: **Answer (their words)**, **What we now know**, **What it changes**, **Follow-up needed (owner, date)**. Update the hypotheses in section 1 as true, false or unclear within 24 hours of the call.

## 9. Caveat

The TakaTrace details come from a September 2026 review-edition guide that uses training data in its screenshots and lists outstanding defects. Treat them as our best reading, to be confirmed on the call.
