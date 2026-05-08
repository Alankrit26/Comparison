# RADIOPRO_20260017 — CE (DOCX) Comparison Report

**Article:** "Preliminary Assessment of Radiation Dose Levels and Potential Health Risks in Thermal Spa Environments"  
**Client:** Radioprotection (EDP Sciences)  
**Files:** `RADIOPRO_20260017_CE_Expected.docx` (115 paragraphs) vs `RADIOPRO_20260017_CE_Tool-generated.docx` (148 paragraphs)

---

## Section-wise Comparison

| # | Section | % Difference | Key Issue |
|---|---------|:---:|---|
| 1 | Title | 40% | Expected garbles title (first letters dropped from 8 words) |
| 2 | Authors & Affiliations | 20% | Expected drops first names; Tool adds caps/parentheses |
| 3 | Keywords | 25% | Expected drops first letters; Tool uses semicolons |
| 4 | Abstract | 15% | **Tool drops "H2" entirely**; Expected drops "/" in units |
| 5 | Introduction | 10% | Expected drops "et al." and °C; Tool drops "H2" |
| 6 | Materials & Methods | 15% | Expected drops "10" in "10 h"; Tool drops model "44-38" & H2 |
| 7 | Results & Discussion | 25% | **Tool drops H2 + numeric ranges**; Expected garbles headings |
| 8 | Risk Assessment | 15% | **Tool: LCC formula 10⁶ instead of 10⁻⁶** (critical) |
| 9 | Conclusion | 5% | Nearly identical |
| 10 | References | 55% | **Tool duplicates all ~37 refs** (~74 entries); some journal names dropped |

---

## Critical Data Errors

### Tool-Generated — "H2" Dropped Throughout

Every instance of the facility identifier **"H2"** is replaced by empty space or removed. The entire paper compares two spas (H1 and H2), making this a **catastrophic systemic error**.

| Location | Expected | Tool-generated |
|----------|----------|---------------|
| Abstract | `H1 and H2` | `H1 and .` ❌ |
| Introduction | `Hammam H1 and H2` | `Hammam H1 and` ❌ |
| Methods | `H1 and H2` | `H1 and` ❌ |
| Results (all sections) | `H2` referenced 15+ times | All instances → empty/space ❌ |
| Tables/Figures references | `H2` | *(dropped)* ❌ |

### Numeric Values Dropped/Corrupted in Tool

| Location | Expected | Tool-generated | Severity |
|----------|----------|---------------|:--------:|
| Results: dose range H1 | `1.2 to 2.22 × 10⁻⁴ mSv/h` | `× 10⁻⁴ mSv/h` (numbers dropped) ❌ | 🔴 |
| Results: dose range unvent. | `1.75 to 3.18` | *(dropped — just spaces)* ❌ | 🔴 |
| LCC formula | `18×10⁻⁶` | **`18░×░10⁶`** (missing minus = 10¹² error) ❌ | 🔴 |
| Detector model | `Model 44-38` | `Model ` (empty) ❌ | 🔴 |
| Possessive | `H1's hall` | `Hs hall` ❌ | 🟡 |
| Grammar | `Both use` | `Both uses` ❌ | 🟡 |
| Moroccan dose | `5.16 ⁻¹` (garbled in Expected) | `5.16 mSv y⁻¹` (correct) | ✅ Tool better |

### Errors in Expected (Not in Tool)

| Location | Expected | Tool-generated | Severity |
|----------|----------|---------------|:--------:|
| Title | `Preliminary of adiation ose evels and otential ealth isks in hermal pa nvironments` | Correct ❌ | 🔴 |
| Authors | `Bellil 1, 2, Boukhenfouf1` (no first names) | `BELLIL Wafa 1, 2, BOUKHENFOUF Wassila1` | 🔴 |
| University | `Ferhat A University` | `Ferhat ABBAS University` | 🔴 |
| Keywords | `adon...hermal spa...bsorbed dose` (first letters dropped) | `Radon; Thermal spa; Absorbed dose` | 🔴 |
| Section heading | `Indoor adon ose ate easurements` | `Indoor Radon Dose Rate Measurements` | 🔴 |
| Section heading | `Study rea` / `Measurement nstrumentation` | `Study Area` / `Measurement Instrumentation` | 🔴 |
| Units throughout | `mSvh`, `mSvy` (no slash) | `mSv/h`, `mSv/y` (correct) | 🟡 |
| Exposure time | `h daily exposure` (10 dropped) | `10░h daily exposure` | 🟡 |
| All citations | `Chenaker , 2017` (missing "et al.") | `Chenaker et al., 2017` | 🟡 |
| Dose ranges | `0.150.27 mSvy` (no dash) | `0.15–0.27 mSv/y` | 🟡 |
| ELCR expansion | `Excess (ELCR)` | `Excess Lifetime Cancer Risk (ELCR)` | 🟡 |
| Ref: Abd Ulshaheed | `xcess ifetime ancer isk...elected oil amples from the ity` | Full text correct | 🔴 |
| Ref: ICRP 1991 | `International  on Radiological Protection` | `International Commssion on Radiological Protection` | 🟡 |

---

## Detailed Section Analysis

### Title

| Expected | Tool-generated |
|----------|---------------|
| `Preliminary of adiation ose evels and otential ealth isks in hermal pa nvironments` | `Preliminary Assessment of Radiation Dose Levels and Potential Health Risks in Thermal Spa Environments` |

Expected systematically drops the first 1–3 characters of capitalized words: "Assessment" → missing, "Radiation" → "adiation", "Dose" → "ose", "Levels" → "evels", etc.

