# AP_20250107 — CE (DOCX) Comparison Report

**Article:** "Cellulose-based metal–semiconductor field-effect transistors for paper electronics"  
**Client:** The European Physical Journal Applied Physics (EDP Sciences)  
**Files:** `AP_20250107_CE_Expected.docx` (109 paragraphs) vs `AP_20250107_CE_Tool-generated.docx` (119 paragraphs)

---

## Section-wise Comparison

| # | Section | % Difference | Key Issue |
|---|---------|:---:|---|
| 1 | Title | 10% | En-dash missing in Expected: "metalsemiconductor" |
| 2 | Authors & Affiliations | 15% | Postal codes dropped in Tool; "Dep" vs "Dep." |
| 3 | Keywords | 20% | Tool prepends `"Key words;"` as spurious label |
| 4 | Abstract | 15% | Both have errors; different dropped content |
| 5 | Body: Introduction | 3% | Virtually identical |
| 6 | Body: Methods | 15% | **Numeric values dropped in Tool** (3.0%, 6-18) |
| 7 | Body: Results 3.1–3.2 | 20% | **Table data bleeds into text** in Tool; values dropped |
| 8 | Body: Results 3.3–3.4 | 15% | Typos in both; **critical value error in Tool** |
| 9 | Body: Discussion | 15% | Tool garbles "nanoelectromechanical system" |
| 10 | Body: Conclusions | 0% | Identical |
| 11 | Back Matter | 20% | Tool merges Funding into Ack; adds correspondence |
| 12 | References | 55% | **Tool duplicates all 36 refs** (72 entries); some data loss |

---

## Critical Data Errors

### Values Dropped/Changed in Tool-Generated

| Location | Expected | Tool-generated | Severity |
|----------|----------|---------------|:--------:|
| Abstract: on/off ratio | `1825` | **`1,825`** (comma = ambiguous) | 🟡 |
| Abstract: "comparison" | `omparison` (typo in Expected) | `Comparison` (capitalized) | 🟡 |
| Methods 2.1: mass concentration | `3.0%` | *(dropped)* ❌ | 🔴 |
| Methods 2.1: water content | `6-18 wt%` | `░wt%` (numbers dropped) ❌ | 🔴 |
| Results 3.2: carrier density | `4 to 7` | *(dropped — just spaces)* ❌ | 🔴 |
| Results 3.4: on/off ratio | `1825` | **`5`** ❌ | 🔴 |
| Results 3.4: resistivity | `10⁻³` | **`10³`** (minus sign dropped) ❌ | 🔴 |
| Results 3.4: on/off range | `2 × 10⁰–10⁷` | `2░×░10°-10⁷` (degree symbol) | 🟡 |
| Discussion: NEMS | `nanoelectromechanical system` | **`anolectroechanical ystem`** ❌ | 🔴 |

### Values Dropped/Errors in Expected

| Location | Tool-generated | Expected | Severity |
|----------|---------------|----------|:--------:|
| Abstract: "In comparison" | `In Comparison` | **`In omparison`** (2 words dropped) ❌ | 🔴 |
| Abstract: `×` symbol | `×` | *(spaces only — symbol dropped)* ❌ | 🟡 |
| Abstract: π–extended | `π–extended` | **`πextended`** (dash dropped) | 🟡 |
| Section 3.2: "analyze" | `analize` | **`analze`** (worse typo) ❌ | 🟡 |
| Section 3.2: "in the order" | `on the order` | `(space) the order` ("in" dropped) | 🟡 |
| Discussion: NEMS | `Nano Electro Mechanical System` | `anolectroechanical ystem` (garbled) ❌ | 🔴 |
| Ref 21 title | Full title preserved | **Truncated**: `π-lectron elocalization...` ❌ | 🔴 |

---

## Detailed Section Analysis

### Title

| Expected | Tool-generated |
|----------|---------------|
| `Cellulose-based metalsemiconductor field-effect transistors…` | `Cellulose-based metal-semiconductor field-effect transistors…` |

- Expected drops the en-dash: "metal**semiconductor**" (merged)
- Tool preserves hyphen correctly: "metal**-**semiconductor"

### Authors & Affiliations

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Postal codes | `Sendai 980-8579` / `Hiroshima 739-0046` | **Dropped** (just `Sendai,` / `Hiroshima, ,`) |
| Dept abbreviation | `Dep of Materials` | `Dep. of Materials` |
| Country punctuation | `Japan.` / `Japan` | `Japan.` / `Japan` |

### Keywords

| Expected | Tool-generated |
|----------|---------------|
| `Key words: metal–semiconductor field-effect transistors / cellulose / …` | `Keywords: Key words; metal-semiconductor field-effect transistors / …` |

Tool adds spurious `"Key words;"` after `"Keywords:"` label.

### Acknowledgements & Back Matter

