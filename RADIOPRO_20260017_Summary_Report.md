# RADIOPRO_20260017 — XML Comparison Report

**Article:** "Preliminary assessment of radiation dose levels and potential health risks in thermal spa environments"  
**Client:** Radioprotection (EDP Sciences)  
**Files:** `RADIOPRO_20260017_Expected.xml` vs `RADIOPRO_20260017_Tool-generated.xml`

---

## Section-wise Comparison

| # | Section | % Difference | Key Issue |
|---|---------|:---:|---|
| 1 | DOCTYPE / DTD | 100% | **Wrong DTD** — Elsevier art560 instead of EDP JATS |
| 2 | Root element | 90% | Wrong lang (`fr`), wrong attributes, wrong schema |
| 3 | Journal metadata | 100% | **Wrong journal** — ANTHRO instead of radiopro |
| 4 | Article metadata | 90% | Wrong DOI, wrong pii, missing ISSNs/publisher |
| 5 | Title / Authors / Affiliations | 40% | Title in `<head>` only; garbled title repeated in `<body>` |
| 6 | Abstract | 20% | Units garbled (mSvh → mSv h⁻¹); superscript mishandled |
| 7 | Keywords | 50% | Single string with garbled text vs proper `<kwd>` elements |
| 8 | Body text | 25% | Section headings garbled; °C dropped; "et al." omitted |
| 9 | Tables | 100% | **All 5 data tables missing** |
| 10 | Equations | 80% | Formulas rendered as section titles instead of `<disp-formula>` |
| 11 | References | 60% | Wrong format; labels "ZZZZZ, 2026"; titles truncated |

---

## Critical Structural Errors

### 1. Wrong DTD / Document Type

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| DOCTYPE | `-//EDP//DTD EDP Publishing JATS v1.0 20130606//EN` | `-//ES//DTD journal article DTD version 5.6.0//EN//XML` |
| DTD file | `JATS-edppublishing1.dtd` | `art560.dtd` |
| Standard | JATS (Journal Article Tag Suite) | Elsevier proprietary |

### 2. Wrong Journal Identity

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Journal ID | `radiopro` | `ANTHRO` ❌ |
| Journal title | Radioprotection | *(not present)* |
| ISSN print | `0033-8451` | *(not present)* |
| ISSN electronic | `1769-700X` | *(not present)* |
| Publisher | EDP Sciences | *(not present)* |
| DOI | `10.1051/radiopro/2026010` | `10.1016/j.anthro.2025.103410` ❌ |
| PII | *(not present)* | `S0003-5521(25)00061-5` ❌ |

### 3. Wrong Language

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| `xml:lang` | `en` | `fr` ❌ |

The paper is entirely in English.

---

## Detailed Section Analysis

### Root Element Attributes

| Expected | Tool-generated |
|----------|---------------|
| `article-type="research-article"` | `docsubtype="fla"` |
| `dtd-version="1.0"` | `version="5.6"` |
| `xml:lang="en"` | `xml:lang="fr"` ❌ |
| `xmlns:mml`, `xmlns:xlink`, `xmlns:xsi` | None |

### Document Structure

| Expected | Tool-generated |
|----------|---------------|
| `<front>` / `<body>` / `<back>` | `<head>` / `<body>` / `<tail>` |
| JATS standard elements | Elsevier `ce:` namespace elements |
| `<sec>`, `<p>`, `<xref>` | `<ce:section>`, `<ce:para>`, `<ce:cross-ref>` |

### Title & Authors Placement

| Expected | Tool-generated |
|----------|---------------|
| Title in `<front><title-group>` | Abstract in `<head>`, title/authors in `<body>` paragraphs |
| Authors in `<contrib-group>` | Authors as bold text in `<ce:para>` |
| Affiliations in `<aff>` | Affiliations as `<ce:sup>` text in `<ce:para>` |

Tool places the **garbled** title inside the body:
```
<ce:bold>Preliminary of adiation ose evels and otential ealth isks in hermal pa nvironments</ce:bold>
```

### Email Corruption

| Expected | Tool-generated |
|----------|---------------|
| `<email>bellil.wafa@gmail.com</email>` | `bellil.wafa@gmail.bellil.wafa@gmail.<ce:sup>com</ce:sup>` ❌ |

Email duplicated and garbled with `.com` in superscript.

### Abstract — Superscript Handling Error

Expected:
```xml
10<sup>−4</sup>
```

Tool-generated:
```xml
10<ce:sup>−</ce:sup><ce:cross-ref id="crf0005" refid="bib0020"><ce:sup>4</ce:sup></ce:cross-ref>
```

