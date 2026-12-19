# NCA ECC Crosswalk

**Interactive crosswalk mapping the Saudi National Cybersecurity Authority (NCA) Essential Cybersecurity Controls, ECC‑2:2024, to five international frameworks.**

🔗 **Live app:** https://siteq8.github.io/NCA-ECC-Crosswalk/

| Baseline | Mapped to |
|---|---|
| [NCA ECC‑2:2024](https://nca.gov.sa/en/regulatory-documents/controls-list/ecc/): 4 domains · 28 subdomains · 108 main controls · 92 subcontrols | NIST CSF 2.0 · NIST SP 800‑53 Rev.5 · CIS Controls v8.1 · ISO/IEC 27001:2022 · PCI DSS v4.0.1 |

## Features

- **Full ECC‑2:2024 coverage**: all 28 subdomains across Governance, Defense, Resilience, and Third‑Party & Cloud, with bilingual English/Arabic subdomain names.
- **Live search**: query by ECC ID (`2-8`), framework reference (`AC-19`, `A.8.24`, `12.10`), keyword (`MFA`), or Arabic (`التشفير`); matches are highlighted.
- **Framework toggles**: show only the frameworks in your audit scope.
- **One‑click export**: download the full crosswalk as CSV (Excel‑ready, UTF‑8 BOM for Arabic) or JSON.
- **Machine‑readable dataset**: [`data/mappings.json`](data/mappings.json) for compliance‑as‑code pipelines, GRC tooling, and automation.
- **Zero dependencies**: a single static HTML file. Clone it, open it, or host it anywhere.

## Use cases

- Gap analysis when adopting ECC‑2:2024 alongside an existing ISO 27001 ISMS or NIST program
- Evidence reuse: satisfy multiple frameworks with one control implementation
- Audit planning and Statement of Applicability preparation
- Feeding GRC platforms via the JSON dataset

## Enforcement

Non-compliance with the ECC now carries a published price. On 30 October 2026 the NCA published its classification schedule of cybersecurity violations and corresponding penalties, issued under the Statutory Enablers of Royal Decree M/117. Not complying with the Essential Cybersecurity Controls is violation 6 in that schedule, graded high severity, with fines that scale with the size of the entity: from SAR 15,000 for a micro enterprise up to SAR 5 million for a large one. Repeat violations within two years raise the fine, and so does owning, operating or hosting critical national infrastructure. Source: [NCA announcement and schedule](https://nca.gov.sa/ar/news/cybersecurity-violations/) (Arabic).

## Data model

```json
{
  "id": "2-8",
  "name_en": "Cryptography",
  "name_ar": "التشفير",
  "map": {
    "csf": ["PR.DS-01", "PR.DS-02"],
    "sp80053": ["SC-12", "SC-13", "SC-17"],
    "cis": ["3.6", "3.10", "3.11"],
    "iso": ["A.8.24"],
    "pci": ["3.6", "3.7", "4.2"]
  }
}
```

## Disclaimer

This is an **independent community reference mapping at the ECC subdomain level**, prepared for gap‑analysis and audit‑planning purposes. It is **not** an official publication of the NCA, NIST, CIS, ISO/IEC, or the PCI Security Standards Council. Mappings indicate thematic alignment, not equivalence, always validate against the authoritative framework texts before relying on them for compliance decisions.

## Contributing

Corrections and refinements to the mappings are welcome, open an issue or PR against `data/mappings.json` (the HTML embeds the same dataset).

## Author

**Ali AlEnezi**, [3li.info](https://3li.info) · [@SiteQ8](https://github.com/SiteQ8)

MIT License
