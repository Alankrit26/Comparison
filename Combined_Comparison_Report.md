# Combined Comparison Report — Expected vs Tool-Generated (All Articles)

> **Date:** May 6, 2026  
> **Scope:** 6 article pairs compared — 4 XML conversions (AS) + 2 DOCX copyediting comparisons (CE)  
> **Purpose:** Evaluate tool-generated output accuracy against expected (publisher-ready) files

---

## Executive Summary

Six article pairs were analyzed across structural, metadata, and content dimensions. The comparisons span two categories:

1. **XML Conversions (AS — Author Services stage):** Tool generates Elsevier-format XML regardless of target publisher, causing systemic structural failures.
2. **DOCX Copyediting (CE stage):** Tool preserves content well but introduces formatting inconsistencies and occasional data errors.

---

## Overall Results at a Glance

| #   | Article               | Stage | Format | Publisher                     | Overall Difference | Overall Match |
| --- | --------------------- | :---: | ------ | ----------------------------- | :----------------: | :-----------: |
| 1   | KMAE_260029           |  AS   | XML    | EDP Sciences                  |      **~52%**      |   **~48%**    |
| 2   | MI_20250162           |  AS   | XML    | EDP Sciences                  |      **~62%**      |   **~38%**    |
| 3   | BCF_26027             |  AS   | XML    | Lippincott Williams & Wilkins |      **~55%**      |   **~45%**    |
| 4   | ACI_202509ra0300      |  AS   | XML    | Georg Thieme Verlag           |      **~99%**      |    **~1%**    |
| 5   | BCF_24198             |  CE   | DOCX   | Lippincott Williams & Wilkins |      **~12%**      |   **~88%**    |
| 6   | BCF_25028             |  CE   | DOCX   | Lippincott Williams & Wilkins |      **~10%**      |   **~90%**    |
|     | **Average (XML/AS)**  |       |        |                               |      **~67%**      |   **~33%**    |
|     | **Average (DOCX/CE)** |       |        |                               |      **~11%**      |   **~89%**    |
|     | **Overall Average**   |       |        |                               |      **~48%**      |   **~52%**    |

---

## Cross-Article Accuracy by Category

### XML Conversions (AS Stage)

| Category                   | KMAE_260029 | MI_20250162 | BCF_26027 | ACI_202509ra0300 | Average |
| -------------------------- | :---------: | :---------: | :-------: | :--------------: | :-----: |
| Document Structure / DTD   |     0%      |     0%      |    0%     |        0%        | **0%**  |
| Journal & Article Metadata |     0%      |     0%      |    30%    |        0%        | **8%**  |
| Title & Abstract           |     99%     |     93%     |    80%    |        0%        | **68%** |
| Authors & Affiliations     |     35%     |     10%     |    20%    |        0%        | **16%** |
| Keywords                   |     50%     |     30%     |    90%    |        0%        | **43%** |
| Body Text Content          |     90%     |     83%     |    60%    |        0%        | **58%** |
| Figures                    |     0%      |     0%      |    0%     |       N/A        | **0%**  |
| Tables                     |     75%     |     70%     |    15%    |        0%        | **40%** |
| Equations                  |     N/A     |     40%     |    N/A    |       N/A        | **40%** |
| References                 |     60%     |     55%     |    65%    |        0%        | **45%** |
| Back Matter                |     30%     |     40%     |    55%    |        0%        | **31%** |

### DOCX Copyediting (CE Stage)

| Category                  | BCF_24198_CE | BCF_25028_CE | Average |
| ------------------------- | :----------: | :----------: | :-----: |
| Header / Metadata         |     95%      |     95%      | **95%** |
| Running Headers           |     60%      |     95%      | **78%** |
| Affiliations              |     80%      |     90%      | **85%** |
| Correspondence            |     95%      |     70%      | **83%** |
| Abstract                  |     95%      |     97%      | **96%** |
| Keywords                  |     85%      |     85%      | **85%** |
| Body Text (Intro/Methods) |     90%      |     92%      | **91%** |
| Body Text (Case/Results)  |     85%      |     85%      | **85%** |
| Discussion/Conclusion     |     93%      |     99%      | **96%** |
| References                |     80%      |     80%      | **80%** |
| Figures                   |     90%      |     90%      | **90%** |
| Tables                    |     85%      |     95%      | **90%** |

---

## Systematic Issues — XML Conversions (AS Stage)

### 1. Wrong DTD / Schema (100% failure rate — all 4 articles)

