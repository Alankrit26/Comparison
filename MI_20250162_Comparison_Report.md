# XML Comparison Report: MI_20250162

## Files Compared

| Property           | File                             |
| ------------------ | -------------------------------- |
| **Expected**       | `MI_20250162_Expected.xml`       |
| **Tool-Generated** | `MI_20250162_tool-generated.xml` |

---

## 1. Summary of Differences

The two XML files represent the same scientific article (_"Fractional model for the characterization of the linear viscoelastic behavior of thermoplastic polymer"_) but use **completely different XML schemas**, resulting in pervasive structural and content differences. The Expected file uses the **EDP/JATS** DTD, while the Tool-Generated file uses the **Elsevier art560** DTD. This fundamental schema mismatch causes differences in virtually every element, tag name, attribute, and structural hierarchy.

### Key Findings at a Glance

| Category                           | Count                      | Severity     |
| ---------------------------------- | -------------------------- | ------------ |
| Schema/DTD mismatch                | 1 (affects entire file)    | **Critical** |
| Wrong journal metadata             | 2 fields (JID, DOI)        | **Critical** |
| Author data corruption             | 1 author record destroyed  | **Critical** |
| Missing/empty affiliations         | 1                          | **Major**    |
| En-dash characters lost            | 20+ occurrences            | **Major**    |
| Missing articles/words in text     | 15+ occurrences            | **Major**    |
| Figures replaced with empty tables | 11 figures lost            | **Critical** |
| Equations replaced with SVG paths  | 4+ equations               | **Major**    |
| Keywords incorrectly split         | 5 keywords corrupted       | **Major**    |
| Figure captions truncated/altered  | 3+ captions                | **Moderate** |
| Reference structure changed        | 39 references restructured | **Major**    |
| Section numbering lost             | All sections               | **Moderate** |
| Back matter reorganized            | 5+ sections                | **Moderate** |

---

## 2. Document-Level / Schema Differences

### 2.1 XML Declaration & DOCTYPE

| Aspect       | Expected                                                                        | Tool-Generated                                                         |
| ------------ | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Encoding     | `UTF-8`                                                                         | `utf-8`                                                                |
| DOCTYPE      | `"-//EDP//DTD EDP Publishing JATS v1.0 20130606//EN" "JATS-edppublishing1.dtd"` | `"-//ES//DTD journal article DTD version 5.6.0//EN//XML" "art560.dtd"` |
| Root Element | `<article>`                                                                     | `<simple-article>`                                                     |

```xml
<!-- EXPECTED -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE article PUBLIC "-//EDP//DTD EDP Publishing JATS v1.0 20130606//EN" "JATS-edppublishing1.dtd">
<article xmlns:mml="http://www.w3.org/1998/Math/MathML" xmlns:xlink="http://www.w3.org/1999/xlink"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  article-type="research-article" dtd-version="1.0" xml:lang="en">

<!-- TOOL-GENERATED -->
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE simple-article PUBLIC "-//ES//DTD journal article DTD version 5.6.0//EN//XML" "art560.dtd" []>
<simple-article version="5.6" xml:lang="" docsubtype="">
```

**Impact**: The entire document tree, tag names, attributes, and namespace usage differ due to this schema mismatch.

### 2.2 Root Element Attributes

| Attribute      | Expected                             | Tool-Generated                        |
| -------------- | ------------------------------------ | ------------------------------------- |
| `article-type` | `research-article`                   | _(not present)_                       |
| `dtd-version`  | `1.0`                                | _(not present; uses `version="5.6"`)_ |
| `xml:lang`     | `en`                                 | `""` (empty)                          |
| `docsubtype`   | _(not present)_                      | `""` (empty)                          |
| `xmlns:mml`    | `http://www.w3.org/1998/Math/MathML` | _(not declared at root)_              |
| `xmlns:xlink`  | `http://www.w3.org/1999/xlink`       | _(not declared at root)_              |

---

## 3. Journal Metadata

### 3.1 Journal Identity

| Field             | Expected       | Tool-Generated    |
| ----------------- | -------------- | ----------------- |
| Journal ID        | `meca`         | `BCF` **(WRONG)** |
| Journal Title     | `XX`           | _(not present)_   |
| Abbreviated Title | `XX`           | _(not present)_   |
| ISSN (print)      | `XXXX-XXXX`    | _(not present)_   |
| ISSN (electronic) | `XXXX-XXXX`    | _(not present)_   |
| Publisher         | `EDP Sciences` | _(not present)_   |

### 3.2 Article Identifiers

