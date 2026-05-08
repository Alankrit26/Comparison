# WCO_390311 CE DOCX Comparison Report

**Article:** Oxidative and nitrosative damage in multiple sclerosis  
**Files:** `WCO_390311_CE_Expected.docx` vs `WCO_390311_CE_Tool-generated.docx`  
**File Size:** Expected: 1679 lines / 48,675 chars | Tool-generated: 335 lines / 67,878 chars

---

## Section 1: Cover Letter (~100% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Cover letter | Not present | Full revision cover letter (13 lines) | **Added** |
| Box 1/Box 2 descriptions | Not present | Present in cover letter text | **Added** |
| Addressee | N/A | "Dear editorial board, dear Sneha Iyer" | **Added** |
| Logo/signature `fx1` | Not present | Present | **Added** |
| Institutional tables | Not present | 5 tables (letterhead, contact, address) | **Added** |

**Section Difference: ~100%** (cover letter only in Tool)

---

## Section 2: Article Metadata & Header (~40% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Article type `fla` | Present | Not present | **Removed** |
| Article ID `WCO WCO390311` | Present | Not present | **Removed** |
| DOI `10.1097/WCO.0000000000001482` | Present | Not present | **Removed** |
| Year `2026` | Present | Not present | **Removed** |
| Running header | `Oxidative and nitrosative damage in  Prozorovski et al.` | Not present | **Removed** |
| Running header content | **Missing article title text** (double space gap) | N/A | **ERROR in Expected** |
| Section label `Multiple sclerosis` | Present | Not present | **Removed** |
| Article type `REVIEW` | Present | Not present | **Removed** |

**Section Difference: ~40%**

---

## Section 3: Title & Authors (~25% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Title | Identical | Identical | Match |
| Author superscripts | Letters: `a, b, c, d` | Numbers: `1, 2, 3, 4` | **Modified** |
| Correspondence markers | None (implied by letter) | `*` asterisks | **Modified** |
| Affiliation a | Missing "Germany" at end | Has "Germany" | **ERROR in Expected** |
| Correspondence format | Single line, full details | Multi-line (name, address, phone, emails) | **Restructured** |
| Postal code `40225` | Present | **Missing** | **ERROR in Tool** |
| Phone number | `+49 211 8105150` (complete) | `+49 211` (truncated) | **ERROR in Tool** |
| Emails | Partial (in correspondence line) | Full: `berndt@hhu.de`, `timpro001@uni-duesseldorf.de` | **Expanded** |

**Section Difference: ~25%**

---

## Section 4: Abstract (~5% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| `Abstract` heading | Not present | Present | **Added** |
| Section labels | No colons: `Purpose of review It is...` | With colons: `Purpose of review: It is...` | **Modified** |
| Content | Identical | Identical | Match |

**Section Difference: ~5%**

---

## Section 5: Keywords (~15% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Heading | `Keywords:` | `Key words` | **Modified** |
| Separator | Semicolons | Commas + period | **Modified** |
| Phrase `immune system ferroptosis` | Combined (no separator) | Split: `immune system, ferroptosis` | **Modified** |
| Order | antioxidative; immune system ferroptosis; MS; neuroinflammation | neuroinflammation, MS, immune system, ferroptosis. antioxidative | **Reordered** |

**Section Difference: ~15%**

---

## Section 6: Key Points (~10% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Position | **Before** body sections | **After** conclusions | **Relocated** |
| Heading | `KEY POINTS` (all caps) | `Key points` (title case) | **Modified** |
| `blood-brain barrier` | `bloodbrain barrier` (**missing hyphen**) | `blood-brain barrier` (correct) | **ERROR in Expected** |
| Content | Otherwise identical | Otherwise identical | Match |
| Typo "faild" | Present | Present | Match (preserved) |

**Section Difference: ~10%**

---

