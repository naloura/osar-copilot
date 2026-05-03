# Module — Source Code Analysis (Microsoft Copilot Edition)
**Module Type:** Conditional — source code reviews only
**Trigger:** Step 1 intake determines that source code files have been provided for review
**Parent Document:** `Security_Impact_Report_AI_Instructions.md`
**Module Reference:** SIR-MOD-SOURCE-001

> **No Code Interpreter in commercial M365 Copilot:** declarative agents in Microsoft 365 Copilot do not have a sandboxed Python execution environment. You cannot run gzip or LOC measurements directly. Walk the user through manual measurement, or — if the source is in a SharePoint document library — ask Copilot in Excel or Power Automate to compute the file sizes from the library metadata. For Copilot Studio agents that have the preview Code Interpreter capability enabled, the limited execution environment may be available; check the agent manifest before attempting.

---

## Analysis Task C — File Size Measurement [CONDITIONAL — source code reviews only]

Skip for vendor SaaS solutions. For source code reviews:

1. Record file size in bytes (the user can copy this from File Explorer Properties or `dir`/`ls -la`)
2. Calculate gzip-compressed size (level 9) — the user runs `gzip -c -9 file > file.gz` and reports the resulting size, or uses an online gzip-test tool inside their tenant boundary
3. Calculate space saved: `(1 - compressed/uncompressed) × 100`, rounded to nearest integer
4. Count lines of code for JavaScript and CSS — the user can use `wc -l` (Unix), VS Code's status bar, or a simple Excel `COUNTA` over a paste of the file
5. Convert to KB with one decimal place
6. Sum raw and compressed totals
7. Identify external dependencies and estimate transfer size

> **Tip for the analyst:** if the source repository is in GitHub or Azure DevOps, ask Copilot in Word to ingest the repo's README or use Bing to look up published bundle sizes for known libraries. For unknown libraries, ask the user for the gzipped CDN-served size from a tool like `bundlephobia.com`.

---

## Analysis Task E — Capacity and Performance [CONDITIONAL — source code reviews only]

Skip for vendor SaaS. Use file sizes from Task C and user count:

```
per_user_bytes      = total_compressed_bytes + external_dependency_bytes
worst_case_mbps     = (user_count × per_user_bytes × 8) ÷ (60 × 1,000,000)
realistic_mbps      = (user_count × per_user_bytes × 8) ÷ (300 × 1,000,000)
total_cohort_mb     = (user_count × per_user_bytes) ÷ (1,024 × 1,024)
```

Round bandwidth to one decimal place. Cohort totals in MB with one decimal place.

> **Excel affordance:** the math is trivial in Excel. Suggest the user open a blank Excel workbook, paste the per-file sizes, and use Copilot in Excel to compute the four formulas above with cell references. The resulting worksheet can be embedded back into the report's Section 5.3.

---

## Report Section 5 — File Sizes and Deployment Analysis (Source Code Subsections)

These subsections are added to Section 5 of the report when source code is provided.

### 5.1 Asset Inventory and File Sizes [CONDITIONAL — source code reviews]

| File | Purpose | Lines of Code | Uncompressed | Compressed | Space Saved |
|---|---|---|---|---|---|
| [FILENAME] | [PURPOSE] | [N or —] | [X.X KB] | [X.X KB] | [XX%] |
| **Total** | — | — | [X.X KB] | [X.X KB] | [XX%] |

### 5.2 Per-User Download Budget [CONDITIONAL — source code reviews]

| Component | Uncompressed | Transferred | Delivered From |
|---|---|---|---|
| [COMPONENT] | [SIZE] | [SIZE] | [SOURCE] |

### 5.3 Capacity Analysis for [N] Simultaneous Users [CONDITIONAL — source code reviews or server-hosted]

| Load Scenario | Peak Bandwidth | Duration | Server CPU | Assessment |
|---|---|---|---|---|
| All [N] load in 60s (worst) | [X Mbps] | ~60s | [Level] | [Assessment] |
| All [N] load in 5min (realistic) | [X Mbps] | ~5min | [Level] | [Assessment] |
| After load (active use) | [X bytes/s] | Indefinite | [Level] | [Assessment] |
| Full cohort total | — | One-time | — | [X MB] |

### 5.7 Recommended Hosting Setup [CONDITIONAL — source code reviews or self-hosted]

| Option | How It Works | Est. Cost | Key Notes |
|---|---|---|---|
| [Recommended] | [DESC] | [COST] | [NOTES] |

[List infrastructure the asset does NOT require, if applicable.]

---

*Module — Source Code Analysis (Microsoft Copilot Edition) | Parent: Security_Impact_Report_AI_Instructions.md*
