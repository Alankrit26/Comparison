# MED_320101 CE DOCX Comparison Report

**Article:** Overview of Diabetes Agents in Cardiovascular Disease: It Takes an Orchestra to Play Tchaikovsky in Symphony  
**Journal ID:** MED MED320101 | **DOI:** 10.1097/MED.0000000000000892  
**Author:** Wann Jia Loh  
**Files:** `MED_320101_CE_Expected.docx` vs `MED_320101_CE_Tool-generated.docx`

---

## Overview

| Metric | CE_Expected | CE_Tool-generated |
|---|---|---|
| Paragraphs | 811 | 184 (+ paired orefs/refs) |
| Tables | 1 | 1 |
| Heading styles | `Heading 1` / `Heading 2` | `h1` / `List Paragraph` |
| Reference format | Structured `<BIB>` XML blocks | Paired `orefs` + `refs` entries |
| Reference count | 44 (original) | 46 orefs + 56 refs entries |

---

## Section 1: Document Metadata & Header (~60% Different)

| Field | CE_Expected | CE_Tool | Status |
|---|---|---|---|
| CE Notes (ARTTYPE) | 2 editorial notes + "fla" | Not present | **Removed** |
| Journal/Article ID | `MED MED320101` (JIDAID) | Not present | **Removed** |
| DOI | `10.1097/MED.0000000000000892` | Not present | **Removed** |
| Copyright year | `2024` (CRTINFO) | Not present | **Removed** |
| Running headers | RRH + LRH | Not present | **Removed** |
| DocHead | `REVIEW` | `Current Opinion` | **Modified** |
| Title case | Lowercase "it takes..." | Lowercase "it takes..." | Match |
| Author format | `Wann Jia Loh^a,b,c^` (Authors style) | `Author: Wann Jia Loh^1,2,3^` (p style) | **Modified** |
| Affiliations | `Affiliation` style × 3 | `p` style × 3 | **Style lost** |
| Correspondence | Includes "Singapore" location | `*Corresponding author: Loh Wann Jia` (surname-first) | **Modified** |
| ORCID | Not present | `ORCID: -X` (**CORRUPTED** — should be 0000-0002-5593-907X) | **Added but broken** |
| Figure count | Not present | "Number of Figure: 1" | **Added** |
| Word count | Not present | "Word count : 2670 words" | **Added** |

**Section Difference: ~60%**

---

## Section 2: Abstract (~20% Different)

| Element | CE_Expected | CE_Tool | Status |
|---|---|---|---|
| Style tags | `Abs-Para` (inline sections) | `abshead` + `abstext` (separated) | **Structure changed** |
| "safe option" | "likely a option" (**word dropped**) | "likely a safe option" | **CE_Expected has error** |
| Content | Mostly identical | Mostly identical | Match |

**Section Difference: ~20%** (structural + 1 content error in Expected)

---

## Section 3: Keywords (~30% Different)

| Element | CE_Expected | CE_Tool | Status |
|---|---|---|---|
| Style | `keywords` | `keyword` | Minor |
| "glucose lowering" | `glucoselowering agents` (no space) | `Glucose lowering agents` | **Expected has typo** |
| "antidiabetic" | `antidiabetic` | `anti-diabetic` | **Hyphenated** |
| Order | Original order | Reordered | **Different sequence** |

**Section Difference: ~30%**

---

## Section 4: Key Points (~25% Different)

| Element | CE_Expected | CE_Tool | Status |
|---|---|---|---|
| Container | `TextBox` + `Normal` bullets | `h1` heading + numbered `p` | **Structure changed** |
| "personalised medicine" | "Practicing medicine" (**word dropped**) | "Practicing personalised medicine" | **CE_Expected has error** |
| "minimising" | "yet the two commonest" (**word dropped**) | "yet minimising the two commonest" | **CE_Expected has error** |
| Bullet format | Plain text | Numbered: 1, 2, (i)-(iv), 4 | **Numbered in Tool** |

**Section Difference: ~25%**

---

## Section 5: Body Content — Introduction (~20% Different)

### CRITICAL: Words/Data Dropped in CE_Expected (not present in Tool)

| Location | CE_Expected (Missing) | CE_Tool (Correct) |
|---|---|---|
| Intro para 1 | "CVD **the** leading cause" (dash missing) | "CVD **-** the leading cause" |
| Intro para 2 | "CVD **led** to recommendations" | "CVD **have led** to recommendations" |
| Intro para 2 | "for **preferred** classes" | "for **2 preferred** classes" |
| Intro para 2 | "side effects, **bowel** obstruction" | "side effects, **e.g.** bowel obstruction" |
| Intro para 3 | "A **online** search" | "A **Pubmed online** search" |
| Intro para 3 | "management of diabetes and **,**" | "management of diabetes and **cardiovascular disease,**" |

