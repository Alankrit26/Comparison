# AP_20250107 — AS (XML) Comparison Report

**Article:** "Cellulose-based metal–semiconductor field-effect transistors for paper electronics"  
**Client:** The European Physical Journal Applied Physics (EDP Sciences)  
**Files:** `AP_20250107_Expected.xml` vs `AP_20250107_Tool-generated.xml`

---

## Section-wise Comparison

| # | Section | % Difference | Key Issue |
|---|---------|:---:|---|
| 1 | Root Element & DTD | 100% | JATS (EDP) vs Elsevier `art560.dtd` |
| 2 | Journal Metadata | 100% | **`ANTHRO` instead of `epjap`; wrong DOI** |
| 3 | Article Metadata | 90% | Wrong PII, wrong copyright type, accepted date only |
| 4 | Title & Authors | 70% | Title in body as plain text; authors unstructured |
| 5 | Abstract | 40% | Content preserved; **entire body placed inside abstract** |
| 6 | Keywords | 60% | All 6 keywords merged into single `<ce:keyword>` entry |
| 7 | Body Sections | 95% | **Body text inside `<ce:abstract>`; no proper `<body>` sections** |
| 8 | Tables | 30% | Only Table 3 present in body; Tables 1 & 2 missing |
| 9 | Figures | 100% | **All 4 figures completely missing** |
| 10 | Equations | 70% | Equation split across abstract sections; MathML degraded |
| 11 | Back Matter | 80% | Merged into abstract; no separate `<ack>`, `<sec>` |
| 12 | References | 30% | All 36 present; structural parsing errors in ~8 refs |

---

## Critical Structural Issues

### 1. Wrong DTD / Schema

| Attribute | Expected | Tool-generated |
|-----------|----------|---------------|
| DTD | EDP Publishing JATS v1.0 | Elsevier `art560.dtd` |
| Root element | `<article>` (JATS) | `<article version="5.6">` (Elsevier) |
| `xml:lang` | `en` | **`fr`** ❌ |
| `docsubtype` | *(none)* | `fla` |

### 2. Wrong Journal Metadata

| Attribute | Expected | Tool-generated |
|-----------|----------|---------------|
| Journal ID | `epjap` | **`ANTHRO`** ❌ |
| Journal title | The European Physical Journal Applied Physics | *(missing)* |
| ISSN (print) | `1286-0042` | *(missing)* |
| ISSN (electronic) | `1286-0050` | *(missing)* |
| Publisher | EDP Sciences | *(missing)* |
| DOI | `*` (placeholder) | **`10.1016/j.anthro.2025.103410`** ❌ |
| PII | *(none)* | `S0003-5521(25)00061-5` ❌ |
| Article number | *(none)* | `103410` |

### 3. Body Content Inside `<ce:abstract>`

The Tool-generated file places **all body text** (Introduction through Conclusions) inside `<ce:abstract>` and `<ce:abstract-sec>` elements:

```
<ce:abstract>
  <ce:abstract-sec> ← Contains Abstract + Introduction + Methods + Results (Sec 3.1–3.3)
  <ce:abstract-sec> ← Contains Equation (1)
</ce:abstract>
<ce:abstract> ← Contains Results (Sec 3.4) + Discussion
<ce:abstract> ← Contains Conclusions
<ce:abstract> ← Contains Funding + Acknowledgements + COI + Data Availability + Author Contributions
```

**Expected structure:** Proper `<body><sec>` hierarchy with numbered sections.

### 4. Section Headings as List Items

In Tool-generated, section transitions use bullet list markup:
```xml
<ce:list><ce:list-item><ce:label>•</ce:label>
  <ce:para><ce:section-title>Introduction</ce:section-title></ce:para>
</ce:list-item></ce:list>
```
**Expected:** `<sec id="S1"><label>1</label><title>Introduction</title>`

---

## Detailed Element Comparison

### Title & Authors

| Element | Expected | Tool-generated |
|---------|----------|---------------|
| `<article-title>` | In `<front><title-group>` | **In `<body>` as `<ce:bold>` plain text** |
| `<contrib-group>` | Structured with `<name>`, `<xref>` | **Plain text in `<ce:para>`**: `Mikio Fukuhara¹*...` |
| Author affiliations | `<aff id="AFF1">` with subfields | Plain text with superscript numbers |
| Corresponding author | `<corresp>` with `<email>` | `<ce:footnote>` with `✳e-mail:` |

### Abstract Content

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Location | `<abstract xml:lang="en">` in `<front>` | `<ce:abstract id="abs0005">` in `<head>` |
| Text content | Preserved ✓ | Preserved ✓ |
| `×` symbol | `&#x00D7;` | `·` (dot instead of multiplication) ❌ |
| "1.825" value | `1.825` (decimal) | **`1,825`** (looks like 1825) ❌ |
| "comparison" | lowercase `comparison` | **`Comparison`** (capitalized) |
| Query comments | `<!--<query id="Q1">-->` | Removed |

