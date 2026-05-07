# XML Comparison Report: KMAE_260029

**Files Compared:**

- **Expected:** `KMAE_260029_Expected.xml` (JATS/EDP Sciences schema)
- **Tool-Generated:** `KMAE_260029_tool-gegerated.xml` (Elsevier `simple-article` schema)

**Date:** 2026-05-06

---

## 1. Executive Summary

The two XML files represent the **same journal article** but are encoded in **entirely different XML schemas/DTDs**. The Expected file uses the **JATS (Journal Article Tag Suite)** standard with the EDP Publishing DTD, while the Tool-Generated file uses the **Elsevier `simple-article` DTD (art560)**. This fundamental structural difference results in hundreds of line-level discrepancies spanning every element: root tags, metadata, author encoding, sections, cross-references, tables, figures, and bibliography.

Beyond the schema differences, the Tool-Generated file contains **critical data errors** including wrong journal identifier, wrong DOI, swapped author name fields, merged authors, missing figures, malformed cross-references, and spurious keywords.

### Key Statistics

| Metric           | Expected                     | Tool-Generated            |
| ---------------- | ---------------------------- | ------------------------- |
| XML Schema/DTD   | JATS-edppublishing1.dtd      | art560.dtd                |
| Root Element     | `<article>`                  | `<simple-article>`        |
| Total References | 68                           | 68 + 4 empty entries      |
| Figures          | 4 (with TIFF/JPEG/thumbnail) | 0 (none encoded)          |
| Tables           | 3                            | 3                         |
| Keywords         | 4                            | 6 (2 spurious)            |
| Sections         | Properly nested (S1–S5)      | Flat/inconsistent nesting |

---

## 2. Document-Level / Root Differences

| Aspect                   | Expected                                | Tool-Generated     | Status               |
| ------------------------ | --------------------------------------- | ------------------ | -------------------- |
| XML declaration encoding | `UTF-8`                                 | `utf-8`            | **Modified** (case)  |
| DOCTYPE                  | `JATS-edppublishing1.dtd`               | `art560.dtd`       | **Modified**         |
| Root element             | `<article>`                             | `<simple-article>` | **Modified**         |
| Namespaces               | `xmlns:mml`, `xmlns:xlink`, `xmlns:xsi` | None               | **Removed**          |
| Article type attribute   | `article-type="research-article"`       | `docsubtype=""`    | **Modified** (empty) |
| DTD version              | `dtd-version="1.0"`                     | `version="5.6"`    | **Modified**         |
| Language attribute       | `xml:lang="en"`                         | `xml:lang=""`      | **Modified** (empty) |