| Field        | Expected                | Tool-Generated                                                           |
| ------------ | ----------------------- | ------------------------------------------------------------------------ |
| DOI          | `10.1051/meca/20250162` | `10.1097/MBC.0000000000001433` **(WRONG - different publisher/journal)** |
| Publisher ID | `meca20250162`          | _(not present)_                                                          |
| AID          | _(not present)_         | `BCF-26-027` **(WRONG)**                                                 |
| PII          | _(not present)_         | `<ce:pii/>` (empty)                                                      |

**Impact**: The tool-generated file has a DOI from a completely different journal (appears to be a Blood Coagulation journal DOI prefix `10.1097/MBC`).

---

## 4. Article Categories & Title

| Element       | Expected                        | Tool-Generated                        |
| ------------- | ------------------------------- | ------------------------------------- |
| Subject       | `Original Article`              | _(not present as structured element)_ |
| Title element | `<article-title xml:lang="en">` | `<ce:title id="tit0005">`             |
| Title text    | ✅ Identical                    | ✅ Identical                          |

The title text is the same in both files.

---

## 5. Author / Contributor Differences

### 5.1 Author Structure

**Expected** — uses JATS `<contrib-group>` with individual `<contrib>` elements:

```xml
<contrib-group content-type="authors">
  <contrib contrib-type="author">
    <name><surname>DANG</surname><given-names>Rongqi</given-names></name>
    <xref rid="AFF1" ref-type="aff">1</xref>
  </contrib>
  <!-- ... 3 more authors ... -->
</contrib-group>
```

**Tool-Generated** — authors placed in `<ce:subtitle>` and `<ce:author-group>` with **corrupted data**:

```xml
<ce:subtitle id="st0005">Rongqi DANG<ce:sup>1</ce:sup>, Gang CHENG<ce:sup>1,*</ce:sup>,
  Michel GRATTON<ce:sup>1</ce:sup>, Roger SERRA<ce:sup>1</ce:sup></ce:subtitle>
<ce:author-group id="aug0005">
  <ce:author id="aut0005">
    <ce:surname>ORIGINAL</ce:surname>
    <ce:given-name>ARTICLE - Extended version of the CFM</ce:given-name>
    ...
  </ce:author>
</ce:author-group>
```

### 5.2 Author Data Corruption

| Author # | Expected (Surname, Given)   | Tool-Generated                                         |
| -------- | --------------------------- | ------------------------------------------------------ |
| 1        | DANG, Rongqi                | **ORIGINAL, ARTICLE - Extended version of the CFM** ❌ |
| 2        | CHENG, Gang (corresponding) | _(not present as structured author)_                   |
| 3        | GRATTON, Michel             | _(not present as structured author)_                   |
| 4        | SERRA, Roger                | _(not present as structured author)_                   |

**Impact**: Only one author record exists in the tool-generated file, and it contains completely wrong data. The actual author names appear only in the unstructured `<ce:subtitle>`.

### 5.3 Corresponding Author

| Field    | Expected                                            | Tool-Generated               |
| -------- | --------------------------------------------------- | ---------------------------- |
| Marker   | `corresp="yes"` on `<contrib>` + `<xref rid="FN1">` | _(not present as attribute)_ |
| Email    | `gang.cheng@insa-cvl.fr`                            | _(not present)_              |
| Footnote | `<corresp id="FN1">` with `&#x002A;` label          | _(not present)_              |

---

## 6. Affiliation Differences

| Element     | Expected                                                                              | Tool-Generated                                   |
| ----------- | ------------------------------------------------------------------------------------- | ------------------------------------------------ |
| Structure   | `<aff id="AFF1">` with `<addr-line>`, `<institution>`, `<named-content>`, `<country>` | `<ce:affiliation>` with empty `<ce:textfn>`      |
| Institution | `Institut National des Sciences Appliquées Centre Val de Loire`                       | _(empty — appears as plain text in `<ce:para>`)_ |
| Street      | `Laboratoire de Mécanique Gabriel Lamé EA 7494, 3 Rue de la Chocolaterie`             | _(appears in `<ce:para>` with inline-graphic)_   |
| Postcode    | `41000`                                                                               | _(in paragraph text)_                            |
| City        | `Blois`                                                                               | _(in paragraph text)_                            |
| Country     | `France`                                                                              | _(in paragraph text)_                            |

The affiliation data in the tool-generated file is placed as a standalone `<ce:para>` paragraph with an inline SVG graphic reference, instead of being in a structured affiliation element.

---

## 7. Publication Metadata

