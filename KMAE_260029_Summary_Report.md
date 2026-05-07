# KMAE_260029 — Summarized Comparison Report

**Expected File:** `KMAE_260029_Expected.xml` (EDP JATS DTD)  
**Tool-Generated File:** `KMAE_260029_tool-gegerated.xml` (Elsevier art560 DTD)

---

## Overall Accuracy: ~40%

The tool-generated file uses a completely different DTD/schema (Elsevier vs. JATS), resulting in fundamental structural mismatches. While body text content is largely preserved, metadata, figures, and structural markup are severely corrupted.

---

## Section-by-Section Comparison

| # | Section | Match % | Key Differences |
|---|---------|---------|-----------------|
| 1 | DTD / Schema | 0% | Expected: `JATS-edppublishing1.dtd`; Generated: `art560.dtd` (Elsevier) |
| 2 | Journal Metadata | 0% | Expected: `journal-id = kmae`; Generated: `jid = BCF` (wrong journal) |
| 3 | Article Identifiers | 0% | Expected DOI: `10.1051/kmae/260029`; Generated DOI: `10.1097/MBC.0000000000001433` (completely wrong) |
| 4 | Title | 100% | Identical |
| 5 | Authors | 30% | Names present but **surname/given-names swapped** (e.g., surname="Tomasz", given-name="K. Czarkowski"); last two authors (Chmieliński + Kapusta) **merged into a single `<ce:author>` element**; affiliation superscripts embedded in given-name strings instead of proper cross-refs |
| 6 | Affiliations | 70% | Text content mostly preserved; structural markup differs (`<ce:affiliation>` vs `<aff>`); affiliation label "1" replaced with superscript character `¹`; Aff4 uses Unicode superscript `⁴` |
| 7 | Corresponding Author | 60% | Email preserved; markup structure differs; extra FCE205 comment artifacts added |
| 8 | Abstract | 98% | Text content identical; minor markup differences (ce:simple-para vs p) |
| 9 | Keywords | 50% | 4 correct keywords present but **2 spurious entries added**: `"Key"` and `"words"` split from the section title |
| 10 | Article Counts | 0% | **Entirely missing** — no fig-count, table-count, ref-count, etc. |
| 11 | Publication Dates / History | 0% | **Missing** — no pub-date, received/accepted dates |
| 12 | Permissions / Copyright | 0% | **Missing** |
| 13 | Custom Metadata | 0% | **Missing** — idline, cover_date, etc. |
| 14 | Body Text (Introduction) | 90% | Content preserved; one cross-ref broken (`Britton ; et al.` with duplicated refid); minor punctuation/formatting differences |
| 15 | Body Text (Methods) | 90% | Content preserved; "Tab. S1" reference changed to "S1 - supplementary data"; Ethical Approval section wrongly assigned `role="acknowledgement"` |
| 16 | Body Text (Results) | 85% | Content preserved; table/figure cross-references changed from `Tab. 1` → `1`, `Fig. 1` → `Fig. 1` text; some inline references simplified |
| 17 | Body Text (Discussion) | 90% | Content preserved; minor text differences (e.g., `&rsquo;` rendering) |
| 18 | Body Text (Conclusions) | 95% | Content nearly identical |
| 19 | Figures | 0% | **All 4 figures replaced with empty `<ce:table>` elements** — no graphic references, no captions, no image files; figure labels appear as plain text paragraphs instead |
| 20 | Tables | 75% | All 3 tables present with data preserved in `<ce:table>` format; Table 3 has an extra empty `<tgroup>`; structural markup differs (ce:table vs table-wrap) |
| 21 | References | 60% | All 68 references present; different markup (`sb:reference` vs `mixed-citation`); some author names corrupted (e.g., `Aas Ø` split incorrectly); some volume/page formatting issues; 4 empty bib-reference entries at end (bib0345–bib0360) |
| 22 | Back Matter | 30% | Funding, competing interests, data availability, author contributions present but **reorganized** — placed inside `<ce:sections>` and `<ce:acknowledgment>` instead of `<back><sec>` |
| 23 | Supplementary Material | 0% | **Missing** |

---

## Summary of Changes

### Added Elements (not in Expected)
- 2 spurious keywords (`"Key"`, `"words"`)
- 4 empty bibliography entries (bib0345–bib0360)
- FCE205 comment artifacts in correspondence
- Empty `<ce:table>` elements where figures should be

### Removed / Missing Elements
- DTD declaration and namespaces (mml, xlink, xsi)
- Journal metadata (journal-id, journal-title, ISSN, publisher)
- Article identifiers (correct DOI, publisher-id)
- Publication dates and history
- Copyright/permissions
- Article counts (fig-count, table-count, ref-count, etc.)
- Custom metadata (idline, cover_date, etc.)
- All 4 figure graphics (tif, jpg, thumbnail alternatives)
- Supplementary material section

### Modified Elements
- Author name fields swapped (surname ↔ given-names)
- Last two authors merged into one element
- Affiliation labels changed from numeric IDs to Unicode superscripts
- Section IDs/roles changed
- Cross-reference system completely restructured
- Table markup changed from JATS to Elsevier schema
- Reference markup changed from mixed-citation to sb:reference
- En-dashes (–) dropped or replaced in some text passages

---

## Percentage Difference by Category

| Category | Weight | Match % |
|----------|--------|---------|
| Document Structure / DTD | 10% | 0% |
| Journal & Article Metadata | 10% | 0% |
| Title & Abstract | 10% | 99% |
| Authors & Affiliations | 10% | 35% |
| Keywords | 5% | 50% |
| Body Text Content | 25% | 90% |
| Figures | 10% | 0% |
| Tables | 10% | 75% |
| References | 5% | 60% |
| Back Matter & Misc | 5% | 30% |
| **Weighted Overall** | **100%** | **~48%** |
