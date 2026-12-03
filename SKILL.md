---
name: paper-review
description: Builds a verifiable literature-review synthesis matrix from online searches, local PDF or LaTeX files, or both, producing per-paper Markdown tables and optional CSV, XLSX, BibTeX, EndNote XML, and RIS exports. Use when creating a literature review matrix, extracting structured paper tables (purpose, method, findings, limitations, gaps, theory, novelty, future work, DOI), synthesizing academic papers, or exporting verified bibliography records.
---

# Paper Review

This skill builds a structured literature-review and data-extraction matrix. It supports Search,
Folder, and Hybrid input modes. All instructions in this file and its referenced modules are in
English. Follow the user's requested output language for extracted content.

## Usage

The skill activates automatically for literature-matrix, paper-review, paper-synthesis, PDF/LaTeX
extraction, and bibliography-export requests. Users may also invoke it explicitly by name:

```text
Use paper-review in Search mode. Review 15 papers on [topic], preserve provenance,
verify DOI metadata, build papers.json, and validate before exporting.
```

Select `Search`, `Folder`, or `Hybrid` from the request. If the mode, scope, columns, filters, or
export formats are ambiguous, ask once before acquisition. Do not require a slash command when the
host supports natural-language skill activation.

## Mandatory load order

1. Load this `SKILL.md`.
2. Load `references/search-sources.md` for online acquisition, or
   `references/extracting-papers.md` for local PDF/LaTeX extraction.
3. Load `references/table-builder.md` before rendering or exporting.
4. Load `protocols/output-guardrails.md` before delivery.
5. For substantial matrices or comparisons, load `protocols/evaluation.md` and
   `references/output-rubric.md`.

## Input modes

| Mode | Use when | Sources |
|---|---|---|
| **Search** | The user provides a topic, keywords, and optional target count | **Paper Search MCP** (`search_papers`, `search_openalex`, `search_semantic`, `search_crossref`, `search_arxiv`, `search_pubmed`, `get_crossref_paper_by_doi`, `get_referenced_papers`, `get_citing_papers`, `download_with_fallback`) → lock screened items & PDFs in **Zotero MCP** (`zotero_add_item`, `zotero_attach_file`) → read PDFs via **AnyMD MCP** (`outline`, `read`, `search`, `inspect`) |
| **Folder / Zotero** | The user provides a local folder or a Zotero collection | Local `.pdf`/Office/`.tex` files or **Zotero MCP** collection (`zotero_get_collection_items` with `detail="summary"`, `zotero_get_attachment_path`, `zotero_get_annotations`) read via **AnyMD MCP** (`outline`, `read`, `search`, `inspect`) |
| **Hybrid** | The user requests both | Merge **Paper Search MCP**, **Zotero MCP**, and local **AnyMD MCP** results, then deduplicate by `Citation Key` → DOI → normalized title |