| Field                | Expected                              | Tool-Generated                                            |
| -------------------- | ------------------------------------- | --------------------------------------------------------- |
| Pub date             | `<pub-date date-type="pub">` → `2026` | _(not present)_                                           |
| Volume               | `0`                                   | _(not present)_                                           |
| Issue                | `0`                                   | _(not present)_                                           |
| History (received)   | Empty `<date date-type="received">`   | _(not present)_                                           |
| History (accepted)   | Empty `<date date-type="accepted">`   | _(not present)_                                           |
| Copyright            | `© EDP Sciences, 2026`                | `<ce:copyright type="" year="2026"/>` (no statement text) |
| Counts (figures)     | `11`                                  | _(not present)_                                           |
| Counts (tables)      | `2`                                   | _(not present)_                                           |
| Counts (equations)   | `10`                                  | _(not present)_                                           |
| Counts (references)  | `39`                                  | _(not present)_                                           |
| Custom-meta (idline) | `Metall. Res. Technol. 0, 0 (2026)`   | _(not present)_                                           |

---

## 8. Abstract Differences

### 8.1 Structural

| Aspect             | Expected                      | Tool-Generated                                                                                |
| ------------------ | ----------------------------- | --------------------------------------------------------------------------------------------- |
| Element            | `<abstract xml:lang="en"><p>` | `<ce:abstract><ce:section-title>Abstract</ce:section-title><ce:abstract-sec><ce:simple-para>` |
| Language attribute | `xml:lang="en"`               | _(not present)_                                                                               |

### 8.2 Content — Missing En-Dash Characters

The tool-generated file systematically **drops en-dash characters** (`–`, `&#x2013;`) from compound terms:

| Expected                | Tool-Generated           |
| ----------------------- | ------------------------ |
| `time–temperature`      | `timetemperature` ❌     |
| `Cole–Cole`             | `ColeCole` ❌            |
| `Williams–Landel–Ferry` | `WilliamsLandelFerry` ❌ |

### 8.3 Content — Minor Text Differences

| Expected                                      | Tool-Generated                                            |
| --------------------------------------------- | --------------------------------------------------------- |
| `the prediction of the viscoelastic behavior` | `the prediction of viscoelastic behavior` (missing "the") |

---

## 9. Keywords Differences

**Expected** — 5 properly separated keywords:

```xml
<kwd>Fractional model</kwd>
<kwd>Williams–Landel–Ferry equation</kwd>
<kwd>dynamic mechanical analysis</kwd>
<kwd>viscoelasticity</kwd>
<kwd>thermoplastic polymer</kwd>
```

**Tool-Generated** — 6 incorrectly split keywords:

```xml
<ce:keyword><ce:text>Fractional model / Williams</ce:text></ce:keyword>
<ce:keyword><ce:text>Landel</ce:text></ce:keyword>
<ce:keyword><ce:text>Ferry equation /</ce:text></ce:keyword>
<ce:keyword><ce:text>mechanical analysis /</ce:text></ce:keyword>
<ce:keyword><ce:text>iscoelasticity /</ce:text></ce:keyword>    <!-- "v" missing -->
<ce:keyword><ce:text>polymer</ce:text></ce:keyword>
```

| Issue                   | Details                                                     |
| ----------------------- | ----------------------------------------------------------- |
| Keyword splitting error | "Williams–Landel–Ferry equation" split across 3 keywords    |
| Slash artifacts         | `/` characters appear within keyword text                   |
| Truncated text          | `iscoelasticity` instead of `viscoelasticity` (missing "v") |
| Missing prefix          | `dynamic` dropped from "dynamic mechanical analysis"        |
| Missing prefix          | `thermoplastic` dropped from "thermoplastic polymer"        |

---

## 10. Body Text Differences

### 10.1 Section Heading Changes

| Section     | Expected                | Tool-Generated                                |
| ----------- | ----------------------- | --------------------------------------------- |
| Sec 2 title | `Materials and methods` | `Materials and ethods` ❌ (missing "m" → "M") |

### 10.2 Systematic Text Content Losses

