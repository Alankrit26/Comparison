# BCF_25028_CE — Comparison Report (Expected vs Tool-Generated DOCX)

**Expected File:** `BCF_25028_CE_Expected.doc`
**Tool-Generated File:** `BCF_25028_CE_Tool-generated.docx`
**Article:** Hermansky–Pudlak syndrome — Case report, 2 authors, 2 figures, 1 table, 10 references

---

## Section-wise Comparison Summary

| # | Section | % Difference |
|---|---------|:------------:|
| 1 | Header / Metadata | **5%** |
| 2 | Running Headers | **5%** |
| 3 | Affiliations | **10%** |
| 4 | Correspondence | **30%** |
| 5 | Abstract | **3%** |
| 6 | Keywords | **15%** |
| 7 | Introduction | **8%** |
| 8 | Case Presentation | **15%** |
| 9 | Discussion | **3%** |
| 10 | Conclusion | **0%** |
| 11 | Acknowledgements | **0%** |
| 12 | References | **20%** |
| 13 | Figures | **10%** |
| 14 | Table | **5%** |
| **Overall** | | **~10%** |

---

## 1. Header / Metadata — 5% Different

| Element | Expected | Tool-Generated |
|---------|----------|----------------|
| Dates | `21-2-2025` (hyphens) | `21−2-2025` (minus sign mixed with hyphens) |
| CE notes | Not present | **Added:** 2 notes about privacy and renumbering |

- Minus sign encoding difference in dates. Two editorial notes prepended.

---

## 2. Running Headers — 5% Different

| Element | Expected | Tool-Generated |
|---------|----------|----------------|
| Right running header | `...Hermansky–Pudlak syndrome Shahbazi` (en-dash) | `...Hermansky-Pudlak syndrome...Shahbazi` (hyphen) |

- En-dash → hyphen in running header title.

---

## 3. Affiliations — 10% Different

| Affiliation | Expected | Tool-Generated |
|-------------|----------|----------------|
| a | `...Ahvaz` (ends without country) | `...Ahvaz, Iran.` (adds "Iran." with period) |
| b | Identical | Identical |

- Country "Iran" and trailing period added to affiliation (a).

---

## 4. Correspondence — 30% Different

| Element | Expected | Tool-Generated |
|---------|----------|----------------|
| Address | `POB14665-1157` | `P.O.B.14665−1157` (dots added, minus sign) |
| Phone 1 | `+98 2188601501 30` | `+02,188,601,501 30` (country code removed, commas in number) |
| Phone 2 | `+98 9123032195` | `09,123,032,195` (country code removed, commas in number) |
| Fax | `+98 9821 88601545` | `+(9821) 88,601,545` (reformatted, commas in number) |

- **Critical:** Phone numbers have commas inserted (digit grouping), making them non-functional. Country codes altered/removed.

---

## 5. Abstract — 3% Different

| Element | Expected | Tool-Generated |
|---------|----------|----------------|
| En-dash | `Hermansky–Pudlak` | `Hermansky–Pudlak` (preserved here) |

- Abstract text essentially identical.

---

## 6. Keywords — 15% Different

| Expected | Tool-Generated | Change |
|----------|----------------|--------|
| `Hermansky–Pudlak syndrome` | `Hermansky-Pudlak syndrome` | En-dash → hyphen |
| *(not present)* | `HPS2` | **Keyword added** |

- En-dash removed from keyword. One extra keyword `HPS2` inserted.

---

## 7. Introduction — 8% Different

| Expected | Tool-Generated | Type |
|----------|----------------|------|
| `1 in 500 000 to 1 000 000` | `1 in 500,000 to 1000,000` | Space-separated → comma-separated (inconsistent: `1000,000`) |
| `(HSP1–HSP11)` | `(HSP-1-HSP11)` | En-dash removed, extra hyphen added |
| `Hermansky–Pudlak` (title) | `Hermansky-Pudlak` | En-dash → hyphen throughout |

- All en-dashes in "Hermansky–Pudlak" consistently replaced with hyphens.
- Number formatting inconsistency: `1000,000` appears malformed.

---

## 8. Case Presentation — 15% Different

| Expected | Tool-Generated | Type |
|----------|----------------|------|
| `HPS` (abbreviation used) | `Hermansky-Pudlak syndrome` | Abbreviation expanded |
| `(l` (unit) | `(L` (unit) | Lowercase → uppercase L in all lab units |
| `g/dl` | `g/dL` | Unit case changed |
| `(g/ml` | `(g/mL` | Unit case changed |
| `(mol/l` | `(mol/L` | Unit case changed |
| `[` bracket before CD63 text | `)` bracket (changed) | Bracket character changed |
| `0.84%` | `%0.84` | **Percent sign moved** before number |
| `(range:` | `(Range:` | Capitalization changed |
| `(local reference range` | `(Local reference range` | Capitalization changed |
| Lab results paragraph | `''The WBC count...` | **Added opening quotes** before sentence |
| Mid-paragraph | `"Platelet aggregation...` | **Added opening quote** before sentence |

- Systematic unit casing change: all `l` → `L` (liters).
- **Data formatting error:** `0.84%` → `%0.84` (percent sign misplaced).
- Spurious quotation marks inserted in two places within the case text.

---

## 9. Discussion — 3% Different

