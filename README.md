# Security Impact Report (SIR) — Microsoft Copilot Edition

An open-source, organization-agnostic toolkit for producing decision-grade **security and impact reports** on technology assets — applications, vendor SaaS, infrastructure changes, source-code releases — deployed on Microsoft Copilot. Three deployment surfaces are supported: M365 Copilot declarative agent (primary), Copilot Studio agent, and Copilot for Security promptbook.

This is the Microsoft-Copilot-tailored fork of the model-agnostic SIR toolkit. The architecture is the same hub-and-spoke prompt system: a Main Instructions file orchestrates the report and seven specialized analysis modules cover cost, infrastructure impact, NIST 800-53 control inheritance, plan-of-action-and-milestones (POA&M), source-code analysis, vendor compliance, and WCAG accessibility. The output is a defensible, decision-grade report suitable for security review boards, change-advisory boards, and risk committees.

## What's different in the Microsoft Copilot Edition

- **Three Copilot deployment surfaces** documented end-to-end in `Tenant_Deployment_Guide.md`: declarative agent (primary), Copilot Studio agent (alternative), Copilot for Security promptbook (advanced).
- **SharePoint document library as the canonical knowledge source.** The spec and seven modules live in a tenant SharePoint library; the agent's manifest references them by URL via the `OneDriveAndSharePoint` capability. Adopters' Purview labels and access controls govern who can read them.
- **Purview pre-filtering as the first layer of defense.** The Step 0 attestation gate is now documented as the *second* layer — Purview sensitivity labels enforced at the policy layer can hard-block content before the agent ever sees it.
- **Sensitivity-label propagation** to derivative outputs: when the report is exported to Word or saved back to SharePoint, the recommended Purview label from Section 6.6 propagates with it.
- **No Code Interpreter affordances** in the commercial declarative agent path — file size, gzip, contrast checks, and POA&M XLSX export use M365-native alternatives (Excel formulas, Word native integration, manual measurement) instead. The Copilot Studio path can re-introduce Code Interpreter via its preview capability if the tenant has it enabled.
- **Cost analysis pivoted** from per-token API billing to a wall-clock + analyst-hour + license-allocation model; Copilot for Security path adds SCU consumption tracking.
- **Bing Search citations** replace generic web browsing. Vendor SOC 2 / FedRAMP / StateRAMP / NIST / WCAG verification all use Copilot's standard citation format.
- **Microsoft Graph awareness** integrated throughout intake — when source documents already live in the tenant (SharePoint, OneDrive, Teams chats, Outlook attachments), the agent reads them directly via Graph rather than asking for re-uploads.

The model-agnostic v1 baseline of the toolkit lives in the sibling `OSAR v1/` folder.

## Who this is for

CISOs and GRC teams operating on Microsoft 365 Copilot (commercial), Copilot Studio, or Copilot for Security who want a tenant-resident, repeatable, AI-assisted process for producing security impact reports. The toolkit ships with placeholder tokens for organization-specific values; the in-chat configurator (or a tenant SharePoint config list) turns those tokens into a working Session Config in about five minutes.

## What's in the box

```
OSAR v1 - CoPilot/
├── declarative-agent.json                     # M365 Copilot declarative agent manifest
├── Tenant_Deployment_Guide.md                 # all three deployment surfaces — paths 1, 2, 3
├── Copilot_Data_Handling_Notes.md             # tier-by-tier data handling reference
├── CopilotForSecurity_Promptbook.yaml         # Copilot for Security promptbook (advanced)
├── Security_Impact_Report_AI_Instructions.md  # the spec — uploaded to SharePoint Knowledge library
├── modules/
│   ├── Module_Cost_Analysis.md
│   ├── Module_Infrastructure_Impact.md
│   ├── Module_NIST_800-53_Controls.md
│   ├── Module_POAM.md
│   ├── Module_Source_Code_Analysis.md
│   ├── Module_Vendor_Compliance.md
│   └── Module_WCAG_Accessibility.md
├── assets/
│   └── Cover_Logo_Base64.txt                  # neutral placeholder — replace with your own
├── examples/
│   ├── Example_Report_AcmeStateCyber.md       # fully-rendered sample using a fictional org
│   └── Example_Report_AcmeStateCyber.pdf      # styled PDF render of the same
├── config.example.yaml                        # full token list — uploaded to SharePoint
├── configure.sh                               # power-user tool for pre-baking tokens (optional)
├── LICENSE                                    # Apache-2.0
├── SECURITY.md                                # vulnerability disclosure
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── CHANGELOG.md
```

## How it works