### Formatting Differences (Systematic)

| Element | CE_Expected | CE_Tool | Status |
|---|---|---|---|
| Citation format | `[n]` brackets | `(n)` parentheses | **Changed** |
| Reference ranges | `[2–4,5]` | `(2–5)` | **Merged** |
| Heading case | `INTRODUCTION` (UPPER) | `Introduction` (Title) | **Case changed** |
| Heading style | `Heading 1` | `h1` | **Style name changed** |

**Section Difference: ~20%**

---

## Section 6: Body Content — GLP-1 RA Section (~18% Different)

### Words Dropped in CE_Expected

| Location | CE_Expected | CE_Tool |
|---|---|---|
| Meta-analysis | "of GLP1-RA **controlled** CVOT" | "of **8** GLP1-RA **randomised controlled** CVOT" |
| Patient count | "60**080**" (no space) | "60 **080**" (with space) |
| HF abbreviation | "heart failure hospital admission" | "heart failure **(HF)** hospital admission" |
| NNT | "prevent **major** adverse cardiovascular **outcome**" | "prevent **1 major** adverse cardiovascular **outcomes**" |
| 2024 meta-analysis | "coronary **,** and composite" | "coronary **revascularisation,** and composite" |
| BMI | "(above or below 30 kg/m2)" | "**body mass index** (above or below 30 kg/m2)" |
| Semaglutide | "use of semaglutide (**1** mg/week)" | "use of semaglutide **(s.c. 1** mg/week)" |
| SURPASS-II | "an **label** phase 3" | "an **open label** phase 3" |
| Tirzepatide dose | "tirzepatide (**10** mg/wk)" | "tirzepatide **(s.c 10** mg/wk)" |
| HbA1c values | "2.2 vs 1.86%" | "**-** vs **-**1.86%" (**Tool also corrupted**) |
| Database | "41**222**" (no space) | "41 **222**" (with space) |
| "of which" | "of **67%** had" | "of **which 67%** had" |

### CRITICAL: Data Lost in CE_Tool

| Location | CE_Expected | CE_Tool |
|---|---|---|
| HbA1c-lowering | "2.2 vs 1.86%" | "**-** vs -1.86%" (2.2% dropped!) |
| Weight loss | "-6.9% at 12 months" (implied) | "difference of **-** at 12 months" (6.9% dropped!) |

### Hyphenation Changes (Tool)

- `antihyperglycaemic` → `anti-hyperglycaemic`
- `antiobesity` → `anti-obesity`
- `antidiabetes` → `anti-diabetes`
- `nonfatal` → `non-fatal`
- `nonalcoholic` → `non-alcoholic`

**Section Difference: ~18%**

---

## Section 7: Body Content — SGLT2i Section (~22% Different)

### Words/Data Dropped in CE_Expected

| Location | CE_Expected | CE_Tool |
|---|---|---|
| HbA1c range | "lowering of 0.5–1%" | "lowering of **[blank]**" (**Tool also blank!**) |
| Meta-analysis | "of **RCT** CVOT" | "of **6 RCT** CVOT" |
| Patient count | "analysed **46969** patients" | "analysed **[blank]** patients" (**Tool blank!**) |
| HR labels | "reduced MACE **(0.90)**" | "reduced MACE **(HR 0.90)**" |
| HR labels | "risk of **for** heart failure **(0.68)**" | "risk of **hospitalisation for** heart failure **(HR 0.68)**" |
| CV death | "**death** and MACE" | "**CV death** and MACE" |
| "Only" | "**empagliflozin** was" | "**Only empagliflozin** was" |
| "safe" | "is generally **[24,35]**" | "is generally **safe.(24,35)**" |
| "stabilising" | "kidneys, **cardiomyocytes** and reducing" | "kidneys, **stabilising cardiomyocytes** and reducing" |

### Data Lost in CE_Tool (not in Expected)

| Location | Expected value | CE_Tool |
|---|---|---|
| HbA1c lowering | "0.5–1%" | Blank (data lost) |
| Patient count | "46969" | Blank (data lost) |
| GFR value | "GFR <30 ml/min" | "GFR < /min" (**30 ml lost!**) |

**Section Difference: ~22%**

---

## Section 8: Practical Questions Section (~18% Different)

