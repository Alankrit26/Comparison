# MI_20250162 — Summarized Comparison Report

**Expected File:** `MI_20250162_Expected.xml` (EDP JATS DTD)  
**Tool-Generated File:** `MI_20250162_tool-generated.xml` (Elsevier art560 DTD)

---

## Overall Accuracy: ~35%

The tool-generated file uses an entirely wrong DTD (Elsevier art560 vs. JATS), wrong journal identity, and severely corrupts author records, figures, and equations. Body text is mostly preserved but with notable word omissions and formatting loss.

---

## Section-by-Section Comparison

| #   | Section                           | Match % | Key Differences                                                                                                                                                                                                                                                                                                          |
| --- | --------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | DTD / Schema                      | 0%      | Expected: `JATS-edppublishing1.dtd`; Generated: `art560.dtd` (Elsevier)                                                                                                                                                                                                                                                  |
| 2   | Journal Metadata                  | 0%      | Expected: `journal-id = meca`; Generated: `jid = BCF` (wrong journal — same BCF as KMAE report)                                                                                                                                                                                                                          |
| 3   | Article Identifiers               | 0%      | Expected DOI: `10.1051/meca/20250162`; Generated DOI: `10.1097/MBC.0000000000001433` (completely wrong — identical to KMAE error)                                                                                                                                                                                        |
| 4   | Title                             | 95%     | Title in `<ce:title>` matches; authors incorrectly placed in `<ce:subtitle>` tag instead of author-group                                                                                                                                                                                                                 |
| 5   | Authors                           | 5%      | **First author record completely corrupted**: surname=`"ORIGINAL"`, given-name=`"ARTICLE - Extended version of the CFM"` with `<ce:sup>2025</ce:sup>Conference paper`; remaining 3 authors missing from author-group entirely (only appear in subtitle text); no proper author elements for DANG, CHENG, GRATTON, SERRA  |
| 6   | Affiliations                      | 50%     | Single affiliation text preserved but empty (`<ce:textfn></ce:textfn>`); affiliation address appears as a standalone `<ce:para>` with **local file path**: `D:\Deepak\...\image1.svg`                                                                                                                                    |
| 7   | Corresponding Author              | 40%     | Email `gang.cheng@insa-cvl.fr` preserved in source-text; markup has extra FCE205 comment artifacts                                                                                                                                                                                                                       |
| 8   | Abstract                          | 92%     | Content preserved; all en-dashes (`–`) dropped (e.g., `time–temperature` → `timetemperature`, `Cole–Cole` → `ColeCole`, `Williams–Landel–Ferry` → `WilliamsLandelFerry`)                                                                                                                                                 |
| 9   | Keywords                          | 30%     | 5 keywords expected; generated has 6 entries with **incorrect splitting**: `"Fractional model / Williams"`, `"Landel"`, `"Ferry equation /"`, `"mechanical analysis /"`, `"iscoelasticity /"` (missing leading "v"), `"polymer"`                                                                                         |
| 10  | Article Counts                    | 0%      | **Entirely missing**                                                                                                                                                                                                                                                                                                     |
| 11  | Publication Dates / History       | 0%      | **Missing**                                                                                                                                                                                                                                                                                                              |
| 12  | Permissions / Copyright           | 0%      | **Missing**                                                                                                                                                                                                                                                                                                              |
| 13  | Custom Metadata                   | 0%      | **Missing**                                                                                                                                                                                                                                                                                                              |
| 14  | Body Text (Introduction)          | 85%     | Content mostly preserved; missing words: `"a"` before `"complex modulus"`, period after `"response"`, `"of"` before `"both storage"`, period after `"materials"`, `"the"` before `"glassy"`, `":"` after `"follows"`; `"corresponding"` → `"correspond"`                                                                 |
| 15  | Body Text (Methods)               | 80%     | Content preserved; section title `"Materials and methods"` → `"Materials and ethods"` (missing "m"); `"±0.0005"` and `"±6.5"` replaced with local SVG paths; `"%"` symbols replaced with inline-graphic SVG references; `"−150"` → `"150"` (minus sign dropped)                                                          |
| 16  | Body Text (Results)               | 80%     | Content preserved; `"as a"` → `"a"` (missing "as"); `"tests."` → `"tests"` (missing period); figure labels appear as plain text paragraphs; `"element model; (b)"` → `"element model(b)"` (missing semicolon+space); `"0.5%"` → `"0"` (critical data loss)                                                               |
| 17  | Body Text (Discussion/Conclusion) | 85%     | Content preserved; `"Kelvin–Voigt"` → `"KelvinVoigt"` throughout; `"integer"` → `"integer"` (OK); `"fractional"` → `"fractional"` (OK); `"(a) integer Zener model; (b) fractional Zener model"` → `"(a) Zener model(b) Zener model"` (labels lost)                                                                       |
| 18  | Figures                           | 0%      | **All 11 figures replaced with empty `<ce:table>` elements**; figure captions appear as `<ce:legend>` text or standalone `<ce:para>` (e.g., `"Fig 1 Schematic..."`, `"Fig 2 Configurations..."`); no graphic file references; some captions truncated (Fig 10a/10b merged, Fig 11 labels lost)                           |
| 19  | Tables                            | 70%     | Table 1: header present as plain text paragraph; data preserved in `<ce:table>` with `%` signs replaced by inline-graphic SVG paths; Table 2: data fully preserved with correct values                                                                                                                                   |
| 20  | Equations                         | 40%     | 10 equations expected; Equations 1–3, 6–7: MathML preserved correctly; Equations 4, 5, 8, 10: replaced with `<graphic>` or `<inline-graphic>` pointing to **local file paths** (`D:\Deepak\...\imageXX.svg`); Equation 9 label displaced outside formula element; many inline math symbols replaced with local SVG paths |
| 21  | References                        | 55%     | All 39 references present; different markup (`sb:reference` vs `mixed-citation`); some author names corrupted (e.g., `Boumbimba` missing `"Matadi"` prefix); some journal titles absorbed into other fields; multiple `<query>` editor comments injected                                                                 |
| 22  | Back Matter                       | 40%     | Acknowledgments, funding, conflicts of interest present but restructured; "Data availability statement" and "Author contribution statement" section titles present but **content placed inside `<ce:acknowledgment>` blocks** instead of proper back matter                                                              |