### Expected (Lines 1–3):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE article PUBLIC "-//EDP//DTD EDP Publishing JATS v1.0 20130606//EN" "JATS-edppublishing1.dtd">
<article xmlns:mml="http://www.w3.org/1998/Math/MathML" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" article-type="research-article" dtd-version="1.0" xml:lang="en">
```

### Tool-Generated (Line 1):

```xml
<?xml version="1.0" encoding="utf-8"?><!DOCTYPE simple-article PUBLIC "-//ES//DTD journal article DTD version 5.6.0//EN//XML" "art560.dtd" []><simple-article version="5.6" xml:lang="" docsubtype="">
```

---

## 3. Journal & Article Metadata

### 3.1 Journal Identification

| Field                | Expected       | Tool-Generated | Status      |
| -------------------- | -------------- | -------------- | ----------- |
| Journal ID           | `kmae`         | `BCF`          | **WRONG**   |
| Journal Title        | `XX`           | _(absent)_     | **Removed** |
| Abbrev Journal Title | `XX`           | _(absent)_     | **Removed** |
| ISSN (print)         | `XXXX-XXXX`    | _(absent)_     | **Removed** |
| ISSN (electronic)    | `XXXX-XXXX`    | _(absent)_     | **Removed** |
| Publisher            | `EDP Sciences` | _(absent)_     | **Removed** |

> **Critical Error:** The Tool-Generated file assigns journal ID `BCF` instead of `kmae`.

### 3.2 Article Identification

| Field            | Expected              | Tool-Generated                 | Status      |
| ---------------- | --------------------- | ------------------------------ | ----------- |
| DOI              | `10.1051/kmae/260029` | `10.1097/MBC.0000000000001433` | **WRONG**   |
| Publisher ID     | `kmae260029`          | `BCF-26-027`                   | **WRONG**   |
| Article Category | `Original Article`    | _(absent)_                     | **Removed** |

> **Critical Error:** The DOI and publisher ID belong to an entirely different journal/article.

### 3.3 Publication Metadata

| Field                             | Expected                                 | Tool-Generated                        | Status                 |
| --------------------------------- | ---------------------------------------- | ------------------------------------- | ---------------------- |
| Pub date                          | `<pub-date><year>2026</year></pub-date>` | _(absent as structured element)_      | **Removed**            |
| Volume                            | `0`                                      | _(absent)_                            | **Removed**            |
| Issue                             | `0`                                      | _(absent)_                            | **Removed**            |
| History (received/accepted dates) | Present (empty)                          | _(absent)_                            | **Removed**            |
| Copyright statement               | `© EDP Sciences, 2026`                   | `<ce:copyright type="" year="2026"/>` | **Modified** (no text) |
| Counts (figs/tables/refs/pages)   | Present                                  | _(absent)_                            | **Removed**            |
| Custom meta group                 | Present                                  | _(absent)_                            | **Removed**            |

---

## 4. Title

| Aspect  | Expected                        | Tool-Generated            | Status                          |
| ------- | ------------------------------- | ------------------------- | ------------------------------- |
| Tag     | `<article-title xml:lang="en">` | `<ce:title id="tit0005">` | **Modified** (different schema) |
| Content | Identical                       | Identical                 | **Match**                       |

---

## 5. Author / Contributor Differences

### 5.1 Structural Format

| Aspect         | Expected                                                            | Tool-Generated                                                   |
| -------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Container      | `<contrib-group content-type="authors">`                            | `<ce:author-group id="aug0005">`                                 |
| Author element | `<contrib contrib-type="author">`                                   | `<ce:author>`                                                    |
| Name structure | `<name><surname>...</surname><given-names>...</given-names></name>` | `<ce:surname>...</ce:surname><ce:given-name>...</ce:given-name>` |

### 5.2 Author Name Errors (Surname/Given-Name Swapped)

In the Tool-Generated file, **surnames and given names are systematically swapped**:

| #   | Expected (Surname, Given) | Tool-Generated (Surname, Given) | Status                           |
| --- | ------------------------- | ------------------------------- | -------------------------------- |
| 1   | Czarkowski, Tomasz K.     | **Tomasz**, K. Czarkowski¹      | **SWAPPED + inline affiliation** |
| 2   | Nowosad, Joanna           | **Joanna**, Nowosad¹²           | **SWAPPED + inline affiliation** |
| 3   | Stawecki, Konrad          | **Konrad**, Stawecki¹           | **SWAPPED + inline affiliation** |
| 4   | Kupren, Krzysztof         | **Krzysztof**, Kupren           | **SWAPPED**                      |
| 5   | Hakuć-Błażowska, Anna     | **Anna**, Hakuć-Błażowska       | **SWAPPED**                      |
| 6   | Bryszewski, Kamil         | **Kamil**, Bryszewski⁴          | **SWAPPED + inline affiliation** |
| 7   | Mariańska, Natalia        | **Natalia**, Mariańska          | **SWAPPED**                      |
| 8   | Chmieliński, Piotr        | **Piotr**, Chmieliński          | **SWAPPED**                      |
| 9   | Kapusta, Andrzej          | **Andrzej**, Kapusta¹           | **SWAPPED + inline affiliation** |

> **Critical Error:** All author names have surname and given-name fields reversed.

### 5.3 Authors 8 & 9 Merged

In the Tool-Generated file, **Chmieliński and Kapusta are merged into a single `<ce:author>` element**:

```xml
<!-- Tool-Generated: TWO authors inside ONE element -->
<ce:author id="aut0040" ...>
  <ce:surname>Piotr</ce:surname>
  <ce:given-name>Chmieliński</ce:given-name>
  <ce:surname>Andrzej</ce:surname>
  <ce:given-name>Kapusta¹</ce:given-name>
  ...