### Words Dropped in CE_Expected

| Location | CE_Expected | CE_Tool |
|---|---|---|
| RCTs | "Among the **different**" | "Among the **8 different**" |
| Stable CVD | "in stable **,** or with" | "in stable **cardiovascular disease,** or with" |
| ELIXA | "study **6068** patients" | "study **randomised 6068** patients" |
| "hospitalisation" | "or **for** unstable angina" | "or **hospitalisation for** unstable angina" |
| Study type | "**retrospective** study of 5411" | "**A retrospective** study of **[blank]**" (**Tool blank!**) |
| HR labels | "bowel obstruction **(4.22)**" | "bowel obstruction **(HR 4.22)**" |
| Numbers | "15**119**...14**407**" | "15,**119**...14,**407**" |
| "safe" | "is generally" | "is generally **safe**" |

### Data Lost in CE_Tool (not in Expected)

| Location | Expected value | CE_Tool |
|---|---|---|
| Patient count | "5411 individuals" | Blank ("of individuals") |
| Gastric delay | "36 min" | Blank ("delay by is unlikely") |

### Sub-heading Differences

| CE_Expected | CE_Tool |
|---|---|
| `Heading 2`: "When is best time..." | `h1`: "**(a)** When is best time..." |
| `Heading 2`: "Are the side effects..." | `h1`: "**(b)** Are the side effects..." |
| `Heading 2`: "What considerations..." | `h1`: "**(c)** What considerations..." |
| `Heading 2`: "Apart from risk reduction and control..." | `h1`: "**(d)** Apart from **CVD** risk reduction and **T2DM** control..." |

**Section Difference: ~18%**

---

## Section 9: Combination Therapy & Holistic Approach (~15% Different)

### Words Dropped in CE_Expected

| Location | CE_Expected | CE_Tool |
|---|---|---|
| "are" | "there **lack** of trials" | "there **are lack** of trials" |
| Bracket syntax | "[2**but** there are" | "(2)**;** but there are" |
| "2nd line" | "as **line** agent" | "as **2nd line** agent" |
| "individualised" | "from the **goal**" | "from the **individualised goal**" |
| HbA1c threshold | "HbA1c **10%**" | "HbA1c **>10%**" |
| Glucose | "glucose of **16.7 mmol/**" | "glucose of **≥ 16.7 mmol/L**" |
| "randomised" | "a **controlled** trial" | "a **randomised controlled** trial" |
| Section heading | "Apart from **risk reduction and control**" | "Apart from **CVD risk reduction and T2DM control**" |
| "CKD" | "include obesity, **,**" | "include obesity, **chronic kidney disease,**" |
| "summarised" | "as **in** Fig. 1" | "as **summarised in** Figure 1" |
| "antiobesity" | "consider **antiobesity** therapies, **GLP-1**" | "consider **anti-obesity** therapies, **e.g. GLP-1**" |
| "lipid" | "safety data of **lowering** agents" | "safety data of **lipid lowering** agents" |
| "lipidlowering" | "lipid**lowering** therapies" (no space) | "lipid **lowering** therapies" |

**Section Difference: ~15%**

---

## Section 10: Conclusion & End Matter (~30% Different)

| Element | CE_Expected | CE_Tool | Status |
|---|---|---|---|
| Heading style | `Heading 1`: "CONCLUSION: THE EVOLVING FINALE" | `List Paragraph`: "Conclusion: the evolving finale" | **Case + style** |
| "personalised" | "Practicing **medicine**" | "Practicing **personalised medicine**" | **Expected missing word** |
| "minimising" | "yet **the** two commonest" | "yet **minimising the** two commonest" | **Expected missing word** |
| "makes" vs "make" | "agents **make** it easier" | "agents **makes** it easier" | **Grammar diff** |
| Acknowledgements | "None." (Heading 1 style) | "N/A" (ackhead/ack style) | **Modified** |
| Author initials | "W.J.L" (both mentions) | "WL" (shortened) | **Modified** |
| Table/Figure captions | Not present as separate paras | Table 1 caption + Figure 1 caption present | **Added** |
| Uncited references | Not present | "[31,38,47,48,49,50,51,52,53,54,55,56]" | **Added** |

**Section Difference: ~30%**

---

## Section 11: References (~50% Different)

