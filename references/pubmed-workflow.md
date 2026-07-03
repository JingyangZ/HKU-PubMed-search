# HKU Library PubMed Workflow Notes

## Recorded Access Path

Use this route when a user asks to access HKU e-library PubMed through the in-app browser.

1. Open `https://lib.hku.hk/`.
2. Locate the `Tools` section on the HKU Libraries homepage.
3. Open `Databases` at `https://libguides.lib.hku.hk/az.php`.
4. In `Search all E-resources`, search `PubMed`.
5. HKU redirects the search to Find@HKUL electronic resources:
   `https://julac-hku.primo.exlibrisgroup.com/discovery/search?vid=852JULAC_HKU:HKU_ER&tab=HKU_ER&offset=0&query=any,contains,PubMed&search_scope=HKU_ER`.
6. Use the first database result: `PubMed / NCBI, National Library of Medicine`.
7. Open the record detail page.
8. Under `View Online`, use the `PubMed` link. The resolver observed in testing was:
   `https://julac-hku.primo.exlibrisgroup.com/view/action/uresolver.do?operation=resolveService&package_service_id=57247247800003414&institutionId=3414&customerId=3405&VE=true`.
9. Confirm PubMed opens at:
   `https://pubmed.ncbi.nlm.nih.gov/?holding=ihkumlib&otool=ihkuhklib`.

The HKU record described this as `customized HKUL PubMed with Find@HKUL linking`.

## Sample Searches

Initial loose sample search:

```text
artificial intelligence spine
```

Direct HKU-aware result URL:

```text
https://pubmed.ncbi.nlm.nih.gov/?term=artificial+intelligence+spine&holding=ihkumlib&otool=ihkuhklib
```

Observed result count on 2026-07-02: `3,678 results`.

Prefer this default professional query. It uses `[Title/Abstract]`, not `[Title]`, so articles are captured when the key concepts appear in the abstract even if not all concepts appear in the title.

```text
("artificial intelligence"[Title/Abstract] OR "machine learning"[Title/Abstract] OR "deep learning"[Title/Abstract] OR "neural network*"[Title/Abstract])
AND
(spine[Title/Abstract] OR spinal[Title/Abstract] OR "spine surgery"[Title/Abstract] OR "spinal surgery"[Title/Abstract] OR "spinal cord"[Title/Abstract])
```

Observed on 2026-07-02: `4,822 results`.

Top observed results for the `[Title/Abstract]` query included:

| Title | Citation | PMID |
| --- | --- | --- |
| Neurosurgery and artificial intelligence. | AIMS Neurosci. 2021 Aug 6;8(4):477-495. doi: 10.3934/Neuroscience.2021025. eCollection 2021. | 34877400 |
| Artificial Intelligence in Spine Surgery. | Neurosurg Clin N Am. 2024 Apr;35(2):253-262. doi: 10.1016/j.nec.2023.11.001. Epub 2023 Nov 29. | 38423741 |
| Current trends and advancements in spine surgery. | J Orthop. 2023 Aug 18;44:31-32. doi: 10.1016/j.jor.2023.08.002. eCollection 2023 Oct. | 37664558 |
| Machine Learning Applications in Spine Surgery. | Cureus. 2023 Oct 31;15(10):e48078. doi: 10.7759/cureus.48078. eCollection 2023 Oct. | 38046496 |
| Radiomics in Spine Surgery. | Int J Spine Surg. 2023 Jun;17(S1):S57-S64. doi: 10.14444/8501. Epub 2023 May 16. | 37193607 |

Use a title-only query only as an optional quick screening pass after the `[Title/Abstract]` search:

```text
("artificial intelligence"[Title] OR "machine learning"[Title] OR "deep learning"[Title] OR "neural network*"[Title])
AND
(spine[Title] OR spinal[Title] OR "spine surgery"[Title] OR "spinal surgery"[Title] OR "spinal cord"[Title])
```

Observed on 2026-07-02: `1,010 results`. This has higher apparent precision but lower recall.

Use the following broader Boolean query when recall matters, such as early review scoping:

```text
("Artificial Intelligence"[MeSH Terms] OR "artificial intelligence"[Title/Abstract] OR "machine learning"[Title/Abstract] OR "deep learning"[Title/Abstract] OR "neural network*"[Title/Abstract])
AND
("Spine"[MeSH Terms] OR spine[Title/Abstract] OR spinal[Title/Abstract] OR "spine surgery"[Title/Abstract] OR "spinal surgery"[Title/Abstract] OR "spinal cord"[Title/Abstract])
```

Observed on 2026-07-02: `6,773 results`. This is broader because MeSH expansion and abstract matches increase recall.

Clinical task-focused variant:

```text
("Artificial Intelligence"[MeSH Terms] OR "artificial intelligence"[Title/Abstract] OR "machine learning"[Title/Abstract] OR "deep learning"[Title/Abstract])
AND
("Spine"[MeSH Terms] OR spine[Title/Abstract] OR spinal[Title/Abstract] OR "spine surgery"[Title/Abstract] OR "spinal imaging"[Title/Abstract])
AND
(diagnosis[Title/Abstract] OR imaging[Title/Abstract] OR surgery[Title/Abstract] OR outcome*[Title/Abstract] OR prediction[Title/Abstract])
```

Observed on 2026-07-02: `3,694 results`.

Optional filters to add when requested:

```text
AND ("systematic review"[Publication Type] OR review[Publication Type])
AND ("2021/01/01"[Date - Publication] : "3000"[Date - Publication])
```

Top observed results included:

| Title | Authors | Citation | PMID |
| --- | --- | --- | --- |
| Artificial intelligence in spine surgery. | Benzakour A, Altsitzioglou P, Lemee JM, Ahmad A, Mavrogenis AF, Benzakour T. | Int Orthop. 2023 Feb;47(2):457-465. doi: 10.1007/s00264-022-05517-8. Epub 2022 Jul 29. | 35902390 |
| Artificial Intelligence in Spine and Paraspinal Muscle Analysis. | Elliott JM, Wesselink EO, Crawford RJ, Cornwall J, McKay M, Smith Z, Weber KA 2nd. | Adv Exp Med Biol. 2024;1462:465-473. doi: 10.1007/978-3-031-64892-2_28. | 39523283 |
| Artificial Intelligence in Spine Imaging Interpretation. | Gitto S, Omoumi P, Albano D, Xiberta P, Rossi S, Rizzo A, Messina C, Splendiani A, Barile A, Sconfienza LM. | Semin Musculoskelet Radiol. 2026 Jun;30(3):319-326. doi: 10.1055/a-2836-8033. Epub 2026 Apr 14. | 41980600 |
| The role of Artificial intelligence in the assessment of the spine and spinal cord. | Martin-Noguerol T, Onate Miranda M, Amrhein TJ, Paulano-Godino F, Xiberta P, Vilanova JC, Luna A. | Eur J Radiol. 2023 Apr;161:110726. doi: 10.1016/j.ejrad.2023.110726. Epub 2023 Feb 3. | 36758280 |
| Artificial intelligence and spine: rise of the machines. | Martin BI, Bono CM. | Spine J. 2021 Oct;21(10):1604-1605. doi: 10.1016/j.spinee.2021.06.012. Epub 2021 Jun 17. | 34146706 |

## Article Detail Check

Opening the first result with HKU parameters:

```text
https://pubmed.ncbi.nlm.nih.gov/35902390/?holding=ihkumlib&otool=ihkuhklib
```

PubMed briefly displayed an automated browser check with reCAPTCHA protection text, then automatically loaded the article page. If it does not auto-load, ask the user to handle the check.

The article detail page showed:

- Title: `Artificial intelligence in spine surgery`
- Journal: `International orthopaedics`
- Citation: `2023 Feb;47(2):457-465`
- PMID: `35902390`
- DOI: `10.1007/s00264-022-05517-8`
- Publisher link: `Springer`
- HKU resolver link text: `Find@HKUL`
- HKU resolver URL pattern:
  `https://julac-hku.primo.exlibrisgroup.com/openurl/852JULAC_HKU/852JULAC_HKU:HKU?sid=Entrez:PubMed&id=pmid:35902390`

Use the `Find@HKUL` link to check HKU full-text availability for a PubMed record. If it leads to HKU authentication, ask the user to sign in.
