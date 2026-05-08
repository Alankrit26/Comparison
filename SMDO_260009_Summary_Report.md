# SMDO_260009 — XML Comparison Report

**Article:** "Engineering-objective-driven optimization modeling and decision analysis of cable force adjustment"  
**Files:** `SMDO_260009_Expected.xml` vs `SMDO_260009_Tool-generated.xml`

---

## Section-wise Comparison

| # | Section | % Difference | Key Issue |
|---|---------|:---:|---|
| 1 | XML Declaration & DTD | 100% | **Wrong DTD** (Elsevier art560 vs EDP JATS) |
| 2 | Root `<article>` attributes | 80% | Wrong language (`fr`), wrong version (`5.6`), extra attributes |
| 3 | Journal Metadata | 100% | **Wrong journal** (ANTHRO vs smdo), wrong identifiers |
| 4 | Article Metadata | 0% | Identical (title, authors, affiliations, abstract, keywords) |
| 5 | Front Matter Structure | 70% | `<head>` vs `<front>`, abstract in wrong element |
| 6 | Body — Section Structure | 60% | `<ce:section>` vs `<sec>`, no section labels/numbering |
| 7 | Body — Section Titles | 40% | ~15 headings garbled (first-letter truncation) |
| 8 | Body — Paragraphs/Text | 5% | Text content largely identical |
| 9 | Equations | 70% | `<ce:formula>` with local SVG paths vs `<disp-formula>` with MathML |
| 10 | Inline Math | 80% | `<inline-graphic>` with local paths vs `<inline-formula>` with MathML |
| 11 | Cross-references | 50% | `<ce:cross-refs>` vs `<xref>` — same content, different markup |
| 12 | Figures | 90% | No `<fig>` elements; images as `<ce:figure>` with entity reference |
| 13 | Tables | 40% | Same data, but garbled headers + content misplaced into `<ce:legend>` |
| 14 | Back Matter / Acknowledgments | 50% | Structure differs but content same |
| 15 | References | 60% | `<ce:bibliography>` with missing authors vs proper JATS `<ref-list>` |

---

## 1. XML Declaration & Document Type Definition

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| DTD | `"-//EDP//DTD EDP Publishing JATS v1.0 20130606//EN" "JATS-edppublishing1.dtd"` | `"-//ES//DTD journal article DTD version 5.6.0//EN//XML" "art560.dtd"` ❌ |
| Standard | JATS (Journal Article Tag Suite) | Elsevier proprietary DTD ❌ |
| Entity declarations | None | `<!ENTITY fx1 SYSTEM "fx1" NDATA IMAGE>` ❌ |

**Impact:** 🔴 **Critical** — The entire document uses the wrong DTD/schema. The Tool-generated file uses Elsevier's proprietary `art560.dtd` instead of EDP Sciences' JATS-based DTD. This makes the XML structurally incompatible with the target system.

---

## 2. Root Element Attributes

| Attribute | Expected | Tool-generated |
|-----------|----------|---------------|
| `xml:lang` | `en` | `fr` ❌ |
| `dtd-version` / `version` | `dtd-version="1.0"` | `version="5.6"` ❌ |
| `article-type` | `research-article` | *(missing)* ❌ |
| `docsubtype` | *(not present)* | `fla` ❌ |
| Namespaces | `xmlns:mml`, `xmlns:xlink`, `xmlns:xsi` | *(implicit from DTD)* |

---

## 3. Journal Metadata

| Element | Expected | Tool-generated |
|---------|----------|---------------|
| Journal ID | `<journal-id>smdo</journal-id>` | `<jid>ANTHRO</jid>` ❌ |
| Journal Title | `International Journal for Simulation and Multidisciplinary Design Optimization` | *(not present — only in body paragraph)* ❌ |
| Abbreviated Title | `Int. J. Simul. Multidisci. Des. Optim.` | *(missing)* ❌ |
| ISSN | `1779-6288` (epub) | *(missing)* ❌ |
| Publisher | `EDP Sciences` | *(missing)* ❌ |
| Article ID (DOI) | `*` (placeholder) | `10.1016/j.anthro.2025.103410` ❌ (Elsevier DOI) |
| PII | *(not present)* | `S0003-5521(25)00061-5` ❌ |
| Article Number | *(not present)* | `103410` ❌ |
| Aid | *(not present)* | `103410` ❌ |

