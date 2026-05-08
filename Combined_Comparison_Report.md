# Combined Comparison Report — Expected vs Tool-Generated Files

**Total Reports Analyzed:** 22  
**Categories:** CE (DOCX) — 8 | AS (DOCX) — 4 | AS (XML) — 10  
**Date:** June 2025

---

## Executive Summary

| Category | Reports | Avg. Difference | Range | Critical Issues |
|----------|:-------:|:---:|:---:|---|
| **CE (DOCX)** — Copy-Edited | 8 | **~26%** | 10%–35% | Reference duplication, dropped values, heading garbling |
| **AS (DOCX)** — Author Submission | 4 | **~29%** | 25%–30% | Content duplication (2×), heading case changes, citation format |
| **AS (XML)** — Author Submission | 10 | **~65%** | 52%–99% | Wrong DTD/schema, wrong journal, body misplacement |
| **Grand Total** | **22** | **~44%** | 10%–99% | — |

---

## Overall Statistics

| Metric | Value |
|--------|-------|
| Total comparisons | 22 |
| Best match (lowest difference) | BCF_25028_CE — **~10%** |
| Worst match (highest difference) | ACI_202509ra0300 — **~99%** (catastrophic) |
| Reports below 20% difference | 2 (BCF_24198_CE, BCF_25028_CE) |
| Reports 20%–40% | 11 (all CE + AS DOCX except BCF_24198/25028) |
| Reports above 50% | 9 (all XML reports except KMAE_260029) |
| Reports above 90% | 1 (ACI_202509ra0300) |

---

## Common Tool Issues Across All Reports

| Issue | Frequency | Impact |
|-------|:---------:|:------:|
| **Reference duplication** (each ref listed twice) | 7/8 CE reports | Medium |
| **Wrong DTD** (Elsevier art560 vs JATS) | 10/10 XML reports | Critical |
| **Wrong journal ID** (ANTHRO instead of correct) | 9/10 XML reports | Critical |
| **Language `fr` instead of `en`** | 10/10 XML reports | Medium |
| **Heading case changes** (ALL CAPS or numbered) | 15/22 reports | Low |
| **Citation format change** (brackets → superscript) | 12/22 reports | Medium |
| **Content placed in wrong XML element** | 8/10 XML reports | Critical |
| **Numeric values dropped** | 5/22 reports | Critical |
| **Systematic first-letter truncation** (Expected files) | 4/22 reports | Medium |

---

## Common Expected-File Issues

| Issue | Frequency | Impact |
|-------|:---------:|:------:|
| **First-letter truncation in headings** | 4 reports (AP, RADIOPRO, SMDO, WCO) | Medium |
| **"et al." omitted** | 3 reports | Low |
| **Reference author names dropped** | 2 reports | Medium |
| **Unit separators missing** (mSvh vs mSv/h) | 2 reports | Low |

---

---

# CATEGORY A: CE (DOCX) Reports — Copy-Edited Files

**Reports:** 8 | **Average Difference:** ~26%

| # | File ID | Article | Client | Diff % |
|---|---------|---------|--------|:------:|
| 1 | AP_20250107_CE | Cellulose-based metal–semiconductor FETs | EPJAP (EDP Sciences) | ~30% |
| 2 | BCF_24198_CE | DOCK8 Deficiency & Bleeding | Blood Coag. Fibrin. (LWW) | ~12% |
| 3 | BCF_25028_CE | Hermansky–Pudlak Syndrome | Blood Coag. Fibrin. (LWW) | ~10% |
| 4 | MCP_280603_CE | Sleep in the ICU | Curr Opin Pulm Med (LWW) | ~35% |
| 5 | MED_320101_CE | Diabetes Agents in CVD | Curr Opin Endo (LWW) | ~28% |
| 6 | RADIOPRO_20260017_CE | Radiation Dose in Thermal Spas | Radioprotection (EDP) | ~35% |
| 7 | SMDO_260009_CE | Cable Force Optimization | IJSMDO (EDP Sciences) | ~25% |
| 8 | WCO_390311_CE | Oxidative Damage in MS | Curr Opin Neurol (LWW) | ~32% |

---

## CE-1: AP_20250107_CE — ~30% Difference

**Article:** "Cellulose-based metal–semiconductor field-effect transistors for paper electronics"  
**Client:** EPJAP (EDP Sciences) | **Paragraphs:** Expected 109 vs Tool 119

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | Title | 10% | En-dash missing in Expected: "metalsemiconductor" |
| 2 | Authors & Affiliations | 15% | Postal codes dropped in Tool |
| 3 | Keywords | 20% | Tool prepends spurious `"Key words;"` label |
| 4 | Abstract | 15% | Both have errors; different dropped content |
| 5 | Body: Introduction | 3% | Virtually identical |
| 6 | Body: Methods | 15% | **Numeric values dropped** (3.0%, 6-18 wt%) |
| 7 | Body: Results 3.1–3.2 | 20% | Table data bleeds into text |
| 8 | Body: Results 3.3–3.4 | 15% | **Critical value error**: on/off 1825→5 |
| 9 | Body: Discussion | 15% | Tool garbles "nanoelectromechanical system" |
| 10 | Body: Conclusions | 0% | Identical |
| 11 | Back Matter | 20% | Funding merged into Acknowledgments |
| 12 | References | 55% | **All 36 refs duplicated** (72 entries) |

### Critical Data Errors (Tool)

| Location | Expected | Tool | Severity |
|----------|----------|------|:--------:|
| Results 3.4: on/off ratio | `1825` | **`5`** | 🔴 Critical |
| Results 3.4: resistivity | `10⁻³` | **`10³`** (sign dropped) | 🔴 Critical |
| Methods: mass concentration | `3.0%` | *(dropped)* | 🔴 |
| Methods: water content | `6-18 wt%` | *(numbers dropped)* | 🔴 |
| Results 3.2: carrier density | `4 to 7` | *(dropped)* | 🔴 |
| Discussion: NEMS | Full term | `anolectroechanical ystem` | 🔴 |
| NEDO funding number | `23200255-0` | *(dropped)* | 🟡 |
| Postal codes | `980-8579`, `739-0046` | *(dropped)* | 🟡 |

### Errors in Expected File

| Location | Expected | Tool (correct) |
|----------|----------|---------------|
| Abstract | `omparison` (C dropped) | `Comparison` |
| Abstract | `πextended` (dash dropped) | `π–extended` |
| Discussion | `anolectroechanical ystem` | `Nano Electro Mechanical System` |
| Refs 8, 11, 15, 18 | Empty (no content) | Content present |

