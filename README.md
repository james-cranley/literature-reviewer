# literature-reviewer

A Claude Code skill that turns a directory of scientific PDFs into a grounded, honest literature review tailored to a researcher's stated interests.

## What it does

Given a directory of PDFs and a `config.yaml` (which points at your profile), it produces:

- `notes/<slug>.md` — one per PDF, with TL;DR, page-referenced key findings, paper-type-appropriate critical appraisal, and three-axis relevance scoring (direct topical / methodological / cross-pollination).
- `summary.md` — 3–5-theme synthesis with cross-paper threads, a ranked overview table, gap analysis, and (where genuinely relevant) cross-references to the researcher's own ORCID-listed publications.
- `summary.pdf` — pandoc conversion of `summary.md` (best-effort; degrades cleanly if pandoc/LaTeX is missing).

The skill is opinionated about three things: every claim must trace to a quoted passage in the source PDF; low-relevance papers get low scores rather than manufactured enthusiasm; and URLs/DOIs are never guessed (see hard rule 7 in `SKILL.md`).

## Repository layout

```
.
├── README.md                                  this file
├── config.yaml                                points at your profile.md
├── pdfs/                                      drop PDFs here; outputs land alongside
│   ├── <paper>.pdf
│   ├── notes/<slug>.md                        per-paper notes (created by the skill)
│   ├── summary.md                             synthesis (created by the skill)
│   └── summary.pdf                            pandoc build (created by the skill)
└── .claude/
    └── skills/literature-reviewer/SKILL.md    the skill specification
```

## Config

`config.yaml` is read in this order: the PDF directory, its parent, then the current working directory. It does **not** hold profile values directly — it points at a single-source-of-truth `profile.md` (a markdown file with a YAML frontmatter) elsewhere on disk and maps the keys the skill needs onto dotted paths into that frontmatter.

Shape:

```yaml
profile_source:
  path: ~/GitHub/dotfiles/profile/profile.md
  fields:
    interests: research_interests
    orcid: identifiers.orcid
```

- `profile_source.path` — path to a `.md` file with YAML frontmatter. `~` expands to `$HOME`.
- `profile_source.fields` — maps each skill input (left) to a dotted path into the profile frontmatter (right). The skill consumes exactly two inputs:
  - `interests` (list of strings) — **required**.
  - `orcid` (string) — optional; if omitted from `fields:`, the ORCID self-publication fetch is skipped silently.

The skill fails loudly (no fallbacks, no silent skips) if `config.yaml` is missing, `profile_source.path` does not exist, the profile's YAML frontmatter cannot be parsed, or any dotted path declared in `fields:` does not resolve in the frontmatter. ORCID API failure during the fetch step itself (network error, empty record) is still non-blocking — that's external lookup, not config.

## Filename annotations (optional but useful)

The skill detects paper type from a parenthetical suffix in the filename and applies the matching appraisal lens. Recognised annotations:

- `(paper)` — original research (design, n, primary endpoint, effect size, limitations)
- `(systematic review)` / `(meta-analysis)` — search strategy, heterogeneity, risk-of-bias
- `(case study)` / `(case series)` — novelty, mechanism, generalisability
- `(comment)` / `(editorial)` / `(briefing)` / `(outlook)` / `(further comment)` — author's argument, evidence cited, counterpoints

Example: `Stem-Cell–Derived Biologic Ventricular Assist Tissue in Heart Failure (paper).pdf`

If no annotation is present, the skill infers the type from the content.

## Running it

In Claude Code, with this repo as the working directory:

```
/literature-reviewer
```

Or pass a specific directory:

```
/literature-reviewer path/to/some-other-pdfs
```

If `path/to/some-other-pdfs` contains a `config.yaml` it will be used; otherwise the one in the repo root is used.

## Dependencies

All optional, but each enables a different level of output:

| Dependency       | Needed for                                           | macOS install                                    |
|------------------|------------------------------------------------------|--------------------------------------------------|
| poppler-utils    | reading PDFs >10 pages (provides `pdftoppm`, `pdftotext`) | `brew install poppler`                       |
| pandoc           | converting `summary.md` → `summary.pdf`              | `brew install pandoc`                            |
| a LaTeX engine   | pandoc PDF backend (`xelatex` is the default tried)  | `brew install basictex` then `eval $(/usr/libexec/path_helper)` and `sudo tlmgr update --self && sudo tlmgr install collection-fontsrecommended` |

Without poppler, large PDFs error during read; the skill falls back to `pdftotext` if poppler is present without `pdftoppm`. Without pandoc or LaTeX, `summary.md` is still produced and the skill reports cleanly that the PDF build was skipped.

## Output conventions

A few formatting choices baked into the skill that you'll see in the output:

- **Ranked overview table** has three columns only (Paper / `Σ (D/M/X)` / Takeaway) in a 30% / 20% / 50% width split, rendered via raw LaTeX `tabularx` so the ratio is exact. Each takeaway fits on one visual line. Verified DOIs are embedded as links in the paper-name cell; papers without a PDF-printed DOI or other verifiable URL are left as plain text.
- **Scoring** uses three 0–3 axes (D = direct topical / M = methodological / X = cross-pollination), summed into a 0–9 composite `Σ`. The breakdown is shown alongside the composite, e.g. `8 (3/3/2)`.
- **PDF build** uses XeLaTeX with Helvetica/Menlo as the main/mono fonts so unicode glyphs (α, ₂, ≥, etc.) render correctly. The YAML header in `summary.md` carries the `tabularx` and `booktabs` package loads.

## Hard rules

See `.claude/skills/literature-reviewer/SKILL.md` for the full skill specification. The seven hard rules in brief:

1. **Grounding** — every factual claim traces to a quoted passage in the PDF.
2. **Honest relevance scoring** — low-overlap papers get low scores; don't flatter the corpus.
3. **Paper-type awareness** — don't apply RCT-style appraisal to an editorial.
4. **Quality ≠ relevance** — a high-quality paper can have low relevance, and vice versa; note when this matters.
5. **Self-citation is earned, not filled** — only cite the user's own ORCID works when they strengthen a point.
6. **External lookups capped at 5/run** — synthesis should be primarily corpus-grounded.
7. **No fabricated URLs (including DOIs)** — only include a URL or DOI link if it appears verbatim in the PDF, in the ORCID API response, or in a successful web search/fetch. Never construct one from a journal-pattern. Plain italicised citation text is the fallback.
