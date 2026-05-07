# BCF-26-027 XML Comparison Report

**Expected File:** `BCF_26027_Expected.xml`
**Tool-Generated File:** `BCF_26027_AS_Tool-generated.xml`

---

## Section-wise Comparison Summary

| # | Section | % Difference |
|---|---------|:------------:|
| 1 | Document Structure / DTD | **100%** |
| 2 | Journal Metadata | **70%** |
| 3 | Article Metadata | **60%** |
| 4 | Title | **10%** |
| 5 | Authors & Affiliations | **80%** |
| 6 | Abstract | **30%** |
| 7 | Keywords | **10%** |
| 8 | Body / Sections | **40%** |
| 9 | Tables | **85%** |
| 10 | Figures | **100%** |
| 11 | References | **35%** |
| 12 | Back Matter / Appendix | **45%** |
| **Overall** | | **~55%** |

---

## 1. Document Structure / DTD — 100% Different

| Attribute | Expected | Tool-Generated |
|-----------|----------|----------------|
| DTD | JATS (Z39.96) v1.2 | Elsevier `art560.dtd` |
| Root element | `<article>` | `<simple-article>` |
| Structure | `<front>` / `<body>` / `<back>` | `<item-info>` / `<simple-head>` / `<body>` / `<simple-tail>` |
| Language | `xml:lang="en"` | `xml:lang=""` (empty) |
| Article type | `article-type="research-article"` | `docsubtype=""` (empty) |

- **Key Issue:** Entirely wrong DTD. This is a Lippincott Williams & Wilkins journal using JATS; the tool generated an Elsevier-format XML.

---

## 2. Journal Metadata — 70% Different

| Element | Expected | Tool-Generated |
|---------|----------|----------------|
| Journal ID | `MBC` (publisher-id) | `BCF` (jid) |
| Journal title | Blood Coagulation & Fibrinolysis | Missing |
| ISSN (print) | 0957-5235 | Missing |
| ISSN (electronic) | 1473-5733 | Missing |
| Publisher | Lippincott Williams & Wilkins, Hagerstown, MD | Missing |

- **Retained:** Article ID (`BCF-26-027`) and DOI (`10.1097/MBC.0000000000001433`) are correct.
- **Missing:** All journal-level metadata (title, ISSNs, publisher).

---

## 3. Article Metadata — 60% Different

| Element | Expected | Tool-Generated |
|---------|----------|----------------|
| Art-access-id | `01433` | Missing |
| Article version | `3` (Version of Record) | Missing |
| Article category | `Original article` | Missing |
| Publication date | Present (empty fields) | Missing entirely |
| Volume / Issue / Pages | `<volume/>`, `<issue/>`, 00–00 | Missing |
| History (received) | 26 January 2026 | Missing |
| History (accepted) | 3 April 2026 | Missing |
| Copyright | Full statement with © 2026 Wolters Kluwer | Empty `type=""`, only `year="2026"` |
| Supplemental content note | Present | Missing |
| Running headers | Present (in comments) | Misplaced as affiliation text |
| Correspondence | Full address + email | Generic "To whom correspondence should be addressed:" |

---

## 4. Title — 10% Different

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Case | Sentence case | Title Case |
| Text | "...bethesda...multicenter trial" | "...Bethesda...Multi-Center Trial" |
| Hyphenation | "multicenter" | "Multi-Center" |

- Core title content is preserved; only capitalization and hyphenation differ.

---

## 5. Authors & Affiliations — 80% Different

### Authors

| # | Expected (Surname, Given) | Tool-Generated |
|---|--------------------------|----------------|
| 1 | Mindiola Romero, Andres E. | **Reversed:** surname="Andres", given="E. Mindiola Romero" |
| 2 | Marlar, Richard A. | **Reversed:** surname="Richard", given="A. Marlar" |
| 3 | Rollins-Raval, Marian A. | **Not an author element** — embedded in affiliation text |
| 4 | Burns, Ian | **Not an author element** — embedded in affiliation text |
| 5 | Plumhoff, Elizabeth A. | **Not an author element** — embedded in affiliation text |
| 6 | NASCOLA collab | Present as affiliation text (partially correct) |