</ce:author>
```

> **Critical Error:** Author count is effectively 8 instead of 9 due to merge.

### 5.4 Affiliation Label Mapping

| Expected Label | Expected ID | Tool-Generated Label     | Tool-Generated ID |
| -------------- | ----------- | ------------------------ | ----------------- |
| 1              | AFF1        | _(inline ¹ superscript)_ | aff0005           |
| 2              | AFF2        | b                        | aff0010           |
| 3              | AFF3        | c                        | aff0015           |
| 4              | AFF4        | _(inline ⁴ superscript)_ | aff0020           |

> Affiliations 1 and 4 lost their structured labels; instead, superscript numbers are embedded directly in author given-name strings.

### 5.5 Corresponding Author

| Aspect       | Expected                                 | Tool-Generated                                                                          |
| ------------ | ---------------------------------------- | --------------------------------------------------------------------------------------- |
| Tag          | `<corresp id="FN1">`                     | `<ce:correspondence id="cor0005">`                                                      |
| Email format | `<email>a.kapusta@infish.com.pl</email>` | Plain text + comments: `<comment content-type="FCE205">kapusta@infish.com.pl</comment>` |

> **Error:** Tool-Generated uses `<comment>` tags for the email, and the prefix `a.` is lost from the email address.

---

## 6. Abstract

| Aspect        | Expected                   | Tool-Generated                                  | Status                |
| ------------- | -------------------------- | ----------------------------------------------- | --------------------- |
| Tag           | `<abstract xml:lang="en">` | `<ce:abstract id="abs0005">`                    | **Modified** (schema) |
| Section title | _(none – implied)_         | `<ce:section-title>Abstract</ce:section-title>` | **Added**             |
| Content       | Identical                  | Identical                                       | **Match**             |

---

## 7. Keywords

| Expected               | Tool-Generated         | Status                       |
| ---------------------- | ---------------------- | ---------------------------- |
| angling                | **Key**                | **WRONG** (spurious keyword) |
| anthropogenic pressure | **words**              | **WRONG** (spurious keyword) |
| eutrophication         | angling                | Shifted                      |
| recreational fisheries | anthropogenic pressure | Shifted                      |
| —                      | eutrophication         | Shifted                      |
| —                      | recreational fisheries | Shifted                      |

> **Error:** The word "Keywords" from the title was incorrectly split into two separate keyword entries ("Key" and "words"), producing 6 keywords instead of 4.

### Expected:

```xml
<kwd-group xml:lang="en">
  <title>Keywords</title>
  <kwd>angling</kwd>
  <kwd>anthropogenic pressure</kwd>
  <kwd>eutrophication</kwd>
  <kwd>recreational fisheries</kwd>
</kwd-group>
```

### Tool-Generated:

```xml
<ce:keywords id="kwd0005" class="keyword">
  <ce:section-title>Keywords</ce:section-title>
  <ce:keyword id="kw0005"><ce:text>Key</ce:text></ce:keyword>
  <ce:keyword id="kw0010"><ce:text>words</ce:text></ce:keyword>
  <ce:keyword id="kw0015"><ce:text>angling</ce:text></ce:keyword>
  ...