| Expected | Tool-generated |
|----------|---------------|
| Separate **Funding** section (NEDO) | **Merged** into Acknowledgments |
| Separate **Acknowledgment** (Editage) | Combined: Funding + Editage in one block |
| NEDO number: `23200255-0` | *(number dropped — just comma)* ❌ |
| Data availability | Standard text | Adds: `"Correspondence should be addressed to M. F. (mikio.fukuhara.b2@tohoku.ac.jp)."` |
| Section label | `Acknowledgment` (singular) | `Acknowledgments` (plural) |

### Table Data Bleeding Into Text (Tool)

Tool-generated has table column headers/data leaking into paragraph text:
- `"Fiber width (nm)The average diameter…"` — Table 1 header merged with paragraph
- `"presented inKenaf Table 2"` — Table 2 data merged with paragraph
- `"critical parameter  MESFET.for the non-volatile"` — Figure caption text merged
- `"characteristics of the MESFET.First, we calculated"` — Caption merged with body

---

## References

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Total entries | 36 | **72** (each ref listed twice) |
| Format | Numbered: `1.` through `36.` | Paired: `1.` + `[1]` for each |
| Refs 8, 11, 15 | **Empty** (just number, no content) | Full content present |
| Ref 3 title | `n-ype semiconductor` (typo) | `n-type semiconductor` (correct for [3]) |
| Ref 7 (Expected) | "C=O bonds" preserved | First copy: "with**bonds**" (C=O dropped) |
| Ref 10 (Expected) | `https://nanohub.org…` only | `M. Lundstrom, Physics of nanoscale MOSFET` (more info) |
| Ref 18 (Tool) | Full text with date | Truncated at `"11th"` (date cut off) |
| Ref 21 (Expected) | Title garbled: `π-lectron elocalization in uinoid-ased…` | Title correct in Tool |

### Empty References in Expected (content lost)

| Ref # | Status |
|-------|--------|
| 8 | Empty (S.M. Sze book — missing) |
| 11 | Empty (von Hassel — missing) |
| 15 | Empty (Britannica — missing) |
| 18 | Empty (Samoto — missing) |

These 4 references have **no content** in Expected but are present in Tool.

---

## Shared Typos (Present in Both Files)

| Typo | Correct | Location |
|------|---------|----------|
| `stablizing` | stabilizing | Section 3.4 |
| `This differen` / `This different` | This difference | Section 3.4 |
| `the an on/off ratio` | the on/off ratio | Section 3.4 (Tool) |
| `analize` / `analze` | analyze | Section 3.2 |
| `Figure1a` | Figure 1a | Section 3.3 (no space) |
| `Jone Wiley` | John Wiley | Ref 8 |

---

## Added / Removed / Modified Elements

### Added in Tool (not in Expected)

- `"Key words;"` spurious label in keywords
- Correspondence info in Data Availability section
- NEDO funding merged into Acknowledgments
- Duplicate `[n]` entries for all 36 references
- Table header text bleeding into paragraphs

### Removed from Tool (present in Expected)

- Postal codes (`980-8579`, `739-0046`)
- `3.0%` mass concentration value
- `6-18` wt% range
- `4 to 7` orders of magnitude
- NEDO number `23200255-0`
- Separate Funding section
- On/off ratio: `1825` → `5` (catastrophic)
- Negative exponent sign: `10⁻³` → `10³`

### Modified in Tool

| Element | Expected → Tool |
|---------|----------------|
| On/off ratio (abstract) | `1825` → `1,825` |
| On/off ratio (sec 3.4) | `1825` → `5` ❌ |
| Resistivity exponent | `10⁻³` → `10³` ❌ |
| Keywords label | `Key words:` → `Keywords: Key words;` |
| Acknowledgment | Singular → Plural + merged |
| "nanoelectromechanical" | Garbled in Expected → `Nano Electro Mechanical System` in Tool |
| Sec 3.1 heading | `2.2` (omitted in Expected) | `ESR and Hall measurements` (no number) |

---

## Overall Percentage Difference: ~30%

| Metric | Assessment |
|--------|-----------|
| Content preservation | ~85% (body text largely intact) |
| Structure preservation | ~75% (section structure similar) |
| Data integrity | ~70% (**critical numeric values lost/changed in both**) |
| References | ~45% (all present but duplicated in Tool; 4 empty in Expected) |
| Severity | 🟡 **Moderate** (with critical data errors) |

---

## Summary

Both files exhibit **content errors**, but of different types:

- **Expected** drops content: "In comparison" → "In omparison", `×` symbols disappear, ref 21 title garbled, 4 references empty, "nanoelectromechanical" garbled
- **Tool** drops numeric data: `3.0%`, `6-18`, `4 to 7`, NEDO number, **on/off ratio 1825→5**, **resistivity 10⁻³→10³**, postal codes; also duplicates all references (72 entries)

The most critical Tool error is the on/off ratio changing from **1.825** (or 1825) to **5** in section 3.4 — a complete data corruption that would alter the scientific conclusions.