## Section 7: Body — Headings & Structure (~25% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Heading style | ALL CAPS | Numbered + sentence case | **Modified** |
| `MULTIPLE SCLEROSIS` | All caps, no number | `1Multiple Sclerosis` | **Modified** |
| `OXIDATIVE/NITROSATIVE DAMAGE AND REDOX SIGNALING` | All caps | `2 Oxidative/nitrosative damage and redox signaling` | **Modified** |
| `IMPACT OF REDOX REGULATION ON THE IMMUNE SYSTEM` | All caps | `3 Impact of redox regulation on the immune system` | **Modified** |
| `OXIDATIVE AND NITROSATIVE DAMAGE IN MULTIPLE SCLEROSIS` | All caps | `4Oxidative and nitrosative damage in Multiple Sclerosis` | **Modified** |
| `THERAPEUTIC AND DIAGNOSTIC OPTIONS` | All caps | `5Therapeutic and diagnostic options` | **Modified** |
| `CONCLUSION AND FUTURE DIRECTIONS` | Singular "CONCLUSION" | `6 Conclusions and future directions` (plural) | **Modified** |
| Section numbering | None | 1–6 | **Added** |

**Section Difference: ~25%**

---

## Section 8: Body — Text Content Errors (~12% Different)

### Errors in Expected (Missing/Merged Characters)

| Location | Expected (ERROR) | Tool-generated (Correct) | Issue |
|---|---|---|---|
| Key Points | `bloodbrain barrier` | `blood-brain barrier` | Missing hyphen |
| Section 3 | `Tcell-specific loss` | `T cell-specific loss` | Merged T+cell |
| Section 3 | `CD8mediated protection` | `CD8+ mediated protection` | Missing `+` and space |
| Section 6 | `intraor extracellular` | `intra- or extracellular` | Merged words |
| Section 6 | `abovementioned` | `above mentioned` | Merged words |
| Therapeutics | `H2O2detoxifying` | `H2O2 detoxifying` | Missing space |
| RRMS section | `[8991]` | `89 90 91` | Refs 89, 90, 91 merged into one number |
| RRMS section | Missing `especially` | `especially RRMS patients` | **Word dropped** |
| Therapeutics refs | `[7,46]` | `7 75 46` | **Ref 75 dropped** |
| DMF refs | `[76]` only (one cite) | `77 76` (two cites) | **Ref 77 dropped** |
| Author contrib | `-first draft: TP, SGM, HPH CB` | `Writing-first draft: TP, SGM, HPH, CB` | Missing "Writing", comma |
| Author contrib | `-review editing:` | `Writing-review & editing:` | Missing "Writing", & vs nothing |
| Author contrib | `preparation: SGMCB` | `Figure preparation: SGM, CB` | Merged, missing "Figure" |

### Errors in Tool-generated

| Location | Expected (Correct) | Tool-generated (ERROR) | Issue |
|---|---|---|---|
| Postal code | `40225 Düsseldorf` | `Düsseldorf` (no code) | **Postal code dropped** |
| Phone | `+49 211 8105150` | `+49 211` (truncated) | **Number truncated** |
| Citation format | `[10,11]`, `[8]` (bracketed) | `10 11`, `8` (bare numbers) | Brackets removed |
| O2 radical symbol | `O2-•` (superscript dot) | `O2•` (no hyphen-minus) | Inconsistent rendering |

**Section Difference: ~12%**

---

## Section 9: Acknowledgements & Declarations (~30% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Heading | `Acknowledgements` (plural, British) | `Acknowledgment` (singular, American) | **Modified** |
| Author contributions | Garbled: `-first draft`, `SGMCB` | Clean: `Writing-first draft`, `SGM, CB` | **Fixed in Tool** |
| Financial support | Present (`None`) | Not present | **Removed** |
| Conflicts heading | `Conflicts of interest` (plural) | `Conflict of interest` (singular) | **Modified** |
| `Declarations` umbrella heading | Not present | Present | **Added** |
| `Uncited References` | Not present | `[107,108,...,119]` | **Added** |
| `Figure legend` heading | Not present | Present (with caption) | **Added** |

**Section Difference: ~30%**

---

## Section 10: References (~55% Different)

### Structure

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Format | Structured `<BIB>` tags (S, F, AT, JT, V, D, P, N) | Formatted citations (doubled: numbered + bracketed) | **Completely different** |
| Reference count | 106 BIB entries (refs 1–106) | ~106 refs, each listed twice (~238 lines) | **Duplicated format** |
| Annotations | `N` field inside `<BIB>` | Bullet-prefixed (•, ••) separate paragraphs | **Restructured** |
| Annotation markers | Not visible in output | • (single) and •• (double) used | **Added** |
| Author initials (bracketed) | N/A | With periods: `Mahad D.H.` | **Modified** |
| PubMed comments | Not present (no verification notes) | Not present | Match |

### Reference Numbering Alignment