| Article          | Correct Schema                              | Tool Output                           |
| ---------------- | ------------------------------------------- | ------------------------------------- |
| KMAE_260029      | `JATS-edppublishing1.dtd` → `<article>`     | `art560.dtd` → `<simple-article>`     |
| MI_20250162      | `JATS-edppublishing1.dtd` → `<article>`     | `art560.dtd` → `<simple-article>`     |
| BCF_26027        | `JATS-journalpublishing1.dtd` → `<article>` | `art560.dtd` → `<simple-article>`     |
| ACI_202509ra0300 | `thiemejournals30.xsd` → `<article>`        | `art560.dtd` → `<article>` (Elsevier) |

### 2. Wrong Journal Identity (100% failure rate)

| Article          | Expected Journal            | Expected DOI            | Tool Journal | Tool DOI                       |
| ---------------- | --------------------------- | ----------------------- | ------------ | ------------------------------ |
| KMAE_260029      | `kmae` (EDP)                | `10.1051/kmae/260029`   | `BCF`        | `10.1097/MBC.0000000000001433` |
| MI_20250162      | `meca` (EDP)                | `10.1051/meca/20250162` | `BCF`        | `10.1097/MBC.0000000000001433` |
| BCF_26027        | `MBC` (LWW)                 | `10.1097/MBC...1433`    | `BCF`        | `10.1097/MBC...1433`           |
| ACI_202509ra0300 | `Appl Clin Inform` (Thieme) | `10.1055/a-2863-4806`   | `REMNIE`     | `10.1016/j.remnie.2026.500300` |

- KMAE/MI/BCF all receive hardcoded `BCF` identity.
- ACI receives a completely unrelated journal (REMNIE — Spanish nuclear medicine journal).

### 3. Author Name Corruption (100% failure rate)

| Article          | Authors | Issue                                                           |
| ---------------- | :-----: | --------------------------------------------------------------- |
| KMAE_260029      |    9    | All surname/given-name fields **swapped**; last 2 merged into 1 |
| MI_20250162      |    4    | First author = article title text; other 3 missing              |
| BCF_26027        |    5    | 2 reversed; 3 not tagged as authors                             |
| ACI_202509ra0300 |    5    | **All authors completely missing**                              |

### 4. Complete Figure Loss (100% failure rate)

| Article          | Expected Figures |       Tool Output        |
| ---------------- | :--------------: | :----------------------: |
| KMAE_260029      |        4         | 0 (→ empty `<ce:table>`) |
| MI_20250162      |        11        | 0 (→ empty `<ce:table>`) |
| BCF_26027        |        5         |  0 (stripped entirely)   |
| ACI_202509ra0300 |        0         |           N/A            |
| **Total**        |      **20**      |          **0**           |

### 5. ACI_202509ra0300 — Total Content Loss (Catastrophic Failure)

The ACI article represents the worst case: the tool produced XML for a **completely different article** from a different journal (REMNIE), publisher (Elsevier), and medical specialty (nuclear medicine). Zero source content — title, authors, abstract, body, tables, references — is present in the output.

---

## Systematic Issues — DOCX Copyediting (CE Stage)

### 1. En-Dash Handling (Both articles)

- All en-dashes systematically replaced with hyphens
- Affects: disease names (`Hermansky–Pudlak`), compound terms (`Epstein–Barr`), ranges
- BCF_24198: ~5 instances; BCF_25028: ~15 instances

### 2. Number/ID Formatting (Both articles)

- PubMed IDs: plain numbers → comma-separated (`20456745` → `20,456,745`)
- Phone numbers: digits comma-grouped, making them non-functional (BCF_25028)
- Page ranges: hyphens → minus signs

### 3. Capitalization & Unit Changes (Both articles)

- Reference titles: Sentence case → Title Case
- Unit abbreviations: `l` → `L` (liters) systematically (BCF_25028)
- Figure sub-labels: `(a)` → `(A)` (BCF_25028)
- Table labels: mixed case → ALL CAPS (BCF_24198)

### 4. Data/Content Errors Introduced

| Article      | Error                                               | Impact                 |
| ------------ | --------------------------------------------------- | ---------------------- |
| BCF_24198_CE | `"a group of disorders"` → `"a group if disorders"` | Typo introduced        |
| BCF_25028_CE | `0.84%` → `%0.84`                                   | Percent sign misplaced |
| BCF_25028_CE | `1 000 000` → `1000,000`                            | Malformed number       |
| BCF_25028_CE | Phone numbers comma-formatted                       | Numbers non-functional |
| BCF_25028_CE | Spurious quotation marks (`''`, `"`) added          | Data corruption        |

---

## Detailed Report — KMAE_260029 (AS)

**Expected:** `KMAE_260029_Expected.xml` (EDP JATS DTD)  
**Generated:** `KMAE_260029_tool-gegerated.xml` (Elsevier art560 DTD)  
**Subject:** Fishing groundbaits — 9 authors, 4 figures, 3 tables, 68 references