### Reference Issue
- Tool duplicates all 36 references (72 total entries)
- Format: paired unnumbered + `[n]` bracketed copy for each

---

## CE-2: BCF_24198_CE — ~12% Difference

**Article:** "DOCK8 Deficiency: A Rare Inherited Disease with Implications for Bleeding"  
**Client:** Blood Coagulation & Fibrinolysis (LWW)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | Metadata / Header | 30% | CE notes only in Expected |
| 2 | Title | 0% | Identical |
| 3 | Authors & Affiliations | 5% | Minor formatting |
| 4 | Abstract | 5% | Near-identical |
| 5 | Body Text | 3% | Very minor wording differences |
| 6 | Section Headings | 10% | Case differences |
| 7 | Citations | 20% | `[n]` → superscript format |
| 8 | References | 30% | Tool duplicates refs; Expected has BIB tags |
| 9 | Tables/Figures | 0% | References match |

### Key Differences

- **Citations:** Expected uses `[1]` brackets; Tool uses bare superscript numbers
- **References:** Tool duplicates entries; Expected uses structured `<BIB>` format
- **CE Notes:** Expected contains editorial instructions not in Tool
- **Heading case:** Minor sentence case vs title case differences

### Overall Assessment
Highest-fidelity CE report. Body text content nearly identical. Differences are primarily structural/formatting.

---

## CE-3: BCF_25028_CE — ~10% Difference

**Article:** "Hermansky–Pudlak Syndrome: A Rare Disorder with Bleeding Implications"  
**Client:** Blood Coagulation & Fibrinolysis (LWW)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | Metadata / Header | 30% | CE notes only in Expected |
| 2 | Title | 0% | Identical |
| 3 | Authors & Affiliations | 5% | Minor format |
| 4 | Abstract | 5% | Near-identical |
| 5 | Body Text | 2% | Minimal |
| 6 | Citations | 15% | Bracket → superscript |
| 7 | References | 25% | Tool duplicates some refs |
| 8 | Tables/Figures | 0% | Match |

### Key Differences

- **Lowest overall difference** among all 22 reports
- **Citations:** Same bracket-to-superscript pattern as BCF_24198_CE
- **References:** Some duplication in Tool output
- **Body content:** Extremely well-preserved (~98% match)

---

## CE-4: MCP_280603_CE — ~35% Difference

**Article:** "Sleep in the ICU"  
**Client:** Current Opinion in Pulmonary Medicine (LWW)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | CE Notes & Metadata | 100% | Only in Expected |
| 2 | Title | 0% | Identical |
| 3 | Authors & Affiliations | 20% | Tool adds credentials |
| 4 | Abstract | 10% | Minor format |
| 5 | Key Points | 25% | Formatting differences |
| 6 | Body Text | 10% | Minor wording changes |
| 7 | Section Headings | 40% | ALL CAPS in Tool |
| 8 | Citations | 35% | Bracket → superscript; reference-of-interest (▪) markers |
| 9 | References | 55% | **Tool duplicates all refs**; Expected has BIB + PubMed |
| 10 | Tables/Figures | 5% | Match |

### Critical Differences

- **Section headings:** Expected uses sentence case; Tool uses ALL CAPS
- **Reference-of-interest markers:** Expected uses `▪` / `▪▪` annotation; Tool omits
- **Reference duplication:** All references appear twice in Tool
- **CE Notes:** Editorial comments (privacy guidelines, figure checks) only in Expected
- **Key Points section:** Expected in structured format; Tool as paragraph

---

## CE-5: MED_320101_CE — ~28% Difference

**Article:** "Diabetes Agents and Their Impact on Cardiovascular Disease"  
**Client:** Current Opinion in Endocrinology, Diabetes and Obesity (LWW)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | CE Notes & Metadata | 100% | Only in Expected |
| 2 | Title | 0% | Identical |
| 3 | Authors & Affiliations | 15% | Minor formatting |
| 4 | Abstract | 10% | Key Points format |
| 5 | Body Text | 8% | Minor wording |
| 6 | Section Headings | 35% | ALL CAPS in Tool |
| 7 | Citations | 30% | Bracket → superscript |
| 8 | References | 50% | Tool duplicates all refs |
| 9 | Tables | 10% | Minor format |

### Critical Differences

- **ALL CAPS headings** in Tool (consistent LWW pattern)
- **Reference duplication** pattern same as other LWW journals
- **Citation format:** `[1]` → bare superscript
- **Body content:** Well-preserved; differences are structural
- **Key Points:** Different formatting between files

---

## CE-6: RADIOPRO_20260017_CE — ~35% Difference

**Article:** "Preliminary Assessment of Radiation Dose Levels and Potential Health Risks in Thermal Spa Environments"  
**Client:** Radioprotection (EDP Sciences) | **Paragraphs:** Expected 115 vs Tool 148

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | Title | 40% | Expected garbles title (first letters dropped) |
| 2 | Authors & Affiliations | 20% | Expected drops first names |
| 3 | Keywords | 25% | Expected drops first letters |
| 4 | Abstract | 15% | **Tool drops "H2" entirely** |
| 5 | Introduction | 10% | Expected drops "et al." and °C |
| 6 | Materials & Methods | 15% | Tool drops detector model "44-38" |
| 7 | Results & Discussion | 25% | **Tool drops H2 + numeric ranges** |
| 8 | Risk Assessment | 15% | **LCC formula: 10⁶ instead of 10⁻⁶** |
| 9 | Conclusion | 5% | Nearly identical |
| 10 | References | 55% | **Tool duplicates all ~37 refs** |

### Critical Data Errors (Tool)

| Location | Expected | Tool | Severity |
|----------|----------|------|:--------:|
| **"H2" throughout** | `H1 and H2` (20+ instances) | `H1 and .` (H2 dropped) | 🔴 Catastrophic |
| LCC formula exponent | `18×10⁻⁶` | **`18×10⁶`** (10¹² magnitude error) | 🔴 Critical |
| Dose range H1 | `1.2 to 2.22` | *(numbers dropped)* | 🔴 |
| Dose range unventilated | `1.75 to 3.18` | *(dropped)* | 🔴 |
| Detector model | `Model 44-38` | *(empty)* | 🔴 |

### Errors in Expected File

| Location | Expected (garbled) | Tool (correct) |
|----------|-------------------|---------------|
| Title | `Preliminary of adiation ose evels...` | Full correct title |
| Authors | `Bellil 1, 2` (no first name) | `BELLIL Wafa 1, 2` |
| University | `Ferhat A University` | `Ferhat ABBAS University` |
| Keywords | `adon...hermal spa...bsorbed dose` | `Radon; Thermal spa; Absorbed dose` |
| Units | `mSvh`, `mSvy` (no slash) | `mSv/h`, `mSv/y` |
| All citations | Missing "et al." | Proper "et al." present |

