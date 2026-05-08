# MCP_280603 CE (Copy-Edited) Comparison Report

**Article:** "Sleep in the intensive care unit"  
**Authors:** Eugenia Y. Lee, M. Elizabeth Wilcox  
**Files Compared:** `MCP_280603_CE_Expected.docx` vs `MCP_280603_CE_Tool-generated.docx`

---

## Executive Summary

Both files contain the same article. The Expected file is the **publisher's copy-edited version** with structured `<BIB>` tags and CE-specific formatting, but with **multiple words/phrases dropped** during copy-editing. The Tool-generated file is an **author-formatted manuscript** with parenthetical citations, annotation markers, and duplicated references. Both files share many of the same textual omissions (dropped words), indicating similar processing errors.

---

## Section-by-Section Comparison

### 1. Document Header & Metadata (~75% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| CE Notes | Absent (removed vs AS version) | Not present |
| Article type marker | `fla` | Not present |
| Journal/DOI | `MCP MCP280603` / `10.1097/MCP.0000000000000912` | Not present |
| Running headers | Present | Not present |
| Word counts | Not present | `Word Count: 2662` |
| Author format | Superscript letters (a, b) | Superscript numbers (1, 2) with degrees |
| Correspondence phone | `Tel: +416 603 5800 ext. 6203` | `T: -5800 ext. 6203` (**truncated — missing 416 603**) |
| Affiliation "Toronto, Canada" | Missing from aff "a" | Present in both |

**Key Issues:**
- Tool truncates phone number to `-5800 ext. 6203` (missing area code/prefix)
- Expected omits "Toronto, Canada" from affiliation (a)

---

### 2. Abstract (~10% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| "multicentre" (Summary) | Dropped → `larger  trials` | Present ✓ `larger multicentre trials` |
| "randomized" (Recent findings) | Present ✓ `randomized controlled trial` | Dropped → `one recent  controlled trial` |
| "Summary:" spacing | Space after colon | No space: `Summary:Further` |

**Both files have one word dropped in the abstract, but different words.**

---

### 3. Keywords (~15% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Label | `Keywords:` | `Key Words:` |
| Order | circadian rhythm; critical illness; intensive care; sleep | sleep; critical illness; circadian rhythm; intensive care |

---

### 4. Key Points Placement (~30% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Position | **Before** INTRODUCTION | **After** Conclusions |
| Heading | `KEY POINTS` (all caps) | `Key points` (sentence case) |
| Content | Identical ✓ | Identical ✓ |

---

### 5. Section Headings (~40% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Main headings | ALL CAPS | Title Case |
| Sub-headings | Sentence case | Title Case |
| Conclusion heading | `CONCLUSION` (singular) | `Conclusions` (plural) |

---

### 6. Body Text — Dropped Words/Phrases (Critical Errors)

Both files exhibit words/phrases that are **dropped** (replaced by whitespace or omitted). Below is a comprehensive comparison:

#### Words Dropped in EXPECTED (not in Tool):

| Location | Missing Text | Expected Shows | Tool Shows |
|----------|-------------|----------------|------------|
| Abstract Summary | "multicentre" | `larger  trials` | `larger multicentre trials` ✓ |
| Normal Sleep section | "behavioural" | `during  wakefulness` | `during behavioural wakefulness` ✓ |
| Consequences heading | "centred" | `patient- outcomes` | `patient-centred outcomes` ✓ |
| Immune section | "caecal" | `the  ligation puncture` | `the caecal ligation puncture` ✓ |
| Immune section | "behavioural" | `anticipate  activity` | `anticipate behavioural activity` ✓ |
| Glycemic heading | "glycemic" | `Disruptions in  control` | `Disruptions in Glycemic Control` ✓ |
| Glycemic section | "glycemic" | `changes in  homeostasis` | `changes in glycemic homeostasis` ✓ |
| Glycemic section | "glycemic" | `improved  control` | `improved glycemic control` ✓ |
| Glycemic section | "hyperglycemia" | `patients,  is a common` | `patients, hyperglycemia is a common` ✓ |
| Glycemic section | "glycemic" | `and  control is of special` | `and glycemic control is of special` ✓ |
| Glycemic section | "glycemic" | (in relation to  control) | (in relation to glycemic control) ✓ |
| Glycemic section | "While" | `existing literature has yet` | `While existing literature has yet` ✓ |
| Glycemic section | "While" | `this study introduces` | `While this study introduces` ✓ |
| Delirium section | "While" | `sleep and circadian rhythm disruption are...` | `While sleep and circadian rhythm...` ✓ |
| Delirium section | "center/case-control" | `single  casecontrol` | `single center case-control` ✓ |
| Interventions section | "While" | (missing from sentence start) | `While a general approach...` ✓ |
| Nonpharm section | "multicentre" | `Large,  studies` | `Large, multicentre studies` ✓ |
| Pharm section | "anesthetic" | `analgesic, , and sympatholytic` | `analgesic, anesthetic, and sympatholytic` ✓ |
| Pharm section | "randomised" | `In a  controlled trial` | `In a randomised controlled trial` ✓ |
| Pharm section | "multicentre" | `conducted a , double-blind` | `conducted a multicentre, double-blind` ✓ |
| Ref 1 title | "Sleep Stages" | `Physiology, .` | `Physiology, Sleep Stages.` ✓ |
| Ref 2 title | "'Chronomics'" | Missing from AT field | Present ✓ |
| Conflicts of interest | "None" | Just `.` (period only) | `none` |

#### Words Dropped in TOOL (not in Expected):