> **CLI-Only & Mandatory MCP Prerequisites:** This skill is designed **exclusively for AI Agent CLI hosts** (e.g., Claude Code, Antigravity CLI, Gemini CLI, OpenCode, Codex CLI, GitHub Copilot CLI) that support local stdio MCP servers. Web, mobile, and desktop chat apps (such as Gemini Apps, ChatGPT web/app, or Claude.ai) are **not supported** because they cannot run local MCP servers.
>
> Before using this skill, install **Zotero Desktop** and configure **all three** required MCP servers in your CLI host (see `README.md`):
> 1. **[Paper Search MCP](https://github.com/openags/paper-search-mcp)** (`paper-search`) — online search, DOI verification, citation snowballing, and OA retrieval.
> 2. **[Zotero](https://www.zotero.org/) + [Zotero MCP](https://pypi.org/project/zotero-mcp-server/)** (`zotero`) — local reference library, collections, PDF attachment storage, citation keys, and bibliography management (`ZOTERO_LOCAL=true`).
> 3. **[AnyMD MCP](https://github.com/SylphxAI/anymd)** (`anymd`) — native local PDF/document-to-Markdown conversion (`outline`, `read`, `search`, `inspect`) with two-column reading order, table recovery, and page anchors.

## Pipeline & workflow checklist

Copy this checklist and track progress internally before delivering:

- [ ] **Step 0 — Clarify**: Confirm input mode (`Search`, `Folder`, or `Hybrid`), topic/keywords, target count, columns, filters (years, quartile), language, and export formats.
- [ ] **Step 1 — Acquire & verify**: Collect, deduplicate, and verify papers (`references/search-sources.md` or `references/extracting-papers.md`).
- [ ] **Step 2 — Extract with provenance**: Read available sources and populate every agreed field with `[AB]` or section markers (`[I-1]`, `[M-2]`, `[R-1]`, etc.).
- [ ] **Step 3 — Build & export**: Create `papers.json` as the master source, render `literature_table.md`, and run `scripts/export_formats.py` for requested formats (`references/table-builder.md`).
- [ ] **Step 4 — Validate**: Run `protocols/output-guardrails.md`, DOI checks, and quality gates (`protocols/evaluation.md` + `references/output-rubric.md`) before delivering.

Ask for one initial confirmation when the scope is unclear. Do not ask for confirmation for each
candidate after the user has approved the topic, count, columns, and filters.

## Step 0 — Clarify

Confirm only the parameters that are not already clear:

- input mode: Search, Folder, or Hybrid;
- topic, keywords, and target number;
- default or custom columns;
- meaning of `Gaps`: gap addressed by the paper or potential new research gap;
- publication-year range and document type;
- journal-quality filter: Q1/Q2/Q3/Q4, peer-reviewed only, or no filter;
- paper language and output language;
- Markdown and requested export formats;
- local folder path or Zotero collection name/key (for Folder/Zotero or Hybrid mode, and for saving Search results).

Default to 10–15 papers for Search, all eligible files for Folder, the default matrix columns, the
last five years, English papers, and Markdown output unless the user specifies otherwise.

## Step 1 — Acquire and verify

### Search mode

1. Decompose the topic into 3–5 concepts and create 8–15 query combinations.
2. Acquire candidates via **Paper Search MCP** (`paper-search`):
   - Start with `search_papers` for concurrent multi-source search and deduplication, or call targeted connectors (`search_openalex`, `search_semantic`, `search_crossref`, `search_pubmed`, `search_europepmc`, `search_arxiv`, `search_doaj`, `search_core`, `search_dblp`, `search_openreview`) as needed.
   - Verify DOIs and bibliographic metadata using `get_crossref_paper_by_doi` (and `search_unpaywall` when configured).
   - Use `get_referenced_papers` (backward) and `get_citing_papers` (forward) for citation snowballing when candidate counts are low.
   - Retrieve open-access full text when needed via `download_with_fallback` and `extract_sections` (or source-specific `read_*_paper` tools).
3. Collect approximately 1.5 times the target count as candidates.
4. Score title/abstract relevance from 0–10 and retain candidates scoring at least 7 until the target is met.
5. Lock retained papers into **Zotero MCP** (`zotero_add_item`, `zotero_attach_file` for downloaded OA PDFs, organized in a target collection via `zotero_manage_collection` / `zotero_set_item_collections`) so Zotero (+ Better BibTeX) becomes the single source of truth for metadata and `Citation Key`.
6. Record `citation_key`, `zotero_item_key`, DOI, title, abstract, authors, year, journal, publisher, URL, query, source, and search date.

### Folder / Zotero mode

1. Either recursively scan the target local folder for `.pdf` and `.tex` files, or list items from the target Zotero collection via **Zotero MCP** (`zotero_get_collections` → `zotero_get_collection_items` with `detail="summary"` to save tokens, then `zotero_get_item_metadata` and `zotero_get_attachment_path` for selected items).
2. Read `.pdf` (and `.docx`/`.pptx`/`.xlsx`/`.epub`) files using **AnyMD MCP** (`anymd:outline` for structure, `anymd:read` with `pages`/`max_tokens`/`cursor` for clean Markdown with `<!-- page N -->` markers, `anymd:search` for cross-PDF lookup, and `anymd:inspect` for scanned/image pages). Cross-check page 1 (`pages: "1"`) against Zotero metadata to catch preprint/year/venue discrepancies. Read `.tex` files directly.
3. Optionally incorporate existing highlights/notes from Zotero via `zotero_get_annotations` / `zotero_get_notes` (always verifying against the PDF text).
4. Read the abstract, introduction, methods, results, discussion, limitations, conclusion, and future-work sections as available.
5. If extraction is incomplete, use only the readable content and mark unavailable fields `—`.

### Hybrid mode

Merge **Paper Search MCP**, **Zotero MCP**, and local folder results. Prefer local full text (read via **AnyMD MCP**) over search metadata. Deduplicate by `Citation Key` (if locked in Zotero), then DOI, then normalized title. Keep a record of removed duplicates.

### Verification rules

- Every row must have a verifiable DOI or a readable local file.
- Resolve each DOI when web access is available.
- Mark failed resolution `UNVERIFIED — check manually`.
- Never add a paper that has no evidence of existence.

## Step 2 — Extract

Create one row per paper. Fill every agreed column or use `—` when the source does not provide the
information. Do not turn a recap, count, or candidate list into the primary output.

### Default columns

| Column | Required content |
|---|---|
| Title & Authors | Title and concise author list; use `et al.` after six authors |
| Journal | Journal name |
| Year | Publication year |
| Purpose | Study purpose from the abstract or introduction |
| Method (Variables/Samples) | Design, variables, sample, instruments, and analysis |
| Key Findings | Main findings and reported values |
| Limitations | Limitations stated by the authors |
| Gaps | Gap addressed by the paper, unless another meaning is selected |
| Theory Used | Theory or conceptual framework and its role |
| Novelty/Contribution | Author-stated novelty or contribution |
| Future Studies | All stated future-work recommendations |
| DOI & Publisher | DOI and publisher with verification status |

### Provenance

Every factual sentence must end with a provenance marker:

```text
[AB]      Abstract or search metadata
[I-2]     Introduction, paragraph 2
[M-3]     Methods, paragraph 3
[R-1]     Results, paragraph 1
[D-2]     Discussion, paragraph 2
[L-1]     Limitations, paragraph 1
[C-1]     Conclusion, paragraph 1
[F-1]     Future Work, paragraph 1
```

Use `[AB]` for search-only evidence. Do not claim full-text methods, results, limitations, or
future work when only an abstract is available. Use `(summarized)` for explicit inference and
never use inference to manufacture missing facts.

## Step 3 — Build and export

1. Build `papers.json` as the master data source (preserving `citation_key` and `zotero_item_key` when locked in Zotero).
2. Render `literature_table.md` with one row per paper.
3. Add search metadata and the provenance legend above or below the table.
4. Run the export script only after validating JSON (and optionally export formatted references directly from Zotero via `zotero_export_bibliography`):

```bash
python3 scripts/export_formats.py papers.json \
  --formats csv,xlsx,bib,xml,ris \
  --out . \
  --prefix literature_table
```

If `openpyxl` is missing, install it with `python3 -m pip install openpyxl`, or provide CSV and
clearly report that XLSX was not generated.

## Step 4 — Validate

Load `protocols/output-guardrails.md`. For substantial output, also load
`protocols/evaluation.md` and `references/output-rubric.md`.

Before delivery, verify:

- every row has a source and correct metadata;
- every factual sentence has provenance;
- claims preserve source scope and modality;
- unavailable values use `—`;
- unresolved sources use `UNVERIFIED`;
- no papers, findings, numbers, citations, quotations, DOI values, or quartiles were invented;
- `papers.json`, Markdown, CSV/XLSX, BibTeX, XML, and RIS agree in count and bibliographic values;
- JSON and XML parse, RIS contains `TY` and `ER`, and BibTeX contains valid entries.

Report:

```text
papers_checked: N
metadata_mismatches: N
claims_without_provenance: N
unverified_sources: N
export_mismatches: N
flags: N
status: PASS | PASS_WITH_FLAGS | FAIL
```

Any fabricated source/content, unsupported finding, missing required provenance, or master/export
mismatch is a hard failure. `PASS_WITH_FLAGS` is allowed only for explicitly reported unresolved
source limitations.

## Handling missing or ambiguous information

- **Unclear scope, mode, columns, or filters**: Ask once before acquisition (Step 0). If the user asks to proceed with defaults, use 10–15 papers (Search), all eligible files (Folder), the 12 default columns, the last 5 years, English papers, and Markdown output.
- **Unavailable field in a paper**: Mark the cell with `—`. Never guess or infer missing sample sizes, methods, theories, limitations, or findings.
- **Abstract-only access (no full text)**: Extract only what is explicitly stated in the abstract/metadata and tag with `[AB]`. Mark full-text-only columns that are absent from the abstract as `—`.
- **Unresolved DOI or unverified bibliographic metadata**: Preserve the available source text and mark the status `UNVERIFIED — check manually`. Never fabricate a DOI, volume, issue, page range, or quartile.
- **Scanned or unreadable PDFs**: Report the unreadable file to the user and use `—` for unavailable fields rather than guessing from the title.

## Common mistakes to avoid

- **Replacing the table with a prose summary or candidate list**: The primary deliverable must always be a complete, one-row-per-paper synthesis table.
- **Inventing papers, DOIs, quartiles, or statistics**: Never hallucinate citations or repair missing metadata from memory.
- **Claiming full-text provenance from an abstract**: Never attach `[M-1]` or `[R-1]` markers when only the abstract (`[AB]`) was read.
- **Omitting provenance markers**: Every factual extraction sentence in the table must end with a provenance tag (`[AB]`, `[I-2]`, `[M-3]`, `[R-1]`, `[D-2]`, `[L-1]`, `[C-1]`, `[F-1]`).
- **Diverging export files**: Never edit Markdown, CSV, XLSX, BibTeX, XML, or RIS independently of `papers.json`; always generate exports from the validated `papers.json`.

## Non-negotiable rules

1. The primary output is a complete per-paper table.
2. Never invent papers, metadata, findings, methods, statistics, quotations, or recommendations.
3. Extract claims from the paper, not from the agent's opinion.
4. Preserve citations, provenance, scope, modality, terminology, numbers, and units.
5. Keep `papers.json` as the single source of truth.
6. Save artifacts in the user's working folder, not only in chat.
7. Include search date, sources, filters, and keyword combinations for reproducibility.