The "4" in "10⁻⁴" is incorrectly wrapped as a **bibliographic cross-reference** to `bib0020` (the Benmarce reference). This occurs for all 4 instances of "10⁻⁴" in the abstract.

### Abstract — Unit Formatting

| Expected | Tool-generated |
|----------|---------------|
| `mSv h<sup>−1</sup>` | `mSvh` (no space, no superscript) |
| `mSv yr<sup>−1</sup>` | `mSvy` |
| `0.15 and 0.27` | `0.150.27` (merged) |
| `0.19 and 0.40` | `0.190.40` (merged) |

### Keywords

| Expected | Tool-generated |
|----------|---------------|
| `<kwd-group>` with 5 `<kwd>` elements | Single `<ce:keywords>` string |
| `radon` / `LUDLUM detector` / `thermal spa` / `absorbed dose` / `health risk.` | `"Keywords: adon LUDLUM detector hermal spa bsorbed dose health risk."` ❌ |

Tool garbles keywords: "radon" → "adon", "thermal" → "hermal", "absorbed" → "bsorbed".

---

## Body Text Differences

### Section Headings Garbled in Tool

| Expected | Tool-generated |
|----------|---------------|
| `Study area` | `Study rea` ❌ |
| `Measurement instrumentation` | `Measurement nstrumentation` ❌ |
| `Indoor radon dose rate measurements` | `Indoor adon ose ate easurements` ❌ |

### Missing Content in Tool Body

| Item | Expected | Tool-generated |
|------|----------|---------------|
| °C symbols | `19°C to 98°C` | `19 to 98` ❌ |
| "et al." | `Chenaker et al., 2017` | `Chenaker, 2017` |
| "and" conjunction | `Boukhenfouf and Boucenna` | `Boukhenfouf Boucenna` |
| Exposure period | `10-h daily` | `h daily` (10 dropped) ❌ |
| "swimming pool" | Two words | `swimmingpool` (merged) |
| "Excess lifetime cancer risk" | Full phrase | `Excess (ELCR)` (text dropped) ❌ |
| Moroccan dose unit | `5.16 mSv yr⁻¹` | `5.16 ⁻¹` (unit dropped) ❌ |

### Cross-References

| Expected | Tool-generated |
|----------|---------------|
| `<xref ref-type="bibr" rid="R27">Polvêche, 1960</xref>` | Plain text: `Polvêche, 1960` |
| `<xref ref-type="table" rid="T1">Tables 1</xref>` | Plain text: `Tables 1` |
| Properly linked citations | No cross-reference linking |

---

## Tables — All Missing

| Table | Expected | Tool-generated |
|-------|----------|---------------|
| Table 1 | 36 data cells (H1 dose rates) | **MISSING** ❌ |
| Table 2 | 36 data cells (H2 dose rates) | **MISSING** ❌ |
| Table 3 | Staff dose rates (H1 vs H2) | **MISSING** ❌ |
| Table 4 | International comparison (17 rows) | **MISSING** ❌ |
| Table 5 | ELCR & EInh results | **MISSING** ❌ |

Tool has only one `<ce:table>` element containing the Deff formula as a table header — not actual data.

---

## Equations

| Expected | Tool-generated |
|----------|---------------|
| 4 `<disp-formula>` with TeX, MathML, and PNG | Formulas rendered as **section titles** |
| `<tex-math>` + `<mml:math>` + `<inline-graphic>` | `<ce:section-title>ELCR = Deff × RF × DL</ce:section-title>` ❌ |

Equations treated as headings rather than mathematical display elements.

---

## References

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Count | 40 (R1–R40) | 40 (bib0005–bib0200) |
| Container | `<ref-list><ref>` | `<ce:bibliography><ce:bib-reference>` |
| Format | `<mixed-citation>` with `<string-name>`, `<surname>`, `<source>`, `<volume>` | `<sb:reference>` with `<sb:contribution>`, `<sb:host>` |
| Labels | Sequential numbers | **"ZZZZZ, 2026"** for most ❌ |
| Given names | Present (`<given-names>AS</given-names>`) | Missing in structured data |
| "et al." | Present as `<italic>et al.</italic>` | `<sb:et-al/>` element (structural) |

### Garbled Reference Titles in Tool

