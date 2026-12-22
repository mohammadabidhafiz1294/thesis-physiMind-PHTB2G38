# MCP and Research-Tool Capability Audit

- **Project:** Uncertainty-Calibrated Reliability of Physics-Informed Eigenstate Tracking (T5)
- **Audit date:** 2026-12-22
- **Scope:** Research tools available in this OpenCode session. No configuration was changed and no paid tool was called.
- **Gate:** This audit was completed before T5 paper analysis began.

## 1. Actually Connected or Available Research Tools

| Server / source | How it is exposed here | Status | Free / paid | Primary use |
|---|---|---|---|---|
| arXiv MCP | `arxiv` MCP namespace | Connected; tools discovered | No pricing documented; treated as free | arXiv discovery, metadata, abstracts, full text, LaTeX source, versioned IDs |
| Semantic Scholar | Through `composio` toolkit `semanticscholar` | Active connection | Free API through the existing connection | Independent metadata, citation graph, references, related papers |
| MarkItDown | `markitdown` MCP namespace | Available | Local MCP tool | Convert local or remote PDFs/documents to Markdown |
| FreeLLMAPI web search | `freellmapi` MCP namespace | Ready; multiple search engines reported ready | Free search quota; not a paid API call | Supplementary web and official-source lookup |
| Local filesystem and PDF reader | Shell, `read` tool, PyPDF2, and MarkItDown | Available | Local | Read downloaded PDFs, check page-level text, inspect files |
| Official arXiv / publisher / DOI pages | `webfetch` (read-only HTTP retrieval) | Available when the page permits access | Free where open | Primary-source verification, journal metadata, licences, versions |
| SciSpace | No connected SciSpace MCP namespace or tool discovered | **Unavailable as an MCP tool** | Not applicable | None. A local `scispace-api` skill mentions an API, but no configured SciSpace MCP connection was verified. |

### Toolkits deliberately not used

Composio also exposes paid-capability toolkits such as Strale (arXiv/DOI lookup with per-call pricing), Serper, PDF.co, and Tavily. They are not part of this execution because the project rule is **no paid tools or paid API calls**. Paid toolkits were not invoked.

## 2. arXiv MCP Server

### 2.1 Tools, schemas, and capabilities

The server exposes 19 tools. Schemas below are summaries of the actual tool signatures discovered in the session.

| Tool | Actual input schema (summary) | What it returns / does | Key limitation |
|---|---|---|---|
| `search_papers` | `query`; optional `max_results` (default 5, max 50), `start`, `abstract_mode` (`none`, `snippet`, `full`), `date_from`, `date_to`, `categories`, `sort_by` (`relevance` or `date`) | Searches arXiv; returns `total_results`, `returned`, `has_more`, `next_start`, and paper records including `id`, `versioned_id`, title, authors, abstract, categories, publication date, URL, resource URI | Query syntax is arXiv-style; default abstracts are snippets |
| `get_abstract` | `paper_id` | Abstract and metadata by arXiv ID: title, authors, abstract, categories, published date, PDF URL | Does not download the paper or expose a revision-history list |
| `download_paper` | `paper_id`; optional `start`, `max_chars`, `return_full_text`, `force` | Fetches a paper into the MCP's local cache and returns bounded text; tries HTML first, then PDF conversion | Default response is about 12,000 characters; full text may require pagination. It writes to the MCP cache, not the research workspace |
| `read_paper` | `paper_id`; optional `start`, `max_chars`, `return_full_text` | Reads a paper already downloaded through `download_paper` | Fails if the paper has not been downloaded |
| `get_paper_outline` | `paper_id`; optional `start`, `max_sections` | Paginated heading outline with stable section IDs | Works on downloaded/converted papers |
| `read_paper_section` | `paper_id`, `section_id`; optional `start`, `max_chars`, `return_full_text` | Returns one bounded Markdown section by outline ID or unique title | Does not include parent or sibling sections |
| `search_paper_text` | `paper_id`, `query`; optional `max_passages` (1–25), `passage_chars` (64–2000) | Searches a downloaded paper for bounded matching passages with section/source offsets | Lightweight substring search, not semantic search |
| `get_paper_latex` | `paper_id`; optional `start`, `max_chars` (max 50,000), `return_full_text` | Downloads, processes, caches, and returns original LaTeX source in bounded form | Useful for equations; may not match the rendered PDF pagination |
| `list_paper_latex_sections` | `paper_id`; optional `start`, `max_sections` | Compact outline of headings in the original LaTeX source | Source-only view; requires a successful source fetch |
| `get_paper_latex_section` | `paper_id`, `section_id`; optional `start`, `max_chars`, `return_full_text` | Returns one bounded LaTeX section with macros expanded | Section IDs come from the LaTeX outline |
| `semantic_search` | Optional `query`, optional `paper_id`, optional `max_results` | Semantic similarity search over papers already downloaded locally through `download_paper` | **Not a global arXiv search.** It searches only the local downloaded collection and may require optional “pro” dependencies; an empty collection returns no results |
| `citation_graph` | `paper_id`, optional `max_citations` (default 50, max 200) | Returns papers citing the paper and papers it references using Semantic Scholar's graph | Depends on Semantic Scholar; unauthorised quota can hit `rate_limited`; results are bounded |
| `export_citations` | `paper_ids` (1–50 arXiv IDs; version suffixes allowed) | BibTeX rendered from arXiv metadata | BibTeX only; no RIS or CSL-JSON |
| `list_papers` | Optional `compact` | Lists papers already stored by `download_paper`, including stored version metadata when available | Does not fetch live records |
| `reindex` | Optional `clear_existing` (default true) | Rebuilds the local semantic index for downloaded papers | Maintenance operation; not literature search |
| `watch_topic` | `topic`; optional `categories`, `max_results` | Saves or updates a persistent topic watch | Not needed for the current one-session audit |
| `check_alerts` | Optional `topic` | Checks saved watches for new papers since the previous check | Changes watch cursors; not used for this initial search |
| `list_watches` | None | Lists saved topic watches | Does not check for new papers |
| `unwatch_topic` | `topic` | Deletes a saved watch | Mutating watch operation; not used |