### Overall Match: ~48%

### Section-by-Section Breakdown

| #   | Section                 | Match % | Key Differences                                                  |
| --- | ----------------------- | :-----: | ---------------------------------------------------------------- |
| 1   | DTD / Schema            |   0%    | JATS → Elsevier art560                                           |
| 2   | Journal Metadata        |   0%    | `kmae` → `BCF` (wrong journal)                                   |
| 3   | Article Identifiers     |   0%    | DOI `10.1051/kmae/260029` → `10.1097/MBC.0000000000001433`       |
| 4   | Title                   |  100%   | Identical                                                        |
| 5   | Authors                 |   30%   | All surname/given-names swapped; last 2 authors merged           |
| 6   | Affiliations            |   70%   | Text preserved; structural markup differs                        |
| 7   | Corresponding Author    |   60%   | Email preserved; FCE205 comment artifacts                        |
| 8   | Abstract                |   98%   | Text identical; minor markup differences                         |
| 9   | Keywords                |   50%   | 4 correct + 2 spurious (`"Key"`, `"words"`)                      |
| 10  | Article Counts          |   0%    | Entirely missing                                                 |
| 11  | Publication Dates       |   0%    | Missing                                                          |
| 12  | Permissions / Copyright |   0%    | Missing                                                          |
| 13  | Custom Metadata         |   0%    | Missing                                                          |
| 14  | Body (Introduction)     |   90%   | One cross-ref broken; minor formatting                           |
| 15  | Body (Methods)          |   90%   | "Tab. S1" → "S1 - supplementary data"                            |
| 16  | Body (Results)          |   85%   | Table/figure cross-refs simplified                               |
| 17  | Body (Discussion)       |   90%   | Minor text differences                                           |
| 18  | Body (Conclusions)      |   95%   | Nearly identical                                                 |
| 19  | Figures                 |   0%    | All 4 figures → empty `<ce:table>` elements                      |
| 20  | Tables                  |   75%   | 3 tables preserved; Table 3 has extra empty `<tgroup>`           |
| 21  | References              |   60%   | All 68 present; some authors corrupted; 4 empty entries appended |
| 22  | Back Matter             |   30%   | Funding/COI present but in wrong containers                      |
| 23  | Supplementary Material  |   0%    | Missing                                                          |

### Weighted Score

| Category                   |  Weight  | Match % | Weighted |
| -------------------------- | :------: | :-----: | :------: |
| Document Structure / DTD   |   10%    |   0%    |   0.0    |
| Journal & Article Metadata |   10%    |   0%    |   0.0    |
| Title & Abstract           |   10%    |   99%   |   9.9    |
| Authors & Affiliations     |   10%    |   35%   |   3.5    |
| Keywords                   |    5%    |   50%   |   2.5    |
| Body Text Content          |   25%    |   90%   |   22.5   |
| Figures                    |   10%    |   0%    |   0.0    |
| Tables                     |   10%    |   75%   |   7.5    |
| References                 |    5%    |   60%   |   3.0    |
| Back Matter & Misc         |    5%    |   30%   |   1.5    |
| **Total**                  | **100%** |         | **~48%** |

### Critical Issues

1. Wrong DTD (Elsevier instead of JATS)
2. Wrong journal ID (`BCF` instead of `kmae`)
3. Wrong DOI (Lippincott DOI instead of EDP Sciences DOI)
4. Author name fields swapped for all 9 authors
5. Last two authors merged into single element
6. All 4 figures lost — replaced with empty table elements
7. 2 spurious keywords injected
8. 4 empty bibliography entries appended

### Added Elements (Not in Expected)

- 2 spurious keywords (`"Key"`, `"words"`)
- 4 empty bibliography entries (bib0345–bib0360)
- FCE205 comment artifacts in correspondence
- Empty `<ce:table>` elements where figures should be

### Removed / Missing Elements

- Correct DTD, namespaces (mml, xlink, xsi)
- Journal metadata (journal-id, journal-title, ISSN, publisher)
- Correct DOI and publisher-id
- Publication dates and history
- Copyright / permissions
- Article counts (fig-count, table-count, ref-count)
- Custom metadata (idline, cover_date, etc.)
- All 4 figure graphics
- Supplementary material section

---

## Detailed Report — MI_20250162 (AS)

**Expected:** `MI_20250162_Expected.xml` (EDP JATS DTD)  
**Generated:** `MI_20250162_tool-generated.xml` (Elsevier art560 DTD)  
**Subject:** Fractional viscoelastic models for PMMA — 4 authors, 11 figures, 2 tables, 10 equations, 39 references

### Overall Match: ~38%

### Section-by-Section Breakdown