### Authors & Affiliations

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Author names | `Bellil 1, 2, Boukhenfouf1` | `BELLIL Wafa 1, 2, BOUKHENFOUF Wassila1` |
| First names | Missing | Present (Wafa, Wassila) |
| University | `Ferhat A University` | `Ferhat ABBAS University` |
| Country (affil. 2) | `Blida Algeria` | `Blida (Algeria)` |
| Email | `bellil.wafa@gmail.com` | `*bellil.wafa@gmail.com.` (extra period) |

### Keywords Format

| Expected | Tool-generated |
|----------|---------------|
| `adon LUDLUM detector hermal spa bsorbed dose health risk.` | `Radon; LUDLUM detector; Thermal spa; Absorbed dose; health risk.` |

Expected drops initial capital letters. Tool uses proper semicolons and capitalization.

### Results: Dose Rate Ranges

| Context | Expected | Tool-generated |
|---------|----------|---------------|
| H1 ventilated empty | `1.2 to 2.22 × 10⁻⁴ mSvh` | `× 10⁻⁴ mSv/h` (values dropped) |
| H1 unventilated filled | `1.75 to 3.18 mSv` (truncated) | `× 10⁻⁴ mSv/h` (values dropped) |

Both files have issues here: Expected drops the unit denominator; Tool drops the numeric range values entirely.

### LCC Formula — Critical Sign Error

| File | Formula |
|------|---------|
| Expected | `LCC = 18×10-6 × EInh` ✅ |
| Tool | `LCC░=░18░×░10⁶ × E Inh` ❌ (missing minus sign — 10⁶ vs 10⁻⁶) |

This represents a **12-order-of-magnitude error** that would make all LCC calculations invalid if the formula were used.

---

## References

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Total entries | ~37 | **~74** (each ref listed twice) |
| Format | Author-date: `Author, Year. Title...` | Paired: citation-key header + full entry |
| "et al." | Mostly omitted (just commas) | Present in most entries |
| Journal names | Some dropped in Expected | Some dropped in first copy of Tool pairs |
| Reference ordering | Alphabetical | Alphabetical (doubled) |

**Tool Reference Duplication Pattern:**
Each reference appears as:
1. `AuthorKey, YearAuthor, A., et al. (Year). Title. Journal...` (citation-key + partial)
2. `Author, A., et al. (Year). Title. Journal...` (full entry)

Some first copies drop journal names (e.g., Boukhenfouf 2019 first copy has no journal; second copy has "Radiation Protection Dosimetry").

---

## Added / Removed / Modified Elements

### Added in Tool (not in Expected)

- Full author first names (Wafa, Wassila)
- University full name (ABBAS)
- `et al.` in all citations
- `°C` temperature symbols
- Proper `/` in units (mSv/h, mSv/y)
- `10 h` exposure duration value
- Semicolons as keyword separators
- Duplicate set of all references (~37 extra entries)
- "ELCR" full expansion text

### Removed from Tool (present in Expected)

- **"H2"** — dropped entirely from all occurrences (~20+ instances) ❌
- Numeric dose rate ranges (1.2, 2.22, 1.75, 3.18) ❌
- Detector model number "44-38" ❌
- Negative sign in LCC formula exponent ❌
- Proper possessive ("H1's" → "Hs")

### Modified in Tool

| Element | Expected → Tool |
|---------|----------------|
| Headings case | `Introduction` / `Materials and methods` | `INTRODUCTION` / `MATERIALS AND METHODS` |
| Swimming pool | `swimmingpool` (merged) | `swimming-pool` (hyphenated) |
| Citation separators | `Boukhenfouf Boucenna` | `Boukhenfouf and Boucenna` |
| ELCR formula spacing | `ELCR = Deff × 𝑅𝐹× 𝐷𝐿` | `ELCR░=░D eff × 𝑅𝐹× 𝐷𝐿` |
| Units | `mSvy`, `mSvh`, `hy` | `mSv/y`, `mSv/h`, `h/y` |
| Year abbreviation | `32 y` | `32 years` |
| Visitor dose | `0.008and 0.001 mSvy` | `0.008 mSv/y and 0.001 mSv/y` |

---

## Shared Errors (Present in Both)

| Error | Both Files |
|-------|-----------|
| "Commssion" (ICRP ref) | Missing "i" — "Commission" |
| Section heading `Health risk assessment due radon's exposure` | Missing "to" — "due to radon's exposure" |
| Paragraph spacing issues | Multiple instances |

---

## Overall Percentage Difference: ~35%

| Metric | Assessment |
|--------|-----------|
| Content preservation | ~80% (body text largely shared) |
| Structure preservation | ~70% (section structure similar; headings differ in case) |
| Data integrity (Expected) | ~65% (title/headings/keywords garbled; units missing) |
| Data integrity (Tool) | ~60% (**H2 systematically dropped; numeric values lost; formula sign error**) |
| References | ~45% (all present but duplicated in Tool) |
| Severity | 🔴 **High** — both files have critical errors |

---

## Summary

| File | Primary Error Pattern | Impact |
|------|----------------------|--------|
| **Expected** | Systematic first-letter truncation in titles/headings/keywords; "et al." dropped; unit separators "/" missing | Formatting/readability — recoverable |
| **Tool** | **"H2" identifier deleted throughout** (~20 instances); numeric ranges dropped; LCC formula sign error (10⁶ vs 10⁻⁶); references doubled | **Scientific integrity compromised** — unrecoverable without source |

The Tool-generated file's systematic deletion of "H2" makes the paper incomprehensible since the entire study is a comparison between two facilities. Combined with the LCC formula sign error (12 orders of magnitude wrong) and dropped dose rate values, the Tool output has more severe scientific errors despite having better formatting (proper headings, units, citations).
