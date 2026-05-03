# Module — Cost Analysis and Comparative Assessment (Microsoft Copilot Edition)
**Module Type:** Required for all assessments
**Parent Document:** `Security_Impact_Report_AI_Instructions.md`
**Module Reference:** SIR-MOD-COST-001

---

## Step 5 — Cost Analysis Methodology

After all analysis and report sections are complete, append Section 9.2 (project resource usage) and Section 9.3 (comparative assessment model). Both are **[REQUIRED]**.

Microsoft 365 Copilot does not surface per-thread token-billing data to end users — Copilot is licensed on a per-seat basis and individual interactions are not separately metered to the user. The cost methodology in this module therefore uses a **wall-clock + analyst-hour + license-allocation** model. There is no token-level estimation pathway in commercial M365 Copilot declarative agents because Code Interpreter is not available; do not attempt one.

### 5.1 Primary Method — Wall-Clock and Analyst Hours

For Section 9.2, capture:

- **Active session duration:** From the user's first message in the assessment thread to the final report delivery, in hours and minutes. The user provides this; the agent cannot directly observe wall-clock time.
- **Analyst review time:** Time the analyst spent providing context, validating output, and making edits, in hours.
- **Total elapsed calendar time:** The wall-clock span from kickoff to delivery, in business days, accounting for review cycles.

This is the canonical cost view for a Copilot-driven workflow because the analyst's time dominates the total cost — the per-seat license cost is a fixed monthly amortization.

### 5.2 License Cost Allocation

For M365 Copilot users, the relevant cost is the per-seat license amortized across the analyst's monthly usage:

- **Microsoft 365 Copilot:** $30 per user per month (commercial)
- **Copilot for Security:** Variable — security compute units (SCUs) consumed; pricing varies by deployment model. Verify with your Microsoft account team or at `https://www.microsoft.com/en-us/security/business/ai-machine-learning/microsoft-security-copilot`.

Allocate a fraction of the analyst's monthly seat cost to each report based on how many reports the seat produces in a typical month. **Verify current subscription pricing** at `https://www.microsoft.com/en-us/microsoft-365/copilot/business` or via your Microsoft Customer Engagement Account team — pricing changes from time to time, and most government tenants negotiate enterprise agreement rates that differ from the public list price.

### 5.3 Required Tables in Section 9.2

- **Wall-Clock and Effort Summary:** Active session duration / Analyst review hours / Calendar elapsed days / Method
- **License Cost Allocation:** Tier / Seat cost / Reports per month / Allocated cost per report
- **Microsoft 365 Compute Allocation (optional, Copilot for Security only):** SCU consumption per session

Include a paragraph identifying the largest cost driver (almost always analyst time).

---

## Report Section 9.2 — Project Resource Usage and Cost Analysis [REQUIRED]

This section documents the cost of AI-assisted report generation for transparency and budget accountability. Use the wall-clock + analyst-hour model as the primary view.

**Wall-Clock and Effort Summary:**

| Metric | Value | Notes |
|---|---|---|
| Active session duration | [HH:MM] | Wall-clock from kickoff to report delivery, per analyst |
| Analyst review hours | [N hours] | Time spent providing context, validating, and editing AI output |
| Calendar elapsed | [N business days] | Includes review cycles |
| Total analyst effort | [N hours] | Sum of active + review time |
| Method | Microsoft Copilot ([surface]) | M365 Copilot declarative agent / Copilot Studio agent / Copilot for Security promptbook — see Session Config |

**License Cost Allocation:**

| Metric | Value | Notes |
|---|---|---|
| Copilot tier | [M365 Copilot / Copilot for Security] | Per Session Config / user attestation |
| Seat cost (monthly) | $[X] | Verify at microsoft.com/microsoft-365/copilot/business — government EA rates may differ |
| Reports per month per seat | [N] | Adopter estimate |
| Allocated cost per report | $[X.XX] | Seat cost / reports per month |
| Pricing reference date | [YYYY-MM-DD] | Date pricing was confirmed |

**Microsoft 365 Compute Allocation (Copilot for Security only):**

| Metric | Value | Notes |
|---|---|---|
| SCUs consumed | [N] | Approximate; refer to your tenant's Copilot for Security usage dashboard |
| Cost per SCU | $[X] | Per Microsoft contract |
| Compute cost per report | $[X.XX] | SCUs × cost per SCU |

[Include a brief paragraph identifying the largest cost driver — typically analyst time at $[RATE]/hour, which dominates the per-report license allocation by 1–2 orders of magnitude. Note that Microsoft 365 Copilot license cost is essentially fixed regardless of report volume, so per-report cost falls as utilization rises.]

---

## Report Section 9.3 — Comparative Assessment Model — AI-Assisted vs Alternative Delivery [REQUIRED]

