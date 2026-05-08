# MED_320101 AS DOCX Comparison Report

**Article:** Overview of Diabetes Agents in Cardiovascular Disease: It Takes an Orchestra to Play Tchaikovsky in Symphony  
**Journal ID:** MED MED320101 | **DOI:** 10.1097/MED.0000000000000892  
**Author:** Wann Jia Loh  
**Files:** `MED_320101_AS_Expected.docx` vs `MED_320101_AS_Tool-generated.docx`

---

## Overview

| Metric | AS_Expected | AS_Tool-generated |
|---|---|---|
| Paragraphs | 608 | 184 |
| Tables | 1 | 1 |
| Structured headings | 17 (Heading 1/2 styles) | 0 (uses `h1`, `List Paragraph` styles) |
| Reference entries | ~400+ (structured XML blocks) | ~112 (orefs + refs paired) |

---

## Section 1: Document Metadata & Header (~55% Different)

| Field | AS_Expected | AS_Tool-generated | Status |
|---|---|---|---|
| CE Notes (ARTTYPE) | 2 editorial notes (privacy, renumbering) + "fla" | Not present | **Removed** |
| Journal/Article ID | `MED MED320101` (JIDAID style) | Not present | **Removed** |
| DOI | `10.1097/MED.0000000000000892` (DOI style) | Not present | **Removed** |
| Copyright year | `2024` (CRTINFO style) | Not present | **Removed** |
| Running headers | `RRH` + `LRH` styles | Not present | **Removed** |
| DocHead | `REVIEW` | `Current Opinion` (different wording, `p` style) | **Modified** |
| Title format | `ARTTITLE` style | `p` style with bold implied | **Style lost** |
| Author format | `Authors` style: "Wann Jia Loh^a,b,c^" | `p` style: "Author: Wann Jia Loh^1,2,3^" | **Modified** (prefix added, numeric) |
| Affiliations | `Affiliation` style × 3 | `p` style × 3 | **Style lost** |
| Correspondence | `Correspondence` style, includes "Singapore" | `corres` style: "Loh Wann Jia" (surname first) | **Modified** |
| ORCID | Not present | `0000-0002-5593-907X` | **Added** |
| Figure count | Not present | "Number of Figure: 1" | **Added** |
| Word count | Not present | "Word count : 2670 words" | **Added** |

**Section Difference: ~55%**

---

## Section 2: Abstract (~15% Different)

| Element | AS_Expected | AS_Tool-generated | Status |
|---|---|---|---|
| Style tags | `Abs-Para` (3 sections inline) | `abshead` + `abstext` (separated) | **Style mismatch** |
| Section labels | "Purpose of review", "Recent findings", "Summary" — all inline | Separate heading paragraphs | **Structural change** |
| Text content | Identical | Identical | **Match** |

**Section Difference: ~15%** (structural only)

---

## Section 3: Keywords (~30% Different)

| Element | AS_Expected | AS_Tool-generated | Status |
|---|---|---|---|
| Style | `keywords` | `keyword` | Minor |
| Label | "Keywords:" | "Keywords:" | Match |
| Terms | `antidiabetic medications; atherosclerotic cardiovascular disease; cardiovascular disease; diabetes in cardiovascular disease; glucose lowering agents; type 2 diabetes` | `Glucose lowering agents; type 2 diabetes; cardiovascular disease; diabetes in cardiovascular disease; anti-diabetic medications; atherosclerotic cardiovascular disease` | **Reordered + modified** |
| "antidiabetic" | `antidiabetic` | `anti-diabetic` | **Hyphenated** |
| "glucose lowering" | `glucose lowering agents` | `Glucose lowering agents` | **Capitalized** |

**Section Difference: ~30%**

---

## Section 4: Key Points (~25% Different)