| Location              | Expected                                                                 | Tool-Generated                                                                   |
| --------------------- | ------------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| Sec 1, Para 1         | `a complex modulus, which consists of a storage modulus`                 | `complex modulus, which consists of storage modulus` (missing articles "a")      |
| Sec 1, Para 1         | `a loss modulus`                                                         | `loss modulus` (missing "a")                                                     |
| Sec 1, Para 1         | `response. Viscoelasticity`                                              | `responseViscoelasticity` (missing `. `)                                         |
| Sec 1, Para 2         | `from the glassy to rubbery state`                                       | `from glassy to rubbery state` (missing "the")                                   |
| Sec 1, Para 2         | `characterization of both`                                               | `characterization o both` (truncated "of" → "o")                                 |
| Sec 1, Para 3         | `materials. These models`                                                | `materialsThese models` (missing `. `)                                           |
| Sec 1, Para 4         | `their corresponding integer models`                                     | `their correspond integer models` (truncated)                                    |
| Sec 1, Para 4         | `compared with the integer model`                                        | `compared the integer model` (missing "with")                                    |
| Sec 1, Para 6         | `as follows : Section 2`                                                 | `as followsSection 2` (missing `:`)                                              |
| Sec 2.1               | `The prepared specimens`                                                 | _(present)_                                                                      |
| Sec 2.1               | `±0.0005 to ±6.5 mm`                                                     | Uses `<inline-graphic>` SVG references ❌                                        |
| Sec 2.1               | `−150 to 600°C`                                                          | `150 to 600 °C` (missing minus sign)                                             |
| Sec 2.1               | `amplification, and conversion`                                          | `amplification and conversion` (missing comma)                                   |
| Sec 2.1               | `from 0.01% to 0.8%`                                                     | `from 0.01 [SVG] to 0.8 [SVG]` (% replaced with SVGs)                            |
| Sec 2.2               | `Kelvin–Voigt model`                                                     | `KelvinVoigt model` (missing en-dash)                                            |
| Sec 2.2               | `spring pot` / `spring-pot`                                              | `springpot` (inconsistent)                                                       |
| Sec 2.2 Fig 5 caption | `(a) fractional element model and (b) fractional Zener model`            | `(a) element model(b) Zener model` (missing "fractional" x2, missing space)      |
| Sec 3.1               | `as a function of`                                                       | `a function of` (missing "as")                                                   |
| Sec 3.1               | `0.8%`                                                                   | `0.8 [SVG]` (% symbol replaced)                                                  |
| Sec 3.1               | `0.5%`                                                                   | `0.5 [SVG]` (% symbol replaced)                                                  |
| Sec 3.1               | `sweep tests. The experimental`                                          | `sweep testsThe experimental` (missing `. `)                                     |
| Sec 3.3               | Fig 10 caption: `(b) The shift factors`                                  | `°C(b) The shift factors` (missing period/space)                                 |
| Sec 3.3               | `standardized RMSE`                                                      | `RMSE` (missing "standardized")                                                  |
| Sec 3.3               | `Kelvin–Voigt, and`                                                      | `KelvinVoigt and` (missing en-dash, comma)                                       |
| Sec 3.3               | `Zener models are`                                                       | `Zener model are` (missing "s")                                                  |
| Sec 3.3               | Fig 11 caption: `(a) integer Zener model and (b) fractional Zener model` | `(a) Zener model(b) Zener model` (missing "integer"/"fractional", missing space) |
| Sec 3.3               | `the Fourier transform`                                                  | `Fourier transform` (missing "the")                                              |
| Sec 4                 | `strain amplitude of 0.5%`                                               | `strain amplitude of 0` ❌ (missing ".5%")                                       |
| Sec 4                 | `Cole–Cole`                                                              | `ColeCole` (missing en-dash)                                                     |
| Sec 4                 | `Kelvin–Voigt`                                                           | `KelvinVoigt` (missing en-dash)                                                  |
| Sec 4                 | `frequency- and temperature-dependent`                                   | `frequency and temperature-dependent` (missing hyphen)                           |

---

## 11. Figure Handling

### Expected — Proper JATS `<fig>` elements with alternatives:

```xml
<fig id="F1" position="float">
  <label>Fig. 1</label>
  <caption><p>Schematic of viscoelastic constitutive elements.</p></caption>
  <alternatives>
    <graphic mime-subtype="tiff" mimetype="image" xlink:href="meca20250162-fig1.tif"/>
    <graphic mime-subtype="jpeg" mimetype="image" xlink:href="meca20250162-fig1.jpg"/>
    <graphic mime-subtype="jpeg" specific-use="thumbnail" xlink:href="meca20250162-fig1_small.jpg"/>
  </alternatives>
</fig>
```

### Tool-Generated — Figures replaced with empty `<ce:table>` + plain text captions:

```xml
<ce:table id="tbl0010" frame="topbot" colsep="0" rowsep="0"><ce:legend></ce:legend></ce:table>
<ce:para id="par0025">Fig 1 Schematic of viscoelastic constitutive elements.</ce:para>
```

### Figure Comparison Table