</ce:keywords>
```

---

## 8. Section / Body Structure

### 8.1 Overall Document Architecture

| Expected                        | Tool-Generated                                               |
| ------------------------------- | ------------------------------------------------------------ |
| `<front>` / `<body>` / `<back>` | `<item-info>` / `<simple-head>` / `<body>` / `<simple-tail>` |

### 8.2 Section Hierarchy Comparison

| Expected Section                | Expected ID | Tool-Generated Section      | Tool-Generated ID | Role                | Status                       |
| ------------------------------- | ----------- | --------------------------- | ----------------- | ------------------- | ---------------------------- |
| 1 Introduction                  | S1          | Introduction                | sec0010           | `introduction`      | Flattened (no label)         |
| 2 Methods                       | S2          | Methods                     | sec0015           | `materials-methods` | **Empty section**            |
| 2.1 Angler survey               | S2.1        | Angler survey               | sec0020           | _(none)_            | **Not nested** under Methods |
| 2.2 Ethical approval            | S2.2        | Ethical approval            | sec0025           | `acknowledgement`   | **Wrong role**               |
| 2.3 Groundbait selection        | S2.3        | Groundbait selection        | sec0030           | _(none)_            | Not nested                   |
| 2.4 Analysis of proteins...     | S2.4        | Analysis of proteins...     | sec0035           | _(none)_            | Not nested                   |
| 2.5 Short-term nutrient...      | S2.5        | Short-term nutrient...      | sec0040           | _(none)_            | Not nested                   |
| 2.6 Statistical analysis        | S2.6        | Statistical analysis        | sec0045           | _(none)_            | Not nested                   |
| 3 Results                       | S3          | Results                     | sec0050           | `results`           | OK                           |
| 3.1 Angler survey               | S3.1        | Angler survey               | sec0055           | _(none)_            | Nested OK                    |
| 3.2 Groundbait composition      | S3.2        | Groundbait composition      | sec0060           | _(none)_            | **Not nested** under Results |
| 3.3 Short-term nutrient...      | S3.3        | Short-term nutrient...      | sec0065           | _(none)_            | Not nested                   |
| 4 Discussion                    | S4          | Discussion                  | sec0070           | `discussion`        | OK                           |
| 4.1 Main findings               | S4.1        | _(bold paragraph)_          | —                 | —                   | **Demoted** to bold text     |
| 4.2 Use of groundbait...        | S4.2        | Use of groundbait...        | sec0075           | _(none)_            | Not nested                   |
| 4.3 Nutrients and heavy metals  | S4.3        | Nutrients and heavy metals  | sec0080           | _(none)_            | Not nested                   |
| 4.4 Short-term nutrient release | S4.4        | Short-term nutrient release | sec0085           | _(none)_            | Not nested                   |
| 4.5 Implications...             | S4.5        | Implications...             | sec0090           | _(none)_            | Not nested                   |
| 5 Conclusions                   | S5          | Conclusions                 | sec0095           | `conclusion`        | OK                           |

> **Key Issues:**
>
> - The **Methods section is empty** in the Tool-Generated file — its subsections are siblings, not children.
> - **"Ethical approval"** is incorrectly assigned `role="acknowledgement"`.
> - Section **4.1 "Main findings"** is converted to a `<ce:bold>` paragraph instead of a subsection.
> - Section labels (1, 2, 2.1, etc.) are absent in the Tool-Generated file.
> - An empty section `<ce:section id="sec0005">` exists with no content.

---

## 9. Figures

| Figure | Expected                                                | Tool-Generated | Status      |
| ------ | ------------------------------------------------------- | -------------- | ----------- |
| Fig. 1 | `<fig id="F1">` with 3 graphics (TIFF, JPEG, thumbnail) | **Absent**     | **Removed** |
| Fig. 2 | `<fig id="F2">` with 3 graphics                         | **Absent**     | **Removed** |
| Fig. 3 | `<fig id="F3">` with 3 graphics                         | **Absent**     | **Removed** |
| Fig. 4 | `<fig id="F4">` with 3 graphics                         | **Absent**     | **Removed** |

> **Critical Error:** All 4 figures are completely missing from the Tool-Generated file. Text references to "Fig. 1", "Fig. 2", etc. exist but are not linked to any figure elements.

---

## 10. Tables

### 10.1 Table Schema Differences

| Aspect         | Expected               | Tool-Generated                          |
| -------------- | ---------------------- | --------------------------------------- |
| Wrapper        | `<table-wrap id="T1">` | `<ce:table id="tbl0005">`               |
| Placement      | Inline within sections | Grouped in `<ce:floats>` at top         |
| Column headers | `<th>`                 | `<entry>` in `<thead>`                  |
| Data cells     | `<td>`                 | `<entry>` with `role="rowhead"`         |
| Row spanning   | `rowspan="8"`          | `morerows="7"`                          |
| Superscripts   | `<sup>`                | `<ce:sup>`                              |
| ± symbol       | `&#x00B1;`             | `&plusmn;` / `&thinsp;&plusmn;&thinsp;` |