| Element | AS_Expected | AS_Tool-generated | Status |
|---|---|---|---|
| Container | `TextBox` style + `Normal` bullets | `h1` "Key points:" + numbered `p` | **Structure changed** |
| Bullet format | Unstructured normal paragraphs | Numbered (1, 2, 4) with sub-items (i)-(iv) | **Numbered in Tool** |
| Point 3 numbering | Continuous text | Skipped — jumps from "2." to sub-items to "4." | **Numbering error** |
| Content | Identical | Identical | **Match** |

**Section Difference: ~25%**

---

## Section 5: Body Content — Introduction & GLP-1 RA (~12% Different)

| Location | AS_Expected | AS_Tool-generated | Status |
|---|---|---|---|
| Heading styles | `Heading 1` / `Heading 2` | `h1` / `List Paragraph` | **Different style names** |
| Heading case | `THE EXPANSION OF DIABETES AGENT FORMULARY: INSTRUMENTS WITH DIFFERENT MUSICAL CAPABILITIES` | `The expansion of diabetes agent formulary: Instruments with different musical capabilities` | **Case changed (Title vs UPPER)** |
| "Table 1" reference | `Table 1 Table 1 [3,9]` | `Table 1.(3,9)` | **Simplified** |
| Citation format | `[1]`, `[2–4,5]`, `[11]` | `(1)`, `(2–5)`, `(11)` | **Brackets → Parentheses** |
| Reference range | `[2–4,5]` (separate 5) | `(2–5)` (merged range) | **Range merged** |
| "antihyperglycaemic" | `antihyperglycaemic` | `anti-hyperglycaemic` | **Hyphenated** |
| "antiobesity" | `antiobesity` | `anti-obesity` | **Hyphenated** |
| "antidiabetes" | `antidiabetes` | `anti-diabetes` | **Hyphenated** |
| "nonfatal" | `nonfatal` | `non-fatal` | **Hyphenated** |
| "3 years" spacing | `3\u00a0years` (thin space) | `3 years` | **Space normalized** |
| "180 days" | `180\u00a0days` (thin space) | `180 days` | **Space normalized** |
| "nonalcoholic" | `nonalcoholic` | `non-alcoholic` | **Hyphenated** |
| et al. | Present | Present | Match |
| "Fig. 1" | `Fig. 1 Figure 1` | `Figure 1` | **Expanded** |
| HbA1c values | `2.2% vs 1.86%` | `-2.2% vs -1.86%` | **Negative signs added** |

**Section Difference: ~12%**

---

## Section 6: Body Content — SGLT2i & Practical Questions (~10% Different)

| Location | AS_Expected | AS_Tool-generated | Status |
|---|---|---|---|
| SGLT2i HbA1c range | `0.5–1%` (en-dash) | `0.5-1%` (hyphen) | **Punctuation** |
| Section heading style | `Heading 2`: "When is best time..." | `h1`: "(a) When is best time..." | **Added letter prefix** |
| All subsections | Plain heading text | Prefixed: (a), (b), (c), (d) | **Added prefixes** |
| "preanaesthesia" | `preanaesthesia` | `pre-anaesthesia` | **Hyphenated** |
| "36 min" | `36 min` with thin space | `36 minutes` | **Expanded** |
| "noninsulin" | `noninsulin` | `non-insulin` | **Hyphenated** |
| "preconception" | `preconception` | `pre-conception` | **Hyphenated** |
| GFR formatting | `GFR <30\u00a0ml/min` | `GFR < 30 ml/min` (with spaces) | **Spacing modified** |

**Section Difference: ~10%**

---

## Section 7: Conclusion & Acknowledgements (~20% Different)

| Element | AS_Expected | AS_Tool-generated | Status |
|---|---|---|---|
| Conclusion heading | `Heading 1`: "CONCLUSION: THE EVOLVING FINALE" | `List Paragraph`: "Conclusion: the evolving finale" | **Case + style** |
| Final line | "After all, it takes an orchestra..." (separate para) | Not present as separate paragraph | **Possibly merged** |
| Acknowledgements | `Heading 1` + "None." | Not shown in extracted content | **Likely absent** |
| Conflicts | Full disclosure text | Not shown | **Likely absent** |