| #   | Section                 | Match % | Key Differences                                              |
| --- | ----------------------- | :-----: | ------------------------------------------------------------ |
| 1   | DTD / Schema            |   0%    | JATS → Elsevier art560                                       |
| 2   | Journal Metadata        |   0%    | `meca` → `BCF` (wrong journal)                               |
| 3   | Article Identifiers     |   0%    | DOI `10.1051/meca/20250162` → `10.1097/MBC.0000000000001433` |
| 4   | Title                   |   95%   | Title correct; authors in `<ce:subtitle>`                    |
| 5   | Authors                 |   5%    | First author = article title text; other 3 missing           |
| 6   | Affiliations            |   50%   | Empty `<ce:textfn>`; local file path injected                |
| 7   | Corresponding Author    |   40%   | Email preserved; FCE205 artifacts                            |
| 8   | Abstract                |   92%   | Content preserved; all en-dashes dropped                     |
| 9   | Keywords                |   30%   | 5 → 6 incorrectly split entries                              |
| 10  | Article Counts          |   0%    | Missing                                                      |
| 11  | Publication Dates       |   0%    | Missing                                                      |
| 12  | Permissions / Copyright |   0%    | Missing                                                      |
| 13  | Custom Metadata         |   0%    | Missing                                                      |
| 14  | Body (Introduction)     |   85%   | Missing words: `"a"`, `"of"`, `"the"`, periods               |
| 15  | Body (Methods)          |   80%   | `"methods"` → `"ethods"` (missing "m"); `%` → SVG paths      |
| 16  | Body (Results)          |   80%   | `"0.5%"` → `"0"` (critical data loss)                        |
| 17  | Body (Discussion)       |   85%   | `"Kelvin–Voigt"` → `"KelvinVoigt"` throughout                |
| 18  | Figures                 |   0%    | All 11 figures → empty `<ce:table>` elements                 |
| 19  | Tables                  |   70%   | Data preserved; `%` signs → SVG paths                        |
| 20  | Equations               |   40%   | 5/10 MathML preserved; 5 → local file paths                  |
| 21  | References              |   55%   | All 39 present; author corruption; `<query>` comments        |
| 22  | Back Matter             |   40%   | Restructured into wrong containers                           |

### Weighted Score

| Category                   |  Weight  | Match % | Weighted |
| -------------------------- | :------: | :-----: | :------: |
| Document Structure / DTD   |   10%    |   0%    |   0.0    |
| Journal & Article Metadata |   10%    |   0%    |   0.0    |
| Title & Abstract           |    8%    |   93%   |   7.4    |
| Authors & Affiliations     |   10%    |   10%   |   1.0    |
| Keywords                   |    5%    |   30%   |   1.5    |
| Body Text Content          |   20%    |   83%   |   16.6   |
| Figures                    |   10%    |   0%    |   0.0    |
| Tables                     |    7%    |   70%   |   4.9    |
| Equations                  |   10%    |   40%   |   4.0    |
| References                 |    5%    |   55%   |   2.75   |
| Back Matter & Misc         |    5%    |   40%   |   2.0    |
| **Total**                  | **100%** |         | **~38%** |

### Critical Issues

1. Wrong DTD (Elsevier instead of JATS)
2. Wrong journal ID (`BCF` instead of `meca`)
3. Wrong DOI (Lippincott DOI instead of EDP Sciences DOI)
4. First author record contains article title text
5. 3 of 4 authors completely missing
6. All 11 figures lost — replaced with empty table elements
7. 30+ local file paths (`D:\Deepak\...`) injected
8. Keywords incorrectly split (6 garbled entries)
9. Missing "m" in section title (`"ethods"`)
10. Critical data loss: `"0.5%"` → `"0"`

### Added Elements (Not in Expected)

- Corrupted first author record with article title text
- Authors placed in `<ce:subtitle>`
- 30+ local file path references (`D:\Deepak\New_version_of_AS_and_CE\...`)
- Empty `<ce:table>` elements replacing all figures
- `<query>` editor comments in references
- "Uncited References" section

### Removed / Missing Elements

- Correct DTD, namespaces
- Journal metadata, correct DOI
- Publication dates and history
- Copyright / permissions, article counts, custom metadata
- All 11 figure graphics
- Proper author elements for all 4 authors
- ~25+ en-dash instances
- ~15+ missing words / punctuation marks

---

## Detailed Report — BCF_26027 (AS)

**Expected:** `BCF_26027_Expected.xml` (LWW JATS DTD)  
**Generated:** `BCF_26027_AS_Tool-generated.xml` (Elsevier art560 DTD)  
**Subject:** FVIII inhibitor assay comparison — 5 authors + NASCOLA collab, 5 figures, 9 tables, 26 references

