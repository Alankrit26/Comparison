# MCP_280603 XML Comparison Report

**Article:** Sleep in the Intensive Care Unit  
**Expected File:** `MCP_280603_Expected.xml` (73,242 bytes)  
**Tool-generated File:** `MCP_280603_Tool-generated.xml` (86,854 bytes)

---

## 1. Root Element & DTD Declaration (~95% Different)

| Attribute | Expected | Tool-generated | Status |
|---|---|---|---|
| DTD version | `5.0.1` (`art501.dtd`) | `5.6.0` (`art560.dtd`) | **Modified** |
| DTD path | `C:\Teeslww\TDML\dtd\art501.dtd` | `art560.dtd` (relative) | **Modified** |
| ENTITY declaration | `gr1` NDATA IMAGE | None | **Removed** |
| `article version` | `5.0` | `5.6` | **Modified** |
| `xml:lang` | `en` | `fr` | **ERROR: Wrong language** |

---

## 2. Item-Info / Metadata (~90% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| `<jid>` | `MCP` | `ANTHRO` | **ERROR: Wrong journal** |
| `<aid>` | `MCP280603` | `103410` | **ERROR: Wrong article ID** |
| `<ce:article-number>` | Not present | `103410` | **Added (incorrect)** |
| `<ce:pii>` | Not present | `S0003-5521(25)00061-5` | **Added (incorrect)** |
| `<ce:doi>` | `10.1097/MCP.0000000000000912` | `10.1016/j.anthro.2025.103410` | **ERROR: Wrong DOI** |
| `<ce:copyright>` | `year="2022"` with statement | `type="unknown" year="2026"` | **Modified** |
| `<rrh>` (Running Right Header) | Present | Not present | **Removed** |
| `<lrh>` (Running Left Header) | Present | Not present | **Removed** |
| `<ce:date-accepted>` | Not present | `day="23" month="5" year="2025"` | **Added (incorrect)** |

**Section Difference: ~95%** — Critical errors in journal identity.

---

## 3. Floats: Figure & Table (~100% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| `<ce:floats>` container | Present | **Completely absent** | **CRITICAL** |
| **Figure 1** (`<ce:figure id="fig1">`) | Full figure with label, caption, link | Not present as structured element | **Removed** |
| **Table 1** (`<ce:table id="tbl1">`) | Full structured table with `<tgroup>`, `<thead>`, `<tbody>`, 5 data rows, 4 columns | Not present | **Removed** |
| Figure legend | In `<ce:caption>` under `<ce:figure>` | Inline in a separate `<ce:abstract>` section | **Relocated/wrong** |

**Section Difference: ~100%** — All float structures completely missing.

---

## 4. Head: Author & Affiliation Structure (~70% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| `<ce:dochead>` | `<ce:textfn>REVIEW</ce:textfn>` | Not present | **Removed** |
| `<ce:title>` | Present in `<head>` | Not present | **Removed** |
| `<ce:author-group>` | Structured with `<ce:author>`, `<ce:given-name>`, `<ce:surname>`, `<ce:cross-ref>` | Minimal `<ce:author-group>` with only `<ce:correspondence>` | **Degraded** |
| Author names | Structured XML elements | Plain text in `<ce:para>` in body | **Relocated** |
| `<ce:affiliation>` | Two entries with `id="aff1"`, `id="aff2"`, labels `a`/`b` | Not present; affiliations as `<ce:para>` in body | **Removed/relocated** |
| Correspondence | Structured with `<tel>`, `<email>`, `<ce:inter-ref>` | Plain text: "Corresponding Author:" label only | **Degraded** |
| Superscript refs | `<ce:sup>a</ce:sup>`, `<ce:sup>b</ce:sup>` | `<ce:sup>1</ce:sup>`, `<ce:sup>2</ce:sup>` (numeric) | **Modified** |

**Section Difference: ~70%**

---

## 5. Abstract Structure (~45% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Single `<ce:abstract>` | With 3 `<ce:abstract-sec>` (Purpose, Findings, Summary) | Split into 3 separate `<ce:abstract>` elements | **Structural error** |
| Abstract section titles | Inside `<ce:abstract-sec>/<ce:section-title>` | Correct structure maintained | Match |
| Summary placement | Inside abstract as `<ce:abstract-sec>` | As `<ce:label>Summary</ce:label>` + body content dumped inside | **ERROR: Body in abstract** |
| `<ce:keywords>` | `class="keyword"`, title "Keywords" | `class=""`, title "Key Words" | **Modified** |
| Keyword order | circadian rhythm; critical illness; intensive care; sleep | sleep; critical illness; circadian rhythm; intensive care | **Reordered** |
| Keyword IDs | Not present | `id="kw0005"` etc. | **Added** |

