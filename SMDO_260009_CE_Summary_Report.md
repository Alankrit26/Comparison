# SMDO_260009 — CE (DOCX) Comparison Report

**Article:** "Engineering-Objective-Driven Optimization Modeling and Decision Analysis of Cable Force Adjustment"  
**Client:** International Journal for Simulation and Multidisciplinary Design Optimization (IJSMDO, EDP Sciences)  
**Files:** `SMDO_260009_CE_Expected.docx` (263 paragraphs) vs `SMDO_260009_CE_Tool-generated.docx` (264 paragraphs)

---

## Section-wise Comparison

| # | Section | % Difference | Key Issue |
|---|---------|:---:|---|
| 1 | Title | 30% | Expected garbles title (first letters dropped); Tool adds "fx1" |
| 2 | Authors & Affiliations | 10% | Tool drops postal code "2060-10010" |
| 3 | Abstract | 100% | **Tool drops entire abstract text** |
| 4 | Keywords | 5% | Minor formatting difference |
| 5 | Introduction | 5% | Nearly identical |
| 6 | Methodology (Sec 2) | 20% | Expected garbles all sub-headings |
| 7 | Case Studies (Sec 3) | 15% | **Tool drops numeric values**; Expected garbles headings |
| 8 | Discussion & Conclusions | 3% | Nearly identical |
| 9 | Author Contributions | 50% | Expected drops contribution category labels |
| 10 | References | 55% | **Tool duplicates all 22 refs**; Expected drops author names |

---

## Critical Errors

### Tool-Generated: Entire Abstract Text Missing

| Expected | Tool-generated |
|----------|---------------|
| Full 12-line abstract paragraph | `Abstract` heading + `Keywords` heading only — **no abstract body** ❌ |

The abstract section is entirely empty in the Tool output. Only the word "Abstract" and "Keywords" appear.

### Tool-Generated: Numeric Values Dropped

| Location | Expected | Tool-generated | Severity |
|----------|----------|---------------|:--------:|
| Case II: relative deviation | `about 8.5%` | `about ` (empty) ❌ | 🔴 |
| Case II: SQP max deviation | `about 1.7%` | `about ` (empty) ❌ | 🔴 |
| Affiliation postal code | `BP 2060-10010 Troyes` | `BP  Troyes` (dropped) ❌ | 🟡 |

### Expected: Systematic First-Letter Truncation in Headings

The Expected file drops the first letter of most capitalized words in headings/titles:

| Expected (garbled) | Tool-generated (correct) |
|-------------------|-------------------------|
| `Engineering-bjective-riven ptimization odeling and ecision nalysis of able orce djustment` | `Engineering-Objective-Driven Optimization Modeling and Decision Analysis of Cable Force Adjustment` |
| `Unified odeling ramework ased on the nfluence atrix` | `Unified Modeling Framework Based on the Influence Matrix` |
| `Definition of ecision ariables and esponse pace` | `Definition of Decision Variables and Response Space` |
| `Accuracy-riented ontinuous ptimization odel` | `Accuracy-Oriented Continuous Optimization Model` |
| `Objective unction efinition` | `Objective Function Definition` |
| `Constraints and easible egion` | `Constraints and Feasible Region` |
| `Efficiency-riented iscrete ptimization odel` | `Efficiency-Oriented Discrete Optimization Model` |
| `Relationship etween the wo ptimization odels` | `Relationship Between the Two Optimization Models` |
| `Case tudies and omparative nalysis` | `Case Studies and Comparative Analysis` |
| `Case I: ccuracy-riented able orce djustment` | `Case I: Accuracy-Oriented Cable Force Adjustment` |
| `Engineering ackground` | `Engineering Background` |
| `Construction of the nfluence atrix` | `Construction of the Influence Matrix` |
| `Case II: fficiency-riented able orce djustment` | `Case II: Efficiency-Oriented Cable Force Adjustment` |

This affects **~20+ headings** throughout the document.

---

## Detailed Section Analysis