- **Critical:** Only 2 of 5 authors are tagged as `<ce:author>`, and both have **reversed surname/given-name**.
- **3 authors** (Rollins-Raval, Burns, Plumhoff) are crammed into an `<ce:affiliation>` element as plain text.

### Affiliations

| Expected | Tool-Generated |
|----------|----------------|
| 4 consolidated affiliations (a–d) | **13 fragmented** affiliation elements |
| (a) Dept. of Pathology, Univ. of New Mexico, Albuquerque, NM | Split into 3: aff0015 (Dept), aff0020 (Univ), aff0025 (City) |
| (b) Dept. of Pathology & Lab Med, Univ. of Vermont, Burlington, VT | Split into 3: aff0030, aff0035, aff0040 |
| (c) Precision BioLogic Inc., Dartmouth, NS, Canada | Split into 2: aff0045, aff0050 |
| (d) NASCOLA, Rochester, MN, USA | Split into 2: aff0055, aff0060 |
| Running header (in comment) | **Misplaced** as aff0065: "Brief Title:Comparison of FVIII Inhibitor Assays" |

---

## 6. Abstract — 30% Different

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Structure | 5 separate `<p>` elements | Single `<ce:simple-para>` with inline labels |
| Labels | None (implied by paragraph breaks) | Adds "Objective:", "Methods:", "Results:", "Conclusions:" |
| TOC abstract | Present ("Supplemental Digital Content...") | Missing |
| Terminology | "hemophilia A" | "HA" (abbreviated) |
| Terminology | "laboratories" | "labs" (informal) |
| Terminology | "coefficient of variation" | "coefficient of variation (CV)" |

- Text content is largely preserved but merged and slightly reworded.

---

## 7. Keywords — 10% Different

| Expected | Tool-Generated |
|----------|----------------|
| Bethesda assay | Bethesda assay |
| factor VIII assay | factor VIII assay |
| factor VIII inhibitor | factor VIII inhibitor |
| hemophilia A | Hemophilia A (capitalized) |

- Same 4 keywords; minor capitalization difference.

---

## 8. Body / Sections — 40% Different

### Structural Issues

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Section headings | Sentence/title case | ALL CAPS ("INTRODUCTION", "METHODS", "RESULTS") |
| "Materials and methods" | Single section with subsections | Separate empty "METHODS" section + subsections split out |
| Correspondence info | In `<author-notes>` (front matter) | **Misplaced** at start of `<body>` as plain paragraphs |
| Acknowledgment of support | In Acknowledgements (back) | **Duplicated** at start of body |
| Disclaimers / COI | In back matter | **Duplicated** at start of body AND in acknowledgment section |

### Text Content

- Body text is largely preserved with minor wording changes.
- Cross-references differ in format: Expected uses `[1]`, `[2,3]`, `[4–6]`; Tool uses superscripts `1`, `2,3`, `4,5,6`.
- En-dash ranges (`[4–6]`) converted to comma-separated (`4,5,6`) in some places.
- Special characters: Expected uses XML entities (`&#x2013;`, `&#x00B0;`); Tool uses HTML entities (`&ndash;`, `&deg;`).
- Thin spaces (`&#x200A;`) in Expected are rendered as `&thinsp;` in Tool.
- Some abbreviations differ: "hemophilia A" vs "HA", "laboratory" vs "lab".

---

## 9. Tables — 85% Different

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Tables 1–9 | Fully structured `<table-wrap>` with headers, rows, data | **Completely absent** — only referenced as "Table X" in text |
| Appendix table | Present (participating labs in `<table-wrap>`) | Present as `<ce:table>` (content preserved) |
| Table footnotes | Present for Tables 2, 3, 6, 9 | Missing (Tables 1–9 absent) |

- **Critical:** 9 of 10 tables are missing. Only the Appendix table (participating laboratories list) is present.