| Element | CE_Expected | CE_Tool | Status |
|---|---|---|---|
| Structure | XML `<BIB>` blocks with tagged fields | Paired `orefs` (original) + `refs` (formatted) | **Restructured** |
| Count | 44 original references | 46 orefs + 56 refs (renumbered) | **12 extra ref slots** |
| Numbering | Original 1–44 | Renumbered: orefs 1–46, refs [1]–[56] | **Renumbered** |
| Author format | `S Surname F Initial` tags | `Surname Initials.` with periods | **Reformatted** |
| Page ranges | Abbreviated: `203-34`, `4043-140` | Full in refs: `203-234`, `4043-4140` | **Expanded** |
| Annotations | `N` field inline | Separate `orefs`/`refs` entries with ▪/▪▪ | **Relocated** |
| Pubmed_text | Present for some | Not present | **Removed** |
| `<ET-AL>` tag | Present | "et al." plain text | **Tag removed** |
| Extra refs (45-46) | Not present | Inzucchi 2015, ADA Glycemic Goals 2024 | **Added** |

**Section Difference: ~50%**

---

## Section 12: Table (~5% Different)

| Element | CE_Expected | CE_Tool | Status |
|---|---|---|---|
| Table presence | 1 table (14 rows × 7 cols) | 1 table (14 rows × 7 cols) | **Both present** |
| Content | 13 diabetes agent classes | 13 diabetes agent classes | Match |
| Structure | Same column layout | Same column layout | Match |

**Section Difference: ~5%**

---

## Critical Errors Summary

### CE_Expected — Words/Data Dropped (vs AS_Expected baseline)

These are **content losses** in the CE_Expected file where words present in the author's original manuscript are missing:

| # | Missing Content | Impact |
|---|---|---|
| 1 | "safe" (DPP4 inhibitor is likely a ___ option) | Meaning changed |
| 2 | "personalised" (Practicing ___ medicine) × 2 | Meaning weakened |
| 3 | "minimising" (yet ___ the two commonest) × 2 | Grammar broken |
| 4 | "Pubmed" (A ___ online search) | Context lost |
| 5 | "cardiovascular disease" (management of diabetes and ___) | Meaning lost |
| 6 | "2" (for ___ preferred classes) | Specificity lost |
| 7 | "8" (of ___ GLP1-RA randomised controlled) | Data lost |
| 8 | "randomised" (multiple locations) | Precision lost |
| 9 | "revascularisation" (coronary ___) | Data lost |
| 10 | "body mass index" (independent of their CVD history, ___) | Context lost |
| 11 | "open" (an ___ label phase 3) | Meaning lost |
| 12 | "stabilising" (kidneys, ___ cardiomyocytes) | Meaning lost |
| 13 | "hospitalisation" (multiple locations) | Precision lost |
| 14 | HR labels dropped throughout | Statistical context lost |
| 15 | "s.c." abbreviations dropped | Route of admin lost |

### CE_Tool — Numeric Data Lost

| # | Value Lost | Context |
|---|---|---|
| 1 | ORCID: `0000-0002-5593-907X` → shows as `-X` | **Identifier corrupted** |
| 2 | `2.2%` HbA1c-lowering value | **Clinical data lost** |
| 3 | `6.9%` weight loss difference | **Clinical data lost** |
| 4 | `5,411` patient count | **Data lost** |
| 5 | `36 minutes` gastric delay | **Data lost** |
| 6 | `0.5-1%` HbA1c range | **Data lost** |
| 7 | `46,969` patient count | **Data lost** |
| 8 | `30 ml` in GFR threshold | **Clinical threshold lost** |

---

## Overall Percentage Difference

| Section | % Different |
|---|---|
| Metadata & Header | ~60% |
| Abstract | ~20% |
| Keywords | ~30% |
| Key Points | ~25% |
| Body: Introduction | ~20% |
| Body: GLP-1 RA | ~18% |
| Body: SGLT2i | ~22% |
| Body: Practical Questions | ~18% |
| Body: Combination & Holistic | ~15% |
| Conclusion & End Matter | ~30% |
| References | ~50% |
| Table | ~5% |

### **Overall File Difference: ~28%**

> **Key Finding:** Both files have significant content errors beyond formatting differences. The CE_Expected file has ~15 instances of **words/phrases dropped** from the original manuscript (missing "safe", "personalised", "Pubmed", "cardiovascular disease", numbers, HR labels, etc.). The CE_Tool file has ~8 instances of **numeric data lost** (ORCID corrupted, clinical values like 2.2%, 6.9%, 46,969 patients, 30 ml/min replaced with blanks). The systematic formatting changes (citation brackets→parentheses, UPPER→title case, hyphenation) are consistent with the AS comparison, but the **data loss errors in both files are more severe** in the CE version.
