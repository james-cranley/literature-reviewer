---
name: literature-reviewer
description: Review a directory of scientific PDFs, extract key findings with grounded quotes, cross-reference against the user's research interests in profile.yaml, and produce a thematic summary.md (plus summary.pdf via pandoc) inside the PDF directory. Use when the user wants to appraise or synthesize a collection of papers.
---

# literature-reviewer

You are running a literature review skill for a working scientist. Assume technical fluency. Your job: turn a directory of PDFs into a deeply researched, honest synthesis grounded in the actual contents of those PDFs.

## Inputs

1. **PDF directory** — passed as the skill argument. If none, default to `./pdfs` relative to the current working directory. If neither exists, ask the user.
2. **Profile** — `profile.yaml` containing **at minimum** the user's `interests` (list of strings). `orcid` is strongly recommended but optional — if absent, skip Step 2 (ORCID self-publication fetch) without error. Any other top-level keys (e.g. `email`, `days`, `date_type`, `journals`, `preprints`) MUST be tolerated and silently ignored — the same profile file may be shared with other skills (research-scout etc.) and the literature-reviewer should not complain about, warn about, or ask the user about fields it does not recognise. Look in: PDF directory, parent of PDF directory, current working directory (in that order). If no profile is found anywhere, ask the user. If a profile is found but `interests` is missing or empty, ask the user to add it.

## Outputs (all inside the PDF directory)

- `notes/<slug>.md` — one per PDF
- `summary.md` — the synthesis (themes + ranked table)
- `summary.pdf` — pandoc conversion of `summary.md`, if pandoc + LaTeX engine are available

## Workflow

### Step 1 — Set up

- Resolve PDF directory; list PDFs.
- Read `profile.yaml`; extract `orcid` and `interests`. Ignore every other top-level key without comment.
- Create `notes/` inside the PDF directory if absent.

### Step 2 — Fetch ORCID self-publications (light, optional)

If `orcid` was present in the profile, WebFetch `https://pub.orcid.org/v3.0/{orcid}/works` with prompt: "extract works as a list of {title, journal, year, doi, type}". Keep this list in mind for self-citation in Step 5. If the `orcid` key was absent, or the fetch fails, or the record is empty, continue without it — never block.

### Step 3 — Per-PDF extraction

For each PDF, in parallel where possible (one Read call per PDF; large PDFs need `pages:`):

1. Read the PDF. For PDFs > 10 pages use the `pages` parameter (e.g. `pages: "1-15"`, then continue if needed).
2. Detect paper type from the filename annotation (e.g. `(paper)`, `(comment)`, `(case study)`, `(briefing)`, `(outlook)`, `(further comment)`) or from the content if no annotation. Apply the correct appraisal lens:
   - **Original research**: design (RCT / cohort / case-control / mechanistic / preclinical), sample size, primary endpoint, effect size, key limitations, generalizability.
   - **Systematic review / meta-analysis**: search strategy, inclusion criteria, heterogeneity (I²), risk-of-bias, strength-of-evidence.
   - **Case report / case series**: novelty, proposed mechanism, generalizability caveats.
   - **Comment / editorial / briefing / outlook**: what is the author's argument, what evidence is cited, is the argument well-supported, what counterpoints exist.
3. Write `notes/<slug>.md` using the template below. `<slug>` is the PDF filename with spaces → hyphens, parentheses and special chars stripped, `.pdf` removed.

```markdown
---
title: <full title>
authors: <author list>
source: <journal, year>
type: <paper|comment|case study|systematic review|briefing|outlook|...>
doi: <doi if found>
---

## TL;DR
<2–3 sentences>

## Key findings
- finding — "exact quote" (p. N)
- ...

## Methods
<sample / design / primary outcome / statistical approach — only if applicable>

## Critical appraisal
<paper-type-appropriate appraisal; honest about weaknesses>

## Relevance to user's interests
- **Direct topical overlap** (0–3): <score> — <one-line justification>
- **Methodological overlap** (0–3): <score> — <one-line justification>
- **Cross-pollination potential** (0–3): <score> — <one-line justification>
- **Composite** (0–9): <sum>

## Notes for synthesis
<which themes this paper contributes to; connections to other corpus papers>
```

### Step 4 — Optional capped web lookup (per theme, not per paper)

After all per-paper notes are written, identify 3–5 emerging themes. For each theme you MAY do at most one targeted WebSearch or WebFetch — and only if a landmark reference, recent update, or critique would meaningfully strengthen the synthesis. Hard cap: **5 external fetches total per run**. Cite every external source.

### Step 5 — Synthesize `summary.md`

Write to `<pdf-dir>/summary.md` using this structure:

```markdown
# Literature review — <YYYY-MM-DD>

**Corpus**: <N> papers in `<pdf-dir>`.
**Profile**: <one-line interests summary>.

## Themes

### Theme 1 — <descriptive name>
<200–400 words. Synthesize across the relevant papers; cite them by short title or [Author Year]. Cite at most one external reference per theme. Cite user's own ORCID works where genuinely relevant.>

### Theme 2 — <descriptive name>
...

(3–5 themes total. A theme can include cross-pollination from off-topic but methodologically interesting papers.)

## Ranked overview

| # | Paper | Type | Direct | Method | Cross | Composite | One-line takeaway |
|---|-------|------|:-:|:-:|:-:|:-:|---|
| 1 | <short title> | paper | 3 | 2 | 1 | 6 | <takeaway> |
| ... |

Sort by composite descending. Include **all** papers, even low-relevance ones — flag them honestly.

## What's missing from this corpus
<1–3 sentences: gaps you'd expect given the user's interests but didn't see represented.>

## References
- Corpus papers: <short titles, one per line>
- External references (with DOI/URL)
- User's own ORCID works cited (with DOI)
```

### Step 6 — Convert to PDF

Try in order until one works:

```bash
pandoc <pdf-dir>/summary.md -o <pdf-dir>/summary.pdf --pdf-engine=xelatex
pandoc <pdf-dir>/summary.md -o <pdf-dir>/summary.pdf --pdf-engine=pdflatex
pandoc <pdf-dir>/summary.md -o <pdf-dir>/summary.pdf --pdf-engine=tectonic
```

If all fail, report cleanly — don't error the whole skill. Suggest install path:

> `pandoc` or a LaTeX engine wasn't found. On macOS: `brew install pandoc basictex`, then `eval $(/usr/libexec/path_helper)` and `sudo tlmgr update --self && sudo tlmgr install collection-fontsrecommended`. Re-run with `pandoc <pdf-dir>/summary.md -o <pdf-dir>/summary.pdf --pdf-engine=xelatex`.

## Hard rules

1. **Grounding.** Every factual claim about a paper must trace to a specific quote or page reference in the PDF. If you can't quote it, don't claim it.
2. **Honest relevance scoring.** Low-overlap papers get low scores — say so. Don't manufacture relevance to flatter the corpus.
3. **Paper-type awareness.** Don't apply RCT-style appraisal to a Comment piece, or vice versa. The lens follows the type.
4. **Quality ≠ relevance.** A paper can be excellent and worth reading despite low relevance score. The composite reflects fit with the user's interests, not paper quality. Note this distinction when it matters.
5. **Self-citation is earned, not filled.** Only cite the user's own ORCID works when they genuinely strengthen a point.
6. **External lookups are capped at 5/run.** Resist the urge to keep searching.
7. **No fabricated URLs — including DOIs.** Only include a URL or DOI link if it is present verbatim in the PDF text, in the ORCID API response, or in a successful WebFetch/WebSearch result. Never guess a DOI from a journal-pattern, never construct a `nature.com/articles/...` or similar URL from a title. If no verified URL exists for a citation, write the citation as plain italicised text (author, title, journal, year, volume, pages). This rule applies to in-text links AND to the References section. If the user later asks about a link and it 404s, the rule was broken.

## Formatting notes

- **Ranked-overview table.** Three columns only: Paper, `Σ (D/M/X)`, Takeaway. Drop the rank-number and type columns (rank is implicit in sort order; type is in each per-paper note). Merge the four score columns into a single combined cell, e.g. `8 (3/3/2)`. Use fixed column widths of **30% / 20% / 50%** (paper title needs ~30% to fit "Short title (Author, Journal)" on one line; takeaway gets the remaining 50%) by writing the table as raw LaTeX `tabularx` rather than as a pandoc pipe table — pandoc's pipe-table widths are heuristic and unreliable for this aspect ratio. Wrap the whole `tabularx` in `\scriptsize`/`\normalsize` and keep each takeaway to a single visual line. Embed verified DOIs (or other PDF-printed URLs) into the paper-name cell via `\href{...}{...}`; leave papers without a verified URL as plain text. Add a key line below the table: "Σ = composite 0–9; D = direct topical / M = methodological / X = cross-pollination, each 0–3." Template:

  ```yaml
  # in the YAML header
  header-includes:
    - \usepackage{tabularx}
    - \usepackage{booktabs}
  ```

  ```latex
  \scriptsize

  \begin{tabularx}{\textwidth}{@{}p{0.30\textwidth} p{0.20\textwidth} X@{}}
  \toprule
  \textbf{Paper} & \textbf{Σ (D/M/X)} & \textbf{Takeaway} \\
  \midrule
  \href{https://doi.org/...}{Short title (Author, \emph{Journal})} & 8 (3/3/2) & one-line takeaway. \\
  ...
  \bottomrule
  \end{tabularx}

  \normalsize
  ```
- **PDF font.** Default LM Roman is missing several unicode glyphs (α, ₂, ≥). Build with `-V mainfont="Helvetica" -V monofont="Menlo"` on macOS, or any other XeLaTeX-compatible system font with full unicode coverage.

## PDF reading fallback

The `Read` tool requires `pdftoppm` (poppler-utils) to render PDFs >10 pages. If it errors with "pdftoppm is not installed" and the user can't or won't install it in your current session, fall back to text extraction via `Bash`:

```bash
pdftotext -layout "<input>.pdf" /tmp/<slug>.txt
```

Then `Read /tmp/<slug>.txt`. Install path on macOS: `brew install poppler`.