| Figure  | Expected Label | Expected ID | Tool-Generated                               | Status             |
| ------- | -------------- | ----------- | -------------------------------------------- | ------------------ |
| Fig. 1  | `Fig. 1`       | `F1`        | `<ce:table>` + `<ce:para>` with "Fig 1"      | ❌ No image refs   |
| Fig. 2  | `Fig. 2`       | `F2`        | `<ce:table>` + `<ce:para>` with "Fig 2"      | ❌ No image refs   |
| Fig. 3  | `Fig. 3`       | `F3`        | `<ce:table>` with legend "3 ElectroForce..." | ❌ Label wrong     |
| Fig. 4  | `Fig. 4`       | `F4`        | `<ce:table>` with legend text + `<ce:para>`  | ❌ No image refs   |
| Fig. 5  | `Fig. 5`       | `F5`        | `<ce:table>` + `<ce:para>` caption truncated | ❌ Caption altered |
| Fig. 6  | `Fig. 6`       | `F6`        | `<ce:table>` + `<ce:para>`                   | ❌ No image refs   |
| Fig. 7  | `Fig. 7`       | `F7`        | `<ce:table>` with legend "7 Cole..."         | ❌ Label in legend |
| Fig. 8  | `Fig. 8`       | `F8`        | `<ce:table>` with legend "8 Comparison..."   | ❌ Label in legend |
| Fig. 9  | `Fig. 9`       | `F9`        | `<ce:table>` with legend "9 Temperature..."  | ❌ Label in legend |
| Fig. 10 | `Fig. 10`      | `F10`       | `<ce:table>` with legend (merged text)       | ❌ Caption merged  |
| Fig. 11 | `Fig. 11`      | `F11`       | `<ce:table>` with legend (truncated caption) | ❌ Caption altered |

**Impact**: All 11 figures are **completely lost** as image references. They are replaced with empty `<ce:table>` elements, and captions appear as unstructured plain text. No TIFF, JPEG, or thumbnail image references are preserved.

---

## 12. Table Handling

### Table 1 — Parameter setting for DMA tests

| Aspect      | Expected                                                             | Tool-Generated                                           |
| ----------- | -------------------------------------------------------------------- | -------------------------------------------------------- |
| Element     | `<table-wrap id="T1">`                                               | `<ce:table id="tbl0035">`                                |
| Label       | `<label>Table 1</label>`                                             | Plain text "Table 1 Parameter setting..." in `<ce:para>` |
| Caption     | `<caption><p>Parameter setting for DMA tests on PMMA.</p></caption>` | _(merged into paragraph text)_                           |
| Structure   | `<table><tbody><tr><td>`                                             | `<tgroup><tbody><row><entry>`                            |
| Data        | ✅ Present                                                           | ✅ Present (mostly identical)                            |
| `%` symbols | `0.01% to 0.8%`                                                      | `0.01[SVG] to 0.8[SVG]` (% replaced with inline SVG)     |

### Table 2 — Fractional order and correlation coefficient

| Aspect      | Expected               | Tool-Generated                                     |
| ----------- | ---------------------- | -------------------------------------------------- |
| Element     | `<table-wrap id="T2">` | `<ce:table id="tbl0085">`                          |
| Header row  | `<thead>` present      | `<thead>` present                                  |
| Data values | ✅ Identical           | ✅ Identical                                       |
| Caption     | In `<caption>` element | Plain text in `<ce:para>` with SVG inline-graphics |

---

## 13. Equation Handling

### Equations 1–3 (Maxwell, Kelvin–Voigt, Zener)

| Aspect         | Expected                                                    | Tool-Generated                                          |
| -------------- | ----------------------------------------------------------- | ------------------------------------------------------- |
| Wrapper        | `<disp-formula id="FD1">`                                   | `<ce:formula id="eq0005">`                              |
| MathML         | Full `<mml:math>` with `display="block"` and unique `id`    | `<mml:math altimg="si2.svg">` (references external SVG) |
| Fallback image | `<inline-graphic>` PNG files (e.g., `meca20250162-eq1.png`) | `altimg` attribute pointing to SVG                      |
| Label          | `<label>(1)</label>` inside `<disp-formula>`                | `<ce:label>(1)</ce:label>` inside `<ce:formula>`        |

### Equations 4–5 (Fractional element, Fractional Zener)

| Aspect | Expected                                | Tool-Generated                                                                |
| ------ | --------------------------------------- | ----------------------------------------------------------------------------- |
| MathML | Full `<mml:math>` block                 | **MISSING** — replaced with `<graphic xlink:href="...image21.svg"/>`          |
| Path   | Relative (e.g., `meca20250162-eq4.png`) | **Absolute local path**: `D:\Deepak\New_version_of_AS_and_CE\AS_files\...` ❌ |