**Key Issue:** The entire body content (Introduction through Conclusions) is incorrectly placed inside `<ce:abstract>` in the Tool-generated file.

**Section Difference: ~45%**

---

## 6. Body Sections Structure (~85% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| `<body><ce:sections>` | Proper nested `<ce:section>` with `<ce:section-title>` for each heading | Body content placed inside `<ce:abstract>` in `<head>` | **CRITICAL: Wrong location** |
| Section nesting | H1 → H2 properly nested | Flat `<ce:simple-para>` with `<ce:bold><ce:underline>` for headings | **Structural loss** |
| KEY POINTS box | `<ce:textbox>` with `<ce:caption>` and `<ce:list>` | Placed at end inside an `<ce:abstract-sec>` | **Relocated** |
| Section headings formatting | Semantic `<ce:section-title>` | Mix of `<ce:section-title>`, `<ce:underline>`, `<ce:bold><ce:underline>` | **Inconsistent** |
| Body `<ce:para>` content | Proper body paragraphs | Title/author/correspondence as body paras | **Wrong content in body** |
| "Uncited References" | Not present | Added as `<ce:section>` in body | **Added** |
| Figure label | Not in body | `<ce:label>Figure 1</ce:label>` in body para | **Added** |

**Section Difference: ~85%**

---

## 7. Text Content Differences (~15% Different)

| Location | Expected | Tool-generated | Status |
|---|---|---|---|
| "nonrapid" | `nonrapid eye movement` | `non-rapid eye movement` | **Hyphenated** |
| "90 min" | `90 min` | `90 minutes` | **Expanded** |
| "24 h" | `24<ce:hsp sp="0.16"/>h` | `24&thinsp;hours` | **Unit expanded + entity change** |
| "48 h" | `48<ce:hsp sp="0.16"/>h` | `48&thinsp;hrs` | **Modified** |
| Thin space | `<ce:hsp sp="0.16"/>` | `&thinsp;` | **Entity substitution** |
| "behavioral" | `behavioral` | `behavioural` | **Spelling (US→UK)** |
| "centered" | `patient-centered` | `patient-centred` | **Spelling (US→UK)** |
| "multicenter" | `multicenter` | `multicentre` | **Spelling (US→UK)** |
| "nonseptic" | `nonseptic` | `non-septic` | **Hyphenated** |
| "nondiabetic" | `nondiabetic` | `non-diabetic` | **Hyphenated** |
| "well established" | `well established` | `well-established` | **Hyphenated** |
| "premorbid" | `premorbid` | `pre-morbid` | **Hyphenated** |
| "postimplementation" | `postimplementation` | `post-implementation` | **Hyphenated** |
| "Although" | `Although` (×4) | `While` (×4) | **Word substitution** |
| "7 days" | `7 days` | `seven days` | **Number spelled out** |
| "cecal" | `cecal` | `caecal` | **Spelling (US→UK)** |
| "requires" (Summary) | `requires further evaluation` | `require further evaluation` | **Grammar change** |
| Sleep-wake | `sleep&ndash;wake` (en-dash) | `sleep-wake` (hyphen) | **Punctuation** |
| HPA expansion | `hypothalamo&ndash;pituitary&ndash;adrenal` | `hypothalamo-pituitary-adrenal` | **En-dash → hyphen** |
| `et al.` formatting | `<ce:italic>et al.</ce:italic>` | Plain `et al.` | **Lost italic** |
| "Fig. 1" | `Fig. 1` | `Figure 1` | **Expanded** |
| "Table 1" ref | `<ce:cross-ref refid="tbl1">Table 1</ce:cross-ref>` | Plain text `Table 1` | **Lost cross-ref** |

**Section Difference: ~15%**

---

## 8. Citation/Cross-Reference Format (~60% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Citation display | `[1]`, `[2,3,4▪]` | `(1)`, `(2, 3, 4*)` | **Bracket→Parenthesis** |
| Importance markers | `&z.squf;` (▪) / `&z.squf;&z.squf;` (▪▪) | `*` / `**` | **Symbol change** |
| Cross-ref tags | All citations wrapped in `<ce:cross-ref>` / `<ce:cross-refs>` | Only some wrapped; many are plain text | **Partial loss** |
| Ref ID format | `refid="bib1"` through `refid="bib43"` | `refid="bib0005"` through `refid="bib0290"` (×5 offset) | **ID scheme changed** |
| Cross-ref `id` attribute | Not present | `id="crf0005"`, `id="crfs0005"` etc. | **Added** |
| Float anchors | `<ce:float-anchor refid="tbl1"/>`, `<ce:float-anchor refid="fig1"/>` | Not present | **Removed** |