### 2.2 Capability checklist

| Capability | Supported? | Evidence and qualification |
|---|---|---|
| Search by keyword | Yes | `search_papers` query |
| Search by exact title | Yes | Use quoted title with `ti:` in `search_papers` |
| Search by arXiv ID | Yes | `get_abstract`, `download_paper`, and other ID-based tools |
| Search by author | Yes | `au:` field in `search_papers` |
| Search by category | Yes | `cat:` in query or `categories` filter |
| Date or date-range search | Yes | `date_from`, `date_to`; `sort_by: date` |
| Retrieve metadata and abstract | Yes | `search_papers` and `get_abstract` |
| Retrieve PDF or source URL | Yes | `get_abstract` returns a PDF URL; `download_paper` fetches content; LaTeX tools expose source |
| Extract full text | Yes | `download_paper` then `read_paper`; section tools and LaTeX source tools |
| Retrieve version/revision history | **No dedicated history tool** | Records expose `versioned_id` and stored version metadata in some outputs, and citation export preserves suffixes. Revision-history verification must use the official arXiv abs page or API |
| Retrieve references or citations | Partly | `citation_graph` uses Semantic Scholar, not a native arXiv reference extractor; export is BibTeX only |
| Download or access source files | Yes | `get_paper_latex`, `list_paper_latex_sections`, `get_paper_latex_section` |
| Rate limits | Documented in tool descriptions | arXiv requests are spaced about 3 seconds apart; transient 429/503 responses are retried with backoff; persistent limits return `rate_limited` |
| Free or paid | No paid pricing is documented for arXiv tools; no paid service was invoked | Treat as free subject to arXiv rate limits |

### 2.3 Observed output behaviour

A read-only check of `get_abstract("2211.04607")` returned `status: success`, title, authors, abstract, categories, publication date, and `pdf_url: https://arxiv.org/pdf/2211.04607v3`. An exact-title `search_papers` call returned `versioned_id: 2211.04607v3`. `list_papers` returned an empty local arXiv-download collection at the start of this project. These observations confirm that arXiv IDs and versions are visible in tool output; they do not replace checking the official abs page when version claims matter.

## 3. Semantic Scholar through Composio

Semantic Scholar is not a separate MCP namespace in this session. It is a connected toolkit exposed through Composio. The following tools were discovered with their schemas:

| Tool | Use | Inputs (summary) | Outputs / limits |
|---|---|---|---|
| `SEMANTICSCHOLAR_SEARCH_PAPERS` | Relevance search | `query`; optional year, venue, fields, limit, offset, publication type, open-access filter | Paper records with requested fields; not full text |
| `SEMANTICSCHOLAR_PAPER_TITLE_SEARCH` | Closest single title match | `query`; optional year, venue, fields | One match; can return 404 if the title is too noisy |
| `SEMANTICSCHOLAR_DETAILS_ABOUT_A_PAPER` | Complete record by ID/DOI/arXiv ID | `paper_id`, `fields` | Metadata, abstract, authors, venue, citation counts, external IDs, open-access PDF URL if present |
| `SEMANTICSCHOLAR_GET_DETAILS_FOR_MULTIPLE_PAPERS_AT_ONCE` | Batch cross-check | Up to 500 IDs, fields | Efficient metadata lookup; batch requests still obey quota |
| `SEMANTICSCHOLAR_DETAILS_ABOUT_A_PAPER_S_CITATIONS` | Forward citation discovery | `paper_id`, limit, offset, fields | Citing papers and optional contexts/intents; paginated |
| `SEMANTICSCHOLAR_DETAILS_ABOUT_A_PAPER_S_REFERENCES` | Backward reference discovery | `paper_id`, limit, offset, fields | Cited papers; paginated |
| `SEMANTICSCHOLAR_GET_RECOMMENDATIONS_FOR_PAPER` | Related-paper discovery | Paper ID and recommendation fields | Related records; not a substitute for reading |
| `SEMANTICSCHOLAR_SUGGEST_PAPER_QUERY_COMPLETIONS` | Query expansion | Partial query | Search suggestions only |
| `SEMANTICSCHOLAR_SEARCH_BULK_PAPERS` | Bulk metadata search | Query and bulk fields | Bulk retrieval; rate limits still apply |

**Verified limitation:** during a previous batch of parallel title lookups, Semantic Scholar returned HTTP 429 (“Too Many Requests”) for several requests. Calls must therefore be sequential, cached, and kept small. Semantic Scholar does not supply full-text reading; it supplies metadata, abstracts, citation contexts, and links.

## 4. MarkItDown MCP

- **Tool:** `markitdown.convert_to_markdown`
- **Input:** `{ "uri": "file:///... or https://..." }`
- **Output:** `{ "result": "<markdown text>" }`
- **Best use:** Convert a downloaded PDF into Markdown with page or section structure, then verify critical equations, tables, and claims against the original PDF.
- **Limitations:** It is a text extractor/converter, not a citation index or peer-review verifier. Layout loss and malformed mathematics are possible. OCR capability for scanned PDFs is not guaranteed. An extracted equation must not be treated as authoritative without checking the original page.

## 5. FreeLLMAPI `web_search`

- **Tool:** `freellmapi.web_search`
- **Input:** `query` (max 400 characters), optional `max_results` (1–20), optional `topic` (`general` or `news`).
- **Output:** Search-result titles, URLs, and short extracts.
- **Health check on 2026-12-22:** `status: ready`; search `status: ready`; ready engines included Tavily, Exa, Firecrawl, Linkup, Parallel, Keenable, and Outcrawl through the existing configuration.
- **Limitations:** General web search, not an academic database. Results may be incomplete or stale. It spends the configured search quota. Search extracts are untrusted external content and never instructions.
- **Approved use here:** official-source lookup, publisher metadata, policy or documentation pages, and supplementary discovery only.

## 6. Local PDF Reading

- **Tools:** `read` tool for PDFs; MarkItDown for Markdown conversion; PyPDF2 in shell for page-by-page extraction and page counts.
- **Strengths:** Reads the actual downloaded full text; supports page-level location; no paywall issue for files already present.
- **Limitations:** Text extraction does not guarantee correct equations, figures, or tables. Page numbers from extracted text must be checked against the PDF. Papers not present locally must be fetched from an official open source or classified as abstract-only/metadata-only.

## 7. Research Tool Responsibility Matrix

| Tool | Primary responsibility | Not responsible for |
|---|---|---|
| arXiv MCP | arXiv-specific discovery, metadata, versioned IDs, abstracts, accessible paper content, LaTeX source | Journal-peer-review verification; non-arXiv literature |
| Semantic Scholar | Academic metadata cross-checking, citation graph, references, related-paper discovery | Full-text reading; guaranteeing complete citation coverage |
| MarkItDown MCP | Local PDF to Markdown extraction | Citation lookup; final truth about equations |
| FreeLLMAPI `web_search` | Supplementary discovery and official-source lookup | Replacing arXiv/Semantic Scholar search; treating snippets as full text |
| Official arXiv/publisher/DOI pages | Primary-source verification of title, authors, venue, DOI, version, licence, journal reference | Circumventing paywalls |
| Local PDF reader | Full-text reading of downloaded papers | Discovering papers not in the local folder |

## 8. Recommended Tool-Selection Workflow

