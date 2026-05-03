# SIR-Agent Tenant Deployment Guide

This guide walks a Microsoft 365 administrator through deploying the Security Impact Report toolkit on Microsoft Copilot. It covers three deployment surfaces:

1. **Primary — M365 Copilot declarative agent** (recommended for most adopters)
2. **Alternative — Copilot Studio agent** (for adopters who want topics, actions, and Power Platform connectors)
3. **Advanced — Copilot for Security promptbook + plugin** (for security-domain users who already have Copilot for Security licensed)

You can deploy one, two, or all three. The same SharePoint knowledge library backs all three surfaces.

---

## Prerequisites

- A Microsoft 365 tenant with one or more of the following licenses:
  - **Microsoft 365 Copilot** ($30/user/month commercial) — required for the declarative agent and Copilot Studio paths
  - **Copilot Studio** (consumption-based licensing) — required for the Copilot Studio path only
  - **Copilot for Security** — required for the Copilot for Security promptbook path only
- A tenant administrator account with permissions to:
  - Create SharePoint sites and document libraries
  - Configure Microsoft Purview sensitivity labels
  - Publish agents via the Microsoft 365 admin center
  - Configure Conditional Access policies (recommended)
- A copy of this folder (`OSAR v1 - CoPilot/`) downloaded locally or pulled from your fork of the repo
- A logo file for your cover page — replace `assets/Cover_Logo_Base64.txt` if you want your own

## Choosing the right surface

| Surface | Use when... | Watch out for |
|---|---|---|
| **Declarative agent (M365 Copilot)** | You want the closest analogue to a ChatGPT Custom GPT with full M365 governance. Most common deployment. | No Code Interpreter — gzip, PDF rendering, XLSX export must use Copilot's native M365 integrations (Word, Excel) instead of programmatic execution. |
| **Copilot Studio agent** | You need Power Platform connectors (e.g., Qualys, ServiceNow, Defender, Sentinel via certified or custom connectors), topic-driven orchestration, or a multichannel publish (Teams + web + Slack). | Heavier ongoing maintenance. Topic design takes work. Some preview features (Code Interpreter) exist but are not GA. |
| **Copilot for Security promptbook** | Your analysts work primarily in Copilot for Security and you want the SIR workflow as a native promptbook with Defender / Sentinel / Purview plugins. | Different licensing, different audience. The promptbook is a sequence of prompts rather than a persistent agent. |

For a state CISO with a G5 tenant, the declarative agent is almost always the right primary surface. Copilot for Security can be added later as an advanced offering for SOC analysts.

---

# Path 1 — Primary: M365 Copilot Declarative Agent

## Step 1 — Create the SharePoint knowledge library

The declarative agent's knowledge files (the spec and seven modules) need to live in a SharePoint document library that the agent can read.

