# MED_320101 XML Comparison Report

**Article:** Overview of Diabetes Agents in Cardiovascular Disease  
**Files:** `MED_320101_Expected.xml` vs `MED_320101_Tool-generated.xml`

---

## Section 1: Root Element & DTD (~80% Different)

| Attribute | Expected | Tool-generated | Status |
|---|---|---|---|
| DTD version | `5.0.1` (art501.dtd, full path) | `5.6.0` (art560.dtd, relative) | **Modified** |
| Article version | `5.0` | `5.6` | **Modified** |
| `xml:lang` | `en` | `fr` | **CRITICAL ERROR** |
| `docsubtype` | `fla` | `fla` | Match |
| ENTITY declarations | `gr1` figure entity declared | None | **Removed** |

**Section Difference: ~80%**

---

## Section 2: `<item-info>` Metadata (~90% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| `<jid>` | `MED` | `ANTHRO` | **CRITICAL ERROR** |
| `<aid>` | `MED320101` | `103410` | **CRITICAL ERROR** |
| `<ce:article-number>` | Not present | `103410` | **Added** |
| `<ce:pii>` | Not present | `S0003-5521(25)00061-5` | **Added (wrong PII)** |
| `<ce:doi>` | `10.1097/MED.0000000000000892` | `10.1016/j.anthro.2025.103410` | **CRITICAL ERROR** |
| `<ce:copyright>` | year="2024", Wolters Kluwer text | type="unknown" year="2026" | **CRITICAL ERROR** |
| `<rrh>` | Running header present | Not present | **Removed** |
| `<lrh>` | Running header present | Not present | **Removed** |
| `<!--<STAGE>-->` | Not present | `<!--<STAGE version="S100.1">-->` | **Added** |

**Section Difference: ~90%**

---

## Section 3: `<head>` — Title, Authors, Affiliations (~70% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| `<ce:dochead>` | `REVIEW` | Not present (in body as `<ce:para>`) | **Removed from head** |
| `<ce:title>` | Present in `<head>` | Not present (title in `<ce:para><ce:bold>`) | **Restructured** |
| `<ce:author-group>` | Full structured: given-name, surname, cross-refs | Minimal: only `<ce:correspondence>` inside | **Gutted** |
| Author name | `<ce:given-name>Wann Jia</ce:given-name><ce:surname>Loh</ce:surname>` | Plain text in `<ce:para>`: "Author: Wann Jia Loh" | **Flattened** |
| Affiliations | 3 `<ce:affiliation>` with ids (aff1-3) | Plain text `<ce:para>` paragraphs | **Flattened** |
| Affiliation labels | `a`, `b`, `c` (letter) | `1`, `2`, `3` (numeric) | **Modified** |
| Correspondence | Full: name, MBBS BSc MCI MRCP, postal code 529889 | Surname-first: "Loh Wann Jia" only | **Truncated** |
| `<ce:date-accepted>` | Not present | `day="23" month="5" year="2025"` | **Added** |

**Section Difference: ~70%**

---

## Section 4: `<ce:abstract>` (~25% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Structure | Single `<ce:abstract>` with 3 `<ce:abstract-sec>` | Split into 2 separate `<ce:abstract>` elements | **Restructured** |
| "Summary" section | Inside first abstract as 3rd sec | Separate `<ce:abstract>` with `<ce:label>Summary` | **Separated** |
| IDs | Not present | `id="abs0005"`, `id="abst0005"` etc. | **Added** |
| "well tolerated option" | `well tolerated option` | `safe option` | **Modified** |
| Content | Identical otherwise | Identical | Match |

**Section Difference: ~25%**

---

## Section 5: `<ce:keywords>` (~35% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| IDs | Not present | `id="kwd0005"`, `id="kw0005"` etc. | **Added** |
| `glucose-lowering agents` | With hyphen | `Glucose lowering agents` (no hyphen, capitalized) | **Modified** |
| `antidiabetic medications` | Lowercase, no hyphen | `anti-diabetic medications` (hyphenated) | **Modified** |
| Order | antidiabetic, ASCVD, CVD, diabetes in CVD, glucose-lowering, T2D | Glucose lowering, T2D, CVD, diabetes in CVD, anti-diabetic, ASCVD | **Reordered** |