### 10.2 Table Content

The **data values in all three tables are identical** between both files. Only the markup differs.

### 10.3 Table 3 Additional Issues

- Tool-Generated has an **extra empty `<tgroup cols="4">` and `<ce:legend>`** appended after Table 3 that do not exist in the Expected file.

---

## 11. Cross-References / Citations

### 11.1 Format

| Aspect             | Expected                           | Tool-Generated                                       |
| ------------------ | ---------------------------------- | ---------------------------------------------------- |
| Bibliographic refs | `<xref ref-type="bibr" rid="R##">` | `<ce:cross-ref refid="bib####">` / `<ce:cross-refs>` |
| Figure refs        | `<xref ref-type="fig" rid="F#">`   | Plain text ("Fig. 1")                                |
| Table refs         | `<xref ref-type="table" rid="T#">` | Plain text or number only                            |

### 11.2 Specific Cross-Reference Errors

| Location                    | Expected                                                        | Tool-Generated                                                                    | Issue                                                          |
| --------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Body §6 (Britton 2022)      | `<xref ref-type="bibr" rid="R19">Britton et al. (2022)</xref>`  | `<ce:cross-refs refid="bib0095 bib0095">Britton ; et al.</ce:cross-refs>; (2022)` | **Malformed:** duplicated refid, stray semicolons, text broken |
| Body §6 (Imbert 2024)       | `<xref ref-type="bibr" rid="R42">Imbert et al. (2024)</xref>`   | Plain text (no cross-ref)                                                         | **Missing cross-ref**                                          |
| Body §6 (Imbert 2022, 2025) | Two separate `<xref>` elements                                  | Plain text "Imbert et al. (2022, 2025)"                                           | **Missing cross-refs**                                         |
| Body §3 (Christie 1972)     | `<xref ref-type="bibr" rid="R21">Christie, 1972</xref>`         | Plain text "Christie, 1972"                                                       | **Missing cross-ref**                                          |
| Results (Tab. 1 ref)        | `<xref ref-type="table" rid="T1">Tab. 1</xref>`                 | Plain text "1"                                                                    | **Broken** (just number)                                       |
| Results (Tab. 2 ref)        | `<xref ref-type="table" rid="T2">Tab. 2</xref>`                 | Plain text "2"                                                                    | **Broken** (just number)                                       |
| Results (Tab. 3 ref)        | `<xref ref-type="table" rid="T3">Tab. 3</xref>`                 | Plain text "3"                                                                    | **Broken** (just number)                                       |
| De Santis 2019 ref          | `<xref ref-type="bibr" rid="R31">De Santis et al., 2019</xref>` | Plain text "De Santis et al., 2019"                                               | **Missing cross-ref**                                          |

---

## 12. Text Content Differences

| Location                    | Expected                            | Tool-Generated                          | Issue                                                  |
| --------------------------- | ----------------------------------- | --------------------------------------- | ------------------------------------------------------ |
| Groundbait classification   | `(Tab. S1 - supplementary data)`    | `(S1 - supplementary data)`             | **"Tab." dropped**                                     |
| Second reference to Tab. S1 | `(Tab. S1)`                         | `(S1)`                                  | **"Tab." dropped**                                     |
| Nutrient release §2.5       | `0.5–2%`                            | `0.52%`                                 | **CRITICAL: en-dash lost**, values merged into "0.52%" |
| Fig 4 reference             | `Figs. 4b and 4c`                   | `Fig. 4b and 4c`                        | "Figs." → "Fig."                                       |
| Table 3 label               | `SpearmanCorelation` (no space)     | `Spearman Corelation` (with space)      | Minor formatting                                       |
| Subscript encoding          | `CO<sub>2</sub>`, `BOD<sub>5</sub>` | `CO₂`, `BOD₅` (Unicode subscript chars) | Different encoding approach                            |