### Overall Match: ~45%

### Section-by-Section Breakdown

| #   | Section                  | Match % | Key Differences                                                   |
| --- | ------------------------ | :-----: | ----------------------------------------------------------------- |
| 1   | Document Structure / DTD |   0%    | JATS v1.2 → Elsevier art560                                       |
| 2   | Journal Metadata         |   30%   | `MBC` → `BCF`; title/ISSNs/publisher missing; DOI retained        |
| 3   | Article Metadata         |   40%   | Version, category, pub dates, full copyright missing              |
| 4   | Title                    |   90%   | Sentence case → Title Case; "multicenter" → "Multi-Center"        |
| 5   | Authors & Affiliations   |   20%   | 2/5 tagged (both reversed); 3 embedded in affiliation text        |
| 6   | Abstract                 |   70%   | 5 paragraphs → 1 merged; adds inline labels; TOC abstract missing |
| 7   | Keywords                 |   90%   | Same 4 keywords; minor capitalization                             |
| 8   | Body / Sections          |   60%   | ALL CAPS headings; correspondence duplicated at body start        |
| 9   | Tables                   |   15%   | 9/10 tables completely absent; only Appendix table preserved      |
| 10  | Figures                  |   0%    | All 5 figures with captions absent                                |
| 11  | References               |   65%   | All 26 present; 13 (50%) have structural/parsing errors           |
| 12  | Back Matter              |   55%   | Acknowledgements/COI present but relocated                        |

### Weighted Score

| Category                   |  Weight  | Match % | Weighted |
| -------------------------- | :------: | :-----: | :------: |
| Document Structure / DTD   |   10%    |   0%    |   0.0    |
| Journal & Article Metadata |   10%    |   30%   |   3.0    |
| Title & Abstract           |   10%    |   80%   |   8.0    |
| Authors & Affiliations     |   10%    |   20%   |   2.0    |
| Keywords                   |    5%    |   90%   |   4.5    |
| Body Text Content          |   25%    |   60%   |   15.0   |
| Figures                    |   10%    |   0%    |   0.0    |
| Tables                     |   10%    |   15%   |   1.5    |
| References                 |    5%    |   65%   |   3.25   |
| Back Matter & Misc         |    5%    |   55%   |   2.75   |
| **Total**                  | **100%** |         | **~40%** |

### Critical Issues

1. Wrong DTD (Elsevier `art560.dtd` instead of JATS)
2. Author name reversal for both tagged authors
3. 3/5 authors not tagged (embedded in affiliation text)
4. 9/10 tables missing (only Appendix table preserved)
5. All 5 figures missing
6. 50% of references (13/26) have structural/parsing errors

### Reference Parsing Errors (13 of 26)

| Ref # | Issue                                                         |
| ----- | ------------------------------------------------------------- |
| 6     | Broken XML — author/contribution elements missing             |
| 8     | Collab text not properly parsed                               |
| 10    | Journal title outside `<sb:host>`                             |
| 15    | surname="Core", given="R" (should be "R Core Team")           |
| 17    | surname="Outliers", given="Komsta L." (garbled)               |
| 18    | surname="Hemophilia", given="Batsuli G." (title as author)    |
| 19    | Authors combined into single surname                          |
| 20    | surname="Inhibitors", given="Dimichele D." (title as surname) |
| 22    | Title merged into host element                                |
| 23    | Author parsed as article title                                |
| 25    | Title merged into host                                        |
| 26    | Authors partially outside `<sb:contribution>`                 |

---

## Detailed Report — ACI_202509ra0300 (AS)

**Expected:** `ACI_202509ra0300_Expected.xml` (Thieme `thiemejournals30.xsd`)  
**Generated:** `ACI_202509ra0300_Tool-generated.xml` (Elsevier `art560.dtd`)  
**Subject:** Nursing Informatics & Clinical Decision-Making — 5 authors, 4 tables, 0 figures, 24 references

### Overall Match: ~1% (Catastrophic Failure)

### Section-by-Section Breakdown