1. Create a new SharePoint communication site or modern team site dedicated to the agent. Recommended URL: `https://YOURTENANT.sharepoint.com/sites/SIR-Agent`.
2. In that site, create a document library named `Knowledge`.
3. Apply a Microsoft Purview sensitivity label of `Internal` (or your tenant's equivalent) to the library by default. The contents are governance documents, not user data — they should not be over-shareable.
4. Upload the following 11 files into the `Knowledge` library:
   - `Security_Impact_Report_AI_Instructions.md`
   - `modules/Module_NIST_800-53_Controls.md`
   - `modules/Module_Cost_Analysis.md`
   - `modules/Module_Infrastructure_Impact.md`
   - `modules/Module_POAM.md`
   - `modules/Module_Source_Code_Analysis.md`
   - `modules/Module_Vendor_Compliance.md`
   - `modules/Module_WCAG_Accessibility.md`
   - `assets/Cover_Logo_Base64.txt` *(swap with your tenant logo if desired)*
   - `config.example.yaml`
   - `examples/Example_Report_AcmeStateCyber.md`
5. Ensure the agent's principal (typically a service account or the agent owner) has Read access to the library. The agent reads via Microsoft Graph using the user's identity, so users who don't have access to the library cannot use the agent's knowledge — by design.

> **Filename note:** The declarative agent manifest references each file by its SharePoint URL. The modules' cross-references use the bare filename (e.g., `Module_NIST_800-53_Controls.md`), and SharePoint search retrieves them by content. Do not nest the files into subfolders — keep them all in the `Knowledge` library root.

## Step 2 — Create the SharePoint config list (optional but recommended)

For centralized administrative control over agent configuration:

1. In the same SharePoint site, create a new SharePoint list named `SIR-Agent Session Config`.
2. Add columns matching the keys in `config.example.yaml`: `ORGANIZATION`, `ORG_SHORT`, `DIVISION`, `JURISDICTION`, `MAINTAINER_NAME`, etc. Use single line text columns for most, hex color columns where applicable.
3. Add a single row with your organization's values.
4. Restrict edit permissions to your tenant's GRC team or designated agent owners.

The agent will read the row via Microsoft Graph at session start and use the values for every `{TOKEN}` in the spec.

## Step 3 — Configure the declarative agent manifest

1. Open `declarative-agent.json` in this folder.
2. Find the `capabilities[].items_by_url` section.
3. Replace every `https://YOURTENANT.sharepoint.com/sites/SIR-Agent/Knowledge/...` URL with the actual SharePoint URLs of the files you uploaded in Step 1.
4. Optionally update the `name`, `description`, and `conversation_starters` to match your organization's naming preferences. Do not edit the `instructions` field unless you understand what it controls — it is the agent's behavioral spec and changes ripple through the whole workflow.

## Step 4 — Package and deploy via Microsoft 365 Agents Toolkit

The declarative agent is published as a Microsoft 365 app using the Agents Toolkit (formerly Teams Toolkit).

1. Install the **Microsoft 365 Agents Toolkit** Visual Studio Code extension (or use the command line: `npm install -g @microsoft/m365-agents-cli`).
2. From the toolkit, choose **Create Agent → Declarative Agent** and point it at your edited `declarative-agent.json`.
3. The toolkit packages the manifest into a `.zip` Teams app package.
4. Validate the package against the M365 Copilot declarative agent v1.5 schema — the toolkit does this automatically.

## Step 5 — Publish to your tenant

1. Sign in to the **Microsoft 365 admin center** as a Global Administrator or a Teams Administrator.
2. Navigate to **Settings → Integrated apps → Upload custom apps**.
3. Upload the `.zip` package from Step 4.
4. Set the rollout scope:
   - **Pilot:** publish to a specific group (e.g., `Cybersecurity Reviewers`)
   - **Org-wide:** publish to all licensed M365 Copilot users
5. Approve the app's required permissions when prompted.

The agent now appears in the Copilot Chat agent picker for users in scope. They invoke it by typing `@SIR-Agent` in Microsoft 365 Copilot Chat or by selecting it from the agent flyout.

## Step 6 — Configure data handling and Conditional Access

Pair the agent with platform-level controls before opening it to a wide audience:

1. **Sensitivity labels:** confirm Purview sensitivity labels are configured for the regulated data categories (PII, PHI, PCI, FTI, SSA, CJIS) and that the Copilot Control System is configured to honor them when files are referenced in agent sessions.
2. **Conditional Access:** scope the agent to managed devices only (or to a specific group of users with elevated cybersecurity training) via your Conditional Access policy on Copilot.
3. **Memory:** decide whether M365 Copilot Memory should be enabled for users of this agent. For agents that will touch regulated data, organization-wide Memory disable via the Copilot Control System is the cleanest answer. See `Copilot_Data_Handling_Notes.md`.
4. **Audit:** confirm Microsoft Purview audit logging is enabled for Copilot interactions. Every session with this agent should appear in the audit log within 24 hours.

## Step 7 — Validate against the example report

Before sharing the agent broadly, run a smoke test:

1. Open a Copilot Chat session.
2. Invoke `@SIR-Agent`.
3. When the agent asks "First-time setup, or do you have a saved Session Config block to paste?" — confirm it reads from the SharePoint config list (if you set one up), or paste a fictional config block.
4. Ask: `Run a Security Impact Report on a fictional internal training app called PhishTrainer 2. It uses Entra ID SSO, runs in our Azure Gov subscription, and is internal-only.`
5. Verify the agent:
   - Acknowledges the Session Config and your specified org name on the cover page
   - Executes Step 0 (no regulated data → no challenge required, but the session log entry is generated)
   - Produces all required sections in the right order with the frozen names
   - References modules by exact filename in cross-references
   - Offers the seven follow-up actions in Step 6 (Open in Word, Save to SharePoint with sensitivity label, etc.)

If any of those fail, double-check (a) that all 11 knowledge files exist in the SharePoint library at the URLs in the manifest and (b) that the user testing has Read access to the library.

---

# Path 2 — Alternative: Copilot Studio Agent

Copilot Studio gives you topic-driven orchestration and Power Platform connectors. Use this path if you need to wire the agent into Qualys, CrowdStrike, ServiceNow, Sentinel, or other systems via certified or custom connectors.

## Setup outline

1. **Open Copilot Studio** at `https://copilotstudio.microsoft.com` and sign in.
2. **Create a new agent**. Name it `SIR-Agent` and use a description similar to the one in `declarative-agent.json`.
3. **Paste the orchestration instructions.** Copy the `instructions` field from `declarative-agent.json` into the Copilot Studio agent's "Instructions" field. The 8K-character ChatGPT limit does not apply directly to Copilot Studio; you can use a longer instruction, but stay concise.
4. **Add knowledge sources.** Connect the agent's knowledge to the same SharePoint `Knowledge` library you provisioned in Path 1, Step 1. Copilot Studio supports SharePoint as a native knowledge source.
5. **Define core topics.** The declarative agent path relies on a single instruction-driven flow. In Copilot Studio you can encode the workflow as topics for tighter control:
   - `Topic: Run Step 0 Gate` — triggers on every new file or structured-text input; runs the regulated-data scan and either proceeds, attestation-challenges, or hard-stops
   - `Topic: Run Configurator` — triggered when no Session Config is present; walks the four configurator groups
   - `Topic: Run Assessment` — main report flow; calls into Steps 1–6 of the spec
   - `Topic: Render Word Export` — invoked from the post-delivery follow-ups; uses the Office connector to convert markdown to Word
   - `Topic: Render Excel POA&M` — invoked when the user wants the POA&M as an Excel workbook; uses the Office connector
6. **Add actions / connectors as needed:**
   - **Power Automate flow** to write the report back to SharePoint with the appropriate sensitivity label
   - **Microsoft Graph connector** to query Defender, Purview, or Compliance Manager during analysis
   - **Custom connector to Qualys / CrowdStrike** if you want vendor-vulnerability data inline (advanced)
7. **Publish.** Choose your publish targets — Microsoft 365 Copilot, Teams, web chat, or all three. Each target may require additional consent from a tenant admin.
8. **Validate** with the same smoke test as Path 1, Step 7.

> **Code Interpreter in Copilot Studio:** at the time of writing, Copilot Studio supports a preview Code Interpreter capability. If your tenant has it enabled and you turn it on for this agent, you can re-introduce some of the Code Interpreter affordances that were removed for the declarative agent path (gzip, contrast checks, POA&M XLSX programmatic export). Document this in the agent's runtime instructions and update the relevant module callouts. Test thoroughly — preview features change.

---

# Path 3 — Advanced: Copilot for Security Promptbook + Plugin

For tenants licensed for Microsoft Copilot for Security, the SIR workflow can be deployed as a promptbook — a curated, repeatable sequence of prompts that produces the report end-to-end. This is the right surface for SOC analysts who already work in Copilot for Security and want a one-click "run an SIR" experience.

## Setup outline

1. **Confirm Copilot for Security licensing.** Contact your Microsoft account team to verify SCU (security compute unit) allocation.
2. **Open Copilot for Security** at `https://securitycopilot.microsoft.com`.
3. **Create a new promptbook** named `Security Impact Report — SIR Workflow`. The promptbook YAML format is documented at `https://learn.microsoft.com/en-us/security-copilot/promptbooks-create`.
4. **Use the provided promptbook scaffold.** This folder ships with `CopilotForSecurity_Promptbook.yaml` — a ready-to-import promptbook that captures the Step 0 → intake → analysis → report flow as a chained prompt sequence.
5. **Wire in plugins:**
   - **Microsoft Defender XDR plugin** — for current threat intel during vendor compliance review
   - **Microsoft Sentinel plugin** — for hunting queries against any external IPs the asset might touch
   - **Microsoft Purview plugin** — for sensitivity-label and DLP-policy lookups during Step 0
   - **Microsoft Intune plugin** — for MDM policy verification on assets deployed to managed devices
   - **Custom plugin (optional)** — to read the SharePoint `Knowledge` library directly, so the spec and modules are inline references in the promptbook
6. **Test in a sandbox tenant** before publishing to production. Copilot for Security promptbooks can consume significant SCU per run; budget accordingly.
7. **Publish to your security workspace.** Promptbooks can be shared with specific roles (typically `SecurityReader`, `SecurityOperator`, or `SecurityAdministrator`) within your Security Copilot workspace.

> **Cost note:** Copilot for Security charges by SCU. A full SIR run is more compute-heavy than typical security questions because it consults the entire spec and modules. Track SCU consumption in your tenant's usage dashboard and update the cost methodology in `Module_Cost_Analysis.md` Section 9.2 accordingly.

---

## Updating the agent across all surfaces

When you change the spec or any module:

1. Edit the file locally.
2. Replace the file in the SharePoint `Knowledge` library (this propagates to the declarative agent, Copilot Studio agent, and any Copilot for Security promptbook that references the library).
3. For declarative agents: existing sessions continue with their cached version; new sessions retrieve the updated file.
4. For Copilot Studio agents: republish the agent to push the change.
5. For Copilot for Security promptbooks: republish the promptbook.
6. Bump the version in `Security_Impact_Report_AI_Instructions.md` and add a CHANGELOG entry.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Agent can't find the knowledge files | SharePoint URL mismatch in manifest | Open `declarative-agent.json` and confirm every `items_by_url[].url` resolves to a real file in your tenant |
| User gets "access denied" when invoking the agent | They lack permission on the Knowledge library | Add them (or their group) to the library's permissions |
| Agent ignores the Session Config block | The block heading is wrong | Confirm it starts with `## SIR Session Config` exactly (markdown H2, no leading spaces) |
| Step 0 gate skipped | A small upload's content classifier returned a false negative | Re-share the file and explicitly ask the agent to run the Step 0 gate; check Purview Information Protection policy |
| Cover page renders without the logo | This is correct in chat — base64 inline `<img>` does not render reliably | Ask the agent to "open this report in Word" — the logo embeds correctly there |
| Bing Search returns no result | Web Search capability disabled on the agent, or the URL is gated/blocked at the tenant Bing search policy | Re-enable WebSearch in the agent manifest; check tenant Bing settings; or instruct the user to provide the source manually |
| POA&M Excel export doesn't work | Copilot in Excel integration is not licensed for the user, or the user hasn't opened Excel first | Confirm the user has Microsoft 365 Copilot license, and have them open a blank Excel workbook before asking the agent to convert |
| Agent produces a control outside the 27 in the NIST module | Spec violation — Rule 6 ignored | Tell the agent to re-read `Module_NIST_800-53_Controls.md` and revise |

---

## Where to go from here

- Add custom modules for your org (e.g., privacy impact, threat modeling). Upload them to the SharePoint Knowledge library and update the agent manifest's `items_by_url` list.
- Add Power Platform connectors in the Copilot Studio path to wire the agent into your existing security tools (Qualys, CrowdStrike, Sentinel, Defender).
- Pre-bake a localized version of the toolkit using `configure.sh` (still works for power users who want to ship a pre-substituted variant). The script lives in this folder unchanged from the model-agnostic baseline.
- Contribute back: see `CONTRIBUTING.md`. Vendor stack examples beyond the Microsoft + CrowdStrike + Qualys pattern, jurisdictional law mappings beyond U.S. states, additional fully-rendered example reports, and Copilot Studio topic library contributions are especially welcome.

---

*SIR-Agent Tenant Deployment Guide — Microsoft Copilot Edition | v1.0 | 2026-05-02*