> **Critical Error:** The range "0.5–2%" being rendered as "0.52%" changes the scientific meaning entirely.

---

## 13. Character Encoding Differences

| Character         | Expected Encoding | Tool-Generated Encoding            |
| ----------------- | ----------------- | ---------------------------------- |
| ±                 | `&#x00B1;`        | `&plusmn;` with `&thinsp;` spacing |
| – (en dash)       | `&#x2013;`        | `&ndash;`                          |
| — (em dash)       | `&#x2014;`        | `&mdash;`                          |
| ' (right quote)   | `&#x2019;`        | `&rsquo;`                          |
| ° (degree)        | `&#x00B0;`        | `&deg;`                            |
| < (less than)     | `&#x003C;`        | `&lt;`                             |
| > (greater than)  | `&#x003E;`        | `&gt;`                             |
| © (copyright)     | `&#x00A9;`        | _(absent)_                         |
| α (alpha)         | `&#x03B1;`        | `&alpha;`                          |
| χ (chi)           | `&#x03C7;`        | `&chi;`                            |
| ó (o-acute)       | `&#x00F3;`        | `&oacute;`                         |
| ² (superscript 2) | `<sup>2</sup>`    | `&sup2;`                           |

Both are valid XML but use different entity reference styles (numeric vs. named).

---

## 14. Bibliography / References

### 14.1 Structural Format

| Aspect            | Expected                 | Tool-Generated                           |
| ----------------- | ------------------------ | ---------------------------------------- |
| Container         | `<ref-list>` in `<back>` | `<ce:bibliography>` in `<simple-tail>`   |
| Reference element | `<ref id="R##">`         | `<ce:bib-reference id="bib####">`        |
| Citation format   | `<mixed-citation>`       | `<sb:reference>` with structured fields  |
| Source text       | _(absent)_               | `<ce:source-text>` included for each ref |

### 14.2 Reference ID Mapping

| Expected ID | Tool-Generated ID | Reference              |
| ----------- | ----------------- | ---------------------- |
| R1          | bib0005           | Akinnawo, 2023         |
| R2          | bib0010           | Ali and Khan, 2018     |
| R3          | bib0015           | Alós et al., 2009      |
| ...         | ...               | _(sequential mapping)_ |
| R68         | bib0340           | Xue and Landis, 2010   |
| —           | bib0345–bib0360   | **4 empty entries**    |

### 14.3 Reference Errors

| Reference               | Expected                       | Tool-Generated                                                                                      | Issue                                |
| ----------------------- | ------------------------------ | --------------------------------------------------------------------------------------------------- | ------------------------------------ |
| Christie, 1972          | `<ref id="R21">` year=1972     | `<ce:label>Christie, 2026</ce:label>`                                                               | **Wrong year: 2026 instead of 1972** |
| Arlinghaus et al., 2021 | Clean author list              | `<sb:author><ce:surname>Aas</ce:surname></sb:author>. .Ø,`                                          | **Malformed** author entry           |
| Cooke and Cowx, 2004    | `Cowx, IG`                     | `<sb:author><ce:surname>Cowx</ce:surname></sb:author>` missing given name, `, IG.` as trailing text | **Malformed**                        |
| Gutmann et al., 2017    | All authors in structured tags | `, Britton JR.` as untagged text                                                                    | **Partially untagged**               |
| De Santis et al., 2019  | All authors in structured tags | `, Britton JR.` as untagged text                                                                    | **Partially untagged**               |
| Empty references        | _(none)_                       | `bib0345`, `bib0350`, `bib0355`, `bib0360`                                                          | **4 spurious empty entries**         |

---

## 15. Back Matter / Supplementary Sections