| Ref | Expected title | Tool title |
|-----|---------------|------------|
| R2 (Abd Ulshaheed) | `Calculating the excess lifetime cancer risk...` | `Calculating the xcess ifetime ancer isk...elected oil amples from the ity` ❌ |
| R11 (Degu Belete) | `General overview of radon studies...` | `eneral overview of radon studies...` ❌ |
| R12 (Elzain) | `Assessment of environmental health risks...` | `ssessment of environmental health risks...` ❌ |
| R13 (Ezekiel) | `Assessment of excess lifetime cancer risk...` | `ssessment of excess lifetime cancer risk...` ❌ |
| R9 (Chenaker 2018) | `Hydrogeochemistry and geothermometry...` | `ydrogeochemistry and geothermometry...` ❌ |
| R4 (Benmarce) | `...the case study of Hamma Spring` | `...he case study of Hamma Spring` ❌ |
| R33 (Silva 2016) | `Assessment of indoor radon levels...` | `ssessment of indoor radon levels...` ❌ |
| R34 (Silva 2022) | `Assessment of indoor radon concentration...` | `ssessment of indoor radon concentration...` ❌ |
| R29 (ICRP) | `International Commission on Radiological Protection` | `International on Radiological Protection` ❌ |
| R20 (Misdaq) | `Assessment of alpha doses...` → proper text | `A, Ouguidi J.2022ha doses received...` ❌ |

### Reference Label Errors

- Most references labeled `"ZZZZZ, 2026"` instead of proper author/year labels
- Some have `"et al., 2022"` or `"World Health Organization., 2009"`

---

## Missing Metadata in Tool

| Element | Expected | Tool-generated |
|---------|----------|---------------|
| `<article-categories>` | Present (Article) | Missing |
| `<pub-date>` | `<year>2026</year>` | Only `<ce:date-accepted>` (2025) |
| `<volume>`, `<issue>` | 0, 0 | Missing |
| `<history>` (received/accepted) | Present | Only accepted date |
| `<permissions>` / CC license | Full Open Access text | `<ce:copyright type="unknown" year="2026"/>` |
| `<counts>` | fig:0, table:5, eq:4, ref:40, page:10 | Missing |
| `<custom-meta-group>` | idline, cover_date, etc. | Missing |

---

## Added / Removed / Modified Elements

### Added in Tool (not in Expected)

- `<jid>ANTHRO</jid>` (wrong journal)
- `<aid>103410</aid>` (Elsevier article ID)
- `<ce:pii>S0003-5521(25)00061-5</ce:pii>` (wrong)
- `<ce:article-number>103410</ce:article-number>` (wrong)
- Garbled title paragraph in body
- Authors as body paragraphs
- Email duplicated/garbled
- Exponent "4" linked to bibliography reference

### Removed from Tool (present in Expected)

- **All journal metadata** (title, ISSNs, publisher)
- **Correct DOI** (`10.1051/radiopro/2026010`)
- **All 5 data tables** (Tables 1–5 with ~150+ data cells)
- **Proper equations** (4 `<disp-formula>` with TeX/MathML/PNG)
- **Cross-references** (`<xref>` elements)
- **History dates** (received/accepted)
- **Open Access license**
- **Counts metadata**
- `°C` temperature symbols
- `et al.` in citations
- Exposure time "10" (in "10-h daily")
- Unit superscripts (`h⁻¹`, `yr⁻¹`)

### Modified in Tool

| Element | Expected | Tool-generated |
|---------|----------|---------------|
| DTD | EDP JATS | Elsevier art560 |
| Journal | radiopro | ANTHRO |
| Language | en | fr |
| DOI prefix | 10.1051 | 10.1016 |
| Structure | front/body/back | head/body/tail |
| Namespace | JATS standard | `ce:`, `sb:` (Elsevier) |
| Reference format | `<mixed-citation>` | `<ce:bib-reference>` |

---

## Overall Percentage Difference: ~65%

| Metric | Assessment |
|--------|-----------|
| DTD/Schema | 🔴 100% wrong (different publishing system) |
| Journal identity | 🔴 100% wrong (ANTHRO vs radiopro) |
| Metadata | ~85% different (most fields missing/wrong) |
| Body text content | ~75% preserved |
| Tables | 🔴 0% preserved (all 5 missing) |
| Equations | ~20% preserved (formulas as section titles) |
| References (count) | ~100% preserved (40 refs) |
| References (quality) | ~40% correct (labels/titles garbled) |
| Cross-references | 🔴 0% preserved (all links missing) |

---

## Summary

The Tool-generated XML uses a **completely wrong DTD** (Elsevier art560 instead of EDP JATS), assigns the article to the **wrong journal** (ANTHRO/L'Anthropologie instead of Radioprotection), and marks it as **French** instead of English. All 5 data tables are missing, equations are rendered as section headings, and all bibliographic cross-references are absent. Reference titles exhibit systematic first-letter truncation. The body text is ~75% preserved but with garbled section headings, dropped units/symbols, and merged numerals. This output is **fundamentally incompatible** with the target journal's XML workflow.