| #   | Section                | Match % | Key Differences                                                   |
| --- | ---------------------- | :-----: | ----------------------------------------------------------------- |
| 1   | DTD / Schema           |   0%    | Thieme XSD → Elsevier art560                                      |
| 2   | Journal Metadata       |   0%    | Applied Clinical Informatics → REMNIE (unrelated Spanish journal) |
| 3   | Article Identifiers    |   0%    | DOI `10.1055/a-2863-4806` → `10.1016/j.remnie.2026.500300`        |
| 4   | Title                  |   0%    | **Missing entirely**                                              |
| 5   | Authors & Affiliations |   0%    | **Missing entirely** (all 5 authors, 4 affiliations)              |
| 6   | Correspondence         |   0%    | **Missing entirely**                                              |
| 7   | Publication Dates      |   0%    | Wrong dates (from REMNIE article)                                 |
| 8   | Abstract               |   0%    | **Missing entirely** (structured, 4 sections)                     |
| 9   | Keywords               |   0%    | **Missing entirely** (5 keywords)                                 |
| 10  | Body Text              |   0%    | **Missing entirely** (~1000 lines)                                |
| 11  | Tables                 |   0%    | **Missing entirely** (4 tables)                                   |
| 12  | References             |   0%    | 24 expected → 1 unrelated self-reference                          |
| 13  | Back Matter            |   0%    | **Missing entirely** (COI, funding)                               |
| 14  | Copyright              |   5%    | Only year "2026" matches                                          |

### Root Cause — Wrong Article Entirely

| Aspect       | Source Article                      | Tool Output                          |
| ------------ | ----------------------------------- | ------------------------------------ |
| Journal      | Applied Clinical Informatics        | Revista Española de Medicina Nuclear |
| Publisher    | Georg Thieme Verlag KG              | Elsevier                             |
| DOI prefix   | 10.1055 (Thieme)                    | 10.1016 (Elsevier)                   |
| Content      | Full research article (~1000 lines) | Empty stub (no content)              |
| Subject      | Nursing/informatics                 | Nuclear medicine                     |
| Article type | Research Article                    | `sco` (short communication)          |

### What Was Expected (All Missing)

| Element      | Details                                                                                              |
| ------------ | ---------------------------------------------------------------------------------------------------- |
| Title        | "Nursing Informatics Competency and Effective Clinical Decision-Making among Nurses in Saudi Arabia" |
| Authors      | Alruwaili S., Alosta M.R. (corresp, ORCID), Khalifeh A.H., Albikawi Z., Othman E.H.                  |
| Affiliations | Turif General Hospital (SA); Zarqa Univ (JO); Al-Yarmouk Univ (JO); Applied Science Univ (JO)        |
| Abstract     | 4 structured sections (Objectives, Methods, Results, Conclusion)                                     |
| Keywords     | nursing informatics, competency, clinical decision-making, nurses, Saudi Arabia                      |
| Body         | Background, Research Questions, Methods (7 subsections), Results                                     |
| Tables       | 4 tables (demographics, NICAT scores, CDMNS scores, regression)                                      |
| References   | 24 (22 journal + 2 other)                                                                            |
| Key findings | N=160, NIC M=110.5, CDM M=148.6, r=0.734, β=0.7                                                      |

### Critical Issues

1. Output belongs to entirely different article/journal/publisher
2. Zero source content preserved
3. Wrong DTD, wrong DOI, wrong journal ID
4. Article type misidentified
5. Publication dates belong to wrong article
6. Suggests a routing/input error in the pipeline

---

## Detailed Report — BCF_24198 (CE)

**Expected:** `BCF_24198_CE_Expected.doc`  
**Generated:** `BCF_24198_CE_Tool-generated.docx`  
**Subject:** DOCK8 deficiency syndrome — Case report, 3 authors, 5 figures, 1 table, 9 references

### Overall Difference: ~12%

### Section-by-Section Breakdown

| #   | Section           | % Diff | Key Differences                                                  |
| --- | ----------------- | :----: | ---------------------------------------------------------------- |
| 1   | Header / Metadata |   5%   | Minus sign encoding in dates                                     |
| 2   | Running Headers   |  40%   | Short title → full title in running header                       |
| 3   | Affiliations      |  20%   | Location details added/removed inconsistently                    |
| 4   | Correspondence    |   5%   | `E-mail` → `e-mail`                                              |
| 5   | Abstract          |   5%   | `6-year-old` → `six-year-old`                                    |
| 6   | Keywords          |  15%   | `DOCK8 Deficiency` capitalized; `(HSCT)` added                   |
| 7   | Introduction      |  10%   | **Typo:** `"of"` → `"if"`; word removed; numeral change          |
| 8   | Case Presentation |  15%   | 11 numeral↔word conversions; unit `IU/ml` → `IU/mL`              |
| 9   | Discussion        |  10%   | Abbreviations expanded; en-dash → hyphen; contraction introduced |
| 10  | Conclusion        |   5%   | Abbreviation expanded                                            |
| 11  | Acknowledgements  |  15%   | Same content; reformatted with sub-labels                        |
| 12  | References        |  20%   | Title Case applied; PMIDs comma-formatted; annotations added     |
| 13  | Figures           |  10%   | Spelled-out → numeral in captions                                |
| 14  | Table             |  15%   | Labels → ALL CAPS; formatting differences                        |