| Expected | Tool-Generated | Type |
|----------|----------------|------|
| All `Hermansky–Pudlak` | `Hermansky-Pudlak` | En-dash → hyphen (consistent) |

- Body text otherwise identical. Only en-dash replacement.

---

## 10. Conclusion — 0% Different

- Text identical between both files.

---

## 11. Acknowledgements — 0% Different

- Text identical between both files.

---

## 12. References — 20% Different

### Systematic Changes

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| En-dashes in titles | `Hermansky–Pudlak` | `Hermansky-Pudlak` |
| Page ranges | Hyphens (`1643-L 1645`) | Minus signs (`1643−1645`) |
| PubMed IDs | `20456745` | `20,456,745` (comma-separated) |
| DOI separators | Hyphens | Minus signs in some DOIs |
| Ref 6 title | Sentence case | **Title Case** |
| Ref 7 text | `2020;9:763` | `2020 9(3):763` (semicolon → space, issue added) |
| Ref 10 title | Starts lowercase `Implications` | Starts uppercase (Title Case applied partially) |

### Per-Reference Issues

| Ref # | Issue |
|-------|-------|
| 1 | En-dash → hyphen in title |
| 2 | En-dash → hyphen in title |
| 6 | Title changed to Title Case |
| 7 | Volume/issue formatting changed; Title Case applied |
| 8 | En-dash → hyphen in title |
| 9 | En-dash → hyphen in title |
| All | PubMed IDs comma-formatted; page range hyphens → minus signs |

---

## 13. Figures — 10% Different

| Element | Expected | Tool-Generated | Type |
|---------|----------|----------------|------|
| Fig 1 sub-labels | `(a)`, `(b)`, `(c)`, `(d)` | `(A)`, `(B)`, `(C)`, `(D)` | Lowercase → uppercase |
| Fig 1 caption | `phycoerythrin` | `Phycoerythrin` | Capitalized |
| Fig 2 sub-labels | `(a)`, `(b)` | `(A)`, `(B)` | Lowercase → uppercase |
| Fig 2 caption | `Hermansky–Pudlak` | `Hermansky-Pudlak` | En-dash → hyphen |

---

## 14. Table — 5% Different

| Element | Expected | Tool-Generated | Type |
|---------|----------|----------------|------|
| Column header | `Platelet aggregation (%)` | `Platelet aggregation, (%)` | Comma added |
| Units | `(g/ml`, `mg/ml`, `(mol/l` | `(g/mL`, `mg/mL`, `(mol/L` | Lowercase → uppercase L |
| Span notation | `[0,2-3]` | `[0,2−3]` | Hyphen → minus sign |

- Data values identical.

---

## Summary of All Changes

### Changes by Type

| Change Type | Count | Examples |
|-------------|:-----:|---------|
| En-dash → hyphen | ~15 | All `Hermansky–Pudlak` instances throughout |
| Unit casing (l → L) | ~20 | `g/dl` → `g/dL`, `(mol/l` → `(mol/L` in all lab values |
| PubMed ID formatting | 8 | `20456745` → `20,456,745` |
| Hyphen → minus sign | ~10 | Page ranges, DOI separators, dates |
| Capitalization | 5 | Figure sub-labels, `Range`, `Local`, `Phycoerythrin` |
| Data formatting error | 1 | `0.84%` → `%0.84` |
| Phone number corruption | 3 | Country codes removed, commas inserted |
| Spurious quotes added | 2 | `''The WBC count...`, `"Platelet aggregation...` |
| Keyword added | 1 | `HPS2` |
| Affiliation modified | 1 | "Iran." appended |
| Number formatting | 1 | `1 000 000` → `1000,000` (malformed) |

### Added Elements (Not in Expected)

- 2 CE editorial notes at top
- Keyword `HPS2`
- "Iran." appended to affiliation (a)
- Spurious quotation marks in case presentation (2 instances)

### Removed Elements

- All en-dashes (replaced with hyphens)
- Phone country codes (partially)

### Modified Elements

- All unit abbreviations: lowercase `l` → uppercase `L`
- All PubMed IDs: plain → comma-formatted
- Correspondence phone/fax numbers: reformatted with commas
- Figure sub-labels: lowercase → uppercase
- Number formatting: space-separated → comma-separated

### Errors Introduced

1. **`%0.84` instead of `0.84%`** — percent sign moved before the number
2. **`1000,000`** — malformed number (should be `1,000,000` or `1 000 000`)
3. **Phone number commas** — digits comma-separated, making numbers non-functional
4. **Spurious quotation marks** — `''` and `"` inserted mid-paragraph

---

## Overall Assessment

This is a **copyediting-stage (CE)** comparison of two DOCX files sharing the same format and structure. The differences are predominantly **editorial/stylistic** with a few **genuine errors**:

- **Most frequent change:** En-dash → hyphen throughout (affects disease name "Hermansky–Pudlak" in ~15 places)
- **Second most frequent:** Unit casing (`l` → `L`) — a valid but systematic style choice
- **PubMed ID comma formatting** across all references
- **4 genuine errors:** misplaced percent sign, malformed number, corrupted phone numbers, spurious quotes

**Overall Percentage Difference: ~10%**

The tool-generated DOCX preserves structure and content well. Errors are limited to formatting conventions (en-dash handling, unit casing) plus 4 specific data/formatting issues that would need manual correction.
