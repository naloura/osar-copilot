# Changelog

All notable changes to this toolkit will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.0.0-copilot] — 2026-05-02

### Added

- **Microsoft Copilot Edition fork** of the model-agnostic v1 toolkit, tailored for deployment on Microsoft Copilot surfaces — primarily M365 Copilot declarative agents, with documented variants for Copilot Studio and Copilot for Security.
- `declarative-agent.json` — schema-compliant Microsoft 365 Copilot declarative agent v1.5 manifest. References the SharePoint Knowledge library by URL, defines four conversation starters, enables WebSearch and OneDriveAndSharePoint capabilities, and embeds the orchestration instructions inline.
- `Tenant_Deployment_Guide.md` — end-to-end deployment guide for tenant administrators covering all three surfaces: declarative agent (Path 1, primary), Copilot Studio agent (Path 2, alternative), and Copilot for Security promptbook (Path 3, advanced). Includes SharePoint Knowledge library setup, Purview sensitivity-label configuration, Conditional Access scoping, and validation steps.
- `Copilot_Data_Handling_Notes.md` — tier-by-tier reference (Free, Copilot Pro, M365 Copilot commercial, Copilot for Security) mapping the Step 0 attestation gate to Purview pre-filtering, Memory protocol, and contractual data-handling commitments.
- `CopilotForSecurity_Promptbook.yaml` — ready-to-import Copilot for Security promptbook capturing the SIR workflow as a chained prompt sequence with Defender XDR, Sentinel, Purview, and Intune plugin integrations.
- SharePoint Knowledge library deployment pattern — modules and spec live in a tenant-managed SharePoint document library; the agent reads them via Microsoft Graph using user identity. Purview labels and access controls govern who can read them.
- SharePoint config list pattern — optional centralized administrative control over Session Config values, queried by the agent via Microsoft Graph at session start.
- Bing Search affordance callouts in NIST Controls (revision currency at csrc.nist.gov), Vendor Compliance (FedRAMP marketplace + Microsoft Service Trust Portal), WCAG (w3.org version check), and Cost Analysis (Microsoft pricing).
- Microsoft Graph integration callouts in Step 1 intake — the agent reads documents from SharePoint, OneDrive, Teams chats, and Outlook attachments when access permits.
- Sensitivity-label propagation guidance — the report's saved Word/SharePoint copy inherits the highest classification observed during analysis (per Section 6.6).
- Step 0.7 — M365 Copilot Memory Protocol — explicit guidance for tenant-scoped, admin-controlled Memory in the M365 context.

### Changed

- `Security_Impact_Report_AI_Instructions.md` rewritten for Microsoft Copilot (v13.0): SharePoint knowledge-source pattern documented; Purview as the FIRST layer of defense; Code Interpreter affordances replaced with M365-native alternatives (Word integration for cover-page rendering, Excel integration for POA&M tracking, manual measurement for source-code analysis); Bing Search citations replace generic web browsing; Microsoft Graph awareness integrated throughout; Memory advisory updated for the M365 tenant model.
- `Module_Cost_Analysis.md` — pivoted from per-token API billing to wall-clock + analyst-hour + license-allocation model. Added Copilot for Security SCU consumption tracking. Removed token-level estimation pathway entirely (no Code Interpreter in commercial M365 Copilot).
- `Module_Source_Code_Analysis.md` — removed programmatic gzip/LOC measurement; added Excel-driven measurement workflow and Bing-assisted bundle-size lookups for known libraries.
- `Module_POAM.md` — added Excel export affordance via Copilot's native Excel integration, plus SharePoint list integration pattern for organizations with existing risk registers.
- `Module_Vendor_Compliance.md` — added Microsoft Service Trust Portal as an authoritative source for Microsoft-supplied vendor compliance docs.
- `Module_WCAG_Accessibility.md` — replaced programmatic contrast-ratio checks with manual workflow (WebAIM Contrast Checker, Microsoft Edge DevTools accessibility insights).
- All seven module files updated to reference the parent spec by exact filename and to flag Microsoft Copilot affordances inline.
- `README.md` rewritten to lead with the Microsoft Copilot deployment as primary path; sibling model-agnostic folder (`OSAR v1/`) called out for adopters who prefer the model-agnostic baseline.

### Security

- Step 0 attestation gate language updated to explicitly call out Purview as the first layer of defense and the gate as the second.
- Step 0 hard stop's M365 Copilot–specific notice clarifies that Enterprise Data Protection (EDP) is not a substitute for governance — submitting regulated data to a Copilot agent that has not been formally authorized by your data governance body is still a policy violation regardless of EDP coverage.
- Memory protocol added (Step 0.7) — for any session that may touch regulated data, Memory must be off (per-session or organization-wide via Copilot Control System).

## [1.0.0] — 2026-05-02

### Added

- Initial open-source release.
- Main AI Instructions file (`Security_Impact_Report_AI_Instructions.md`) — orchestrates a hub-and-spoke prompt system that produces a decision-grade security and impact report.
- Six analysis modules under `modules/`:
  - Cost Analysis
  - Infrastructure Impact
  - NIST 800-53 Controls (with control inheritance worked example)
  - Plan of Action and Milestones (POA&M)
  - Source Code Analysis
  - Vendor Compliance
  - WCAG Accessibility
- Configuration token system (`config.example.yaml`) so adopters can localize organization name, policy library, vendor stack, applicable laws, and brand assets without editing source files.
- Helper script (`configure.sh`) that applies a `config.yaml` to a working copy of the source files.
- Neutral placeholder cover-page logo (`assets/Cover_Logo_Base64.txt`).
- Fully-rendered example report (`examples/Example_Report_AcmeStateCyber.md`) against a fictional organization, plus a styled PDF rendering (`examples/Example_Report_AcmeStateCyber.pdf`) so adopters can see the finished output without configuring the toolkit.
- OSS hygiene files: `LICENSE` (Apache-2.0), `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`.

### Security

- Step 0 attestation gate documented as a *procedural* control, not authentication. Adopters are explicitly warned that the model cannot cryptographically verify the attestation block and that the gate must be paired with their own governance.
- Default behavior on disputed regulated-data findings is **refuse-and-escalate**, not proceed.
