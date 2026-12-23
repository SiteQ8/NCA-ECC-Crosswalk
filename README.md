# <img src="about/mark.svg" width="36" height="36" alt="" align="center"> NCA ECC Crosswalk

<!-- film -->
![Ten seconds of the table: an ISO 27001 number is typed into the search, and the Saudi control it meets appears with its match in the other standards](about/flow.gif)

Saudi Arabia’s ECC beside the matching clauses of five international standards.

**[Open it](https://siteq8.github.io/NCA-ECC-Crosswalk/)** | [How it works](https://siteq8.github.io/NCA-ECC-Crosswalk/about/) | [بالعربية](#بالعربية)
<!-- /film -->

A table that sets the Saudi Essential Cybersecurity Controls (ECC-2:2024), issued by the National Cybersecurity Authority, beside the matching references in five other frameworks. Each of the 28 subdomains has a row with its English and Arabic names, a one-sentence summary and its references.

| From | To |
| --- | --- |
| [NCA ECC-2:2024](https://nca.gov.sa/en/regulatory-documents/controls-list/ecc/): 4 domains, 28 subdomains, 108 main controls, 92 subcontrols | NIST CSF 2.0, NIST SP 800-53 Rev. 5, CIS Controls v8.1, ISO/IEC 27001:2022, PCI DSS v4.0.1 |

## Using it

- Search by an ECC number (`2-8`), a reference (`AC-19`, `A.8.24`, `12.10`), a word (`MFA`) or its Arabic name (`التشفير`).
- Clear the frameworks that are outside your scope and their columns go.
- Download the whole table as CSV, with Arabic names that open correctly in a spreadsheet, or as JSON.
- Point to one row with its address, for example `#ecc-2-8`.

The page uses no libraries and asks no other site for anything, so it also works from a local copy.

## The data

The table is read from the data inside `index.html`, and the same data is in [`data/mappings.json`](data/mappings.json) for use in other programs. When you change one, change the other.

```json
{
  "id": "2-8",
  "name_en": "Cryptography",
  "name_ar": "التشفير",
  "map": {
    "csf": ["PR.DS-01", "PR.DS-02"],
    "sp80053": ["SC-8(1)", "SC-12", "SC-13", "SC-17", "SC-28(1)"],
    "cis": ["3.6", "3.10", "3.11"],
    "iso": ["A.8.24"],
    "pci": ["3.5", "3.6", "3.7", "4.2"]
  }
}
```

## Penalties

On 30 October 2026 the NCA published its schedule of cybersecurity violations and penalties, issued under Royal Decree M/117. Not complying with the ECC is violation 6 in that schedule and is graded high. The fine grows with the size of the entity, from SAR 15,000 for a micro enterprise to SAR 5 million for a large one. Repeating the violation within two years raises it, and so does owning, operating or hosting critical national infrastructure. The source is the [announcement and schedule](https://nca.gov.sa/ar/news/cybersecurity-violations/) in Arabic.

## Limits

The mapping is made at the level of the subdomain, not the single control. References in one row deal with the same subject, and meeting one does not mean meeting the other. A PCI DSS number followed by "service providers" binds only them. In the ISO column "Clause" points to the body of the standard and "A." to its Annex A. It is independent work and not a publication of the NCA, NIST, CIS, ISO or PCI SSC, so check the official texts before you rely on it.

Corrections are welcome as an issue. Name the row, the reference and the reason.

## بالعربية

<div dir="rtl">

<!-- film-ar -->
الضوابط الأساسية السعودية وما يقابلها في خمسة معايير دولية.

**[افتحها](https://siteq8.github.io/NCA-ECC-Crosswalk/)** | [شرحها](https://siteq8.github.io/NCA-ECC-Crosswalk/about/ar/)
<!-- /film-ar -->

لكل من المكونات الفرعية الثمانية والعشرين في الضوابط الأساسية السعودية (ECC-2:2024) صف فيه اسمه بالعربية والإنجليزية وملخصه بالإنجليزية ومراجعه في خمسة معايير، هي NIST CSF 2.0 وNIST SP 800-53 وضوابط CIS وISO/IEC 27001 وPCI DSS، والبحث يفهم الاسم العربي مثل «التشفير»، واجتماع بندين في صف واحد يعني أن موضوعهما واحد ولا يعني أن الوفاء بأحدهما وفاء بالآخر.

</div>

<!-- about -->
## In my textbook

<a href="https://cyberingulf.3li.info/"><img src="about/books-en.webp" width="280" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

The crosswalks at the back of my textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/), are corrected from this table whenever a standard is reissued. Its rows on cryptography and on cloud hosting are used in the chapters on those two subjects.

NCA ECC Crosswalk is the work of [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait. [My other tools](https://github.3li.info/)

<br clear="both">

<div dir="rtl">

## في كتابي

<a href="https://gulfcyber.3li.info/"><img src="about/books-ar.webp" width="280" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

خرائط المعايير في آخر فصول كتابي [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/) تصحح من هذا الجدول كلما صدرت نسخة جديدة من معيار، ومنه ما يقابل متطلبات التشفير السعودية في فصل التشفير ومتطلبات السحابة والاستضافة في فصل السحابة.

&rlm;NCA ECC Crosswalk من عمل [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات في الكويت، و[هذه بقية أدواتي](https://github.3li.info/ar/).

<br clear="both">

</div>
<!-- /about -->

## Licence

MIT. See [LICENSE](LICENSE).