### Equation 8 (WLF equation)

| Expected                 | Tool-Generated                                                       |
| ------------------------ | -------------------------------------------------------------------- |
| Full MathML `<mml:math>` | Replaced with `<graphic xlink:href="D:\Deepak\...\image34.svg"/>` ❌ |

### Equation 9 (Optimization)

| Expected                                     | Tool-Generated                                              |
| -------------------------------------------- | ----------------------------------------------------------- |
| `<label>(9)</label>` inside `<disp-formula>` | `(9)` placed in a separate `<ce:para>` after the formula ❌ |

### Equation 10 (Objective function)

| Expected          | Tool-Generated                                                       |
| ----------------- | -------------------------------------------------------------------- |
| Full MathML block | Replaced with `<graphic xlink:href="D:\Deepak\...\image43.svg"/>` ❌ |

**Impact**: Several equations are replaced with references to **absolute local file paths** on a developer's machine (`D:\Deepak\...`). These paths would not resolve in any other environment.

---

## 14. Inline Mathematical Expressions

Throughout the body text, the Expected file uses `<italic>` elements and XML character entities for inline math symbols:

```xml
<!-- Expected -->
<italic>E<sub>1</sub></italic> and <italic>E<sub>2</sub></italic>
```

The Tool-Generated file uses `<inline-graphic>` referencing local SVG files:

```xml
<!-- Tool-Generated -->
<inline-graphic xlink:href="D:\Deepak\...\image9.svg"/> and
<inline-graphic xlink:href="D:\Deepak\...\image10.svg"/>
```

| Count of inline-graphic with local paths | Tool-Generated                                                                                             |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Approximate total                        | **35+** occurrences                                                                                        |
| All reference                            | `D:\Deepak\New_version_of_AS_and_CE\AS_files\MNT_ELSEVIER_JOURNAL_MI_20250162_110\MI_20250162/word/media/` |

---

## 15. Cross-Reference System

| Aspect            | Expected                                         | Tool-Generated                                                  |
| ----------------- | ------------------------------------------------ | --------------------------------------------------------------- |
| Bibliography refs | `<xref ref-type="bibr" rid="R1">1</xref>`        | `<ce:cross-ref id="crf0010" refid="bib0005">[1]</ce:cross-ref>` |
| Multi-refs        | Individual `<xref>` elements                     | `<ce:cross-refs>` with space-separated `refid`                  |
| Figure refs       | `<xref ref-type="fig" rid="F1">Figure 1</xref>`  | Plain text "Figure 1" (no structured cross-ref) ❌              |
| Table refs        | `<xref ref-type="table" rid="T1">Table 1</xref>` | Plain text "Table 1" (no structured cross-ref) ❌               |
| Equation refs     | _(not applicable)_                               | _(not applicable)_                                              |

---

## 16. Section Structure Comparison

### Expected — Numbered `<sec>` elements:

```
<sec id="S1"> → 1 Introduction
<sec id="S2"> → 2 Materials and methods
  <sec id="S2.1"> → 2.1 Experimental setup of DMA
  <sec id="S2.2"> → 2.2 Frequency and temperature dependent viscoelastic models
  <sec id="S2.3"> → 2.3 Parameter identification...
<sec id="S3"> → 3 Results and discussion
  <sec id="S3.1"> → 3.1 DMA tests
  <sec id="S3.2"> → 3.2 Characterization of DMA results below 115°C
  <sec id="S3.3"> → 3.3 Characterization of the master curve at 115°C
<sec id="S4"> → 4 Conclusion
```

### Tool-Generated — Flat `<ce:section>` with roles:

```
<ce:section id="sec0005" role="introduction"> → Introduction
  <ce:section id="sec0010"> → Materials and ethods  ← typo
    <ce:section id="sec0015"> → Experimental setup of DMA
  <ce:section id="sec0020"> → Frequency and temperature...
    <ce:section id="sec0025"> → Parameter identification...
<ce:section id="sec0030"> → Results and discussion
  <ce:section id="sec0035"> → DMA tests
  <ce:section id="sec0040"> → Characterization below 115°C
  <ce:section id="sec0045"> → Characterization of master curve
<ce:section id="sec0050" role="conclusion"> → Conclusion
<ce:section id="sec0055"> → Uncited References  ← NEW (not in Expected)
  <ce:section id="sec0060"> → Data availability statement
  <ce:section id="sec0065"> → Author contribution statement
```