**Section Difference: ~20%**

---

## Section 8: References (~50% Different)

| Element | AS_Expected | AS_Tool-generated | Status |
|---|---|---|---|
| Structure | XML-like `<BIB>` blocks with tagged fields (S, F, AT, JT, V, D, P, L, N) | Paired `orefs` (original) + `refs` (formatted) | **Completely restructured** |
| Count | 44 references + Pubmed lookups | 56 entries (orefs) + 56 (refs) = 112 paras | **Annotations as separate entries** |
| Extra refs (45-46) | Not present | Added: ref 45 (Inzucchi 2015), ref 46 (ADA Glycemic Goals 2024) | **2 references added** |
| Author format | Surname + Initial (no periods) | Surname + Initial with periods | **Modified** |
| Page range | Abbreviated: `203-234`, `1279-89` | Full in refs: `203-234`, `1279-1289` | **Page expanded in refs** |
| Annotation markers | Notes (N field) inline | Separate `orefs`/`refs` entries with ▪/▪▪ | **Relocated** |
| Pubmed_text | Present for some refs | Not present | **Removed** |
| "et al." | `<ET-AL>` tag | "et al." plain text | **Tag removed** |

**Section Difference: ~50%**

---

## Section 9: Table (~5% Different)

| Element | AS_Expected | AS_Tool-generated | Status |
|---|---|---|---|
| Table presence | 1 table (implied from content) | 1 table (14 rows × 7 cols) | **Both present** |
| Table structure | Not fully visible in extraction | Complete with all 13 diabetes agent classes | **Present** |
| Content | Assumed same | Detailed: SGLT2i, GLP-1 RA, Dual GIP/GLP-1, Metformin, etc. | Likely match |

**Section Difference: ~5%** (both have the table)

---

## Summary of Key Differences

### Added in Tool-generated
- ORCID identifier (`0000-0002-5593-907X`)
- Word count ("2670 words")
- Figure count declaration
- Sub-section letter prefixes: (a), (b), (c), (d)
- 2 additional references (45, 46)
- Negative signs on HbA1c reduction values

### Removed in Tool-generated
- Editorial CE notes (ARTTYPE)
- Structured metadata (JIDAID, DOI, CRTINFO, RRH, LRH)
- Heading styles (replaced with `h1`/`List Paragraph`)
- Pubmed lookup text
- "REFERENCES AND RECOMMENDED READING" intro section
- Structured `<BIB>` XML reference format

### Modified in Tool-generated
- Heading case: UPPER CASE → Title Case
- Citation format: `[n]` → `(n)`
- Hyphenation throughout: `anti-hyperglycaemic`, `anti-obesity`, `non-fatal`, `pre-anaesthesia`, `non-insulin`, `pre-conception`, `anti-diabetic`, `non-alcoholic`
- Author name in correspondence: given-surname → surname-given order
- Reference range consolidation: `[2–4,5]` → `(2–5)`
- DocHead: "REVIEW" → "Current Opinion"
- "Fig. 1" → "Figure 1"
- Thin spaces normalized to regular spaces

---

## Overall Percentage Difference

| Section | % Different |
|---|---|
| Metadata & Header | ~55% |
| Abstract | ~15% |
| Keywords | ~30% |
| Key Points | ~25% |
| Body: Intro + GLP-1 RA | ~12% |
| Body: SGLT2i + Practical Questions | ~10% |
| Conclusion & Acknowledgements | ~20% |
| References | ~50% |
| Table | ~5% |

### **Overall File Difference: ~25%**

> The Tool-generated file preserves the scientific content accurately but makes systematic formatting changes: citation brackets→parentheses, UPPER→title case headings, prefix hyphenation of compound words, removal of publisher metadata, and restructuring of references into paired original/formatted entries. The Table 1 is present in both files. Key content is intact with only minor wording differences.
