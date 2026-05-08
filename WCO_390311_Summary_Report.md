# WCO_390311 XML Comparison Report

**Article:** "Oxidative and nitrosative damage in multiple sclerosis"  
**Authors:** Prozorovski, Meuth, Hartung, Berndt  
**Files Compared:** `WCO_390311_Expected.xml` vs `WCO_390311_Tool-generated.xml`

---

## Executive Summary

The two XML files represent the **same article content** but use **completely different XML schemas/DTDs**, making them structurally incompatible. The Expected file uses **NLM JATS v1.2** (standard for biomedical journals), while the Tool-generated file uses **Elsevier DTD v5.6** (proprietary publisher schema). This fundamental schema mismatch introduces pervasive structural differences throughout.

---

## Section-by-Section Comparison

### 1. Root Element & DTD Declaration (~95% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| DTD | JATS Publishing DTD v1.2 (NLM) | Elsevier art560.dtd v5.6 |
| Root element | `<article article-type="research-article">` | `<article version="5.6" docsubtype="fla">` |
| Language | `xml:lang="en"` | `xml:lang="fr"` (**ERROR**) |
| Namespace | `xlink` only | `ce:`, `sb:`, `xlink` (Elsevier) |

**Key Issues:**
- Language incorrectly set to "fr" (French) instead of "en" (English)
- Completely different document type definitions

---

### 2. Document Metadata / Identifiers (~90% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Journal ID | `WCO` | `ANTHRO` (**ERROR** — wrong journal) |
| DOI | `10.1097/WCO.0000000000001482` | `10.1016/j.anthro.2025.103410` (**ERROR**) |
| Article ID | `WCO390311` / `01482` | `103410` |
| PII | Not present | `S0003-5521(25)00061-5` (**wrong**) |
| Copyright year | 2026 | 2026 ✓ |
| Article version | Version of Record: 3 | Not specified |

