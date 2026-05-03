# Security Policy

## Reporting a vulnerability

If you discover a security issue in this toolkit — for example, a prompt-injection vector in the declarative agent manifest or any module, a leaked credential in an example file, a flaw in the Step 0 attestation logic that could be exploited to bypass data-handling controls, an over-permissive SharePoint URL pattern in `declarative-agent.json`, or a misleading data-handling claim in `Copilot_Data_Handling_Notes.md` — please report it privately rather than opening a public issue.

**Preferred channel:** [GitHub Security Advisories](https://docs.github.com/en/code-security/security-advisories/repository-security-advisories/about-repository-security-advisories) on this repository (Security tab → "Report a vulnerability"). This routes the report only to the maintainers and gives us a private space to coordinate a fix.

We aim to acknowledge reports within 5 business days and to publish a fix or mitigation within 30 days for high-severity issues.

## Scope

In scope:

- Prompt-injection vectors in `declarative-agent.json`, the Main Instructions spec, or any module that could cause the agent to leak data, bypass the Step 0 gate, or produce unsafe output
- Hard-coded secrets, credentials, internal hostnames, or PII in any file in this repository
- Logic flaws in the configuration substitution that could result in tokens leaking into rendered reports
- Vulnerabilities in `configure.sh` or in any embedded code reference in a module that could be coerced into unsafe behavior
- Misleading or inaccurate data-handling claims in `Copilot_Data_Handling_Notes.md`
- Inappropriate SharePoint URL patterns in `declarative-agent.json` (e.g., examples that would expose tenant content beyond the intended audience)
- Misuse-prone patterns in `CopilotForSecurity_Promptbook.yaml` plugin references

Out of scope:

- The Step 0 attestation gate is documented as a *procedural* control, not authentication. The agent cannot cryptographically verify an attestation block. This is a known design limitation, not a vulnerability — adopters are expected to pair this gate with their own governance, Purview sensitivity-label enforcement, Conditional Access policies, and tier-appropriate Copilot tenancy.
- Microsoft platform behaviors (Enterprise Data Protection terms, Memory implementation, Purview classifier accuracy, Copilot Control System enforcement) are Microsoft's responsibility and not ours to remediate. Report platform issues to Microsoft directly.
- Issues in third-party tools the toolkit references (CrowdStrike, Qualys, etc.) belong to those vendors.
- Issues in user-supplied configurations (`config.yaml`, Session Config blocks, SharePoint config lists) are the adopter's responsibility.

## Disclosure preference

We follow coordinated disclosure. We'll work with you to publish a fix and CVE (if applicable) before any public discussion of the issue.