### Changes by Type

| Change Type                | Count | Examples                                                               |
| -------------------------- | :---: | ---------------------------------------------------------------------- |
| Numeral ↔ spelled-out      |  12   | `6-year-old` → `six-year-old`, `five doses` → `5 doses`                |
| Capitalization             |   8   | `E-mail` → `e-mail`, `methicillin` → `Methicillin`, Title Case in refs |
| Abbreviation expansion     |   5   | `HSCT` → `Hematopoietic stem cell transplantation`                     |
| Word changed/removed       |   3   | `study` → `report`, `an increased` → `increased`                       |
| **Typo introduced**        |   1   | `of` → `if` (Introduction)                                             |
| Reference annotation added |   3   | `[Internet]`, `[cited...]`, erratum note                               |
| Punctuation/encoding       |   4   | En-dash → hyphen, minus signs, comma-formatted PMIDs                   |
| Structural reformatting    |   2   | Acknowledgements sub-labeled, table headers ALL CAPS                   |
| Affiliation text changes   |   3   | Location details added/removed                                         |

### Error Introduced

| Error                                               | Location     | Description                    |
| --------------------------------------------------- | ------------ | ------------------------------ |
| `"a group of disorders"` → `"a group if disorders"` | Introduction | Typo — "of" replaced with "if" |

---

## Detailed Report — BCF_25028 (CE)

**Expected:** `BCF_25028_CE_Expected.doc`  
**Generated:** `BCF_25028_CE_Tool-generated.docx`  
**Subject:** Hermansky–Pudlak syndrome — Case report, 2 authors, 2 figures, 1 table, 10 references

### Overall Difference: ~10%

### Section-by-Section Breakdown

| #   | Section           | % Diff | Key Differences                                                       |
| --- | ----------------- | :----: | --------------------------------------------------------------------- |
| 1   | Header / Metadata |   5%   | Minus sign encoding; 2 CE notes added                                 |
| 2   | Running Headers   |   5%   | En-dash → hyphen                                                      |
| 3   | Affiliations      |  10%   | "Iran." appended to affiliation (a)                                   |
| 4   | Correspondence    |  30%   | Phone numbers comma-formatted; country codes altered                  |
| 5   | Abstract          |   3%   | Essentially identical                                                 |
| 6   | Keywords          |  15%   | En-dash → hyphen; `HPS2` keyword added                                |
| 7   | Introduction      |   8%   | Number formatting (`1000,000` malformed); HSP range changed           |
| 8   | Case Presentation |  15%   | Unit casing `l`→`L`; `%0.84` error; spurious quotes                   |
| 9   | Discussion        |   3%   | En-dash → hyphen only                                                 |
| 10  | Conclusion        |   0%   | Identical                                                             |
| 11  | Acknowledgements  |   0%   | Identical                                                             |
| 12  | References        |  20%   | PMIDs comma-formatted; en-dashes → hyphens; page ranges → minus signs |
| 13  | Figures           |  10%   | Sub-labels `(a)` → `(A)`; capitalization changes                      |
| 14  | Table             |   5%   | Unit casing; comma added to header                                    |

### Changes by Type

| Change Type             | Count | Examples                                         |
| ----------------------- | :---: | ------------------------------------------------ |
| En-dash → hyphen        |  ~15  | All `Hermansky–Pudlak` instances                 |
| Unit casing (l → L)     |  ~20  | `g/dl` → `g/dL`, `(mol/l` → `(mol/L`             |
| PubMed ID formatting    |   8   | `20456745` → `20,456,745`                        |
| Hyphen → minus sign     |  ~10  | Page ranges, DOI separators, dates               |
| Capitalization          |   5   | Figure sub-labels, `Range`, `Phycoerythrin`      |
| Data formatting error   |   1   | `0.84%` → `%0.84`                                |
| Phone number corruption |   3   | Country codes removed, commas inserted           |
| Spurious quotes added   |   2   | `''The WBC count...`, `"Platelet aggregation...` |
| Keyword added           |   1   | `HPS2`                                           |
| Number formatting error |   1   | `1 000 000` → `1000,000`                         |

### Errors Introduced

| Error                     | Location          | Description                              |
| ------------------------- | ----------------- | ---------------------------------------- |
| `0.84%` → `%0.84`         | Case Presentation | Percent sign moved before number         |
| `1 000 000` → `1000,000`  | Introduction      | Malformed number (should be `1,000,000`) |
| Phone numbers with commas | Correspondence    | Digits grouped, numbers non-functional   |
| Spurious `''` and `"`     | Case Presentation | Quotation marks inserted mid-paragraph   |

---

## Consolidated Statistics

### XML/AS: Total Element Counts

