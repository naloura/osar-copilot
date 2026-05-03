# Contributing

Thanks for your interest in contributing. This toolkit is meant to be improved by the community of practitioners who actually use it. The most valuable contributions are the ones that make the toolkit more portable, more accurate, and more useful to a wider range of organizations.

## Especially welcome

- **New analysis modules** that follow the same hub-and-spoke pattern (e.g., privacy impact, threat-modeling, data-residency). Modules should reference the parent spec by exact filename and use the `SIR-MOD-*-001` reference ID convention.
- **Jurisdictional law mappings** — adding `{STATE_PRIVACY_LAW}` / `{STATE_ACCESSIBILITY_LAW}` examples for additional U.S. states, EU member states, Canadian provinces, etc.
- **Vendor-stack examples** beyond the Microsoft + CrowdStrike + Qualys pattern shown in the included examples.
- **Fully-rendered example reports** in `examples/` against fictional organizations — showing what a finished report looks like is one of the highest-leverage things you can contribute.
- **Copilot Studio topic libraries** — for adopters using Path 2 of the deployment guide. A well-designed topic for Step 0 (the regulated-data gate), the configurator, or the report assembly flow makes the Copilot Studio path easier to deploy and maintain.
- **Copilot for Security promptbook variants and plugin recipes** — additional Defender / Sentinel / Purview / Intune integrations that improve the analysis quality.
- **Bug fixes** in the configuration substitution, helper scripts, or `declarative-agent.json` schema compliance.

## Before you submit

1. Open an issue first if your change is non-trivial, so we can align on direction.
2. Keep the source files org-agnostic — every value an adopter would reasonably want to change should be a `{TOKEN}`, not a hard-coded string.
3. Add or update the entry in `config.example.yaml` for any new tokens you introduce.
4. Grep your changes for any organization-specific values (your own org name, internal policy numbers, real `.gov` or `.com` email addresses, IP addresses, hostnames, tenant URLs) before pushing. The repository is meant to be org-agnostic. Pay particular attention to `declarative-agent.json` — never commit your actual tenant SharePoint URLs; use the `YOURTENANT.sharepoint.com` placeholder instead.

## Pull request checklist

- [ ] No hard-coded organization, person, or jurisdictional values (use `{TOKEN}`s)
- [ ] No secrets, credentials, internal hostnames, or PII
- [ ] `config.example.yaml` updated for any new tokens
- [ ] Examples directory unaffected, or updated consistently if structure changed
- [ ] CHANGELOG.md updated under "Unreleased"
- [ ] If you added a new module: cross-reference added in `Security_Impact_Report_AI_Instructions.md` Module Loading Directives, the new file is listed in `Tenant_Deployment_Guide.md` Step 1 (Knowledge library upload list), and the new file's URL is added to `declarative-agent.json` `capabilities[].items_by_url`
- [ ] If you changed `declarative-agent.json`: validated against the M365 Copilot declarative agent v1.5 schema (the M365 Agents Toolkit will check this automatically on packaging)
- [ ] If you changed `CopilotForSecurity_Promptbook.yaml`: validated against the Microsoft Copilot for Security promptbook YAML schema

## Code of conduct

See `CODE_OF_CONDUCT.md`. Be kind, assume good faith, and remember that other contributors may be working in very different organizational contexts than yours.