---

## Summary of Changes

### Added Elements (not in Expected)

- Corrupted first author record (`"ORIGINAL ARTICLE - Extended version of the CFM"`)
- Authors placed in `<ce:subtitle>` tag
- 30+ local file path references (`D:\Deepak\New_version_of_AS_and_CE\...`)
- Empty `<ce:table>` elements replacing all figures
- `<query>` editor comments injected in references
- "Uncited References" section added

### Removed / Missing Elements

- Correct DTD, namespaces (mml, xlink, xsi)
- Journal metadata (journal-id, title, ISSN, publisher)
- Correct DOI and publisher-id
- Publication dates and history
- Copyright/permissions
- Article counts
- Custom metadata (idline, cover_date, etc.)
- All 11 figure graphics (tif, jpg, thumbnail alternatives)
- Proper author elements for all 4 authors
- En-dashes throughout (~25+ instances)
- Multiple words/punctuation marks (~15+ instances)

### Modified Elements

- Author-group structure completely broken
- Keyword string splitting corrupted
- All figure elements replaced with empty tables
- Several equations replaced with local SVG file references
- Section IDs and roles changed
- Cross-reference system restructured
- Table markup changed from JATS to Elsevier schema
- Reference markup changed from mixed-citation to sb:reference
- Inline math partially preserved as MathML, partially as SVG paths

---

## Percentage Difference by Category

| Category                   | Weight   | Match %  |
| -------------------------- | -------- | -------- |
| Document Structure / DTD   | 10%      | 0%       |
| Journal & Article Metadata | 10%      | 0%       |
| Title & Abstract           | 8%       | 93%      |
| Authors & Affiliations     | 10%      | 10%      |
| Keywords                   | 5%       | 30%      |
| Body Text Content          | 20%      | 83%      |
| Figures                    | 10%      | 0%       |
| Tables                     | 7%       | 70%      |
| Equations                  | 10%      | 40%      |
| References                 | 5%       | 55%      |
| Back Matter & Misc         | 5%       | 40%      |
| **Weighted Overall**       | **100%** | **~38%** |
