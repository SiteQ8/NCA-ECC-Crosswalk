<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="about/logo-dark.svg">
    <img src="about/logo.svg" height="84" alt="NCA ECC Crosswalk">
  </picture>
</p>
<!-- /logo -->

# NCA ECC Crosswalk

A table that sets the Saudi Essential Cybersecurity Controls (ECC-2:2024), issued by the National Cybersecurity Authority, beside the matching references in five other frameworks. Each of the 28 subdomains has a row with its English and Arabic names, a one-sentence summary and its references.

Open it at [siteq8.github.io/NCA-ECC-Crosswalk](https://siteq8.github.io/NCA-ECC-Crosswalk/).

![The table with the first subdomains of the ECC](about/shot-en.webp)

| From | To |
| --- | --- |
| [NCA ECC-2:2024](https://nca.gov.sa/en/regulatory-documents/controls-list/ecc/): 4 domains, 28 subdomains, 108 main controls, 92 subcontrols | NIST CSF 2.0, NIST SP 800-53 Rev. 5, CIS Controls v8.1, ISO/IEC 27001:2022, PCI DSS v4.0.1 |

## Using it

- Search by an ECC number (`2-8`), a reference (`AC-19`, `A.8.24`, `12.10`), a word (`MFA`) or its Arabic name (`التشفير`).
- Clear the frameworks that are outside your scope and their columns go.
- Download the whole table as CSV, with Arabic names that open correctly in a spreadsheet, or as JSON.
- Point to one row with its address, for example `#ecc-2-8`.

The page is a single file with no libraries and no requests to other sites, so it also works from a local copy.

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

<!-- about -->
## The author and the book

<a href="https://cyberingulf.3li.info/"><img src="about/books-en.webp" width="360" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

NCA ECC Crosswalk is by [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait who leads security architecture at one of the largest financial institutions in the country and chairs cybersecurity risk committees in the financial sector in Kuwait and the Arabian Gulf.

Its information is used to update his textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/). Clause numbers change whenever a standard is reissued, and the crosswalks in the book’s appendices are corrected from this same file. It adds:

- The schedule of violations and penalties the NCA published in October 2026 (chapter 3, National Cybersecurity Governance)
- The 28 subdomains of the Saudi ECC, each with its references in five frameworks (chapter 4, Laws, Regulations, and Standards)
- What the Saudi requirements for cryptography correspond to in NIST and PCI DSS (chapter 7, Cryptography and Trust Infrastructure)
- What the cloud and hosting requirements correspond to in ISO/IEC 27001 and the CIS Controls (chapter 8, Network and Cloud Security, Residency and Sovereignty)

The [About page](https://siteq8.github.io/NCA-ECC-Crosswalk/about/) shows where each of these lands in the book.

<br clear="both">

<div dir="rtl">

## عن الأداة والكتاب

<a href="https://gulfcyber.3li.info/"><img src="about/books-ar.webp" width="360" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

جدول يضع الضوابط الأساسية للأمن السيبراني في السعودية أمام ما يقابلها في خمسة أطر ومعايير دولية، لمن يحلل الفجوات أو يستعد لتدقيق.

الأداة من إعداد [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات يقود هندسة الأمن في إحدى كبرى المؤسسات المالية في الكويت، ويرأس لجانا لمخاطر الأمن السيبراني في القطاع المالي في الكويت والخليج العربي.

تستخدم معلومات الأداة في تحديث كتابه [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/).

تتغير أرقام البنود كلما صدرت نسخة جديدة من معيار، وخرائط الأطر في آخر فصول الكتاب تصحح من هذا الملف نفسه.

- المكونات الفرعية الثمانية والعشرون في الضوابط السعودية ومراجع كل منها في خمسة أطر (الفصل 4، الحوكمة والسياسات والأطر والامتثال)
- جدول المخالفات والعقوبات الذي نشرته الهيئة في أكتوبر 2026 (الفصل 4، الحوكمة والسياسات والأطر والامتثال)
- ما يقابل متطلبات التشفير وإدارة المفاتيح السعودية في NIST وPCI DSS (الفصل 5، التشفير)
- ما يقابل متطلبات السحابة والاستضافة في ISO/IEC 27001 وضوابط CIS (الفصل 10، أمن الحوسبة السحابية)

في [صفحة عن الأداة](https://siteq8.github.io/NCA-ECC-Crosswalk/about/ar/) موضع كل إضافة من فصول الكتاب.

<br clear="both">

</div>
<!-- /about -->

## License

MIT
