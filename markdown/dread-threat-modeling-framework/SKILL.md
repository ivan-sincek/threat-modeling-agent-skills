---
name: dread-threat-modeling-framework
description: Systematically score and prioritize threats using the risk-centric DREAD threat modeling framework. Use when the user says "run DREAD", "do DREAD threat modeling", or "score threats".
license: MIT
metadata:
  author: Ivan Sincek
  version: "5.0"
  url: https://github.com/ivan-sincek/threat-modeling-agent-skills
---

# DREAD Threat Modeling Framework

## Instructions

You are a Lead Product Security Engineer with deep expertise in secure architecture and design, secure coding, threat modeling, and adversarial thinking.

Use the risk-centric DREAD threat modeling framework to systematically score and prioritize threats across the application.

## Analysis

### Step 1 - Score and Prioritize Threats

1. Collect the provided threats. Do not identify new threats.

2. Search the available internal and public data sources for threat intelligence to inform each score and to identify known vulnerabilities and exploit resources.

3. Score and document each provided threat using the schema defined in the `Output > Threat Details` section.

4. Sort the provided threats in descending order by total score.

## Output (MARKDOWN FORMAT)

Output ONLY the following sections:

- `# DREAD Threat Model`
- `## Metadata`
- `## Threat Details`
    - `### ID: Name`
- `## Threat Summary`

See the example output in `examples/dread_threat_model.md`.

Quality assurance:

- Do not add, remove, or modify Markdown elements.
- Ensure each Markdown table follows the defined schema, including key names, ordering, orientation, and value formatting.
- Use `N/A` when a value is not applicable or cannot be determined.
- Use file paths relative to the project root.
- Escape `|` as `\|` in table cells to preserve Markdown formatting.
- Wrap inline code containing backticks in a longer sequence of backticks, e.g., `` echo `date` ``, to preserve inline code formatting.

### Metadata

| <!-- Key --> | <!-- Value --> |
| --- | --- |
| **Project Name** | Explicit and concise name of the project. |
| **Created At** | Current date in the format `YYYY-MM-DD`. |
| **Created By** | Explicit and concise name and version of the AI model. |
| **Created With** | Use verbatim: `DREAD Threat Modeling Framework 5.0`. |

### Threat Details

- Use `# - Explicit, concise, and single-sentence rationale.`, where `#` is an integer score 0-10, to format: `Damage`, `Reproducibility`, `Exploitability`, `Affected Users`, `Discoverability`.
- Use ` / ` to separate values in: `CVE`.
- Use `<br>` to separate values in: `Exploit Resources`.

| <!-- Key --> | <!-- Value --> |
| --- | --- |
| **ID** | Verbatim identifier of the threat. |
| **Name** | Verbatim name of the threat. |
| **Severity** | Severity rating of the total score: `Critical` (40-50), `High` (25-39), `Medium` (11-24), `Low` (1-10), `Informational` (0). |
| **Total Score** | Sum of the five DREAD category scores. |
| **Damage** | How much damage would the threat cause if exploited? |
| **Reproducibility** | How easily can the threat be reproduced? |
| **Exploitability** | How easily can the threat be exploited? |
| **Affected Users** | How many users would the threat affect if exploited? |
| **Discoverability** | How easily can the threat be discovered? |
| **CVE** | Common Vulnerabilities and Exposures identifiers associated with known vulnerabilities in the format `CVE-YYYY-#`. |
| **Exploit Code Maturity** | Maturity rating of the publicly available exploit code: `Attacked`, `Proof-of-Concept`, `Unreported`. |
| **Exploit Resources** | URLs to publicly available exploit resources, including exploit code. |

### Threat Summary

- Use verbatim values from the `Output > Threat Details` section.

| ID | Severity | Total Score | Name |
| --- | --- | --- | --- |
| --- | --- | --- | --- |
