# Copilot Data Handling Notes

This document is a tier-by-tier reference for how the Security Impact Report (SIR) Copilot agent behaves with respect to Microsoft's data-handling commitments, and where the Step 0 attestation gate should be paired with platform-level controls. Read this before publishing the agent to anyone outside your immediate trusted group.

> **Important:** Microsoft's data-handling policies and product capabilities change. The summaries below were accurate as of 2026-05-02. Verify against the Microsoft Service Trust Portal (`https://servicetrust.microsoft.com`) and the Microsoft 365 Copilot documentation (`https://learn.microsoft.com/en-us/copilot/microsoft-365`) before making governance decisions. If the agent has Bing Search enabled, you can ask it to fetch the current policy text directly.

---

## Tier comparison

| Concern | Copilot (free, in-Bing) | Copilot Pro (consumer) | Microsoft 365 Copilot (commercial) | Copilot for Security |
|---|---|---|---|---|
| Custom declarative agents | No | Limited | **Yes** | N/A — promptbooks instead |
| Inputs used to train Microsoft's models | Possibly | Possibly | **No** (contractual EDP) | **No** (contractual) |
| Tenant data residency | No | No | **Yes** (per tenant agreement) | **Yes** |
| Enterprise Data Protection (EDP) | No | No | **Yes** | **Yes** |
| SSO via Entra ID | N/A | N/A | **Yes** | **Yes** |
| Microsoft Purview audit logs | No | No | **Yes** | **Yes** |
| Sensitivity label enforcement | No | No | **Yes** | **Yes** |
| Microsoft Graph access (tenant data) | No | No | **Yes** (with user permission) | Limited via plugins |
| Memory feature | No | Yes (consumer) | Yes (preview, admin-controlled) | No |
| Copilot Control System | No | No | **Yes** | **Yes** |
| Suitable for SIR with no regulated data | **No** | Cautiously | **Recommended** | **Recommended** |
| Suitable for SIR with regulated data | **No** | **No** | **Yes**, with org governance | **Yes**, with org governance |

The verdict in the bottom rows matters most. The Step 0 gate is *procedural*; it deters mistakes and creates evidentiary records, but the platform-layer controls (EDP, Purview, audit logs, Conditional Access) are what give you a contractual and technical basis for processing organizational data through the agent.

---

## What changes per tier

### Free Copilot (in-Bing, unauthenticated or personal MSA)

- Do not deploy the SIR-Agent here. It cannot host custom declarative agents and inputs may be used to improve Microsoft's foundation models.
- This tier exists only for completeness; treat it as out of scope.

### Copilot Pro (consumer, $20/month)

- Designed for individuals working in personal Microsoft 365 contexts.
- Limited custom-agent support compared to commercial M365 Copilot.
- Inputs may be used for model improvement unless the user has explicitly opted out.
- Memory is consumer-grade — same caveats as ChatGPT Plus Memory.
- Best for: solo CISOs, individual analysts piloting the toolkit personally, OSS contributors.
- Not recommended for: organizational deployments touching anything more sensitive than `Public` data.

### Microsoft 365 Copilot (commercial, $30/user/month)

- The home turf for state CISOs and any organization with a regulated-data data flow.
- Inputs are not used to train Microsoft's foundation models — this is contractual under Enterprise Data Protection.
- Tenant data residency commitments apply.
- Microsoft Purview, audit logs, sensitivity labels, Conditional Access, and the Copilot Control System are all available.
- Custom declarative agents and Copilot Studio agents are both supported.
- Memory is in preview — admin-controlled, with per-tenant disable available via the Copilot Control System.
- Watch out for: even within the EDP boundary, **submitting regulated data to a Copilot agent that has not been formally authorized by your data governance body is almost certainly a policy violation.** EDP is a contractual data-handling commitment; it is not a substitute for a governance review of *which* data categories your tenant is approved to process through Copilot.

### Copilot for Security

- Security-domain-specific. Native integration with Microsoft Defender XDR, Sentinel, Purview, Intune, and Entra ID.
- Designed to operate over security telemetry inside your Sentinel workspace and Defender tenant — data that is already classified as security operational data.
- Cost model: security compute units (SCUs) consumed per query; pricing varies by deployment and contract.
- Memory is not exposed in the same way as M365 Copilot Memory; promptbooks are the equivalent persistence pattern.
- Best for: SOC analysts and incident responders who already work in Copilot for Security and want a one-click "run an SIR" experience.
- Watch out for: Copilot for Security operates inside the security data boundary. Submitting non-security data (e.g., benefit-program data, tax data) to a Copilot for Security promptbook is almost certainly out of contract scope.

---

## Mapping the Step 0 gate against Purview enforcement