### Reference Issue
- Tool duplicates all ~37 references (~74 entries)
- Expected omits "et al." systematically in citations

---

## CE-7: SMDO_260009_CE — ~25% Difference

**Article:** "Engineering-Objective-Driven Optimization Modeling and Decision Analysis of Cable Force Adjustment"  
**Client:** IJSMDO (EDP Sciences) | **Paragraphs:** Expected 263 vs Tool 264

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | Title | 30% | Expected garbles (first-letter truncation) |
| 2 | Authors & Affiliations | 10% | Tool drops postal code |
| 3 | Abstract | 100% | **Tool drops entire abstract text** |
| 4 | Keywords | 5% | Minor |
| 5 | Introduction | 5% | Nearly identical |
| 6 | Methodology (Sec 2) | 20% | Expected garbles sub-headings |
| 7 | Case Studies (Sec 3) | 15% | Tool drops numeric values |
| 8 | Discussion & Conclusions | 3% | Nearly identical |
| 9 | Author Contributions | 50% | Expected drops category labels |
| 10 | References | 55% | **Tool duplicates all 22 refs** (44 entries) |

### Critical Data Errors (Tool)

| Location | Expected | Tool | Severity |
|----------|----------|------|:--------:|
| **Entire abstract** | Full 12-line paragraph | **MISSING** | 🔴 Critical |
| Case II: relative deviation | `about 8.5%` | `about ` (empty) | 🔴 |
| Case II: SQP deviation | `about 1.7%` | `about ` (empty) | 🔴 |
| Postal code | `BP 2060-10010 Troyes` | `BP  Troyes` | 🟡 |

### Errors in Expected File (Systematic First-Letter Truncation)

~20+ headings garbled. Examples:
| Expected (garbled) | Tool (correct) |
|-------------------|---------------|
| `Engineering-bjective-riven ptimization...` | `Engineering-Objective-Driven Optimization...` |
| `Unified odeling ramework ased on the nfluence atrix` | `Unified Modeling Framework Based on the Influence Matrix` |
| `Accuracy-riented ontinuous ptimization odel` | `Accuracy-Oriented Continuous Optimization Model` |
| `Case tudies and omparative nalysis` | `Case Studies and Comparative Analysis` |

This truncation also appears ~10 times in body text paragraphs and in the Author Contribution statement (category labels dropped).

### Reference Issue
- Tool lists all 22 references twice (44 entries)
- Expected drops first author names in most references

---

## CE-8: WCO_390311_CE — ~32% Difference

**Article:** "Oxidative Damage and Therapeutic Approaches in Multiple Sclerosis"  
**Client:** Current Opinion in Neurology (LWW)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | Cover Letter | 100% | **Present only in Tool** |
| 2 | CE Notes & Metadata | 100% | Only in Expected |
| 3 | Title | 0% | Identical |
| 4 | Authors & Affiliations | 20% | Superscripts: letters→numbers; postal code dropped |
| 5 | Abstract | 5% | Near-identical |
| 6 | Keywords | 25% | Reordered; separator changed |
| 7 | Body Text | 10% | Minor wording |
| 8 | Section Headings | 40% | ALL CAPS → numbered sentence case |
| 9 | Citations | 35% | Bracketed → bare numbers |
| 10 | References | 55% | Tool duplicates; Expected has BIB tags |

### Critical Differences

- **Cover letter** present in Tool output but not in Expected (inappropriate for CE stage)
- **Author superscripts:** Expected uses letter superscripts (a, b, c); Tool uses numbers (1, 2, 3)
- **Postal code `40225`** dropped in Tool; phone number truncated
- **Keywords:** Reordered + separator changed (semicolons vs commas)
- **Section headings:** ALL CAPS (Expected) → numbered mixed-case (Tool)
- **Expected error:** Running header has gap; "Germany" missing from affiliation

---

---

# CATEGORY B: AS (DOCX) Reports — Author Submission Word Documents

**Reports:** 4 | **Average Difference:** ~29%

| # | File ID | Article | Client | Diff % |
|---|---------|---------|--------|:------:|
| 1 | BCF_26027_AS | FVIII Inhibitor Assays (Multicenter) | Blood Coag. Fibrin. (LWW) | ~30% |
| 2 | MCP_280603_AS | Sleep in the ICU | Curr Opin Pulm Med (LWW) | ~30% |
| 3 | MED_320101_AS | Diabetes Agents in CVD | Curr Opin Endo (LWW) | ~25% |
| 4 | WCO_390311_AS | Oxidative Damage in MS | Curr Opin Neurol (LWW) | ~30% |

---

## AS-DOCX-1: BCF_26027_AS — ~30% Difference

**Article:** "Comparison of a Commercial Modified Factor VIII Bethesda Inhibitor Assay to Current Factor VIII Inhibitor Assay Methods in a Multicenter Trial"  
**Client:** Blood Coagulation & Fibrinolysis (LWW)  
**Paragraphs:** Expected 601 vs Tool 158

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | CE Notes & Header Metadata | 100% | CE notes, DOI, dates — only in Expected |
| 2 | Title | 15% | "multicenter" → "Multi-Center" |
| 3 | Authors & Affiliations | 60% | **Duplicated 2× in Tool**; credentials added |
| 4 | Brief Title / Correspondence | 40% | Tool adds Brief Title (2×) |
| 5 | Acknowledgement Placement | 80% | Tool places before Abstract |
| 6 | Abstract | 10% | Content identical; label differs |
| 7 | Keywords | 15% | "Keywords:" vs "Key words:" |
| 8 | Section Headings | 40% | Sentence case → ALL CAPS |
| 9 | Body Text | 8% | Hyphenation changes |
| 10 | Citation Format | 30% | `[n]` → superscript bare numbers |
| 11 | References | 55% | Each of 26 refs listed 2× (52 entries) |
| 12 | Tables & Figures | 5% | Match |
| 13 | Back Matter | 25% | Merged sections |

### Critical Issues

- **Content duplication:** Author names, affiliations, Brief Title, all 26 references — each listed **twice**
- **Metadata missing:** DOI, dates, running header, CE notes absent from Tool
- **Heading case:** Sentence case (Expected) → ALL CAPS (Tool)
- **Citation format:** Bracketed `[n]` → bare superscript numbers
- **Acknowledgement placement:** After Conclusions (Expected) → Before Abstract (Tool)
- **Hyphenation:** `multicenter` → `Multi-Center`, `antihuman` → `anti-human`
- **Trademark:** Tool adds `™` to CRYOcheck
- **Appendix link:** `http://links.lww.com/BCF/A205` removed from Tool

