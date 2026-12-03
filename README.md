# Paper Review Skill

Paper Review helps AI agents turn a set of academic papers into a clear, traceable literature
matrix. It can search online sources, read a local collection of PDF or LaTeX files, or combine
both. The workflow keeps `papers.json` as the master dataset and can produce Markdown, CSV, XLSX,
BibTeX, EndNote XML, and RIS outputs from the same records.

## Features

- Search, Folder, and Hybrid input modes, with deduplication by DOI or normalized title.
- Twelve default extraction columns, plus any custom columns the user needs.
- Source markers such as `[AB]`, `[M-2]`, and `[R-1]` so each factual extraction can be traced back
  to the paper.
- Multi-source academic search, DOI verification, citation snowballing, and OA full-text retrieval powered by **[Paper Search MCP](https://github.com/openags/paper-search-mcp)** (OpenAlex, Semantic Scholar, Crossref, arXiv, PubMed, Europe PMC, DOAJ, CORE, dblp, Zenodo, HAL, OpenReview, etc.).
- Fast, layout-accurate local PDF/document reading (`outline`, `read`, `search`, `inspect`) powered by **[AnyMD MCP](https://github.com/SylphxAI/anymd)** — preserves two-column reading order, tables, and `<!-- page N -->` citation anchors.
- Scopus quartile tagging and multi-round search, including backward/forward snowballing.
- Anti-fabrication rules using `—`, `(summarized)`, and `UNVERIFIED` status markers.
- Output guardrails for metadata, provenance, claim scope, and export consistency.
- Evaluation rubric with hard-failure precedence and `PASS`, `PASS_WITH_FLAGS`, or `FAIL` status.

## Workflow

```text
STEP 0: CLARIFY   → input mode, topic, target count, columns, filters, language, export format
STEP 1: ACQUIRE   → collect, deduplicate, and verify papers
STEP 2: EXTRACT   → read abstracts/full text and populate every agreed field
STEP 3: BUILD     → create papers.json, render Markdown, and export requested formats
STEP 4: VALIDATE  → run guardrails, evaluation, DOI checks, and quality gates
```

The main deliverable is always a complete, one-row-per-paper table. Candidate lists and aggregate
statistics are useful supporting material, but they never replace the table.

## Compatibility and prerequisites

> **AI Agent CLI Only (v2.0+):** Paper Review v2 requires **two local stdio MCP servers** (`paper-search` and `anymd`) and runs **exclusively on AI Agent CLI hosts**. Web, mobile, and desktop chat apps (such as **Gemini Apps**, **ChatGPT Web/App**, and **Claude.ai**) are **not supported** because they cannot run these local MCP servers.

Paper Review follows the folder-based Agent Skills convention. Your CLI host must be able to discover a
directory containing `SKILL.md`, read its `references/`, `protocols/`, `templates/`, and `scripts/`
files, and connect to local stdio MCP servers. Install the complete directory so every referenced
module remains available.

| Supported CLI Host | Project path | Global path | Activation and verification |
|---|---|---|---|
| Claude Code | `.claude/skills/paper-review/` | `~/.claude/skills/paper-review/` | Request a literature matrix; use `/skills` if available |
| Antigravity CLI | `.agents/skills/paper-review/` | `~/.gemini/config/skills/paper-review/` | Start a matching literature-review task |
| OpenCode | `.opencode/skills/paper-review/` or `.agents/skills/paper-review/` | `~/.config/opencode/skills/paper-review/` | Enable the `skill` tool and request `paper-review` |
| Gemini CLI | `.gemini/skills/paper-review/` or `.agents/skills/paper-review/` | `~/.gemini/skills/paper-review/` | Run `/skills`, then request a paper review |
| GitHub Copilot CLI | `.github/skills/paper-review/` or `.agents/skills/paper-review/` | `~/.copilot/skills/paper-review/` | Run `/skills reload`, then `/skills info paper-review` |
| Codex CLI & other MCP-capable CLI agents | Host-specific path or `.agents/skills/paper-review/` | Host-specific | Reload skills and verify discovery |

### Required prerequisites (Mandatory MCP servers)

Both MCP servers below must be installed and registered in your AI Agent CLI host before using this skill:

1. **[Paper Search MCP](https://github.com/openags/paper-search-mcp)** (`paper-search`) — required for online paper search (`search_papers`, `search_openalex`, `search_semantic`, `search_crossref`, `search_pubmed`, `search_arxiv`, etc.), DOI verification (`get_crossref_paper_by_doi`), citation snowballing (`get_referenced_papers` / `get_citing_papers`), and OA full-text retrieval (`download_with_fallback`, `extract_sections`).
   - Requires **Python 3.10+** and [`uv`](https://docs.astral.sh/uv/getting-started/installation/).
   - Install persistently via `uv`:
     ```bash
     uv tool install --python 3.12 git+https://github.com/openags/paper-search-mcp.git
     ```
   - *(Optional)* Add free API keys (`PAPER_SEARCH_MCP_UNPAYWALL_EMAIL`, `PAPER_SEARCH_MCP_OPENALEX_API_KEY`, `PAPER_SEARCH_MCP_SEMANTIC_SCHOLAR_API_KEY`, `PAPER_SEARCH_MCP_CORE_API_KEY`) in `~/.config/paper-search-mcp/.env` for higher rate limits and Unpaywall lookup.

2. **[AnyMD MCP](https://github.com/SylphxAI/anymd)** (`anymd`) — required for fast, layout-accurate local PDF/document reading (`outline`, `read`, `search`, `inspect`), preserving two-column reading order, tables, and `<!-- page N -->` markers for provenance tracking.
   - Install via Homebrew (macOS/Linux):
     ```bash
     brew install sylphxai/tap/anymd
     ```
   - Or via npm / PyPI / Cargo:
     ```bash
     npm install -g @sylphx/anymd   # or: pip install anymd  /  cargo install anymd
     ```

3. **Register both servers in your CLI host MCP config** (e.g., `~/.gemini/config/mcp_config.json` for Antigravity CLI, `~/.claude.json` for Claude Code, or your CLI host's MCP config):
   ```json
   {
     "mcpServers": {
       "paper-search": {
         "command": "/Users/<your-user>/.local/bin/paper-search-mcp"
       },
       "anymd": {
         "command": "/opt/homebrew/bin/anymd",
         "args": ["mcp"]
       }
     }
   }
   ```
   *(If installed via npm instead of Homebrew, you can use `"command": "npx", "args": ["-y", "@sylphx/anymd"]`.)*

### Optional prerequisites

- **Python 3** for the export script (`scripts/export_formats.py`).
- **openpyxl** for XLSX output: `python3 -m pip install openpyxl`.
- **Tesseract** (`brew install tesseract`) or `anymd setup ocr` for OCR on scanned image-only PDFs.
- **Zotero, EndNote, or Mendeley** for importing generated bibliography files.

## Installation

> **Step 0 — Install Required MCP Servers:** Before or right after installing this skill, install and register both **[Paper Search MCP](https://github.com/openags/paper-search-mcp)** and **[AnyMD MCP](https://github.com/SylphxAI/anymd)** in your AI Agent CLI host (see [Required prerequisites](#required-prerequisites-mandatory-mcp-servers) above), then reload your CLI host so both `paper-search` and `anymd` tools are active.

Clone this repository and install it into your CLI host's skills directory:

### Claude Code

```bash
mkdir -p ~/.agents/skills ~/.claude/skills
ln -s /path/to/paper-review ~/.agents/skills/paper-review
ln -s ~/.agents/skills/paper-review ~/.claude/skills/paper-review
# Or copy directly:
cp -R /path/to/paper-review ~/.claude/skills/paper-review
```

### Antigravity CLI

```bash
mkdir -p ~/.gemini/config/skills
cp -R /path/to/paper-review ~/.gemini/config/skills/paper-review
```

### OpenCode

```bash
mkdir -p ~/.config/opencode/skills
cp -R /path/to/paper-review ~/.config/opencode/skills/paper-review
```

### Gemini CLI

```bash
mkdir -p ~/.gemini/skills
cp -R /path/to/paper-review ~/.gemini/skills/paper-review
# In Gemini CLI:
/skills
```

### GitHub Copilot CLI

```bash
mkdir -p ~/.copilot/skills
cp -R /path/to/paper-review ~/.copilot/skills/paper-review
# In Copilot CLI:
/skills reload
/skills info paper-review
```

### Other MCP-capable CLI hosts

Copy the complete directory into the CLI host's documented skills folder (or `.agents/skills/paper-review/` for project-local use), reload the host, and verify that `paper-review` and both MCP servers (`paper-search` and `anymd`) are active. Copying only `SKILL.md` is insufficient for full extraction and export behavior.

## Usage

The skill activates automatically when a request clearly asks for a literature matrix, paper-review
table, paper synthesis, PDF/LaTeX extraction, or bibliography export. Use natural language, or name
`paper-review` explicitly when you want to make the workflow unambiguous. If the request leaves the
mode, scope, columns, filters, or export formats open, the skill clarifies those choices first.

### Search mode

```text
Use paper-review in Search mode. Review 15 papers on [topic] from the last five years.
Lock the columns and filters first. Preserve provenance for every factual sentence,
verify DOI metadata, build `papers.json`, run the output guardrails, and report
`PASS`, `PASS_WITH_FLAGS`, or `FAIL` before exporting CSV, XLSX, BibTeX, XML, or RIS.
```

### Folder mode

```text
Use paper-review in Folder mode. Review every PDF and LaTeX paper in [folder].
Extract the agreed fields with provenance markers. Use `—` when information is unavailable,
verify metadata where possible, build the complete per-paper table, and report the final
guardrail status.
```

### Hybrid mode

```text
Use paper-review in Hybrid mode. Combine verified search results about [topic] with
the papers in [folder]. Deduplicate by DOI, then normalized title; prefer local full text;
build `papers.json` and `literature_table.md`; export the requested formats only after validation.
```

### Targeted requests

```text
Create a literature matrix with these additional columns: [columns].
```

```text
Export the validated papers.json to CSV, XLSX, BibTeX, EndNote XML, and RIS.
```

```text
Review this matrix for missing provenance, fabricated metadata, DOI mismatches,
unsupported findings, and inconsistencies across export formats.
```

## Default matrix columns

1. Title & Authors
2. Journal
3. Year
4. Purpose
5. Method (Variables/Samples)
6. Key Findings
7. Limitations
8. Gaps
9. Theory Used
10. Novelty/Contribution
11. Future Studies
12. DOI & Publisher

Use `—` for every unavailable extraction value. Search-only records must not claim full-text
methods or findings that are absent from the available abstract or metadata.

## Repository structure

```text
paper-review/
├── SKILL.md
├── protocols/
│   ├── output-guardrails.md
│   └── evaluation.md
├── references/
│   ├── search-sources.md
│   ├── extracting-papers.md
│   ├── table-builder.md
│   └── output-rubric.md
├── templates/paper_review_table_template.md
├── scripts/extract_text.sh
├── scripts/export_formats.py
└── tests/sample_papers.json
```

## Rules

1. The primary output is a complete per-paper table, not a candidate list or recap.
2. Never invent papers, DOI metadata, findings, methods, numbers, quotations, or recommendations.
3. Every factual extraction sentence must have a provenance marker.
4. Use `UNVERIFIED` for unresolved sources and `—` for unavailable data.
5. Keep `papers.json` as the single source of truth for every export.
6. Include the search date, sources, filters, and keyword combinations for reproducibility.
7. Run output guardrails before delivery and report the final status.

## License

Released under the [MIT License](LICENSE).