---

## 10. Figures — 100% Different

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Figure count | 5 (Figs. 1–5) | **0** |
| Figure elements | `<fig>` with `<label>`, `<caption>`, `<graphic>` | None |
| Graphic references | gr1.png – gr5.png | None |

- **Critical:** All 5 figures with captions and graphic links are completely absent.

---

## 11. References — 35% Different

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Count | 26 | 26 |
| Format | JATS `<ref>` / `<mixed-citation>` | Elsevier `<ce:bib-reference>` / `<sb:reference>` |
| Author parsing | Correct throughout | Multiple errors (see below) |
| DOIs | Present for most | Present for most |

### Reference Parsing Errors in Tool-Generated

| Ref # | Issue |
|-------|-------|
| 6 | Broken XML structure — author/contribution elements missing |
| 8 | Collab text not properly parsed; broken structure |
| 10 | Broken structure — journal title outside `<sb:host>` |
| 15 | surname="Core", given="R" (should be "R Core Team") |
| 17 | surname="Outliers", given="Komsta L." (completely garbled) |
| 18 | surname="Hemophilia", given="Batsuli G." (title text parsed as author name) |
| 19 | Authors combined into single surname field: "Kempton CL, Meeks SL" |
| 20 | surname="Inhibitors", given="Dimichele D." (title word parsed as surname) |
| 22 | Broken structure — title merged into host element |
| 23 | "Meijer P, the NASCOLA..." parsed as article title instead of author |
| 25 | Broken structure — title merged into host |
| 26 | Authors partially outside `<sb:contribution>` |

- **13 of 26 references** (50%) have structural or parsing errors.

---

## 12. Back Matter / Appendix — 45% Different

| Element | Expected | Tool-Generated |
|---------|----------|----------------|
| Acknowledgements | In `<back>` section | In `<body>` as `<ce:acknowledgment>` (also duplicated at body start) |
| Conflicts of interest | In Acknowledgements section | Separate `<ce:section>` within `<ce:acknowledgment>` |
| Appendix | In `<back>` with full lab table | In `<ce:appendices>` with lab table (content mostly preserved) |
| Supplemental content link | `http://links.lww.com/BCF/A205` | Missing |
| Journal website link | `www.bloodcoagulation.com` | Missing |

---

## Key Differences Summary

### Critical Issues
1. **Wrong DTD/Format:** Elsevier `art560.dtd` instead of JATS — entire structural mismatch
2. **Author Name Reversal:** Both tagged authors have surname and given-name swapped
3. **3 Missing Authors:** Rollins-Raval, Burns, and Plumhoff are not tagged as authors
4. **All 9 Body Tables Missing:** Only the Appendix table is present
5. **All 5 Figures Missing:** No figure elements, captions, or graphic links
6. **50% of References Malformed:** 13 of 26 references have parsing/structural errors

### Moderate Issues
7. Affiliations fragmented into 13 pieces instead of 4 consolidated entries
8. Running header text misplaced as an affiliation element
9. Correspondence details reduced to generic placeholder
10. Publication history (received/accepted dates) absent
11. Abstract merged into single paragraph with inline labels
12. Contact info and disclaimers duplicated at body start

### Minor Issues
13. Title capitalization changed to Title Case
14. "multicenter" → "Multi-Center"
15. Section headings in ALL CAPS instead of sentence case
16. "hemophilia A" abbreviated to "HA" in some places
17. XML entity encoding differences (Unicode vs HTML named entities)
18. Cross-reference format change (bracketed → superscript)

---

## Overall Assessment

The tool-generated XML preserves the core **textual content** of the article reasonably well but fails significantly in **structural fidelity**. The use of an entirely wrong DTD (Elsevier instead of JATS) cascades into systemic issues: author metadata is severely broken, all tables and figures are stripped, and the document hierarchy does not match the publisher's requirements. The reference section, while complete in count, has half its entries malformed. This XML would require substantial manual correction before it could be accepted for publication.

**Overall Percentage Difference: ~55%**