**Section Difference: ~60%**

---

## 9. Bibliography / References (~55% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Section title | `REFERENCES` | `References` | **Case change** |
| Label format | `<ce:label>` tag | `<ce:label>` with `[1]` brackets | **Brackets added** |
| Total `<ce:bib-reference>` entries | 43 (bib1–bib43) | 58 (bib0005–bib0290) | **15 extra entries** |
| Extra entries content | N/A | Annotation notes stored as separate bib entries | **ERROR: Notes as refs** |
| ID scheme | `id="bib1"` sequential | `id="bib0005"` multiples of 5 | **Changed** |
| `<ce:source-text>` | Not present | Present on every reference | **Added** |
| `<sb:reference>` `id` attr | Not present | `id="sbref0005"` etc. | **Added** |
| Author initial format | `<ce:given-name>V</ce:given-name>` (no periods) | `<ce:given-name>V.</ce:given-name>` (with periods) | **Modified** |
| `<sb:issue-nr>` | Not present | Present (issue numbers added) | **Added** |
| `<ce:note>` annotations | Inline within same `<ce:bib-reference>` | Separate numbered entries | **Structural error** |
| Journal title period | No trailing period | Trailing period (e.g., `Intensive Care Med Exp.`) | **Modified** |
| Page range separator | En-dash entity in label | Hyphen in source-text | Varies |
| Ref [5] content | Freedman NS et al. (actual article) | "* Comprehensive review..." (annotation text) | **MISALIGNED** |
| Title case | Sentence case | Title Case in some entries | **Inconsistent** |

**Key Issue:** Reference numbering is misaligned. Tool-generated file treats annotation notes (`*`, `**` descriptions) as separate numbered references, shifting all subsequent reference numbers.

**Section Difference: ~55%**

---

## 10. Acknowledgements & Conflicts (~50% Different)

| Element | Expected | Tool-generated | Status |
|---|---|---|---|
| Acknowledgements | `<ce:section>` with `<ce:section-title>` + `<ce:para><ce:italic>None.</ce:italic></ce:para>` | Inline text: "Acknowledgements: none" in `<ce:simple-para>` | **Structural collapse** |
| Financial support | Nested `<ce:section>` within Acknowledgements | Inline: "Financial support and sponsorship: none" | **Structural collapse** |
| Conflicts | `<ce:italic>There are no conflicts of interest.</ce:italic>` | "Conflicts of interest: none" | **Simplified** |
| "REFERENCES AND RECOMMENDED READING" | Full section with list of importance markers | Not present | **Removed** |

**Section Difference: ~50%**

---

## Summary of Critical Errors

### CRITICAL (Data Integrity Issues)
| # | Issue | Impact |
|---|---|---|
| 1 | **Wrong journal ID** (`ANTHRO` instead of `MCP`) | Metadata corruption |
| 2 | **Wrong DOI** (`10.1016/j.anthro.2025.103410` instead of `10.1097/MCP.0000000000000912`) | Identifier broken |
| 3 | **Wrong language** (`fr` instead of `en`) | Processing error |
| 4 | **Wrong PII** (`S0003-5521(25)00061-5` added) | Foreign article metadata |
| 5 | **Body content inside `<ce:abstract>`** | Structural violation |
| 6 | **Table 1 completely missing** | Content loss |
| 7 | **Reference misalignment** (notes as separate refs) | Citation integrity broken |

### Structural Issues
- Figure/Table floats completely absent
- Author structure degraded to plain text
- Sections flattened (no proper `<ce:section>` nesting in body)
- Running headers removed
- Correspondence structure lost

### Content Modifications (Non-critical)
- US → UK spelling throughout (behavioral→behavioural, etc.)
- Hyphenation added (nonrapid→non-rapid, etc.)
- Units expanded (min→minutes, h→hours)
- Citation brackets→parentheses, ▪→*
- En-dashes→hyphens in compounds
- "Although"→"While" substitutions

---

## Overall Percentage Difference

| Section | % Different |
|---|---|
| Root/DTD | ~95% |
| Item-Info/Metadata | ~95% |
| Floats (Figure + Table) | ~100% |
| Author/Affiliation structure | ~70% |
| Abstract structure | ~45% |
| Body sections structure | ~85% |
| Text content (wording) | ~15% |
| Citations/Cross-refs | ~60% |
| Bibliography | ~55% |
| Acknowledgements | ~50% |

### **Overall File Difference: ~62%**

> While the textual/scientific content is largely preserved (~85% text similarity), the XML structural integrity is severely compromised. The Tool-generated file appears to have been templated with a completely different journal's metadata (ANTHRO/Anthropologie) and uses an incompatible document structure where body content is incorrectly placed inside abstract elements.