| Section                | Expected Location      | Tool-Generated Location                          | Status            |
| ---------------------- | ---------------------- | ------------------------------------------------ | ----------------- |
| Funding                | `<back><sec id="S6">`  | `<ce:acknowledgment><ce:section role="funding">` | **Restructured**  |
| Competing interests    | `<back><sec id="S7">`  | `<body><ce:section id="sec0100">`                | **Moved to body** |
| Data availability      | `<back><sec id="S8">`  | `<body><ce:section id="sec0105">`                | **Moved to body** |
| Author contributions   | `<back><sec id="S9">`  | `<body><ce:section id="sec0110">`                | **Moved to body** |
| Supplementary material | `<back><sec id="S10">` | _(absent)_                                       | **Removed**       |

---

## 16. Nodes Added in Tool-Generated (Not in Expected)

| Element                           | Location                    | Description                      |
| --------------------------------- | --------------------------- | -------------------------------- |
| `<ce:pii/>`                       | `<item-info>`               | Empty PII element                |
| `<ce:alt-text>`                   | Each table                  | Alt-text for accessibility       |
| `<ce:source-text>`                | Each reference, affiliation | Source text duplication          |
| `<sa:affiliation>`                | Each affiliation            | Structured affiliation duplicate |
| `<comment content-type="FCE205">` | Correspondence              | Processing comments              |
| `<ce:section id="sec0005">`       | Body                        | Empty section (no content)       |
| `<ce:section id="sec0115">`       | Body                        | Empty section (no content)       |
| `<ce:legend>` + extra `<tgroup>`  | Table 3                     | Empty legend and column group    |
| `bib0345`–`bib0360`               | Bibliography                | 4 empty reference entries        |

---

## 17. Nodes Removed from Tool-Generated (Present in Expected)

| Element                             | Description                                     |
| ----------------------------------- | ----------------------------------------------- |
| `<journal-meta>` (entire block)     | Journal identification metadata                 |
| `<article-categories>`              | Subject group ("Original Article")              |
| `<pub-date>`, `<volume>`, `<issue>` | Publication date and issue info                 |
| `<history>`                         | Received/accepted date placeholders             |
| `<permissions>` (full)              | Copyright statement, year, holder               |
| `<counts>`                          | Figure, table, equation, reference, page counts |
| `<custom-meta-group>`               | ID line, cover date, first/last year            |
| All `<fig>` elements (F1–F4)        | 4 figures with graphic alternatives             |
| `<back>` element                    | Back matter container                           |
| `<ref-list>` structured refs        | JATS-style reference list                       |
| Supplementary material section      | Table S1 description                            |

---

## 18. Conclusion

The Tool-Generated XML file contains **fundamental and critical differences** compared to the Expected file:

1. **Wrong Schema:** The file uses Elsevier's `art560.dtd` instead of the required JATS/EDP Publishing DTD. This makes every XML element structurally different.

2. **Wrong Metadata:** The journal ID (`BCF` vs `kmae`), DOI (`10.1097/MBC...` vs `10.1051/kmae/260029`), and publisher ID are all incorrect, pointing to a completely different journal.

3. **Author Errors:** All 9 author names have surname and given-name fields swapped. Authors 8 and 9 (Chmieliński and Kapusta) are merged into a single element. Affiliation cross-references use inline superscripts instead of structured links.

4. **Missing Figures:** All 4 figures are completely absent from the generated file.

5. **Broken Structure:** Section hierarchy is flattened (Methods subsections are not nested), one section has the wrong role attribute, and two empty sections exist.

6. **Spurious Keywords:** "Keywords" was split into "Key" and "words" as separate keyword entries.

7. **Data Corruption:** The range "0.5–2%" was corrupted to "0.52%", changing the scientific meaning. A reference year was changed from 1972 to 2026.

8. **Malformed References:** Several cross-references are broken, unlinked, or contain duplicated IDs and stray punctuation. Four empty bibliography entries were added.

9. **Missing Back Matter:** The supplementary material section is absent, and back-matter sections were incorrectly placed in the body.

**Overall Assessment:** The Tool-Generated file is **not suitable for publication** in its current state. It requires a complete re-generation using the correct JATS/EDP schema, with all metadata, author, figure, and cross-reference errors corrected.