### Title & Front Matter

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Title | Garbled (first letters dropped) | Correct ✅ |
| Extra element | None | `fx1` inserted after template line ❌ |
| Abstract body | Present (full text) | **MISSING** ❌ |
| Keywords prefix | `Keywords:` with colon | `Keywords` then content on next line |

### Authors & Affiliations

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Author format | `Yufeng Xu 1, Ao Liu1...` | `Yufeng Xu 1,, Ao Liu1...` (extra comma) |
| Affiliation 2 | `BP 2060-10010 Troyes, France` | `BP  Troyes, France` (code dropped) ❌ |
| Asterisk | After "Xu 1" (no asterisk visible in Expected) | After "Xu 1," (visible) |

### Body Text — Model Name References

Within the body text, the Expected file also garbles model names:

| Expected | Tool-generated |
|----------|---------------|
| `ccuracy-riented ontinuous ptimization odel` | `Accuracy-Oriented Continuous Optimization Model` |
| `fficiency-riented iscrete ptimization odel` | `Efficiency-Oriented Discrete Optimization Model` |

These garbled phrases appear **~10 times** in body paragraphs (not just headings).

### Equations

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Numbering | No numbers (tab-indented) | Numbered: `(1)`, `(2)`, `(3)`... through `(23)` |
| Format | Tab + whitespace | Indent + `(n)` |
| Content | Symbols not rendered (empty placeholders) | Same (empty placeholders) |

Both files have equation content reduced to whitespace/placeholders (inherent DOCX text extraction limitation).

### Figure & Table References

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Figure label | `Fig 1` (no period) | `Fig. 1` (with period) ✅ |
| Figure placement | `Fig. 1 General elevation...` | `Fig. 1. General elevation...` (extra period) |
| Figure grouping | Figs 1–4 listed together | Figs listed separately with blank line |

### Table Notes — Formula Garbling in Expected

| Expected | Tool-generated |
|----------|---------------|
| `Deviation =(Theoretical able orce  easured able orce)/Theoretical able orce×100%` | `Deviation░=░(Theoretical Cable Force - Measured Cable Force) / Theoretical Cable Force×100%` |

Expected drops "C", "F", "M" from "Cable Force", "Measured" etc.

### Case II Results

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Deviation value (3.3.1) | `about 8.5%` | *(empty — value dropped)* ❌ |
| SQP max deviation | `about 1.7%` | *(empty — value dropped)* ❌ |
| "completedbridge" | One instance missing hyphen | `completed-bridge` (consistent) |

---

## Author Contribution Statement

| Expected | Tool-generated |
|----------|---------------|
| `Conceptualization, Y.X. , A.L. and Q.W.; ethodology, Y.X. , A.L., Q.W. and A.C.; , Q.W. and A.L.; , Y.X. , A.L. and Q.W.; analysis, A.L. , Q.W.and A.C.; , A.L. and A.C.; , Y.X.; curation, A.L.; —original draft preparation, A.L. and Q.W.; —review and editing, Y.X. and A.L.; , Q.W.; , Y.X. and A.C.; administration, Y.X. and A.C.; acquisition, Y.X.` | `Conceptualization, Y.X. , A.L. and Q.W.; methodology, Y.X. , A.L., Q.W. and A.C.; software, Q.W. and A.L.; validation, Y.X. , A.L. and Q.W.; formal analysis, A.L. , Q.W.and A.C.; investigation, A.L. and A.C.; resources, Y.X.; data curation, A.L.; writing—original draft preparation, A.L. and Q.W.; writing—review and editing, Y.X. and A.L.; visualization, Q.W.; supervision, Y.X. and A.C.; project administration, Y.X. and A.C.; funding acquisition, Y.X.` |

Expected drops contribution category labels: "methodology" → "ethodology", "software" → *(empty)*, "validation" → *(empty)*, "formal" → *(empty from "formal analysis")*, "investigation" → *(empty)*, "resources" → *(empty)*, "data" → *(just "curation")*, "writing" → *(just "—original draft preparation")*, "visualization" → *(empty)*, "supervision" → *(empty)*, "project" → *(just "administration")*, "funding" → *(just "acquisition")*

---