In M365 Copilot, **Purview runs ahead of the agent.** The Step 0 gate is a *second* layer of defense, not the first.

| Scenario | What Purview does (first layer) | What Step 0 does (second layer) |
|---|---|---|
| User attaches a doc labeled `Public` with no PII content | Allows the file through | Confidence < 60%, no challenge required |
| User attaches a doc labeled `Internal` with low-confidence PII patterns | Allows the file through (per tenant policy) | Confidence 30–59%, no challenge required, but flagged in session log |
| User attaches a doc labeled `Sensitive//PII` | Allows or blocks based on tenant policy and the user's data-handling permissions | If allowed through, confidence ≥ 60% (Purview signal), attestation challenge presented |
| User attaches a doc labeled `Confidential//FTI` to an agent that doesn't have FTI permission | **Blocks at the Purview layer** — the agent never sees the file | (no Step 0 invocation — gate doesn't run because the agent never received the content) |
| User attaches a doc labeled `Confidential//FTI` to an agent that DOES have FTI permission (rare) | Allows | Confidence ≥ 99%, hard stop unless authorized via Session Review file |
| User pastes structured PII text inline (not from a file) | Purview cannot label inline text — no enforcement | Confidence based on heuristic scan; gate runs as normal |

The takeaway: **most regulated-data risk is mitigated at the Purview layer for files** — the Step 0 gate's hard-stop logic catches the residual case where Purview's classifier missed something or the user pasted regulated content as inline text.

---

## Practical guidance for adopters

### If you are deploying on M365 Copilot commercial (most common)

- Confirm Purview sensitivity labels are configured for every regulated data category your org handles (PII, PHI, PCI, FTI, SSA, CJIS, CUI). Without labels, Purview can't enforce.
- Confirm your tenant's Copilot Control System settings disable Memory for any group that may use this agent with regulated data.
- Configure a Conditional Access policy on Copilot that limits agent access to managed devices.
- Confirm Microsoft Purview audit logging is enabled for Copilot interactions.
- Document in your AI Acceptable Use Policy that this agent is approved for assessments touching `[LIST OF APPROVED CATEGORIES]` only — any session intending to touch a category outside that list requires an exception process.
- Pair the SIR-Agent with a designated owner who reviews session logs monthly.

### If you are deploying on Copilot Studio

- Same baseline as commercial M365 Copilot, plus:
- Be careful with custom connectors. A connector to Qualys or CrowdStrike that returns CVE data is fine, but a connector that returns vulnerability scan results that include identifying data needs additional governance.
- Document any preview features you've enabled (e.g., Code Interpreter) and watch for product changes that may affect them.

### If you are deploying on Copilot for Security

- Same baseline as commercial M365 Copilot, plus:
- Track SCU consumption per session — it is significantly higher than typical security queries because the SIR workflow consults the full spec and modules.
- Coordinate with your SOC team on which roles (`SecurityReader`, `SecurityOperator`, `SecurityAdministrator`) get access.
- The promptbook captures the workflow as a chain of prompts. If you change the spec or modules in the SharePoint library, also update the promptbook to reference the new content.

---

## Things the gate cannot do

The Step 0 gate is documented in the spec as a *procedural* control. It cannot:

- Cryptographically verify a Session Review Markdown file's authenticity
- Confirm that the named approver actually signed the document
- Detect a fabricated authorization block that uses the right field names
- Survive a determined bad-faith user
- Reach into Purview's classification engine to override or refine it
- Substitute for tier-appropriate tenancy or for an organizational AI Acceptable Use Policy

These are platform-, governance-, and process-layer concerns. The gate is one layer in a defense-in-depth posture. Your AI Acceptable Use Policy, your sensitivity-label scheme, your Conditional Access policy, your audit cadence, and your tenant's licensing tier are the others.

---

## Where to verify

- **Microsoft Service Trust Portal:** `https://servicetrust.microsoft.com`
- **Microsoft 365 Copilot documentation:** `https://learn.microsoft.com/en-us/copilot/microsoft-365`
- **M365 Copilot pricing:** `https://www.microsoft.com/en-us/microsoft-365/copilot/business`
- **Copilot for Security:** `https://www.microsoft.com/en-us/security/business/ai-machine-learning/microsoft-security-copilot`
- **Microsoft Purview:** `https://learn.microsoft.com/en-us/purview/`
- **Copilot Control System:** `https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-control-system`

If the agent has Bing Search enabled, you can ask it to pull current policy text from any of these directly. Ask for citations with retrieval dates so the answer is auditable.

---

*Copilot Data Handling Notes — SIR-Agent Toolkit | v1.0 | 2026-05-02*
