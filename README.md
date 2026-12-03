# Supplier Compliance Checker (n8n + Amazon Bedrock RAG)

A procurement officer uploads a supplier's contract or proposal as a PDF. Each section is matched against the company's policy handbook and judged **Compliant**, **Non-compliant** or **Unclear**, with the policy clause and a one-line reason. The report is an automated first check: a person reviews every non-compliant and unclear line, and spot-checks some compliant ones, before a decision.

Built for Harbourline Freight, a fictional delivery company.

## How it works

Two n8n workflows:

**1. Policy handbook ingest**

Handbook upload (form) → Extract handbook text (PDF) → Split into clauses → Store clauses (Titan embeddings into n8n's Simple Vector Store)

- The handbook is split into its numbered clauses (DATA-2.1, SEC-3.1, CON-6.2 and so on), so each stored piece is one complete rule
- **Uploading a new handbook clears the old one first**, so two versions of a rule are never stored side by side

**2. Supplier compliance check**

Supplier upload (form) → Extract document text (PDF) → Split into sections → Find policy clauses (vector search) → Collect matches → Check each section (Amazon Nova Lite) → Build report → Show report

- Each supplier section is matched to its closest policy clauses
- Nova Lite (temperature 0) judges each section against the clauses that passed and returns a verdict, the one clause ID that decides it, and a reason
- If **no clause reaches a similarity score of 0.20**, the section is marked **Unclear** whatever the model says. The same code also forces Unclear if the model cites a clause that wasn't retrieved, gives a verdict without a clause, or its reply can't be read
- **Overall verdict:** any non-compliant line makes the supplier NON-COMPLIANT; otherwise any unclear line means NEEDS REVIEW; only all-compliant is COMPLIANT

## Results (3 test suppliers)

| Supplier | Compliant | Non-compliant | Unclear | Overall |
|---|---|---|---|---|
| CloudNest Hosting | 10 | 0 | 0 | **COMPLIANT** |
| QuickShip Couriers | 1 | 8 | 0 | **NON-COMPLIANT** |
| BrightDesk (handbook v3.1) | 0 | 1 | 6 | **NON-COMPLIANT** |
| BrightDesk (handbook v3.2) | 1 | 0 | 6 | **NEEDS REVIEW** |

QuickShip's failures included data stored in Dallas, USA (DATA-2.1), shared portal accounts (SEC-3.3), subcontracting without consent (CON-6.3) and keeping data for 7 years instead of deleting it within 30 days (DATA-2.3).

The proposal is from BrightDesk Facilities Ltd; the report shows "BrightDesk Software Ltd" because that is the name typed into the form.

A full check took 5 to 8 seconds of n8n run time per supplier.

## Finding 1: an ambiguous rule produced a wrong verdict, and clearer wording fixed it

BrightDesk offers a rolling monthly contract that either party can cancel with **one month's** notice.

| Handbook | Clause CON-6.2 (termination for convenience) | BrightDesk Term verdict |
|---|---|---|
| v3.1 | "...end the contract for any reason with no more than 90 days' written notice." | Non-compliant |
| v3.2 | "...The notice period must be 90 days or shorter; any shorter notice period, such as one month, is compliant." | **Compliant** |

One month **was** within "no more than 90 days", so the first verdict was the model's mistake. Nova Lite still marked it non-compliant even though its prompt says a value equal to or smaller than a maximum is allowed. Temperature was 0, and the only change between the two runs was the handbook. It most likely read 90 days as a requirement rather than a maximum. Procurement clarified the clause, the handbook was ingested again (clearing v3.1), and the verdict became correct.

**In RAG, the quality of the answer depends on the quality of the source document.** It is also why a person reviews every non-compliant line.

One caveat: the v3.2 wording names the one-month case directly. So this shows that source quality matters; it does not show that the checker now handles ambiguous clauses in general.

## Finding 2: a retrieval gap, caught by the "Unclear" safety net

BrightDesk's Section 2 says reception staff record **visitor names and car registrations** in a "secure cloud system", with no location given. That is personal data, so the data-location rule (DATA-2.1, UK or EEA only) applies. But no clause reached the 0.20 similarity cut-off, so the section was marked Unclear.

The words "visitor names" and "car registrations" don't resemble the clause's wording ("Harbourline personal data"), so the meaning-based search missed the link. The result was still safe, because Unclear goes to a person rather than to a guess, but the reviewer has to spot the data-location question themselves.

**The fix belongs in the source:** add plain-language keywords to the clause, for example "visitor records, names, car registrations" on DATA-2.1. Hybrid search, which also matches exact words, would then connect the section to the rule.

**The other five Unclear sections in BrightDesk's report:**

| Section | Clause cited | What happened |
|---|---|---|
| 1. Services (cleaning, reception, plant care) | none | Genuinely not covered: no clause is about on-site services |
| 3. Security ("industry-standard practices") | none | Partly a miss: SEC-3.1 (certification) and SEC-3.3 (MFA) apply, since visitor data is stored in a cloud system. Unclear is the right verdict because the section is vague, but no clause was cited |
| 4. Insurance (no amounts given) | INS-5.1 | Correct clause; Unclear because the amounts are missing |
| 5. Payment ("terms to be agreed") | FIN-4.1 | Correct clause; Unclear because there are no terms to check |
| 6. Uniforms and parking | none | Genuinely not covered |

So of BrightDesk's six Unclear sections, two were genuinely outside the handbook, two were correct verdicts on vague supplier text, one was a partial miss (Security) and one a clear retrieval miss (Visitor data).

## Screenshots

**The handbook ingest workflow: 18 clauses embedded and stored**

![Ingest workflow](screenshots/ingest-workflow.png)

**The compliance check workflow**

![Check workflow](screenshots/check-workflow.png)

**CloudNest: fully compliant**

![CloudNest](screenshots/report-cloudnest.png)

**QuickShip: 8 non-compliant sections, each with its clause**

![QuickShip](screenshots/report-quickship.png)

**BrightDesk against handbook v3.1: Term wrongly non-compliant**

![BrightDesk v3.1](screenshots/report-brightdesk-v3.1.png)

**BrightDesk against handbook v3.2: Term now compliant, overall NEEDS REVIEW**

![BrightDesk v3.2](screenshots/report-brightdesk-v3.2.png)

## Design decisions

- **One clause per stored piece:** splitting by clause number keeps each rule whole, so the model always sees a complete rule with its ID
- **Clear before ingest:** an old rule can never be retrieved next to its replacement
- **Unclear instead of a guess:** when nothing matches closely enough, the section goes to a person
- **The overall verdict leans cautious:** a single non-compliant line fails the supplier, and any unclear line needs review
- **Every line cites its clause:** a reviewer can check the exact rule behind each verdict
- **Least-privilege AWS access:** n8n used a dedicated IAM user with an inline policy that allows only Bedrock calls to Amazon Nova Lite and Amazon Titan Embeddings, only in eu-west-2, and has no console access. n8n needs access keys to authenticate, so keys were issued; the user and its keys were deleted when the project ended

## Cost

The vector store is n8n's in-memory Simple Vector Store, so there was **no AWS vector database** billing by the hour. The only AWS costs were pay-per-use calls to Amazon Titan embeddings and Amazon Nova Lite.

## What I'd change for production

- **A persistent vector store:** the in-memory store is lost whenever n8n restarts, so the handbook would have to be ingested again
- **Close retrieval gaps at the source:** add plain-language keywords to each clause, then use hybrid search so those exact words are matched
- **No long-lived keys:** run n8n inside AWS with an IAM role, so it uses short-lived credentials instead of access keys
- **Report every broken requirement:** each section cites one deciding clause and gives one reason, so QuickShip's Term section showed only the first of three breaches of CON-6.1 (a 36-month term where 24 is the maximum, 36-month renewals where 12 is the maximum, and 180 days' notice where 60 is the maximum)
- **Human review of compliant lines too:** nothing asks a person to check a Compliant verdict, so a wrong "compliant" would go unseen. All 10 CloudNest verdicts were right, but that is a small sample, so a reviewer should spot-check some compliant lines
- **Version every verdict:** record which handbook version each report used, so a decision can be traced
- **Test ambiguous clauses on purpose:** run suppliers whose terms sit right on a boundary (exactly 90 days, one day over)

## Note

The workflow design, handbook and supplier documents come from Cloudboosta's AI-Native Cloud programme, so this repo shares my results, analysis and screenshots rather than the files themselves. All AWS resources and n8n workflows were deleted afterwards.

## Skills

n8n · Amazon Bedrock · Amazon Titan Embeddings · Amazon Nova Lite · RAG · Vector search · Document versioning · Compliance automation