1. The user invokes the agent — typically `@SIR-Agent` in Microsoft 365 Copilot Chat.
2. The agent looks for a Session Config: a tenant SharePoint list, a pasted markdown block, or runs the in-chat configurator.
3. The user provides source material on the asset under review — a SOC 2 report, an architecture diagram, a vendor questionnaire, source code, etc. Materials can come from SharePoint, OneDrive, Teams chat threads, Outlook attachments (read via Microsoft Graph), or direct uploads.
4. The agent runs Step 0 (sensitive-data gate, layered with Purview), Step 1 (intake), Step 2 (analysis tasks A–G), then writes the full report in Step 3.
5. After delivery, the agent offers seven follow-up actions: Open in Word, Save to SharePoint with sensitivity label applied, exec brief, NIST checklist, POA&M Excel workbook, cost-comparison summary, and re-run with a different Session Config.

## Quick start

1. Read `Tenant_Deployment_Guide.md` end-to-end — it's the canonical install instructions for all three surfaces.
2. Pick your primary surface (declarative agent recommended).
3. Provision a SharePoint document library and upload the spec, seven modules, logo, `config.example.yaml`, and example report.
4. Edit `declarative-agent.json` to point at your SharePoint URLs.
5. Package and publish via the Microsoft 365 Agents Toolkit; deploy to your tenant.
6. Pair with Purview sensitivity labels, Conditional Access on Copilot, and Copilot Control System Memory settings.
7. Smoke-test with the example asset.

## Configuration tokens

The source files use curly-brace tokens for every value an adopter is expected to localize. The full list lives in `config.example.yaml`. Selected examples:

| Token | What it replaces |
|---|---|
| `{ORGANIZATION}` | Full agency or company name |
| `{ORG_SHORT}` | Short label used in headers, footers, IDs |
| `{DIVISION}` | Sub-org (e.g., "Cyber Security Division") |
| `{MAINTAINER_NAME}`, `{MAINTAINER_TITLE}`, `{MAINTAINER_EMAIL}` | Document maintainer metadata |
| `{IR_CONTACT_EMAIL}` | Incident-response inbox |
| `{POLICY_REF:<topic>}` | Your internal policy number for that topic |
| `{STANDARD_REF:<topic>}` | Your internal standard number |
| `{IDP}`, `{MDM}`, `{EDR}`, `{VULN_SCANNER}`, `{TENANCY}`, `{HOSTING_ENV}` | Your security-tool stack |
| `{STATE_PRIVACY_LAW}`, `{STATE_ACCESSIBILITY_LAW}`, `{STATE_PUBLIC_RECORDS_LAW}` | Applicable jurisdictional statutes |
| `{VENDOR_SECURITY_ADDENDUM}` | Your procurement security exhibit |
| `{COLOR_PRIMARY}`, `{COLOR_ACCENT}` | Your brand colors |

Three paths to apply these:

- **Recommended for tenant deployments:** the SharePoint config list. The list lives in your tenant, governed by your access controls and audit. The agent reads the values via Microsoft Graph at session start.
- **User-driven:** the in-chat configurator. The user runs it once per organization; the resulting `## SIR Session Config` block can be pasted at the top of every new thread or saved to the user's OneDrive.
- **Power-user path:** edit `config.yaml` locally and run `configure.sh` to produce a pre-substituted copy of the source files. Useful for maintainers who want to ship a pre-baked variant.

## Important security notes for adopters

The spec includes a **Step 0 attestation gate** that asks the agent to refuse processing of regulated data unless the user uploads a signed authorization block. This is a **procedural control, not authentication**. In M365 Copilot, the gate is a *second* layer of defense — Microsoft Purview sensitivity-label enforcement is the first. Pair the gate with:

- Purview sensitivity labels for every regulated data category your org handles
- Conditional Access policies on Copilot (managed devices, group scoping, MFA)
- Microsoft Purview audit logging on Copilot interactions
- Copilot Control System Memory configuration (organization-wide disable for groups handling regulated data)
- An AI Acceptable Use Policy that names this gate by reference

The default behavior on a *disputed* regulated-data finding is **refuse-and-escalate**, not proceed. Adjust this default only if your organization's governance explicitly permits.

See `Copilot_Data_Handling_Notes.md` for the full tier-by-tier breakdown.

## Origin and design philosophy

This toolkit was extracted from a working public-sector CISO program and generalized for the open-source community. The hub-and-spoke structure is deliberate: it lets you adopt the modules you need, swap in your own, and keep the orchestrator stable across reports. The Microsoft Copilot Edition is a tailored fork of the model-agnostic baseline — every change here is in service of M365 Copilot's deployment surfaces, governance model, and tenant-resident operating posture.

## Contributing

See `CONTRIBUTING.md`. New analysis modules, jurisdictional law mappings, additional fully-rendered example reports, Copilot Studio topic library contributions, and Copilot for Security plugin recipes are especially welcome.

## License

Apache-2.0 — see `LICENSE`.