This section compares the cost, timeline, and competency profile of the AI-assisted report generation approach against two alternative delivery models: third-party contractor engagement and in-house FTE execution. This data supports executive decision-making and budget justification for the AI-assisted security review program.

**Assumptions and Methodology:**

The comparison below uses the following baseline assumptions. Adjust rates to reflect current {ORGANIZATION} procurement rates and labor agreements when populating the table.

- **AI-Assisted (current model):** The CISO or designated analyst interacts with this Copilot agent to generate the complete Security and Impact Report. The analyst provides subject matter context, reviews AI output, and validates findings. The agent handles research, NIST mapping, formatting, and report assembly within the M365 tenant boundary. Total human effort is review and validation time. License cost is allocated per Section 9.2.
- **Third-Party Contractor:** An external cybersecurity consulting firm is engaged to perform the equivalent security assessment and produce the report. Assumes SOW scoping, vendor selection, kickoff, delivery, and review cycles. Typical rate range: $175–$350/hour depending on firm tier and clearance requirements.
- **In-House FTE:** An existing {ORGANIZATION} staff member performs the assessment. Assumes the FTE is approximately 50% capable for the scope of work but would need to engage SME contractors for 25–50% of the specialized analysis (NIST 800-53 mapping, FedRAMP assessment, regulated data framework evaluation, WCAG compliance) depending on the complexity of the asset under review.

**Cost and Effort Comparison:**

| Delivery Model | Estimated Hours | Hourly Rate | Estimated Cost | Timeline | Competency Coverage | Key Assumptions |
|---|---|---|---|---|---|---|
| **AI-Assisted** (analyst + Copilot) | [X] hrs analyst review + agent generation | Analyst: $[RATE]/hr / Copilot seat allocated: $[X.XX] (from 9.2) | **$[TOTAL]** | [X hours / X days] | Full scope — agent covers NIST mapping, data framework scan, WCAG, formatting; analyst validates | Analyst provides context and validates; agent performs bulk analysis within tenant EDP boundary |
| **Third-Party Contractor** | [X–X] hrs | $[175–350]/hr | **$[X,XXX–$X,XXX]** | [X–X weeks] | Full scope with SME depth | Includes SOW, kickoff, analysis, draft, revision, final delivery; assumes contractor has relevant certifications |
| **In-House FTE** | [X–X] hrs FTE + [X–X] hrs SME | FTE: $[RATE]/hr / SME: $[RATE]/hr | **$[X,XXX–$X,XXX]** | [X–X weeks] | FTE: ~50% capable; SME backfill: 25–50% of specialized work | FTE handles general assessment, asset intake, report structure; SMEs engaged for NIST deep-dive, FedRAMP, regulated data frameworks, WCAG |

**Competency Gap Analysis (In-House FTE Model):**

| Assessment Area | FTE Competency | SME Required? | Estimated SME Hours | Notes |
|---|---|---|---|---|
| Asset intake and architecture review | High | No | 0 | FTE familiar with {ORGANIZATION} environment |
| NIST 800-53 Rev 5 control mapping | Medium | Yes — 25–50% | [X–X] hrs | Requires deep familiarity with control applicability and evidence standards |
| Regulated data framework assessment (FTI, SSA, CJIS, HIPAA, PCI) | Low–Medium | Yes — 50% | [X–X] hrs | Requires specialized knowledge of federal data handling agreements and jurisdictional requirements |
| FedRAMP/StateRAMP vendor evaluation | Low | Yes — 50% | [X–X] hrs | Requires familiarity with authorization packages and continuous monitoring |
| WCAG 2.1/2.2 accessibility compliance | Low | Yes — 50% | [X–X] hrs | Requires accessibility testing expertise and WCAG criterion-level knowledge |
| Report formatting and delivery | High | No | 0 | FTE capable with template |
| **Total SME estimate** | — | — | **[X–X] hrs** | Engagement model: hourly contractor or T&M task order |

**Value Summary:**

[One paragraph comparing the three models on cost, speed, consistency, and scalability. Highlight that the AI-assisted model produces reports at a fraction of the cost and timeline while maintaining consistency through the standardized instruction file. Note that the M365 Copilot model has additional value relative to other AI-assisted options because it processes data within the tenant's EDP boundary and is governed by Purview, audit logs, and Conditional Access — making it the natural choice for assessments that touch any internal-only or regulated content. Acknowledge limitations: AI output requires human validation, cannot replace professional judgment for novel or ambiguous findings, and the cost comparison is most favorable for standardized assessments rather than bespoke engagements.]

---

*Module — Cost Analysis (Microsoft Copilot Edition) | Parent: Security_Impact_Report_AI_Instructions.md*
