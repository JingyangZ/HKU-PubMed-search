---
name: hku-library-pubmed
description: Access HKU Library's customized PubMed route and run biomedical literature searches through HKU e-resources. Use when Codex needs to open HKU Library, locate PubMed via Databases/Find@HKUL, preserve HKU resolver parameters, search PubMed for papers, inspect PubMed records, or identify Find@HKUL/full-text access links for HKU users.
---

# HKU Library PubMed

## Core Workflow

Use the in-app browser when the user asks to access HKU Library, HKU e-library, HKU databases, PubMed through HKU, or to search papers through HKU's PubMed entry.

1. Open HKU Libraries: `https://lib.hku.hk/`.
2. Use the homepage `Databases` link, or go directly to `https://libguides.lib.hku.hk/az.php`.
3. Search the databases page for `PubMed`.
4. Open `PubMed / NCBI, National Library of Medicine`.
5. In the HKU record, use `View Online` -> `PubMed`.
6. Confirm that PubMed opens with HKU parameters:
   `https://pubmed.ncbi.nlm.nih.gov/?holding=ihkumlib&otool=ihkuhklib`.

If a HKU, NCBI, CAPTCHA, PIN, password, SSO, or 2FA prompt appears, stop and ask the user to complete it. Do not bypass authentication or solve CAPTCHA without explicit user confirmation.

## Searching

Build PubMed searches as Boolean concept groups:

- Use `OR` inside a concept group for synonyms and spelling variants.
- Use `AND` between different concept groups.
- Use parentheses around every `OR` group.
- Prefer `[Title/Abstract]` for core concepts so PubMed searches both titles and abstracts. Use `[Title]` only for quick high-precision screening after the broader search has been reviewed.
- Avoid short ambiguous terms by themselves. For example, `AI spine` is noisy; `AI` can behave unpredictably and `spine` alone may retrieve broad anatomy or disease results.

For `AI + spine`, use this as the default professional query:

```text
("artificial intelligence"[Title/Abstract] OR "machine learning"[Title/Abstract] OR "deep learning"[Title/Abstract] OR "neural network*"[Title/Abstract])
AND
(spine[Title/Abstract] OR spinal[Title/Abstract] OR "spine surgery"[Title/Abstract] OR "spinal surgery"[Title/Abstract] OR "spinal cord"[Title/Abstract])
```

Add MeSH terms when the user is scoping a literature review and wants broader recall:

```text
("Artificial Intelligence"[MeSH Terms] OR "artificial intelligence"[Title/Abstract] OR "machine learning"[Title/Abstract] OR "deep learning"[Title/Abstract] OR "neural network*"[Title/Abstract])
AND
("Spine"[MeSH Terms] OR spine[Title/Abstract] OR spinal[Title/Abstract] OR "spine surgery"[Title/Abstract] OR "spinal surgery"[Title/Abstract] OR "spinal cord"[Title/Abstract])
```

For a narrower clinical/search-review style query, add task terms:

```text
("Artificial Intelligence"[MeSH Terms] OR "artificial intelligence"[Title/Abstract] OR "machine learning"[Title/Abstract] OR "deep learning"[Title/Abstract])
AND
("Spine"[MeSH Terms] OR spine[Title/Abstract] OR spinal[Title/Abstract] OR "spine surgery"[Title/Abstract] OR "spinal imaging"[Title/Abstract])
AND
(diagnosis[Title/Abstract] OR imaging[Title/Abstract] OR surgery[Title/Abstract] OR outcome*[Title/Abstract] OR prediction[Title/Abstract])
```

When navigating directly to a PubMed results URL, preserve HKU linking:

```text
https://pubmed.ncbi.nlm.nih.gov/?term=%28%22artificial%20intelligence%22%5BTitle%2FAbstract%5D%20OR%20%22machine%20learning%22%5BTitle%2FAbstract%5D%20OR%20%22deep%20learning%22%5BTitle%2FAbstract%5D%20OR%20%22neural%20network%2A%22%5BTitle%2FAbstract%5D%29%20AND%20%28spine%5BTitle%2FAbstract%5D%20OR%20spinal%5BTitle%2FAbstract%5D%20OR%20%22spine%20surgery%22%5BTitle%2FAbstract%5D%20OR%20%22spinal%20surgery%22%5BTitle%2FAbstract%5D%20OR%20%22spinal%20cord%22%5BTitle%2FAbstract%5D%29&holding=ihkumlib&otool=ihkuhklib
```

On article pages, look for:

- `Find@HKUL`: HKU resolver for institutional access.
- Publisher/DOI links: publisher full text.
- Free full text or PMC links: open access options.

For detailed recorded browser traces and sample Boolean query results, read `references/pubmed-workflow.md`.
