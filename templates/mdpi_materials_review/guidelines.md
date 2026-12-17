# MDPI *Materials* — Review Article Writing Guidelines (for paper-orchestra)

## OVERRIDE OF DEFAULT AGENT ASSUMPTIONS (read first)

The default agent prompts assume a machine-learning conference paper. **This manuscript is not one.** It is a **review article** in biomedical materials science (hydrogels, biosensing, orthopaedic trauma surgery) for the MDPI journal *Materials*. The following rules take precedence:

- **No "Methodology" or "Experiments" sections.** Use exactly the section skeleton in `template.tex`. The `experimental_log.md` file is an **evidence log of published studies**, not the authors' own experiments. Never describe its entries as "our results".
- **No baselines, benchmarks, datasets, optimizers or metrics** in the ML sense. Citation hints must point to biomedical papers: clinical trials, animal studies, materials studies, consensus statements.
- **Tone:** scholarly, critical and clinically grounded (orthopaedic trauma surgery perspective). Avoid hype ("revolutionary", "unprecedented"). Clearly separate in vitro, animal and human evidence, and state the evidence level of every claim.
- **No fabricated numbers.** Quantitative statements may only come from `experimental_log.md` or from papers retrieved by the literature agent and actually cited.
- **Figures** are conceptual diagrams (framework, signal-to-read-out map, translation roadmap) or summary charts of evidence counts. No performance plots.
- **Anonymity does not apply.** MDPI review is single-blind, so author names and affiliations are allowed. Cite the authors' own prior review (doi:10.3390/jfb17100498) in the third person and do not copy its text.

## Language
British or American English, used consistently. Define all abbreviations at first use in the abstract and again in the main text (e.g., fracture-related infection (FRI), hyaluronic acid (HA), X-ray-excited luminescence chemical imaging (XELCI)).

## Article Type and Length
- Review article. MDPI has no strict page limit; target **6000–7500 words** of main text (excluding references, tables and figure captions).
- Expect roughly 90–120 references for a focused review.
- Abstract: a single unstructured paragraph of **about 200 words maximum**, no headings, and no results that are absent from the main text.
- Keywords: 3–10, separated by semicolons.

## Required Structure
1. Title (concise and specific; may include a subtitle).
2. Abstract.
3. Keywords.
4. Introduction: background, gap versus existing reviews, aim, scope. Include a short statement of the literature search: databases, search terms, cut-off date. Call it a **narrative (critical) review**. Do NOT call it "scoping" or "systematic": MDPI requires PRISMA-ScR or PRISMA (checklist, flow diagram, registration) for those.
5. Main body sections as given in `template.tex`. MDPI suggests: Introduction, relevant sections, Discussion, Conclusions, Future Directions. Reviews must be "critical and constructive" and recommend future research.
6. Conclusions (may be combined with future directions).
7. Back matter, in this order: Author Contributions (CRediT), Funding, Data Availability Statement ("No new data were created or analyzed in this study."), Acknowledgments (including the generative-AI disclosure; reviews have no Methods section), Conflicts of Interest (immediately before the references), References.
8. **No new, unpublished data** may be presented in a review.

## Tables and Figures
- Two summary tables are expected:
  - **Table 1:** clinical signal → expected change → hydrogel mechanism → read-out → evidence level.
  - **Table 2:** representative systems → polymer → stimulus → read-out → model → key quantitative finding → maturity.
- Use `booktabs` and `tabularx` for tables. Tables may span the full text width.
- Up to 3–4 figures; each needs a self-contained caption. Cite every figure and table in the text and place it near its first citation.
- Figures: at least 600 dpi (PNG, JPEG or TIFF), English text only, decimal points (not commas). Reprinted or adapted material needs permission, which must be stated in the caption.
- Define every acronym at first use in the abstract, in the main text, and in the first figure or table where it appears.
- Write numbers with five or more digits with a thousands comma (e.g., 10,000).
- Optional graphical abstract: at least 560 × 1100 px (height × width); it must not duplicate a figure.

## Citations and References
- Numbered citations in order of appearance, in square brackets placed **before** punctuation: [1], [1–3], [1,3] (`\cite{key}` with natbib numeric style). Reference list in ACS style with full article titles and abbreviated journal names.
- Prefer primary sources and recent work (last 5 years), plus foundational and consensus papers.
- Every factual claim about a specific system must be cited.
- Text copied from any source, including the authors' own publications, must be in quotation marks and cited (submissions are screened with iThenticate). Avoid excessive self-citation.

## Mathematics
Equations are rarely needed. If used (e.g., a swelling–pH relation), number them and define every symbol.

## Formatting
Single column, A4, standard article class (draft only). The final layout is produced by MDPI.