### Keywords

| Expected | Tool-generated |
|----------|---------------|
| 6 separate `<kwd>` elements | 2 `<ce:keyword>` entries |
| `metal–semiconductor field-effect transistors` | All merged: `"metal-semiconductor field-effect transistors / cellulose / paper electronics / Schottky junction effect / Hall effect / on/off ratio"` |
| Title: "Key words" | Extra keyword: `"Key words"` as first entry ❌ |
| En-dash `–` in keyword | Hyphen `-` |

### Figures

| Element | Expected | Tool-generated |
|---------|----------|:---:|
| Fig. 1 (ESR + I-V + MESFET schematic) | `<fig id="F1">` with 3 graphic variants | ❌ Missing |
| Fig. 2 (Kenaf MESFET behaviors) | `<fig id="F2">` with 3 graphic variants | ❌ Missing |
| Fig. 3 (Broadleaf MESFET behaviors) | `<fig id="F3">` with 3 graphic variants | ❌ Missing |
| Fig. 4 (Threshold voltage) | `<fig id="F4">` with 3 graphic variants | ❌ Missing |
| Figure references in text | `<xref ref-type="fig" rid="F1">` | Plain text: `Figure 1a`, `Figure 2b` |

### Tables

| Table | Expected | Tool-generated |
|-------|----------|---------------|
| Table 1 (CNF characteristics) | `<table-wrap id="T1">` in body | ❌ **Missing** |
| Table 2 (Hall effect properties) | `<table-wrap id="T2">` in body | ❌ **Missing** |
| Table 3 (Kenaf vs GaAs vs Si) | `<table-wrap id="T3">` in body | ✓ Present in `<ce:display>` |
| Table references in text | `<xref ref-type="table" rid="T1">` | Plain text: `Table 1` |

### Equation

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Location | `<disp-formula id="FD1">` in body section | Split across `<ce:abstract-sec>` |
| Label | `(1)` inside formula | `(1)` appended after text |
| MathML | Full `<mml:math>` with `<alternatives>` + PNG | Partial `<mml:math altimg="si1.svg">` |
| Inline graphic fallback | `ap20250107-eq1` PNG | `si1.svg`, `si2.svg` (SVG refs) |
| Structure | Single formula block | **Split**: section title `gd` + equation text |

### Back Matter

| Section | Expected | Tool-generated |
|---------|----------|---------------|
| Acknowledgment | `<ack>` in `<back>` | Inside 4th `<ce:abstract>` (no tag) |
| Funding | `<sec sec-type="funding-statement">` | Merged with Acknowledgment text |
| Conflicts of Interest | `<sec sec-type="coi-statement">` | `<ce:abstract-sec role="acknowledgement">` ❌ |
| Data Availability | `<sec sec-type="data-availability">` | `<ce:abstract-sec>` |
| Author Contributions | `<sec sec-type="author-contribution">` | `<ce:abstract-sec>` |
| Supplementary Material | `<sec sec-type="supplementary-material">` with URL | `<ce:abstract-sec>` |
| Data Availability text | "...from the corresponding author upon request." | Adds: `"Correspondence should be addressed to M. F. (mikio.fukuhara.b2@tohoku.ac.jp)."` |

---

## References Comparison

All 36 references are present in both files. Key structural differences:

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Format | `<mixed-citation>` with `<string-name>` | `<sb:reference>` with `<sb:contribution>` |
| Label | `1.` (period) | `[1]` (brackets) |
| DOI links | `<ext-link ext-link-type="doi">` | `<ce:doi>` element |
| Source text | Not present | `<ce:source-text>` included |

### Reference Parsing Errors (~8)

| Ref # | Issue |
|-------|-------|
| 5 | Title and journal info missing from structured fields |
| 8 | Publisher name garbled: `"Jone Wiley"` instead of `"John Wiley"`; ISBN split: `surname="X"` |
| 9 | Authors N. Fujima unstructured: `",ᵌ N. Fujima, and"` as raw text inside `<sb:authors>` |
| 14 | Some authors unstructured: `"R. S."` + `<ce:surname>Dadler</ce:surname>`, `"C. H."` + `<ce:surname>Carter</ce:surname>` |
| 15 | Author corrupted: `given-name="Semiconductor"`, `surname="device"` + `given-name="Encyclopedia"`, `surname="Britannica"` ❌ |
| 25 | Title word parsed as author: `given-name="Organic"`, `surname="Transistors"` ❌ |
| 26 | Author `"Z. L."` incomplete (should be `Z. Liang`) |
| 29 | `C` as separate `<sb:et-al/>` instead of combining with "Ban" |