| Difference                              | Details                                                                         |
| --------------------------------------- | ------------------------------------------------------------------------------- |
| Section numbering (`<label>`)           | **Missing** in tool-generated                                                   |
| Nesting hierarchy                       | Tool-generated has `sec0020` (Sec 2.2) **outside** `sec0010` (Sec 2) ❌         |
| "Uncited References" section            | **Added** in tool-generated (references [34,35]) — not present in Expected body |
| Data availability / Author contribution | Placed inside body in tool-generated; placed in `<back>` in Expected            |

---

## 17. Back Matter / Tail Differences

### Expected — `<back>` element with structured sections:

```xml
<back>
  <ack><title>Acknowledgments</title>...</ack>
  <sec id="S5"><title>Funding</title>...</sec>
  <sec id="S6"><title>Conflicts of interest</title>...</sec>
  <sec id="S7"><title>Data availability statement</title>...</sec>
  <sec id="S8"><title>Author contribution statement</title>...</sec>
  <ref-list>...</ref-list>
</back>
```

### Tool-Generated — `<ce:acknowledgment>` elements in `<body>`:

```xml
<ce:acknowledgment id="ack0005">  <!-- Acknowledgments -->
<ce:acknowledgment id="ack0010">  <!-- Data availability -->
<ce:acknowledgment id="ack0015">  <!-- Author contribution -->
<ce:acknowledgment id="ack0020">  <!-- Funding + Conflicts -->
```

| Back Section        | Expected Location     | Tool-Generated Location                                       |
| ------------------- | --------------------- | ------------------------------------------------------------- |
| Acknowledgments     | `<back><ack>`         | `<body><ce:acknowledgment>`                                   |
| Funding             | `<back><sec id="S5">` | `<ce:acknowledgment><ce:section role="funding">`              |
| Conflicts           | `<back><sec id="S6">` | `<ce:acknowledgment><ce:section role="conflict-of-interest">` |
| Data availability   | `<back><sec id="S7">` | `<ce:acknowledgment id="ack0010">`                            |
| Author contribution | `<back><sec id="S8">` | `<ce:acknowledgment id="ack0015">`                            |

### Funding Text Difference

| Expected                                                                                    | Tool-Generated                                                                                                                                                      |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `This work was supported by the China Scholarship Council under grant number 202208130030.` | `This work was supported by <ce:grant-sponsor>the China Scholarship Council under grant number</ce:grant-sponsor> <ce:grant-number>202208130030.</ce:grant-number>` |

The tool-generated file adds `<ce:grant-sponsor>` and `<ce:grant-number>` markup.

### Additional Content in Tool-Generated

The tool-generated file includes **XML query comments** not present in the Expected file:

```xml
<!--<query id="Q1">One or more sponsor names and the sponsor country identifier may have been edited...-->
<!--<query id="Q2">AU: Please provide publisher's name and location for reference [12].-->
<!-- etc. -->
```

---

## 18. Reference List Differences

### 18.1 Overall Structure

| Aspect            | Expected                                                  | Tool-Generated                                               |
| ----------------- | --------------------------------------------------------- | ------------------------------------------------------------ |
| Container         | `<ref-list>` in `<back>`                                  | `<ce:bibliography>` in `<simple-tail>`                       |
| Reference element | `<ref id="R1">`                                           | `<ce:bib-reference id="bib0005">`                            |
| ID scheme         | `R1, R2, ... R39`                                         | `bib0005, bib0010, ... bib0195`                              |
| Citation format   | `<mixed-citation>` with `<string-name>`, `<source>`, etc. | `<sb:reference>` with `<sb:contribution>`, `<sb:host>`, etc. |
| Total references  | 39                                                        | 39                                                           |
| Source text       | _(not present)_                                           | `<ce:source-text>` present for each reference                |

### 18.2 Reference Data Issues in Tool-Generated