Both files contain the same 106 references in the same order. The annotation entries in Tool (e.g., `[7]`, `[15]`, `[20]`) map to `N` fields within `<BIB>` entries in Expected.

**Section Difference: ~55%**

---

## Section 11: Figure & Tables (~40% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Figure heading | `FIGURE 1` (all caps) | `Fig. 1` (abbreviated) | **Modified** |
| Figure: `(MS)` after title | Not present | Present: `...multiple sclerosis (MS)` | **Added** |
| Figure: O2 format | `O2-•` (hyphen + bullet) | `O2` (simplified) | **Modified** |
| Table 1 heading | `Table 1 Key evidences for oxidative damage in` (truncated "MS") | In Box format within cover letter | **Relocated** |
| Table 2 heading | `Table 2 Antioxidative therapies in` (truncated "MS") | In Box format within cover letter | **Relocated** |
| Table count | 2 (Box 1, Box 2) | 7 (2 content + 5 institutional/cover) | **Added 5** |

**Section Difference: ~40%**

---

## Summary of Critical Differences

| # | Difference | Category | Impact |
|---|---|---|---|
| 1 | Cover letter present in Tool only | **Added** | Extra content (revision letter) |
| 2 | Article metadata (DOI, ID, type) missing in Tool | **Removed** | Identification lost |
| 3 | Multiple text merge errors in Expected (`bloodbrain`, `Tcell`, `[8991]`) | **ERROR-Expected** | Content corrupted |
| 4 | Dropped references in Expected (`[75]`, `[77]`) | **ERROR-Expected** | Citations lost |
| 5 | Author contributions garbled in Expected | **ERROR-Expected** | Metadata corrupted |
| 6 | Postal code + phone truncated in Tool | **ERROR-Tool** | Contact info lost |
| 7 | Headings: ALL CAPS → numbered sentence case | **Modified** | Formatting change |
| 8 | Key Points relocated (before → after body) | **Relocated** | Structure change |
| 9 | References: structured → formatted (duplicated) | **Restructured** | Major format change |
| 10 | `CONCLUSION` → `Conclusions` (singular→plural) | **Modified** | Heading change |

---

## Elements Added in Tool-generated

- Full cover letter with revision notes
- 5 institutional/letterhead tables
- Section numbering (1–6)
- `Abstract` heading
- `Declarations` umbrella heading
- `Uncited References` [107–119]
- `Figure legend` heading
- `(MS)` abbreviation in figure caption
- Dual reference format (numbered + bracketed)
- Email addresses in full

## Elements Removed from Tool-generated

- Article metadata block (fla, WCO ID, DOI, year)
- Running headers
- Section label ("Multiple sclerosis")
- Article type ("REVIEW")
- Structured `<BIB>` reference format
- `Financial support and sponsorship` section
- Postal code `40225`
- Full phone number

## Content Errors Summary

| File | Error Count | Examples |
|---|---|---|
| **Expected** | ~13 errors | Merged words (`bloodbrain`, `Tcell`, `CD8mediated`, `intraor`, `SGMCB`), dropped refs (`[75]`, `[77]`), merged refs (`[8991]`), garbled author contributions |
| **Tool-generated** | ~3 errors | Truncated phone, missing postal code, missing article metadata |

---

## Overall Percentage Difference

| Section | % Different |
|---|---|
| Cover Letter | ~100% |
| Article Metadata & Header | ~40% |
| Title & Authors | ~25% |
| Abstract | ~5% |
| Keywords | ~15% |
| Key Points | ~10% |
| Body — Headings & Structure | ~25% |
| Body — Text Content | ~12% |
| Acknowledgements & Declarations | ~30% |
| References | ~55% |
| Figure & Tables | ~40% |

### **Overall File Difference: ~32%**

> **Summary:** The core scientific text is largely preserved between both files, but each has distinct problems. The **Expected file** has ~13 text corruption errors where characters/words were dropped or merged (`bloodbrain`, `Tcell`, `CD8mediated`, `[8991]`, references `[75]` and `[77]` lost, garbled author contributions). The **Tool-generated file** has fewer content errors (truncated phone/postal code) but adds a cover letter not expected in a CE file, removes article metadata, changes heading format from ALL CAPS to numbered, relocates Key Points, and presents references in a duplicated formatted style instead of structured `<BIB>` tags. The Tool version correctly renders words that Expected corrupted (e.g., `blood-brain`, `T cell-specific`, `CD8+`).