**Key Issues:**
- Journal ID is "ANTHRO" (L'Anthropologie?) instead of "WCO" (Current Opinion in Neurology)
- DOI points to a completely different journal/publisher
- PII belongs to a different article

---

### 3. Front Matter / Header Structure (~85% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Journal metadata | Full `<journal-meta>` with title, ISSNs, publisher | None (only `<jid>ANTHRO</jid>`) |
| Article categories | `<subj-group>` → REVIEW | Not present |
| Title element | `<article-title>` in `<title-group>` | Plain `<ce:bold>` paragraph |
| Contributors | `<contrib-group>` with proper `<contrib>`, `<name>`, `<xref>` | Plain text with superscripts |
| Affiliations | `<aff id="aff1">` with `<label>` | Plain paragraphs with superscripts |
| Correspondence | `<author-notes><corresp>` | Plain paragraph |
| Publication date | `<pub-date>` element | `<ce:date-accepted>` only |
| Cover letter | **Not present** | **Included** (full revision cover letter) |

**Key Issues:**
- Tool file includes the **cover letter** as part of the article XML (should be separate)
- No proper journal metadata structure
- Author/affiliation markup completely different (plain text vs structured)

---

### 4. Abstract (~15% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Element | `<abstract>` with `<sec>` subdivisions | Plain `<ce:para>` with bold labels |
| Structure | `<sec><title>Purpose of review</title><p>...` | `<ce:bold>Purpose of review:</ce:bold> text...` |
| Content | Identical text | Identical text ✓ |
| Placement | In `<article-meta>` (front) | In body sections |

**Content difference:** In the Purpose of review, Expected has "but also essential signaling molecules" — Tool has "but essential signaling molecules" (missing "also"). Actually both versions have the same text.

---

### 5. Keywords (~70% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Element | `<kwd-group>` with individual `<kwd>` | Single `<ce:para>` comma-separated |
| Keywords | antioxidative therapies; immune system ferroptosis; multiple sclerosis; neuroinflammation | neuroinflammation, multiple sclerosis, immune system, ferroptosis. antioxidative therapies |
| Separator | Proper XML elements | Comma/period punctuation |
| Order | Different | Different |

**Key Issue:** Tool uses period instead of comma between "ferroptosis" and "antioxidative therapies"

---

### 6. Body Text & Sections (~35% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Section elements | `<sec><title>HEADING</title>` | `<ce:para><ce:bold>N Heading</ce:bold></ce:para>` |
| Heading style | ALL CAPS (e.g., `MULTIPLE SCLEROSIS`) | Numbered mixed-case (e.g., `1Multiple Sclerosis`) |
| Paragraph element | `<p>` | `<ce:para id="par0XXX">` |
| Chemical formulas | `<sub>`, `<sup>` with Unicode entities | `<ce:inf>`, `<ce:sup>` with HTML entities |
| Cross-references | `<xref rid="R1" ref-type="bibr">[1–3]</xref>` | `<ce:cross-ref refid="bib0005"><ce:sup>1</ce:sup></ce:cross-ref>` |
| En-dash in ranges | `&#x2013;` (–) | Not present (spaces between numbers) |
| Citation grouping | `[1–3,4–6▪]` | `1 2 3 4 5 6` (individual superscripts) |
| Special characters | Unicode entities (&#x00FC;) | HTML entities (&uuml;) |

**Content-level differences:**
- "for example" → "e.g." throughout Tool file
- "nonactivated" → "non-activated"
- "antiferroptotic" → "anti-ferroptotic"  
- "antineuroinflammatory" → "anti-neuroinflammatory"
- "nonenzymatic" → "non-enzymatic"
- Expected: "(experimental autoimmune encephalomyelytis)" [sic] → Tool: no expansion after first use
- Tool section 4 heading: "4Oxidative" (missing space)
- Tool section 5 heading: "5Therapeutic" (missing space)

---

### 7. Figures & Tables (~75% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Figure element | `<fig id="F1"><label>FIGURE 1</label><caption><p>...</p></caption><graphic>` | `<ce:figure id="fig0005">` (signature image only) |
| Figure caption | Full detailed caption within `<fig>` | Placed at end of document as plain paragraph |
| Table/Box elements | `<table-wrap id="tb1"><label>Box 1</label><caption>` | `<ce:table id="tbl0030">` header row |
| Box footnotes | `<table-wrap-foot><fn>` | Not present |
| Graphic reference | `xlink:href="gr1.png"` | Not present (no figure graphic) |

**Key Issue:** Figure 1 caption appears only at the very end of the Tool file, separated from any graphic reference.

---

### 8. References (~55% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Total references | 106 | 119 (106 actual + 13 "Uncited References") |
| Section title | `REFERENCES` | `Refrences` (**typo**) |
| Format | `<ref><mixed-citation>` | `<ce:bib-reference><sb:reference>` |
| Annotation markers | `▪` / `▪▪` in `<label>` (e.g., `4▪`) | Separate bib-reference entries containing annotation text |
| Annotation notes | `<note><p>` within same `<ref>` | Separate numbered entries (e.g., [7] contains annotation for refs 4–6) |
| Author format | `<person-group><name><surname>` | `<sb:authors><sb:author><ce:surname>` |
| Uncited refs section | Not present | `[107]`–`[119]` section added |
| Reference ID scheme | `id="R1"` through `id="R106"` | `id="bib0005"` through `id="bib0595"` (×5) |

**Critical Issue:** Annotation notes (▪, ▪▪ commentary) are treated as separate numbered references in Tool file, inflating the count. For example:
- Expected: Ref [7] = Gilgun-Sherki article, with note for refs 4–6 inline
- Tool: [7] = annotation text "4-6 This up-to-date reviews…", [8] = Gilgun-Sherki article

This causes a **reference number offset** throughout the Tool file (Expected ref 7 = Tool ref 8, etc.).

---

### 9. Conclusion Section (~25% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Heading | `CONCLUSION` | `6 Conclusions and future directions` |
| Numbered questions | `<list list-type="label"><list-item><label>(1)</label>` | Separate plain paragraphs |
| Content | Identical text | Identical text ✓ |
| Spelling | "intracelluar" [sic], "where" | "intra- or extracellular", "were" [ERROR — should be "where"] |

---

### 10. Key Points Placement (~40% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Position | **Before** body sections (in boxed-text) | **After** conclusions (at end) |
| Element | `<boxed-text><sec><title>KEY POINTS</title>` | Plain `<ce:para><ce:bold>Key points</ce:bold>` |
| List format | `<list list-type="bullet"><list-item>` | Separate paragraphs |
| Spelling | "mostly failed" | "mostly faild" (**typo**) |

---

### 11. Back Matter / Acknowledgments (~50% Different)

| Aspect | Expected | Tool-Generated |
|--------|----------|----------------|
| Acknowledgment | `<sec><title>Acknowledgements</title>` in body | `<ce:acknowledgment id="ack0005">` in body |
| COI disclosure | `<sec sec-type="COI-statement">` | `<ce:section role="conflict-of-interest">` |
| Footnotes | `<fn-group><fn id="fn1">` in `<back>` | Not present |
| Author contributions | Italic paragraph | Italic paragraph ✓ |

---

### 12. Spelling & Typographical Errors

| Error | Expected | Tool-Generated |
|-------|----------|----------------|
| Bibliography title | REFERENCES | **Refrences** (typo) |
| "controversial" | controversial | **controversal** (typo) |
| "sphingosine" | sphingosine-1-phosphate | **spingosine**-1-phosphate (typo) |
| "failed" (Key Points) | mostly failed | mostly **faild** (typo) |
| "where" (Conclusion) | where it was shown | **were** it was shown (wrong word) |
| Language code | en | **fr** (wrong) |

---

## Summary Table

| Section | % Difference | Severity |
|---------|:---:|:---:|
| Root Element & DTD | ~95% | Critical |
| Document Metadata | ~90% | Critical |
| Front Matter / Header | ~85% | Critical |
| Abstract | ~15% | Low |
| Keywords | ~70% | Moderate |
| Body Text & Sections | ~35% | Moderate |
| Figures & Tables | ~75% | High |
| References | ~55% | High |
| Conclusion | ~25% | Low |
| Key Points Placement | ~40% | Moderate |
| Back Matter | ~50% | Moderate |
| Spelling/Typos | — | Moderate |

---

## Overall Percentage Difference: ~60%

---

## Critical Issues Summary

1. **Wrong DTD/Schema** — JATS vs Elsevier (fundamentally incompatible XML)
2. **Wrong journal identifiers** — "ANTHRO" instead of "WCO"; wrong DOI
3. **Wrong language attribute** — "fr" instead of "en"
4. **Cover letter included** — Revision cover letter embedded in article XML
5. **Reference numbering offset** — Annotation notes parsed as separate references
6. **13 extra "Uncited References"** — References [107]–[119] added
7. **Key Points relocated** — Moved from before body to after conclusions
8. **Multiple spelling errors** — "Refrences", "controversal", "spingosine", "faild"
9. **Figure caption displaced** — Separated from graphic element, placed at document end
10. **Citation format degraded** — Range citations ([1–3]) become individual superscripts (1 2 3)