**Section Difference: ~35%**

---

## Section 6: `<ce:floats>` — Figure & Table (~95% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| `<ce:floats>` container | Present in `<head>` area | **Not present** (table inline in body) | **Removed** |
| `<ce:figure id="fig1">` | Full: label, caption, link | **Not present** | **Removed** |
| Figure caption | Structured with abbreviations | Inline `<ce:para>` in body | **Flattened** |
| `<ce:table id="tbl1">` | In `<ce:floats>`, clean structure | In body as `<ce:table id="tbl0005">` | **Relocated** |
| Table: `<ce:label>` | "Table 1" | Not present | **Removed** |
| Table: `<ce:caption>` | Structured with refs | Absent (caption as `<ce:para>` before table) | **Flattened** |
| Table: column headers | `<ce:bold>` not used | `<ce:bold>` wrapping all headers | **Added formatting** |
| Table: `<ce:br/>` | Uses `<!--<LBREAK/>-->` comments | Uses `<ce:br/>` elements | **Modified** |
| Table: `morerows` | Not used | Used (rows 2-3 share mechanism/safety cols) | **Added spanning** |
| Table: `role="rowhead"` | Not present | Added to first column entries | **Added** |
| Table: row 4 spelling | `sensitizer` (US) | `sensitiser` (UK) | **Spelling change** |
| Table: row 11 | `Neutral/well tolerated` | `Neutral/safe` | **Modified** |
| Table legend | Present under table | Present with `id="spar0020"` | Modified format |

**Section Difference: ~95%**

---

## Section 7: `<body>` — Content Structure (~40% Different)

### Structural Differences

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Key Points | `<ce:textbox>` with `<ce:list>` (bullets •/o) | `<ce:section>` with numbered `<ce:para>` | **Restructured** |
| Section headings | Nested `<ce:section>` hierarchy | Flat `<ce:section>` with ids | **Flattened** |
| Section IDs | Not present | `id="sec0005"` through `id="sec0055"` | **Added** |
| Para IDs | Not present | `id="par0005"` through `id="par0245"` | **Added** |
| Section title IDs | Not present | `id="sect0025"` through `id="sect0085"` | **Added** |
| Heading case | `INTRODUCTION`, `THE EXPANSION...` | `Introduction`, `The benefits...` | **UPPER → Title** |
| Sub-section heading | "HOW THE MUSIC..." (italic in Expected) | Becomes `<ce:list>` item with bold/italic | **Modified** |
| Major section titles | Nested: main > sub-sections | `<ce:list>` numbered items (1, 2, 3) for headings | **Flattened** |
| Sub-section prefixes | None | `(a)`, `(b)`, `(c)`, `(d)` added | **Added** |

### Content/Text Differences