**Impact:** 🔴 **Critical** — Wrong journal entirely. Tool outputs metadata for an Elsevier journal (L'Anthropologie, ISSN matching "ANTHRO") instead of IJSMDO (EDP Sciences).

---

## 4. Article Metadata (Content)

| Element | Expected | Tool-generated | Match |
|---------|----------|---------------|:-----:|
| Title | ✅ Present | ✅ Present (in `<ce:bold>` para) | ≈ |
| Authors (4) | ✅ Structured `<contrib>` | ✅ In `<ce:para>` (unstructured) | ~60% |
| Affiliations | ✅ Structured `<aff>` | ✅ In `<ce:para>` (unstructured) | ~60% |
| Abstract text | ✅ in `<abstract><p>` | ✅ in `<ce:section-title>` ❌ (wrong element) | Text same |
| Keywords | ✅ `<kwd-group>` with 4 `<kwd>` | ✅ `<ce:keywords>` with single `<ce:text>` | Text same |
| Counts | ✅ `fig-count=14, table-count=7, eq-count=24, ref-count=22, page-count=34` | *(missing)* ❌ | — |
| Copyright/License | ✅ CC-BY 4.0 | `<ce:copyright type="unknown" year="2026"/>` ❌ | — |
| Pub date | `<year>2025</year>` | `<ce:date-accepted day="23" month="5" year="2025">` (different semantics) | — |
| Custom metadata | ✅ idline, cover_date, first/last year | *(missing)* ❌ | — |

---

## 5. Document Structure

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Top-level | `<front>` / `<body>` / `<back>` (implicit) | `<head>` / `<body>` ❌ |
| Sections | `<sec id="S1">` with `<label>` + `<title>` | `<ce:section id="sec0005">` with `<ce:section-title>` ❌ |
| Section numbering | `<label>1.</label>`, `<label>2.1.</label>` etc. | **No labels** — numbering absent ❌ |
| Section roles | `sec-type="intro"` | `role="introduction"` |
| Paragraphs | `<p>` | `<ce:para>` |
| Bibliography | `<ref-list>` (JATS) expected | `<ce:bibliography>` (Elsevier) ❌ |
| Acknowledgments | Back matter section | `<ce:acknowledgment>` ❌ |

---

## 6. Section Titles — Garbled Text in Tool

The Tool-generated file has systematic first-letter truncation in ~15 section titles:

| Tool (garbled) | Expected (correct) |
|----------------|-------------------|
| `Unified odeling ramework ased on the nfluence atrix` | `Unified modeling framework based on the influence matrix` |
| `Definition of ecision ariables and esponse pace` | `Definition of decision variables and response space` |
| `Accuracy-riented ontinuous ptimization odel` | `Accuracy-oriented continuous optimization model` |
| `Objective unction efinition` | `Objective function definition` |
| `Constraints and easible egion` | `Constraints and feasible region` |
| `Efficiency-riented iscrete ptimization odel` | `Efficiency-oriented discrete optimization model` |
| `Relationship etween the wo ptimization odels` | `Relationship between the two optimization models` |
| `Case tudies and omparative nalysis` | `Case studies and comparative analysis` |
| `Case etup and nalytical ramework` | `Case setup and analytical framework` |
| `Case I: ccuracy-riented able orce djustment` | `Case I: accuracy-oriented cable force adjustment` |
| `Engineering ackground` | `Engineering background` |
| `Case II: fficiency-riented able orce djustment` | `Case II: Efficiency-oriented cable force adjustment` |
| `Discrete ptimization esults` | `Discrete optimization results` |

**Also garbled in body text paragraphs** (~10 occurrences of model names):
- `ccuracy-riented ontinuous ptimization odel` → should be full names

---

## 7. Equations

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Element | `<disp-formula id="FD1"><label>(1)</label><alternatives>` | `<ce:formula id="eq0005">` |
| MathML | Full MathML in `<mml:math display="block">` | Mixed: some `<mml:math altimg="si1.svg">`, some `<graphic>` only |
| Fallback images | `xlink:href="smdo260009-eq1.png"` (relative) | `xlink:href="D:\Deepak\...\image2.svg"` ❌ (absolute local path) |
| Inline math | `<inline-formula><alternatives><mml:math>...</mml:math><inline-graphic>` | `<inline-graphic xlink:href="D:\Deepak\...\imageN.svg"/>` ❌ |
| Equation count | 24 equations (all have MathML + PNG fallback) | 24 equations (partial MathML, local SVG paths) |
| Labels | All labeled `(1)` through `(23)` | Same numbering ✅ |

**Impact:** 🔴 **Critical** — Tool uses absolute Windows file paths (`D:\Deepak\New_version_of_AS_and_CE\...`) that won't resolve in production. Expected uses proper relative filenames.

---

## 8. Figures

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Figure elements | `<fig id="F1">` with proper structure | No `<fig>` elements ❌ |
| Figure references | `<xref ref-type="fig" rid="F1">Fig. 1</xref>` | `<ce:bold>Fig. 1</ce:bold>` in text ❌ |
| Figure graphics | Referenced via proper `<graphic>` | Single entity `fx1` reference + local path images |
| Figure captions | Proper `<caption><p>` expected | Plain text in `<ce:para>` ❌ |
| Figure count | 14 (declared in metadata) | Same 14 referenced in text |
| Word remnants | None | `<w:p xmlns:w="http://schemas.openxmlformats.org/wordprocessingml/2006/main">` ❌ |

---

## 9. Tables

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Table element | `<table-wrap>` (JATS) expected | `<ce:table>` (Elsevier) |
| Table model | OASIS/CALS `<tgroup>` | Same OASIS/CALS model ✅ |
| Table data | All 7 tables with correct numeric data | Same data ✅ |
| Table headers | Correct: "Measured Cable Force", "Theoretical Cable Force" | Garbled: "Measured able orce", "Theoretical able orce" ❌ |
| Content placement | Body text following tables | **Body text placed inside `<ce:legend>`** ❌ |

**Structural Error:** In the Tool-generated file, entire subsections of content (including headings "3.2.3. Optimization Results and Analysis", full optimization formulations, and discussion paragraphs) are incorrectly placed inside `<ce:legend>` elements of tables. This represents a severe structural misplacement of ~30% of the body content.

---

## 10. Cross-References

| Type | Expected | Tool-generated |
|------|----------|---------------|
| Bibliographic | `<xref ref-type="bibr" rid="R1">1</xref>` | `<ce:cross-refs refid="bib0005">[1]</ce:cross-refs>` |
| Figure | `<xref ref-type="fig" rid="F1">Fig. 1</xref>` | Plain text (`Fig 1`) in `<ce:para>` ❌ |
| Equation | `<xref ref-type="disp-formula" rid="FD1">(1)</xref>` | `Eq(1)` as plain text ❌ |
| Section | `<xref ref-type="sec" rid="S2">Section 2</xref>` | Plain text ❌ |
| Footnote | `<xref ref-type="corresp" rid="FN1">*</xref>` | `<ce:cross-ref refid="fn0005">*</ce:cross-ref>` |

---

## 11. References

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Container | `<ref-list>` (JATS back matter) | `<ce:bibliography>` (Elsevier) |
| Reference structure | `<ref><element-citation>` or `<mixed-citation>` | `<ce:bib-reference><sb:reference>` |
| Author names | **Most missing** — only commas before titles | **Most missing** — same garbling pattern |
| Count | 22 references | 22 references ✅ |
| Source text | Present in `<ce:source-text>` | Same ✅ |
| Structured data | Partial (volume, pages, date extracted) | Same partial extraction |

Both files share the same reference parsing failures — most author names are missing or misplaced. However, the XML structure wrapping them is completely different.

---

## 12. Author Contribution Statement

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Location | `<ce:section id="sec0120">` | Same location in body |
| Content | Garbled — category labels truncated: `ethodology`, missing "software", "validation", etc. | **Same garbled content** ❌ |

Both files have identical garbled author contributions — this error is shared.

---

## 13. Back Matter

| Element | Expected | Tool-generated |
|---------|----------|---------------|
| Funding section | `<sec role="funding">` within acknowledgment | Same in `<ce:acknowledgment>` |
| Conflicts section | `<sec role="conflict-of-interest">` | Same in `<ce:acknowledgment>` |
| Data availability | `<ce:section id="sec0115">` in body | Same ✅ |

---

## Added / Removed / Modified Elements

### Present in Tool but NOT in Expected

| Element | Impact |
|---------|--------|
| `<item-info>` block with `<jid>ANTHRO</jid>`, `<aid>`, `<ce:pii>`, `<ce:doi>` | 🔴 Wrong journal metadata |
| `<!ENTITY fx1>` declaration | 🟡 Extra entity for figure |
| `<ce:figure>` with entity link to `fx1` | 🟡 Spurious figure |
| `docsubtype="fla"` attribute | 🟡 Elsevier-specific |
| `<w:p>` Word namespace element in footnote | 🔴 Processing artifact |
| Absolute file paths (`D:\Deepak\...`) in 40+ graphic references | 🔴 Non-portable |
| `<ce:date-accepted day="23" month="5" year="2025">` | 🟡 Different date semantics |

### Present in Expected but NOT in Tool

| Element | Impact |
|---------|--------|
| `<journal-meta>` block (title, ISSN, publisher) | 🔴 Missing journal identity |
| `<article-categories>` with "Research Article" | 🟡 Missing classification |
| Section `<label>` elements (1., 2.1., 2.3.1., etc.) | 🔴 No section numbering |
| `<counts>` element (fig/table/eq/ref/page counts) | 🟡 Missing metadata |
| `<custom-meta-group>` (idline, cover_date) | 🟡 Missing production metadata |
| `<permissions>` with CC-BY license text | 🔴 Missing license |
| Proper `<inline-formula>` with MathML alternatives | 🔴 Inline math structure lost |
| `<xref>` cross-references to figures, equations, sections | 🔴 Cross-linking lost |
| Proper structured `<contrib>` author elements | 🟡 Authors as plain text |
| `<kwd>` individual keyword elements | 🟡 Keywords merged into one |

### Modified (same content, different structure)

| Aspect | Expected → Tool |
|--------|----------------|
| Sections | `<sec id="S1"><label>1.</label><title>` → `<ce:section id="sec0005"><ce:section-title>` |
| Paragraphs | `<p>` → `<ce:para id="par0005">` |
| Citations | `<xref ref-type="bibr" rid="R1">1</xref>` → `<ce:cross-refs refid="bib0005">[1–5]</ce:cross-refs>` |
| Display equations | `<disp-formula><alternatives><mml:math>` → `<ce:formula><graphic>` |
| Bold text | `<bold>` → `<ce:bold>` |
| Italic text | `<italic>` → `<ce:italic>` |
| Superscript | `<sup>` → `<ce:sup>` |

---

## Structural Integrity Issues in Tool-Generated File

### 1. Content Misplaced in Table Legends (~30% of body)

Large portions of the article body (including subsection headings, optimization formulations, constraints, analysis text) are incorrectly placed inside `<ce:legend>` elements attached to tables. Affected content:

- Section 3.2.2 (Influence Matrix construction + Optimization formulation) → inside Table 2's `<ce:legend>`
- Section 3.2.3 (Optimization Results and Analysis) → inside Table 3's `<ce:legend>`
- Section 3.3.2 (Model Setup — both continuous and discrete formulations) → inside Table 5's `<ce:legend>`
- Section 3.3.3 (SQP and ILP results analysis) → inside Tables 6 and 7's `<ce:legend>`

### 2. Abstract in Wrong XML Element

Abstract text is placed inside `<ce:section-title>` instead of a proper abstract body element — semantically incorrect.

### 3. No `<tail>` / Back Matter Separation

The Tool file has no clear separation between body content and back matter (references, acknowledgments are loosely placed).

---

## Overall Percentage Difference: ~65%

| Category | Weight | Difference | Contribution |
|----------|:------:|:----------:|:------------:|
| DTD/Schema | 15% | 100% | 15% |
| Journal metadata | 10% | 100% | 10% |
| Document structure | 15% | 70% | 10.5% |
| Section titles (garbling) | 5% | 40% | 2% |
| Text content | 20% | 5% | 1% |
| Equations/Math | 10% | 70% | 7% |
| Figures | 5% | 90% | 4.5% |
| Tables (structure) | 5% | 40% | 2% |
| Cross-references | 5% | 50% | 2.5% |
| References | 5% | 60% | 3% |
| Back matter | 5% | 50% | 2.5% |
| **Total** | **100%** | | **~60%** |

---

## Summary

| Aspect | Severity | Description |
|--------|:--------:|-------------|
| **Wrong DTD** | 🔴 Critical | Elsevier art560 instead of EDP JATS — entire XML schema mismatch |
| **Wrong journal** | 🔴 Critical | ANTHRO (L'Anthropologie) instead of smdo (IJSMDO) |
| **Wrong language** | 🔴 Critical | `xml:lang="fr"` instead of `"en"` |
| **Local file paths** | 🔴 Critical | 40+ references to `D:\Deepak\...` — non-portable |
| **Content in table legends** | 🔴 Critical | ~30% of body text structurally misplaced |
| **No section numbering** | 🟠 Major | All `<label>` elements missing |
| **Garbled headings** | 🟠 Major | ~15 section titles have first-letter truncation |
| **Missing license/permissions** | 🟠 Major | CC-BY license absent |
| **No figure elements** | 🟠 Major | All 14 figures lack proper `<fig>` markup |
| **Word namespace remnants** | 🟡 Minor | `<w:p>` element in footnote |
| **Text content** | ✅ Good | Body paragraph text ~95% identical |
| **Table data** | ✅ Good | All numeric data preserved correctly |

The Tool-generated XML uses a completely wrong DTD (Elsevier instead of EDP/JATS), wrong journal identity, wrong language attribute, and has severe structural issues including content misplacement into table legends and absolute local file paths. While the text content is largely preserved (~95%), the XML structure is fundamentally incompatible with the target publishing system. This file would require complete re-structuring to be usable.