| Location | Missing Text | Tool Shows | Expected Shows |
|----------|-------------|------------|----------------|
| Abstract | "randomized" | `one recent  controlled trial` | `randomized controlled trial (RCT)` ✓ |
| Normal Sleep | "90 min" | `every .` | `every 90 min.` ✓ |
| Normal Sleep | "24 h" | `roughly .` | `roughly 24░h.` ✓ |
| Glycemic section | "24 h" → "24 hours" | `disruption ( to a few days)` | `disruption (24░h to a few days)` ✓ |
| Immune section | "48 hrs" | `first  after shock` | `first 48░h after shock` ✓ |
| Clock genes | "PER1-3 and CRY1-2" | `PER and CRY` (truncated) | `PER1-3 and CRY1-2` ✓ |
| Pharm section | "21:00" | `at 21: for 14` | `at 21:00░h for 14` ✓ |
| Pharm section | "48 h" | `within  of ICU admission` | `within 48░h of ICU admission` ✓ |
| Nonpharm section | "seven" | (duration of  days) — `median duration of seven days` check | present ✓ |
| Phone number | "416-603" | `T: -5800` | `Tel: +416 603 5800` ✓ |

---

### 7. Body Text — Stylistic Differences (~15%)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Hyphenation | Closed: `nonrapid`, `nonseptic`, `sleepwake`, `casecontrol` | Hyphenated: `non-rapid`, `non-septic`, `sleep-wake`, `case-control` |
| Compound terms | `hypothalamopituitaryadrenal`, `postimplementation` | `hypothalamo-pituitary-adrenal`, `post-implementation` |
| "well established" | No hyphen | `well-established` |
| "premorbid" | `premorbid` | `pre-morbid` |
| Time units | Abbreviated: `90 min`, `24 h`, `48 h` | Full words (but often dropped) |
| Alpha symbol | Missing: `-2-adrenergic` | Present: `α–2-adrenergic` ✓ |
| Year citations | Removed: `Lachmann et al. studied` | Present: `Lachmann et al. (2021) studied` |
| Year citations | `Acuña-Fernández  also showed` | `Acuña-Fernández and colleagues (2020) also showed` |
| Table/Figure refs | Duplicated: `Table 1 Table 1`, `Fig. 1 Figure 1` | Single: `Table 1`, `Figure 1` |
| SCN expansion | Removed 2nd expansion: `The SCN regulates` | Kept: `The suprachiasmatic nucleus (SCN) regulates` |

---

### 8. Citation Format (~35% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Style | Brackets: `[1]`, `[3,5]` | Parentheses: `(1)`, `(3,5)` |
| Annotation markers | Not in citations | `*` and `**` in citations: `(11*)`, `(27**)` |
| Year in text | Removed from most citations | Present: `Patel et al. (2022)` |

---

### 9. References (~55% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Total refs | 43 (structured `<BIB>` tags) | 58 entries (duplicated formats + annotations) |
| Format | `<BIB>` with S/F/AT/JT/V/D/P/N fields | Two parallel formats (numbered + bracketed) |
| Annotations | Inline `N` field within BIB | Separate numbered entries (`[5]*`, `[13]*`) |
| PubMed notes | Present on all refs | Not present |
| Uncited References | Not present | Present (31 items: [1,4,11,...,58]) |
| Extra refs (44–58) | Not present | Present (15 additional) |
| Ref 8 journal | `PLoS ` (dropped "ONE") | `PLoS ONE` ✓ |

---

### 10. Figures & Tables (~40% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Figure reference style | `Fig. 1 Figure 1` (duplicated) | `Figure 1` |
| Figure legend section | After references (inline) | Before references (`Figure Legend` heading) |
| Image marker | `gr1` | Not present |

---

### 11. Back Matter (~30% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Acknowledgements | Separate heading + `None.` | Inline: `Acknowledgements: none` |
| Financial support | Separate heading + `None.` | Inline: `Financial support and sponsorship: none` |
| Conflicts of interest | Shows only `.` (None dropped) | `Conflicts of interest: none` |

---

## Summary Table

| Section | % Difference | Severity |
|---------|:---:|:---:|
| Document Header & Metadata | ~75% | Moderate |
| Abstract | ~10% | Moderate |
| Keywords | ~15% | Low |
| Key Points Placement | ~30% | Moderate |
| Section Headings | ~40% | Low |
| Body Text — Dropped Words | ~20% | **Critical** |
| Body Text — Stylistic | ~15% | Low |
| Citation Format | ~35% | Moderate |
| References | ~55% | High |
| Figures & Tables | ~40% | Moderate |
| Back Matter | ~30% | Low |

---

## Overall Percentage Difference: ~35%

---

## Critical Issues Summary

1. **Expected drops ~20+ words/phrases** — "glycemic" (×5), "multicentre" (×3), "behavioural" (×2), "While" (×4), "caecal", "anesthetic", "randomised", "hyperglycemia", "Sleep Stages", "centred", "center", "'Chronomics'", "None" (conflicts)
2. **Tool drops ~8 words/values** — "randomized", "90 min", "24 h" (×2), "48 h" (×2), "PER1-3/CRY1-2" truncated, "00" from 21:00, phone number prefix "416-603"
3. **References duplicated in Tool** — 58 entries vs 43, with annotation notes as separate numbered entries
4. **Uncited References section** added in Tool (31 items, refs 44–58 extra)
5. **Key Points relocated** — Before Introduction (Expected) → After Conclusions (Tool)
6. **Phone number truncated** in Tool: `T: -5800` instead of full `+416 603 5800`
7. **Conflicts of interest content missing** in Expected (just a period, no "None")
8. **α symbol missing** in Expected's pharmacological section
9. **"PLoS ONE"** → `PLoS ` in Expected ref 8 ("ONE" dropped)
10. **Hyphenation conventions differ** throughout (closed compounds vs hyphenated)