| Location | Expected | Tool-generated | Status |
|---|---|---|---|
| Spelling | `personalized`, `minimizing`, `stabilizing` (US) | `personalised`, `minimising`, `stabilising` (UK) | **US→UK** |
| "antihyperglycaemic" | No hyphen | `anti-hyperglycaemic` | **Hyphenated** |
| "antiobesity" | No hyphen | `anti-obesity` | **Hyphenated** |
| "antidiabetes" | No hyphen | `anti-diabetes` | **Hyphenated** |
| "nonfatal" | No hyphen | `non-fatal` | **Hyphenated** |
| "nonalcoholic" | No hyphen | `non-alcoholic` | **Hyphenated** |
| "noninsulin" | No hyphen | `non-insulin` | **Hyphenated** |
| "preconception" | No hyphen | `pre-conception` | **Hyphenated** |
| "preanaesthesia" | No hyphen | `pre-anaesthesia` | **Hyphenated** |
| Numbers | `eight`, `two`, `six`, `one` (spelled) | `8`, `2`, `6`, `1` (digits) | **Words→digits** |
| HR labels | `hazard ratio 0.90` (spelled) | `HR 0.90` (abbreviated) | **Abbreviated** |
| "subcutaneously" | Spelled out | `s.c.` abbreviated | **Abbreviated** |
| CVD reference | "CVD, heart failure or CKD" (expanded) | "cardiovascular disease, heart failure or chronic kidney disease" | Mixed |
| Citation format | `<ce:cross-ref>` with `refid="bib1"` | `<ce:cross-ref>` with `refid="bib0005"` | **ID scheme changed** |
| Citation display | `[1]`, `[2–4,5]` | `(1)`, `(2–5)` | **Brackets→Parens** |
| `<ce:hsp sp="0.16"/>` | Used for thin spaces | `&thinsp;` entity used | **Different encoding** |
| HbA1c values | `−2.2 versus −1.86%` (minus, "versus") | `-2.2% vs -1.86%` (hyphen, "vs") | **Modified** |
| "of whom" | `of whom 67%` | `of which 67%` | **Modified** |
| Word count | Not present | `Word count : 2670 words` | **Added** |
| ORCID | Not present | `ORCID: 0000-0002-5593-907X` | **Added** |

**Section Difference: ~40%**

---

## Section 8: `<body>` — Acknowledgements & Conflicts (~50% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Acknowledgements | `<ce:section>` in body with "None." (italic) | `<ce:acknowledgment id="ack0005">` with "N/A" | **Restructured** |
| Financial support | Separate sub-section | Not present | **Removed** |
| Conflicts heading | "Conflicts of interest" | "Conflicts of interest and disclosures" | **Modified** |
| Author initials | "W.J.L." (with periods) | "W.J.L" / "W.J.L." (inconsistent) | Minor |
| Italic formatting | Entire section italic | Not italic | **Formatting removed** |
| Uncited References | Not present | `<ce:section id="sec0050">` with list | **Added** |
| Figure/Table captions | In `<ce:floats>` | As `<ce:para>` in body after conclusion | **Relocated** |

**Section Difference: ~50%**

---

## Section 9: `<tail>` — Bibliography (~65% Different)

### Structure

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Reference count | 46 (`bib1`–`bib46`) | 56 (`bib0005`–`bib0280`) | **10 extra entries** |
| ID scheme | `id="bib1"`, `id="bib2"` | `id="bib0005"`, `id="bib0010"` (×5) | **Changed** |
| Labels | `1`, `2▪▪`, `3▪▪` | `[1]`, `[2]`, `[3]` (bracketed) | **Modified** |
| `<ce:source-text>` | Not present | Present for every reference | **Added** |
| `<ce:note>` (annotations) | Inline within bib-reference | **Become separate bib-references** | **CRITICAL ERROR** |
| `<sb:reference>` IDs | Not present | `id="sbref0005"` etc. | **Added** |
| Author names | `<ce:given-name>N</ce:given-name>` | `<ce:given-name>N.</ce:given-name>` (with period) | **Modified** |
| `<sb:volume-nr>` | Contains actual volume number | Some: contains year instead (e.g., `2023`) | **CRITICAL ERROR** |
| Extra text | Not present | `;402`, `;44`, `;47(Suppl 1` dangling | **Parsing errors** |

### CRITICAL: Annotation References Misaligned

The Expected XML has annotations (`<ce:note>`) **inside** bib-references as metadata. The Tool-generated XML treats each annotation as a **separate numbered reference**, causing a cascade misalignment:

| Expected | Tool (ref #) | Tool Content |
|---|---|---|
| bib2 annotation | [3] | "▪▪ A must-read guideline..." (annotation as ref) |
| bib3 (Samson) | [4] | Samson SL, Vellanki... |
| bib3 annotation | [5] | "▪▪ useful guideline..." (annotation as ref) |
| bib4 (ADA) | [6] | ADA Professional Practice... |
| bib4 annotation | [7] | "▪▪ An important..." (annotation as ref) |
| bib5 (Cosentino) | [8] | Cosentino F, Grant PJ... |

This pattern continues through the entire bibliography, resulting in **56 entries** instead of 46.

### Specific Data Errors in Tool References

| Ref | Issue |
|---|---|
| bib0005 [1] | `<sb:volume-nr>2023</sb:volume-nr>` (year in volume field); `;402` dangling text |
| bib0010 [2] | No volume-nr; `<sb:date>2023</sb:date>` duplicated; `;44` dangling |
| bib0030 [6] | Unstructured — just raw text with `;47(Suppl 1` dangling |
| bib0065 [13] | Unstructured — `;47(Suppl 1` dangling |
| bib0085 [17] | Annotation treated as reference content (no proper `<sb:reference>` structure) |
| bib0100 [20] | Annotation as ref |
| bib0145 [29] | Unstructured raw text |
| bib0155 [31] | `;119(6` dangling text |

**Section Difference: ~65%**

---

## Summary of Critical Errors

| # | Error | Impact |
|---|---|---|
| 1 | `xml:lang="fr"` instead of `"en"` | **Wrong language declaration** |
| 2 | `<jid>ANTHRO</jid>` instead of `MED` | **Wrong journal** |
| 3 | `<aid>103410</aid>` instead of `MED320101` | **Wrong article ID** |
| 4 | DOI: `10.1016/j.anthro.2025.103410` | **Wrong DOI (different article)** |
| 5 | PII: `S0003-5521(25)00061-5` | **Wrong PII (ANTHRO journal)** |
| 6 | Copyright: year 2026, type "unknown" | **Wrong year, lost publisher** |
| 7 | Reference annotations as separate entries | **56 refs instead of 46** |
| 8 | Volume/year confusion in structured refs | **Data integrity broken** |
| 9 | Missing `<ce:floats>` container | **Figure/table structure lost** |
| 10 | US→UK spelling reversal | **Inconsistent with Expected** |

---

## Elements Added in Tool-generated

- `<ce:date-accepted>` (23 May 2025)
- `<ce:article-number>`, `<ce:pii>`
- ORCID paragraph, Word count paragraph
- IDs on all elements (`id="par0005"`, `id="sec0005"`, etc.)
- `<ce:source-text>` on every reference
- `<ce:br/>` elements replacing `<!--<LBREAK/>-->`
- Uncited References section
- Figure/Table captions as body paragraphs
- `role="rowhead"` on table entries
- `morerows` attribute for cell spanning

## Elements Removed from Tool-generated

- `<ce:floats>` container (figure + table)
- `<ce:figure>` element with link
- `<ce:dochead>` in `<head>`
- `<ce:title>` in `<head>`
- Full `<ce:author-group>` structure
- Running headers (`<rrh>`, `<lrh>`)
- ENTITY declarations
- `<ce:textbox>` for Key Points
- `<ce:note>` elements (annotations become refs)
- Bullet labels (`•`, `o`)
- Financial support sub-section

---

## Overall Percentage Difference

| Section | % Different |
|---|---|
| Root Element & DTD | ~80% |
| `<item-info>` Metadata | ~90% |
| `<head>` Title/Authors | ~70% |
| Abstract | ~25% |
| Keywords | ~35% |
| Floats (Figure/Table) | ~95% |
| Body Content & Structure | ~40% |
| Acknowledgements & Conflicts | ~50% |
| Bibliography | ~65% |

### **Overall File Difference: ~62%**

> **Summary:** The Tool-generated XML has severe metadata errors — it identifies the article as belonging to journal ANTHRO with a completely wrong DOI, PII, and French language tag. The document structure is significantly altered: floats removed, author/affiliation data flattened into plain paragraphs, annotations treated as separate references (inflating ref count from 46→56), and systematic US→UK spelling changes applied in the wrong direction. Body content text is mostly preserved but with formatting, hyphenation, and abbreviation differences throughout.