| Ref #    | Issue                                                                                                                                                     |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [2]      | Author order reversed: Rajagopal listed first, Koruk in title `<sb:title>`                                                                                |
| [8]      | Given names `C. A.` placed outside `<sb:author>` element                                                                                                  |
| [10]     | Given names `R. M.` placed outside `<sb:author>` element                                                                                                  |
| [11]     | Given names `A. A.` and `D. S.` placed outside `<sb:author>`                                                                                              |
| [18]     | Author `C.` placed outside `<sb:contribution>`                                                                                                            |
| [20]     | Co-authors `K.Kuga,M. Fujikawa` placed in title text                                                                                                      |
| [24]     | Author names swapped: `S.Mazurchevici, A.Marguta` → `A.Marguta S.Mazurchevici` in author element                                                          |
| [28]     | ASTM standard author parsed as `<ce:surname>D5024-15</ce:surname>`                                                                                        |
| [31]     | Given names `J. L.` placed outside `<sb:author>`                                                                                                          |
| [32]     | Given names `B. W. N.` placed outside `<sb:author>`                                                                                                       |
| Multiple | Journal names abbreviated/incomplete (e.g., `Math` instead of `Appl. Math. Comput.`, `Mech` instead of `Mech. Mater.`, `J` instead of full journal names) |
| Multiple | Publication years missing from many references                                                                                                            |
| Multiple | Page numbers occasionally merged with DOI or journal info                                                                                                 |

---

## 19. Inline Graphic Paths (Tool-Generated Only)

The tool-generated file contains **35+ references** to local file paths that would not be portable:

```
D:\Deepak\New_version_of_AS_and_CE\AS_files\MNT_ELSEVIER_JOURNAL_MI_20250162_110\MI_20250162/word/media/image1.svg
D:\Deepak\New_version_of_AS_and_CE\AS_files\...\image2.svg
... through ...
D:\Deepak\New_version_of_AS_and_CE\AS_files\...\image81.svg
```

These references expose the internal processing pipeline path and would fail in production.

---

## 20. Character Encoding Differences

| Character              | Expected Representation | Tool-Generated Representation   |
| ---------------------- | ----------------------- | ------------------------------- |
| En-dash (–)            | `&#x2013;`              | **Missing** (characters merged) |
| Plus-minus (±)         | `&#x00B1;`              | `<inline-graphic>` SVG          |
| Minus sign (−)         | `&#x2212;`              | **Missing**                     |
| Degree (°)             | `&#x00B0;`              | `&deg;`                         |
| Copyright (©)          | `&#x00A9;`              | _(in attribute only)_           |
| Thin space             | _(not used)_            | `&thinsp;`                      |
| Asterisk (\*)          | `&#x002A;`              | _(not present)_                 |
| Right single quote (') | `&#x2019;`              | `&rsquo;`                       |
| É, é, etc.             | `&#x00E9;`              | `&eacute;`                      |

---

## 21. Final Conclusion

The tool-generated XML file has **critical deficiencies** compared to the Expected file:

### Critical Issues

1. **Wrong XML schema** — Uses Elsevier `art560.dtd` instead of EDP JATS DTD, making the entire document structurally incompatible.
2. **Wrong journal identity** — Journal ID `BCF` and DOI prefix `10.1097/MBC` belong to a different journal entirely.
3. **Author data corruption** — The first (and only) structured author record contains `ORIGINAL, ARTICLE - Extended version of the CFM` instead of actual author names.
4. **All 11 figures lost** — Replaced with empty `<ce:table>` elements; no image file references preserved.
5. **Absolute local file paths** — 35+ references to `D:\Deepak\...` paths that are non-portable and expose internal tooling paths.

### Major Issues

6. **En-dash characters systematically lost** — All `–` in compound terms (Cole–Cole, Kelvin–Voigt, Williams–Landel–Ferry, time–temperature) are dropped, creating merged words.
7. **15+ instances of missing words/punctuation** — Articles ("a", "the"), prepositions ("with"), periods between sentences, and partial word truncations throughout body text.
8. **Keywords incorrectly split** — 5 keywords mangled into 6 fragments with artifacts.
9. **Equations degraded** — Several MathML equations replaced with non-portable SVG graphic references.
10. **Reference metadata corrupted** — Author names misplaced, journal titles abbreviated/missing, publication years absent in multiple entries.

### Moderate Issues

11. Section numbering (`<label>`) removed from all sections.
12. Figure captions truncated (missing "fractional"/"integer" qualifiers).
13. Table captions moved from structured elements to plain text paragraphs.
14. Cross-references to figures and tables are plain text instead of structured `<xref>` elements.
15. Back matter sections relocated from `<back>` to `<body>`.
16. XML query comments for author review injected into the document.

### What Is Preserved

- Article title text (identical)
- Abstract text content (minus en-dashes)
- Body paragraph text (with noted losses)
- Table data values (identical)
- Mathematical content of some equations (MathML for Eq. 1–3, 6–7, 9)
- Reference count (39 references)
- General document structure and section ordering

**Overall Assessment**: The tool-generated file is **not suitable for production use**. It requires a complete transformation to the correct EDP/JATS schema, restoration of all figures, correction of journal metadata, repair of author records, and systematic restoration of lost characters and text.