---

## Text Content Differences

| Issue | Expected | Tool-generated |
|-------|----------|---------------|
| "In comparison with" | lowercase `comparison` | **`Comparison`** (capitalized mid-sentence) |
| On/off ratio | `1.825` | **`1,825`** (comma = 1825 not 1.825) |
| `×` (multiplication) | `&#x00D7;` (×) | `·` (middle dot) in abstract |
| "defibrillation" | `defibrillation` | `defibration` |
| "normally on" | `"normally on"` (quotes) | `'normally on'` (single quotes) |
| "stabilizing" | `stabilizing` | **`stablizing`** (typo) ❌ |
| "analyze" | `analyze` | **`analize`** (typo) ❌ |
| "This difference" | `This difference` | **`This different`** (typo) ❌ |
| "MESFETs" | `cellulose MESFETs` | `cellulose MESFET` (singular) |
| "the on/off ratio" | `the on/off ratio` | `the an on/off ratio` (extra "an") ❌ |
| "329 to 344 mT" | `329 to 344 mT` | `329 to 344 m T` (space in mT) |
| "Figure 1a" | `<xref>Figure 1a</xref>` | `Figure1a` (missing space) |
| "nanoelectromechanical system" | `nanoelectromechanical system` | `Nano Electro Mechanical System` |
| `300 k` (for Si/GaAs) | `300 k` | `300ｋ` (fullwidth k: `\xff4b`) ❌ |
| `5000` (GaAs mobility) | `5000` | `5,000` (comma-formatted) |
| `~1500` (Si mobility) | `~1500` | `~1,500` |

---

## Added / Removed / Modified Elements

### Added in Tool (not in Expected)

- `<jid>ANTHRO</jid>`, `<aid>103410</aid>`
- `<ce:pii>S0003-5521(25)00061-5</ce:pii>`
- Wrong DOI: `10.1016/j.anthro.2025.103410`
- `<ce:date-accepted day="23" month="5" year="2025" role="suppressed"/>`
- `<ce:source-text>` for each reference
- `<ce:acknowledgment>` label "Acknowledgments" in body
- Correspondence info added to Data Availability section
- `<ListLine9>` / `<list-item9>` non-standard custom elements

### Removed from Tool (present in Expected)

- Journal title, abbreviation, ISSNs, publisher
- Article categories (`<subj-group>`)
- `<contrib-group>` structured author list
- `<aff>` structured affiliations
- `<author-notes>` / `<corresp>`
- `<pub-date>`, `<volume>`, `<issue>`
- `<permissions>` / `<copyright-statement>` / `<license>`
- `<counts>` (fig-count, table-count, ref-count, page-count)
- `<custom-meta-group>` (idline, cover_date, first_year, last_year)
- All 4 `<fig>` elements with `<graphic>` links
- Tables 1 and 2 (`<table-wrap id="T1">`, `<table-wrap id="T2">`)
- Proper `<body><sec>` structure (5 numbered sections + subsections)
- `<disp-formula>` as standalone element
- `<back>` sections: `<ack>`, funding, COI, data-availability, author-contribution, supplementary
- Editorial query comments (`<!--<query id="Q1">-->`, `<!--<query id="Q2">-->`)

### Modified in Tool

| Element | Change |
|---------|--------|
| DTD | JATS → Elsevier art560 |
| Language | `en` → `fr` |
| Body structure | `<sec>` hierarchy → content inside `<ce:abstract>` |
| Section transitions | Numbered `<title>` → bullet `<ce:list>` items |
| Figure/Table refs | `<xref>` cross-references → plain text |
| Equation | Single `<disp-formula>` → split across sections |
| Multiplication symbol | × → · (dot) |
| Keywords | 6 separate → 1 merged string |

---

## Overall Percentage Difference: ~65%

| Metric | Assessment |
|--------|-----------|
| Content preservation | ~85% (body text largely intact) |
| Structure preservation | ~5% (completely wrong schema) |
| Data integrity | ~80% (critical value: 1.825→1,825; typos introduced) |
| Figures | 0% preserved (all 4 missing) |
| Tables | 33% preserved (1 of 3) |
| References | ~80% (all present; ~8 parsing errors) |
| Severity | 🔴 **High** |

**Summary:** The Tool-generated file uses a completely wrong DTD (Elsevier instead of EDP/JATS), wrong journal identifier (`ANTHRO` instead of `epjap`), wrong language (`fr` instead of `en`), and places the entire article body inside `<ce:abstract>` elements. All 4 figures are missing, 2 of 3 tables are missing, and several typos are introduced (`stablizing`, `analize`, `This different`). The critical data value `1.825` is corrupted to `1,825`. Despite these structural failures, the actual text content is ~85% preserved.