## References

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Total entries | 22 | **44** (each ref listed twice) |
| Format | Unnumbered, author–title–journal | Paired: unnumbered + `[n]` bracketed copy |
| Author names (Expected) | Many first authors dropped: `ambe` instead of `Martins, Lambe`; many refs start directly with title | Present in Tool |
| Missing authors in Expected | Refs 1, 2, 3, 5, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22 — first author(s) missing | All authors present in Tool |

### Specific Reference Errors in Expected

| Ref # | Expected (garbled) | Tool (correct) |
|-------|-------------------|----------------|
| 1 | `ambe, Multidisciplinary design...` | `Martins, Lambe, Multidisciplinary design...` |
| 2 | `Surrogate-based analysis...` (no authors) | `Queipo, Haftka, Shyy, Goel, Vaidyanathan, Tucker, Surrogate-based...` |
| 3 | `A review of surrogate assisted...` (no authors) | `Diaz-Manriquez, Toscano, Hugo Barron-Zambrano, Tello-Leal, A review...` |
| 5 | `Topology optimization of...` (no authors) | `Wu, Sigmund, Groen, Topology optimization...` |
| 6 | `A review of multi-criteria...` (no authors) | `Penades-Pla, Garcia-Segura, Marti, Yepes, A review...` |

---

## Back Matter Differences

| Aspect | Expected | Tool-generated |
|--------|----------|---------------|
| Data availability heading | `Data availability` | `Data availability statement` |
| Funding punctuation | Standard period `.` | Chinese period `。` ❌ |
| Spacing after "Funding" | Normal | Extra blank line |

---

## Added / Removed / Modified Elements

### Added in Tool (not in Expected)

- `fx1` element after template line
- Equation numbers `(1)` through `(23)`
- Periods after "Fig" (`Fig. 1.` format)
- Full author contribution category labels
- Complete author names in all references
- Duplicate `[n]` entries for all 22 references (44 total)
- `statement` in "Data availability statement"

### Removed from Tool (present in Expected)

- **Entire abstract paragraph** ❌
- Postal code `2060-10010`
- Numeric values: `8.5%` and `1.7%`
- Consistent formatting without extra commas

### Modified in Tool

| Element | Expected → Tool |
|---------|----------------|
| Title | Garbled → Correct |
| All headings (~20) | First-letter-truncated → Correct |
| Model names in body | Garbled → Correct |
| Author contributions | Truncated labels → Full labels |
| Reference authors | Dropped → Present |
| Table note formulas | Garbled → Correct |
| Figure references | `Fig 1` → `Fig. 1.` |

---

## Shared Issues

| Issue | Both Files |
|-------|-----------|
| Equation content | Both show only placeholders/whitespace (DOCX text extraction) |
| Mathematical symbols | Not rendered in either file |

---

## Overall Percentage Difference: ~25%

| Metric | Assessment |
|--------|-----------|
| Content preservation | ~85% (body text largely shared) |
| Structure preservation | ~90% (section structure matches closely) |
| Data integrity (Expected) | ~70% (**title + all headings garbled; author names dropped in refs; contribution labels dropped**) |
| Data integrity (Tool) | ~80% (**abstract missing; two numeric values dropped; postal code dropped**) |
| References | ~50% (both have issues: Expected drops authors; Tool duplicates all) |
| Severity | 🟡 **Moderate** — both have significant but different errors |

---

## Summary

| File | Primary Error Pattern | Impact |
|------|----------------------|--------|
| **Expected** | Systematic first-letter truncation in all headings (~20), model name references (~10), table notes, author contributions, and reference author names | Formatting/readability — affects professional appearance but text is recoverable |
| **Tool** | **Entire abstract missing**; two critical percentage values dropped (8.5%, 1.7%); postal code dropped; references duplicated (44 entries); extra `fx1` element | **Data loss** — abstract absence is critical for publication; missing values affect results interpretation |

The Expected file has more widespread (but less severe) errors — systematic first-letter drops across headings and references. The Tool file has fewer but more impactful errors — the missing abstract is a **publication-blocking** deficiency, and the dropped numeric values in the results section compromise scientific integrity.