| Element Type | Expected (Total) |    Correctly Generated    | Accuracy |
| :----------- | :--------------: | :-----------------------: | :------: |
| Figures      |        20        |             0             |  **0%**  |
| Tables       |        19        |             6             | **32%**  |
| Authors      |        23        | 0 (all corrupted/missing) |  **0%**  |
| Affiliations |        16        |       ~4 (partial)        | **25%**  |
| References   |       157        |  ~100 (correctly parsed)  | **64%**  |
| Keywords     |        18        |        8 (correct)        | **44%**  |
| Equations    |        10        |             5             | **50%**  |
| Pub dates    |        8         |             0             |  **0%**  |
| Correct DTD  |        4         |             0             |  **0%**  |
| Correct DOI  |        4         |      1 (BCF partial)      | **25%**  |

### DOCX/CE: Error Summary

| Error Type              | BCF_24198_CE | BCF_25028_CE | Total |
| ----------------------- | :----------: | :----------: | :---: |
| Typos introduced        |      1       |      0       |   1   |
| Data formatting errors  |      0       |      4       |   4   |
| Numeral ↔ word changes  |      12      |      0       |  12   |
| En-dash → hyphen        |      5       |      15      |  20   |
| Capitalization changes  |      8       |      5       |  13   |
| Reference modifications |      9       |      10      |  19   |
| Phone/number corruption |      0       |      4       |   4   |

### Severity Distribution (All 6 Articles)

| Severity     | XML/AS (per article) | DOCX/CE (per article) | Total |
| ------------ | :------------------: | :-------------------: | :---: |
| **Critical** |         5–10         |          0–1          |  ~28  |
| **Moderate** |         4–6          |          3–5          |  ~28  |
| **Minor**    |         4–6          |         8–15          |  ~50  |

---

## Recommendations

### XML/AS Pipeline

1. **DTD Selection:** Must detect and apply correct publisher DTD (JATS/Thieme/Elsevier) based on source.
2. **Journal Identity:** Never hardcode journal ID or DOI. Must extract from source or input parameters.
3. **Author Parsing:** Fix systematic surname/given-name reversal. Ensure all authors are properly tagged.
4. **Figure Handling:** Implement figure extraction. Currently 100% of figures (20/20) are lost.
5. **Table Preservation:** Standardize table handling across publishers (works for KMAE/MI, fails for BCF).
6. **Special Characters:** Preserve en-dashes, thin spaces, and Unicode characters.
7. **Metadata Completeness:** Populate publication dates, copyright, ISSNs, publisher info.
8. **Reference Parsing:** Fix author name parsing (~35% error rate in references).
9. **Local File Paths:** Never inject development paths (`D:\Deepak\...`) into production output.
10. **Article Matching:** Ensure tool processes correct source article (ACI case produced entirely wrong output).

### DOCX/CE Pipeline

1. **En-Dash Preservation:** Do not replace en-dashes with hyphens (especially in compound names).
2. **Number Formatting:** Do not insert commas into PubMed IDs, phone numbers, or page ranges.
3. **Unit Consistency:** If changing unit case (`l` → `L`), apply consistently without errors.
4. **Data Integrity:** Never move percent signs, introduce spurious quotes, or malform numbers.
5. **Proofreading:** Verify no typos introduced during processing.

---

## Final Verdict

| Metric                 |         XML/AS         |       DOCX/CE        |
| ---------------------- | :--------------------: | :------------------: |
| Average Overall Match  |        **~33%**        |       **~89%**       |
| Best Performing        |   KMAE_260029 (~48%)   |   BCF_25028 (~90%)   |
| Worst Performing       | ACI_202509ra0300 (~1%) |   BCF_24198 (~88%)   |
| Correct DTD/Schema     |        0/4 (0%)        |         N/A          |
| Correct Journal ID     |        0/4 (0%)        |         N/A          |
| All Authors Correct    |        0/4 (0%)        |      2/2 (100%)      |
| All Figures Preserved  |        0/4 (0%)        |      2/2 (100%)      |
| Data Errors Introduced |  Multiple per article  |   1–4 per article    |
| Production Usable      |         **No**         | **With corrections** |

### Conclusion

- **XML/AS outputs are not suitable for production** without extensive manual correction. Systemic architectural problems (wrong DTD, hardcoded metadata, author corruption, complete figure loss) indicate fundamental pipeline issues.
- **DOCX/CE outputs are largely usable** but require targeted corrections for en-dash handling, number formatting, and 1–4 specific data errors per article. The content and structure are well-preserved (~89% match).
- The **ACI_202509ra0300 case** represents a catastrophic failure where the tool produced output for an entirely different article, suggesting a routing/input error in addition to conversion issues.