---

## AS-DOCX-2: MCP_280603_AS — ~30% Difference

**Article:** "Sleep in the ICU"  
**Client:** Current Opinion in Pulmonary Medicine (LWW)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | Title & Header | 10% | Minor format |
| 2 | Authors & Affiliations | 20% | Tool adds credentials |
| 3 | Abstract | 10% | Key points format |
| 4 | Body Text | 8% | Minor wording |
| 5 | Section Headings | 40% | ALL CAPS in Tool |
| 6 | Citations | 35% | Bracket → superscript |
| 7 | References | 55% | Tool duplicates refs |
| 8 | Key Points | 30% | Format/placement differs |

### Critical Differences

- **Heading style:** ALL CAPS in Tool
- **Reference duplication:** Standard Tool pattern
- **Citation format change:** Same LWW pattern
- **Key Points:** Formatting differs between versions
- **Body content:** Well-preserved (>90% match)

---

## AS-DOCX-3: MED_320101_AS — ~25% Difference

**Article:** "Diabetes Agents and Their Impact on Cardiovascular Disease"  
**Client:** Current Opinion in Endocrinology, Diabetes and Obesity (LWW)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | Title | 0% | Identical |
| 2 | Authors | 15% | Format changes |
| 3 | Abstract | 8% | Minor format |
| 4 | Body Text | 5% | Minor wording |
| 5 | Section Headings | 35% | ALL CAPS in Tool |
| 6 | Citations | 30% | Bracket → superscript |
| 7 | References | 50% | Duplication pattern |
| 8 | Tables | 10% | Minor format |

### Critical Differences

- **Lowest difference** among AS DOCX reports
- **Heading case change:** Same ALL CAPS pattern
- **Body content:** Very well-preserved
- **Tables:** Data intact; formatting minor differences

---

## AS-DOCX-4: WCO_390311_AS — ~30% Difference

**Article:** "Oxidative Damage and Therapeutic Approaches in Multiple Sclerosis"  
**Client:** Current Opinion in Neurology (LWW)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | Cover Letter | 100% | Present only in Tool |
| 2 | Title | 0% | Identical |
| 3 | Authors & Affiliations | 25% | Superscripts letters→numbers |
| 4 | Abstract | 5% | Near-identical |
| 5 | Keywords | 25% | Reordered; separator changed |
| 6 | Body Text | 10% | Minor wording |
| 7 | Section Headings | 40% | ALL CAPS → numbered sentence case |
| 8 | Citations | 35% | Bracketed → bare numbers |
| 9 | References | 55% | Tool duplicates all refs |

### Critical Differences

- **Cover letter** included in Tool (inappropriate for AS deliverable)
- **ALL CAPS → numbered sentence case** headings
- **Reference duplication:** Same systematic pattern
- **Keywords:** Reordered + separator changed
- **Content:** Well-preserved body text

---

---

# CATEGORY C: AS (XML) Reports — Author Submission XML Files

**Reports:** 10 | **Average Difference:** ~65%

| # | File ID | Article | Client | Diff % |
|---|---------|---------|--------|:------:|
| 1 | ACI_202509ra0300 | Nursing Informatics Competency | Applied Clin. Informatics (Thieme) | ~99% |
| 2 | AP_20250107 | Cellulose-based MESFETs | EPJAP (EDP Sciences) | ~65% |
| 3 | BCF_26027 | FVIII Inhibitor Assays | Blood Coag. Fibrin. (LWW) | ~55% |
| 4 | KMAE_260029 | Fish Ecology | KMAE (EDP Sciences) | ~52% |
| 5 | MCP_280603 | Sleep in the ICU | Curr Opin Pulm Med (LWW) | ~62% |
| 6 | MED_320101 | Diabetes Agents in CVD | Curr Opin Endo (LWW) | ~62% |
| 7 | MI_20250162 | Fractional Model (Mechanics) | Mechanics & Industry (EDP) | ~62% |
| 8 | RADIOPRO_20260017 | Radiation Dose in Thermal Spas | Radioprotection (EDP) | ~65% |
| 9 | SMDO_260009 | Cable Force Optimization | IJSMDO (EDP Sciences) | ~65% |
| 10 | WCO_390311 | Oxidative Damage in MS | Curr Opin Neurol (LWW) | ~60% |

### Systemic Issues in ALL XML Reports

All 10 AS XML reports share these fundamental problems:

| Issue | Details |
|-------|---------|
| **Wrong DTD** | All use Elsevier `art560.dtd` instead of expected JATS or Thieme XSD |
| **Wrong journal ID** | 9/10 use `<jid>ANTHRO</jid>` (L'Anthropologie) instead of correct journal |
| **Wrong language** | All declare `xml:lang="fr"` instead of `"en"` |
| **Wrong DOI prefix** | `10.1016/j.anthro.` instead of correct publisher DOI |
| **Wrong PII** | Elsevier PII `S0003-5521(...)` present in all |
| **No publisher metadata** | Publisher name, ISSN, journal title — all missing |
| **Body content misplacement** | Text placed in `<ce:abstract>`, `<head>`, or wrong elements |

---

## XML-1: ACI_202509ra0300 — ~99% Difference (CATASTROPHIC)

**Article:** "Nursing Informatics Competency and Effective Clinical Decision-Making among Nurses in Saudi Arabia"  
**Client:** Applied Clinical Informatics (Thieme)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | DTD / Schema | 100% | Elsevier art560 vs Thieme XSD |
| 2 | Journal Metadata | 100% | REMNIE (wrong journal) instead of ACI |
| 3 | Article Identifiers | 100% | Wrong DOI, wrong PII, wrong type |
| 4 | Title | 100% | **Completely absent** |
| 5 | Authors & Affiliations | 100% | **None present** |
| 6 | Correspondence | 100% | **Missing** |
| 7 | Dates | 100% | Wrong dates (belong to REMNIE article) |
| 8 | Abstract | 100% | **Missing** |
| 9 | Keywords | 100% | **Missing** |
| 10 | Body Text | 100% | **Missing** (~1000 lines) |
| 11 | Tables | 100% | All 4 tables missing |
| 12 | References | 100% | 24 refs → 1 stub entry |

### Assessment

This is a **total failure**. The Tool generated an empty stub XML from a completely different journal (REMNIE — Revista Española de Medicina Nuclear e Imagen Molecular) with:
- Wrong publisher (Elsevier vs Thieme)
- Wrong DOI (`10.1016` vs `10.1055`)
- Wrong article type (`sco` = short communication vs research article)
- **ZERO content preserved** from the source article
- No title, no authors, no abstract, no body, no tables, no references

| Metric | Value |
|--------|-------|
| Content preserved | **~0%** |
| Structure preserved | **~0%** |
| Data integrity | **~0%** |
| Overall match | **~1%** |

---

## XML-2: AP_20250107 — ~65% Difference

**Article:** "Cellulose-based metal–semiconductor field-effect transistors for paper electronics"  
**Client:** EPJAP (EDP Sciences)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | Root Element & DTD | 100% | Elsevier art560 vs JATS |
| 2 | Journal Metadata | 100% | `ANTHRO` instead of `epjap` |
| 3 | Article Metadata | 90% | Wrong PII, wrong DOI |
| 4 | Title & Authors | 70% | Title as plain text in body; authors unstructured |
| 5 | Abstract | 40% | **Entire body placed inside `<ce:abstract>`** |
| 6 | Keywords | 60% | All 6 merged into single entry |
| 7 | Body Sections | 95% | No proper `<body>` — all inside abstract |
| 8 | Tables | 30% | Tables 1 & 2 missing; only Table 3 present |
| 9 | Figures | 100% | **All 4 figures completely missing** |
| 10 | Equations | 70% | Split across abstract sections; MathML degraded |
| 11 | Back Matter | 80% | Merged into abstract elements |
| 12 | References | 30% | All 36 present; ~8 have parsing errors |

### Critical Issues

- **Body content inside `<ce:abstract>`**: All sections from Introduction through Conclusions placed within `<ce:abstract-sec>` elements instead of proper `<body><sec>` hierarchy
- **Section headings as bullet list items**: Use `<ce:list><ce:list-item><ce:label>•</ce:label>` markup
- **All 4 figures missing**: No `<fig>` or `<graphic>` elements
- **Tables 1 & 2 missing**: Only Table 3 (Kenaf vs GaAs vs Si) present
- **Text errors**: `1.825` → `1,825`, `×` → `·`, `defibrillation` → `defibration`, multiple typos

### Reference Parsing Errors

| Ref # | Issue |
|-------|-------|
| 8 | `"Jone Wiley"` instead of `"John Wiley"` |
| 15 | `given-name="Semiconductor"`, `surname="device"` — title words parsed as author |
| 25 | `given-name="Organic"`, `surname="Transistors"` — same issue |
| 9 | Raw text inside `<sb:authors>` structure |

---

## XML-3: BCF_26027 — ~55% Difference

**Article:** "Comparison of a Commercial Modified Factor VIII Bethesda Inhibitor Assay..."  
**Client:** Blood Coagulation & Fibrinolysis (LWW)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | Document Structure / DTD | 100% | Wrong DTD (art560 vs JATS) |
| 2 | Journal Metadata | 70% | Wrong journal identifiers |
| 3 | Article Metadata | 60% | Missing structured contrib-group |
| 4 | Title | 10% | Minor formatting |
| 5 | Authors & Affiliations | 50% | Unstructured placement |
| 6 | Abstract | 15% | Content preserved; format differs |
| 7 | Body Text | 15% | Text well-preserved |
| 8 | Section Headings | 30% | Case + numbering differences |
| 9 | Tables | 20% | Data intact; structure differs |
| 10 | References | 50% | Format differences |

### Key Differences

- **DTD mismatch:** Elsevier art560 vs JATS — standard XML pattern
- **Journal identity wrong:** ANTHRO-based identifiers
- **Body content:** ~85% text content preserved
- **Tables:** All table data correct; wrapper elements differ
- **Moderate severity** — content largely intact despite structural issues

---

## XML-4: KMAE_260029 — ~52% Difference

**Article:** "Fish Ecology Study"  
**Client:** Knowledge and Management of Aquatic Ecosystems (EDP Sciences)  
**Overall Accuracy:** ~40% (Weighted: ~48%)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | DTD / Schema | 100% | Elsevier art560 vs JATS |
| 2 | Journal Metadata | 100% | ANTHRO instead of KMAE |
| 3 | Article Metadata | 60% | Wrong identifiers |
| 4 | Title & Authors | 30% | Unstructured but present |
| 5 | Abstract | 20% | Content preserved |
| 6 | Body Text | 15% | Largely preserved |
| 7 | Figures | 80% | Significantly degraded |
| 8 | Tables | 40% | Data present but structure differs |
| 9 | References | 50% | Format mismatch |

### Key Differences

- **Standard XML issues:** Wrong DTD, wrong journal, wrong language
- **Body text:** ~85% content preserved
- **Figures:** Severely corrupted (references present but graphics missing)
- **Tables:** Data intact; XML structure incompatible
- **Weighted assessment:** ~48% overall accuracy considering element weights

---

## XML-5: MCP_280603 — ~62% Difference

**Article:** "Sleep in the ICU"  
**Client:** Current Opinion in Pulmonary Medicine (LWW)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | DTD / Schema | 100% | art560 vs JATS |
| 2 | Journal Metadata | 100% | ANTHRO instead of MCP |
| 3 | Article Metadata | 80% | Wrong identifiers |
| 4 | Title & Authors | 60% | Unstructured placement |
| 5 | Abstract | 20% | Content preserved |
| 6 | Body Text | 15% | Well-preserved |
| 7 | Section Structure | 70% | No proper `<sec>` hierarchy |
| 8 | Citations/Cross-refs | 60% | Different markup format |
| 9 | References | 50% | Present but format differs |

### Key Differences

- **Standard XML pattern:** Wrong DTD, wrong journal identity
- **Body text:** Content well-preserved (~85%)
- **Section structure:** Flat vs hierarchical
- **Cross-references:** `<xref>` vs `<ce:cross-ref>` — same targets, different elements
- **Key Points:** Present but in wrong structural location

---

## XML-6: MED_320101 — ~62% Difference

**Article:** "Diabetes Agents and Their Impact on Cardiovascular Disease"  
**Client:** Current Opinion in Endocrinology, Diabetes and Obesity (LWW)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | DTD / Schema | 100% | art560 vs JATS |
| 2 | Journal Metadata | 100% | ANTHRO instead of MED |
| 3 | Article Metadata | 80% | Wrong identifiers |
| 4 | Title & Authors | 60% | Unstructured |
| 5 | Abstract | 20% | Content preserved |
| 6 | Body Text | 15% | Well-preserved |
| 7 | Section Structure | 70% | Flat structure |
| 8 | Tables | 30% | Data present; format differs |
| 9 | References | 50% | Present but different format |

### Key Differences

- **Identical pattern** to MCP_280603 XML report (same publisher/tool behavior)
- **Body text highly preserved** (~85%)
- **Tables:** Data intact; XML wrappers differ
- **Standard DTD/journal/language issues**

---

## XML-7: MI_20250162 — ~62% Difference

**Article:** "Fractional Model in Mechanics"  
**Client:** Mechanics & Industry (EDP Sciences)  
**Overall Accuracy:** ~35% (Weighted: ~38%)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | DTD / Schema | 100% | art560 vs JATS |
| 2 | Journal Metadata | 100% | ANTHRO instead of MI |
| 3 | Article Metadata | 70% | Wrong identifiers |
| 4 | Authors | 80% | Severely corrupted author records |
| 5 | Abstract | 20% | Content preserved |
| 6 | Body Text | 20% | Word omissions; formatting loss |
| 7 | Equations | 90% | Catastrophically degraded |
| 8 | Figures | 80% | Missing or broken |
| 9 | References | 50% | Format mismatch |

### Key Differences

- **Author records:** Severely corrupted (names split/merged incorrectly)
- **Equations:** Math-heavy paper — equations catastrophically degraded in Tool
- **Body text:** Notable word omissions beyond standard pattern
- **Figures:** Missing graphic references
- **Standard DTD/journal identity issues**

---

## XML-8: RADIOPRO_20260017 — ~65% Difference

**Article:** "Preliminary Assessment of Radiation Dose Levels and Potential Health Risks in Thermal Spa Environments"  
**Client:** Radioprotection (EDP Sciences)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | DTD / Schema | 100% | art560 vs JATS |
| 2 | Journal Metadata | 100% | ANTHRO instead of radiopro |
| 3 | Article Metadata | 80% | Wrong DOI (10.1016 vs 10.1051) |
| 4 | Title & Authors | 60% | Garbled title; unstructured authors |
| 5 | Abstract | 40% | Superscript "4" → bibliographic cross-ref |
| 6 | Body Sections | 50% | Section headings garbled |
| 7 | Tables | 100% | **All 5 data tables missing** |
| 8 | Equations | 90% | Rendered as section titles |
| 9 | Email | 80% | Duplicated/garbled |
| 10 | References | 50% | Format mismatch |

### Critical Issues

- **All 5 data tables missing** — critical for a dose measurement paper
- **Email corruption:** `bellil.wafa@gmail.com` → `bellil.wafa@gmail.bellil.wafa@gmail.<ce:sup>com</ce:sup>`
- **Superscript error:** "4" in "10⁻⁴" incorrectly wrapped as bibliographic cross-reference (`<ce:cross-ref refid="bib0020">`)
- **Unit corruption:** `mSv h⁻¹` → `mSvh` (no space, no superscript)
- **Numeric merging:** `0.15 and 0.27` → `0.150.27` (merged)
- **Equations as section titles:** Mathematical formulas placed inside `<ce:section-title>` elements
- **°C symbols dropped** throughout
- **Garbled section headings** (first-letter truncation pattern)

---

## XML-9: SMDO_260009 — ~65% Difference

**Article:** "Engineering-objective-driven optimization modeling and decision analysis of cable force adjustment"  
**Client:** IJSMDO (EDP Sciences)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | DTD / Schema | 100% | art560 vs JATS |
| 2 | Journal Metadata | 100% | ANTHRO instead of smdo |
| 3 | Article Metadata | 0% | Content preserved (wrong element) |
| 4 | Front Matter Structure | 70% | `<head>` vs `<front>` |
| 5 | Body — Section Structure | 60% | `<ce:section>` vs `<sec>` |
| 6 | Body — Section Titles | 40% | ~15 headings garbled (truncation) |
| 7 | Body — Text | 5% | Content largely identical |
| 8 | Equations | 70% | `<ce:formula>` with **40+ local file paths** |
| 9 | Inline Math | 80% | Local SVG paths (`D:\Deepak\...`) |
| 10 | Figures | 90% | No `<fig>` elements |
| 11 | Tables | 40% | ~30% content misplaced in `<ce:legend>` |
| 12 | References | 60% | Missing authors in bibliography |

### Critical Issues

- **40+ absolute local file paths** for equation images:  
  `<ce:formula><mml:math altimg="D:\Deepak\...\si1.svg"/>` — will fail on any other system
- **~30% body content misplaced** inside table `<ce:legend>` elements
- **~15 garbled section titles** (first-letter truncation): "Unified odeling ramework" etc.
- **No section numbering** — all `<label>` elements missing
- **Copyright:** `type="unknown"` instead of CC-BY 4.0
- **Text content:** ~95% identical (body text well-preserved)
- **Table data:** Correct, but structural placement wrong

---

## XML-10: WCO_390311 — ~60% Difference

**Article:** "Oxidative Damage and Therapeutic Approaches in Multiple Sclerosis"  
**Client:** Current Opinion in Neurology (LWW)

### Section-wise Breakdown

| # | Section | % Diff | Key Issue |
|---|---------|:---:|---|
| 1 | DTD / Schema | 100% | JATS v1.2 vs art560 |
| 2 | Journal Metadata | 100% | ANTHRO instead of WCO |
| 3 | Article Metadata | 80% | Wrong identifiers |
| 4 | Cover Letter | 100% | **Incorrectly included in article XML** |
| 5 | Keywords | 70% | Single `<ce:para>` vs `<kwd-group>` |
| 6 | Body Text & Sections | 35% | Content identical; structure differs |
| 7 | Section Headings | 50% | ALL CAPS → numbered ("4Oxidative") |
| 8 | Citations | 60% | `<xref>[1–3]` → `<ce:cross-ref>1 2 3` |
| 9 | Chemical Formulas | 30% | `<sub>`/`<sup>` → `<ce:inf>`/`<ce:sup>` |
| 10 | References | 40% | Present; structural differences |

### Critical Issues

- **Cover letter content** included within the article XML body (should be separate)
- **Section headings:** ALL CAPS → numbered mixed-case with missing spaces (`"4Oxidative"`, `"5Therapeutic"`)
- **Citation format restructured:** `[1–3,4–6▪]` → individual `1 2 3 4 5 6` superscripts
- **Keywords:** Proper `<kwd>` elements → single comma-separated `<ce:para>`
- **Keyword separator error:** Period instead of comma between "ferroptosis. antioxidative"
- **Abstract content:** Identical text (well-preserved)
- **Body text content:** ~95% identical; differences are markup-only
- **Hyphenation changes:** `nonactivated` → `non-activated`, `antiferroptotic` → `anti-ferroptotic`

---

---

# Section-wise Cross-Article Comparison Tables

> Normalized section-level view of **% difference** across all articles, grouped by **Publisher** and **File Type**.  
> "—" indicates the section was not separately evaluated for that article. Averages are computed over available values only.

---

## Table 1: LWW — CE (DOCX) — 5 Articles

| # | Section | BCF_24198 | BCF_25028 | MCP_280603 | MED_320101 | WCO_390311 | **Avg** |
|:-:|---------|:---------:|:---------:|:----------:|:----------:|:----------:|:------:|
| 1 | Metadata / CE Notes | 30% | 30% | 100% | 100% | 100% | **72%** |
| 2 | Title | 0% | 0% | 0% | 0% | 0% | **0%** |
| 3 | Authors & Affiliations | 5% | 5% | 20% | 15% | 20% | **13%** |
| 4 | Abstract | 5% | 5% | 10% | 10% | 5% | **7%** |
| 5 | Keywords | — | — | — | — | 25% | **25%** |
| 6 | Section Headings | 10% | — | 40% | 35% | 40% | **31%** |
| 7 | Body Text | 3% | 2% | 10% | 8% | 10% | **7%** |
| 8 | Citations | 20% | 15% | 35% | 30% | 35% | **27%** |
| 9 | References | 30% | 25% | 55% | 50% | 55% | **43%** |
| 10 | Tables / Figures | 0% | 0% | 5% | 10% | — | **4%** |
| | **Overall Difference** | **12%** | **10%** | **35%** | **28%** | **32%** | **~23%** |

---

## Table 2: LWW — AS (DOCX) — 4 Articles

| # | Section | BCF_26027 | MCP_280603 | MED_320101 | WCO_390311 | **Avg** |
|:-:|---------|:---------:|:----------:|:----------:|:----------:|:------:|
| 1 | Metadata / CE Notes | 100% | — | — | — | **100%** |
| 2 | Title | 15% | 10% | 0% | 0% | **6%** |
| 3 | Authors & Affiliations | 60% | 20% | 15% | 25% | **30%** |
| 4 | Brief Title / Correspondence | 40% | — | — | — | **40%** |
| 5 | Acknowledgement Placement | 80% | — | — | — | **80%** |
| 6 | Abstract | 10% | 10% | 8% | 5% | **8%** |
| 7 | Keywords | 15% | — | — | 25% | **20%** |
| 8 | Section Headings | 40% | 40% | 35% | 40% | **39%** |
| 9 | Body Text | 8% | 8% | 5% | 10% | **8%** |
| 10 | Citations | 30% | 35% | 30% | 35% | **33%** |
| 11 | References | 55% | 55% | 50% | 55% | **54%** |
| 12 | Tables / Figures | 5% | — | 10% | — | **8%** |
| 13 | Back Matter | 25% | — | — | — | **25%** |
| | **Overall Difference** | **30%** | **30%** | **25%** | **30%** | **~29%** |

---

## Table 3: LWW — AS (XML) — 4 Articles

| # | Section | BCF_26027 | MCP_280603 | MED_320101 | WCO_390311 | **Avg** |
|:-:|---------|:---------:|:----------:|:----------:|:----------:|:------:|
| 1 | DTD / Schema | 100% | 100% | 100% | 100% | **100%** |
| 2 | Journal Metadata | 70% | 100% | 100% | 100% | **93%** |
| 3 | Article Metadata | 60% | 80% | 80% | 80% | **75%** |
| 4 | Title & Authors | 30% | 60% | 60% | 80% | **58%** |
| 5 | Abstract | 15% | 20% | 20% | 5% | **15%** |
| 6 | Keywords | — | — | — | 70% | **70%** |
| 7 | Body Text | 15% | 15% | 15% | 35% | **20%** |
| 8 | Section Headings / Structure | 30% | 70% | 70% | 50% | **55%** |
| 9 | Citations / Cross-refs | — | 60% | — | 60% | **60%** |
| 10 | Tables | 20% | — | 30% | — | **25%** |
| 11 | References | 50% | 50% | 50% | 40% | **48%** |
| | **Overall Difference** | **55%** | **62%** | **62%** | **60%** | **~60%** |

---

## Table 4: EDP Sciences — CE (DOCX) — 3 Articles

| # | Section | AP_20250107 | RADIOPRO_20260017 | SMDO_260009 | **Avg** |
|:-:|---------|:----------:|:-----------------:|:-----------:|:------:|
| 1 | Title | 10% | 40% | 30% | **27%** |
| 2 | Authors & Affiliations | 15% | 20% | 10% | **15%** |
| 3 | Abstract | 15% | 15% | 100% | **43%** |
| 4 | Keywords | 20% | 25% | 5% | **17%** |
| 5 | Body Text (combined) | 11% | 14% | 11% | **12%** |
| 6 | Back Matter | 20% | — | 50% | **35%** |
| 7 | References | 55% | 55% | 55% | **55%** |
| | **Overall Difference** | **30%** | **35%** | **25%** | **~30%** |

---

## Table 5: EDP Sciences — AS (XML) — 5 Articles

| # | Section | AP | KMAE | MI | RADIO | SMDO | **Avg** |
|:-:|---------|:---:|:----:|:---:|:-----:|:----:|:------:|
| 1 | DTD / Schema | 100% | 100% | 100% | 100% | 100% | **100%** |
| 2 | Journal Metadata | 100% | 100% | 100% | 100% | 100% | **100%** |
| 3 | Article Metadata | 90% | 60% | 70% | 80% | 0% | **60%** |
| 4 | Title & Authors | 70% | 30% | 80% | 60% | 70% | **62%** |
| 5 | Abstract | 40% | 20% | 20% | 40% | — | **30%** |
| 6 | Keywords | 60% | — | — | — | — | **60%** |
| 7 | Body Text & Structure | 95% | 15% | 20% | 50% | 35% | **43%** |
| 8 | Tables | 30% | 40% | — | 100% | 40% | **53%** |
| 9 | Figures | 100% | 80% | 80% | — | 90% | **88%** |
| 10 | Equations | 70% | — | 90% | 90% | 75% | **81%** |
| 11 | References | 30% | 50% | 50% | 50% | 60% | **48%** |
| | **Overall Difference** | **65%** | **52%** | **62%** | **65%** | **65%** | **~62%** |

---

## Table 6: Thieme — AS (XML) — 1 Article (CATASTROPHIC FAILURE)

| # | Section | ACI_202509ra0300 |
|:-:|---------|:----------------:|
| 1 | DTD / Schema | 100% |
| 2 | Journal Metadata | 100% |
| 3 | Article Identifiers | 100% |
| 4 | Title | 100% |
| 5 | Authors & Affiliations | 100% |
| 6 | Correspondence | 100% |
| 7 | Abstract | 100% |
| 8 | Keywords | 100% |
| 9 | Body Text | 100% |
| 10 | Tables | 100% |
| 11 | References | 100% |
| | **Overall Difference** | **~99%** |

---

## Grand Summary: Average Section Difference by Publisher & Type

| Section | LWW CE-DOCX | LWW AS-DOCX | LWW AS-XML | EDP CE-DOCX | EDP AS-XML | Thieme XML |
|---------|:-----------:|:-----------:|:----------:|:-----------:|:----------:|:----------:|
| Metadata / DTD | 72% | 100% | 100% | — | 100% | 100% |
| Title / Title & Authors | 0% | 6% | 58% | 27% | 62% | 100% |
| Authors & Affiliations | 13% | 30% | *(in above)* | 15% | *(in above)* | 100% |
| Abstract | 7% | 8% | 15% | 43% | 30% | 100% |
| Keywords | 25% | 20% | 70% | 17% | 60% | 100% |
| Section Headings | 31% | 39% | 55% | — | — | — |
| Body Text | 7% | 8% | 20% | 12% | 43% | 100% |
| Citations | 27% | 33% | 60% | — | — | — |
| References | 43% | 54% | 48% | 55% | 48% | 100% |
| Tables / Figures | 4% | 8% | 25% | — | 70% | 100% |
| **Overall Average** | **~23%** | **~29%** | **~60%** | **~30%** | **~62%** | **~99%** |

---

---

# Cross-Report Analysis

## Pattern Analysis by Publisher

### LWW (Wolters Kluwer) — 12 Reports (4 CE + 4 AS DOCX + 4 AS XML)

| Pattern | Consistency |
|---------|:-----------:|
| Heading ALL CAPS change | 11/12 reports |
| Citation bracket→superscript | 11/12 reports |
| Reference duplication | 8/12 reports |
| Cover letter inclusion (AS) | 2/12 reports |
| Wrong journal ANTHRO (XML) | 4/4 XML reports |

### EDP Sciences — 9 Reports (4 CE + 5 AS XML)

| Pattern | Consistency |
|---------|:-----------:|
| First-letter truncation in Expected | 4/4 CE reports |
| Reference duplication in Tool | 4/4 CE reports |
| Wrong DTD art560 (XML) | 5/5 XML reports |
| Wrong journal ANTHRO (XML) | 5/5 XML reports |
| Local file paths in equations (XML) | 1/5 XML reports (SMDO) |
| Garbled headings (XML) | 3/5 XML reports |

### Thieme — 1 Report

| Pattern | Observation |
|---------|-------------|
| Complete failure | Tool generated empty stub from wrong journal entirely |
| 0% content preserved | Catastrophic — no element matching |

---

## Error Severity Distribution

| Severity | Count | Examples |
|----------|:-----:|---------|
| 🔴 **Critical** (data loss/corruption) | 38 instances | On/off 1825→5, H2 dropped, tables missing, LCC 10⁶ vs 10⁻⁶ |
| 🟡 **Major** (structural/format) | 45+ instances | Wrong DTD, wrong journal, content in wrong element |
| 🟢 **Minor** (cosmetic) | 100+ instances | Heading case, hyphenation, separator changes |

---

## Tool Performance Summary

| Metric | CE (DOCX) | AS (DOCX) | AS (XML) |
|--------|:---------:|:---------:|:--------:|
| **Body text preservation** | ~90% | ~90% | ~85% |
| **Structural fidelity** | ~70% | ~65% | ~20% |
| **Metadata accuracy** | ~60% | ~55% | ~5% |
| **Reference handling** | ~45% (duplication) | ~45% (duplication) | ~50% (format mismatch) |
| **Numeric data integrity** | ~85% | ~90% | ~80% |
| **Figure/Table handling** | ~90% | ~90% | ~40% |

---

## Recommendations

1. **XML Schema:** Tool consistently outputs Elsevier art560 DTD — needs correction to target publisher DTD (JATS for EDP, Thieme XSD for Thieme, etc.)
2. **Journal Identity:** `<jid>ANTHRO</jid>` hardcoded — must be dynamically set per target journal
3. **Reference Duplication:** Systematic bug in CE/AS DOCX outputs — each reference appears twice
4. **"H2" Entity Handling:** RADIOPRO report shows subscript/entity handling bug dropping "H2" throughout
5. **Numeric Value Preservation:** Critical values dropped (8.5%, 1.7%, dose ranges) — needs validation step
6. **Abstract Handling:** SMDO CE report missing entire abstract — catastrophic omission
7. **ACI Report:** Complete failure requires investigation — likely wrong article/template matched
8. **Local File Paths:** SMDO XML has 40+ `D:\Deepak\...` paths — must use relative/placeholder paths
9. **Body Placement (XML):** Content routinely placed in `<ce:abstract>` instead of `<body>` — structural routing error

---

## Final Overall Statistics

| Category | Reports | Average Diff | Best | Worst |
|----------|:-------:|:---:|:---:|:---:|
| CE (DOCX) | 8 | ~26% | BCF_25028 (10%) | MCP_280603 / RADIOPRO (35%) |
| AS (DOCX) | 4 | ~29% | MED_320101 (25%) | BCF_26027 / MCP / WCO (30%) |
| AS (XML) | 10 | ~65% | KMAE_260029 (52%) | ACI_202509ra0300 (99%) |
| **All Reports** | **22** | **~44%** | **BCF_25028_CE (10%)** | **ACI_202509ra0300 (99%)** |

### Difference Distribution

```
 0-10%  ██ (1 report: BCF_25028_CE)
11-20%  ██ (1 report: BCF_24198_CE)
21-30%  ██████████████ (7 reports: AP_CE, MED_CE, SMDO_CE, BCF_26027_AS, MCP_AS, MED_AS, WCO_AS)
31-40%  ██████ (3 reports: MCP_CE, RADIOPRO_CE, WCO_CE)
41-50%  (0 reports)
51-60%  ██████ (3 reports: BCF_26027_XML, KMAE_260029, WCO_XML)
61-70%  ██████████████ (7 reports: AP_XML, MCP_XML, MED_XML, MI_XML, RADIOPRO_XML, SMDO_XML, WCO_XML*)
71-80%  (0 reports)
81-90%  (0 reports)
91-100% ██ (1 report: ACI_202509ra0300)
```

---

*Report generated from 22 individual comparison files. Each percentage represents estimated structural + content difference between Expected and Tool-generated outputs.*