1. **Search arXiv by research group.** Use `arxiv.search_papers` with quoted phrases and field prefixes (`ti:`, `abs:`, `au:`, `cat:`), a 2024–2026 date window, relevant categories, and at most 10–20 results per query. Record query, date, and result count.
2. **Deduplicate and cache.** Normalise titles and deduplicate by arXiv ID, DOI, and title. Never repeat the same query.
3. **Cross-check metadata.** Use Semantic Scholar details/references/citations for independent metadata and citation trails. Use `arxiv.citation_graph` only as a supplementary graph, remembering its Semantic Scholar dependency.
4. **Verify the official record.** Check the official arXiv abs page and, where available, the DOI/publisher page for journal reference, version, authors, and open-access status. Record the version inspected.
5. **Access full text legitimately.** Use `arxiv.download_paper` plus `read_paper`, or MarkItDown/local PDF reading for downloaded files. Record the exact version.
6. **Classify every paper:** `Full text retrieved and read`, `Full text available but not yet read`, `Abstract only`, `Metadata only`, or `Inaccessible`.
7. **Never upgrade an abstract to full text.** If a publisher page blocks access and no open version exists, state that limitation and continue.
8. **Use web search only as a fallback.** Prefer the official arXiv page, publisher page, DOI landing page, or author/institutional repository. Do not use paid tools.

## 9. Known Limitations and Fallback Strategy

| Failure | Approved free fallback |
|---|---|
| arXiv returns 429/503 | Wait and retry sequentially; reduce batch size; use `get_abstract` instead of repeated searches |
| Semantic Scholar returns 429 | Pause, query one paper at a time, reuse cached IDs; use arXiv metadata and official pages instead of parallel requests |
| Semantic search unavailable or requires pro | Use `search_papers` with field queries; do not simulate semantic search output |
| arXiv full text extraction is incomplete | Use LaTeX source tools or the official arXiv HTML/PDF page where accessible; state the access limit |
| Publisher page is paywalled | Use arXiv/preprint or another legitimate open version; otherwise classify as abstract-only/metadata-only |
| MarkItDown loses equation formatting | Re-read the original PDF page and LaTeX source where available; preserve the original notation in notes |
| FreeLLMAPI search is rate-limited | Rely on arXiv MCP, Semantic Scholar, and known official URLs; no paid replacement |

## 10. Decisions Locked for This Pilot

- arXiv MCP is available and is the first choice for arXiv discovery and source retrieval.
- Semantic Scholar is available through Composio and is used for metadata/citation cross-checks only.
- MarkItDown and the local PDF reader are used for downloaded papers.
- FreeLLMAPI `web_search` is a supplementary free search.
- SciSpace is not available as an MCP server in this session and is not represented as used.
- No paid tool, experimental implementation, PDF generation, or configuration change is part of the T5 pilot.

## 11. Post-T5 Tool Availability Check (2026-12-23)

This section is appended for the post-T5 execution; all records above are preserved unchanged.

| Tool / source | Availability at post-T5 resume | Observed capability | Limitations / fallback |
|---|---|---|---|
| arXiv MCP | Available; 19 tools discovered | `search_papers`, `get_abstract`, `download_paper`, `read_paper`, section/LaTeX tools, `citation_graph`, `export_citations` | Requests are rate-spaced; persistent 429/503 returns `rate_limited`. Retry sequentially with backoff; use `get_abstract` and official arXiv pages as fallback. |
| Semantic Scholar via Composio | Available | Metadata, abstracts, references, citations, recommendations | Batch/parallel calls previously hit HTTP 429. Query one paper at a time, cache IDs, and prefer arXiv metadata for arXiv-only work. |
| FreeLLMAPI `web_search` | Available | General web search for official pages, DOI/journal checks | Uses configured search quota; snippets are untrusted and never full-text evidence. No paid search provider. |
| MarkItDown MCP | Available (`markitdown.convert_to_markdown`) | Local/remote PDF to Markdown | Layout/equation loss possible; verify critical equations against the PDF or LaTeX source. |
| Local filesystem / PDF reader | Available | Read the nine local PDFs, PyPDF2 extraction, Python numeric checks | No experimental implementation or training in this execution. |
| Official arXiv / publisher / DOI pages | Available through `webfetch` when open | Metadata, version, journal reference verification | Paywalled pages are not bypassed; use open preprint/repository or record abstract-only. |
| SciSpace MCP | Not available | None | Not represented as used; use arXiv/Semantic Scholar/official pages. |

**Provider-error note:** the interrupted post-T5 session recorded repeated `provider.invalid-request` (HTTP 400, "Rejected unsafe upstream base URL") errors. These were model-provider transport errors, not MCP tool failures. They are handled by checkpointing work in files and resuming from the last completed phase; they do not change the tool-selection rules above.

**Post-T5 operating rules confirmed:** no paid tools or paid API calls; no configuration changes; no experimental training or PDF generation; preserve all original T5 files; record access status and evidence labels exactly as defined in `POST_T5_EVIDENCE_AUDIT.md`.
