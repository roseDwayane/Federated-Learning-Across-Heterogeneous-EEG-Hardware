# scholar_mcp

A local [MCP](https://modelcontextprotocol.io) server that lets skills (and Claude Code
generally) search academic literature across **Semantic Scholar, OpenAlex, PubMed, arXiv,
Scopus, IEEE Xplore, and Web of Science** through deterministic, code-backed tools —
instead of having the LLM hand-parse XML / inverted-index abstracts via WebFetch.

Four sources are keyless (Semantic Scholar, OpenAlex, PubMed, arXiv). **Scopus**,
**IEEE Xplore**, and **Web of Science** require API keys; PubMed can optionally take one to lift its rate limit.
Keys are read from the environment / a gitignored `.env` (see [API keys](#api-keys)). A
source whose key is missing is **skipped with a note**, never a hard failure.

It is the search engine behind the `rsrch-C1-identify` skill (Research Agent pipeline,
Step 2), but works standalone for any literature-search task.

## Why this exists

The old flow told Claude to WebFetch each API and parse the response itself. That is
brittle: OpenAlex abstracts come as an inverted index, PubMed returns XML, DOIs need
normalizing, dedup/snowball is mental arithmetic. This server moves all of that into
Python. Claude keeps the *judgment* (what to search, what to keep, how to cluster);
the server handles the *mechanics* (fetch, parse, normalize, dedup, retry).

## Tools

| Tool | What it does | Network |
|------|--------------|---------|
| `scholar_search` | One query → one-or-more sources → normalized papers (intra-call merge) | yes |
| `scholar_dedup` | Merge many search batches; dedup by DOI then fuzzy title; assign stable ids | no |
| `scholar_snowball` | Fetch a seed paper's reference list (Semantic Scholar) | yes |
| `scholar_recover_dois` | Fill missing DOIs via Semantic Scholar lookup | yes |

All tools are read-only and return a JSON string. The normalized paper schema:

```json
{
  "title": "...", "authors": ["..."], "year": 2024, "journal": "...",
  "doi": "10.xxx/yyy", "url": "...", "abstract": "...", "citation_count": 42,
  "sources_found_in": ["semantic_scholar", "openalex", "scopus"],
  "semantic_scholar_id": "...", "openalex_id": "W...", "pubmed_id": "...",
  "arxiv_id": "...", "scopus_id": "...", "ieee_id": "...", "wos_id": "WOS:..."
}
```

`scholar_search` additionally reports `sources_queried` (actually run), `sources_skipped`
(keyed sources with no API key configured), and `source_errors` (sources that errored,
including an inactive IEEE key).

## API keys

Set these in the environment, or in a `.env` at the **project root** (already gitignored).
The server loads `.env` automatically on startup — no `python-dotenv` needed.

| Env var | Source | Required? | Notes |
|---------|--------|-----------|-------|
| `SCOPUS_API_KEY` | Scopus | for Scopus | Get from <https://dev.elsevier.com>. Works without InstToken for standard search; STANDARD view returns first author only + no abstract. |
| `IEEE_API_KEY` | IEEE Xplore | for IEEE | Get from <https://developer.ieee.org>. **A new key returns `403 Developer Inactive` until IEEE activates it** — the adapter reports this cleanly; just retry once active. |
| `WOS_API_KEY` | Web of Science | for WoS | Clarivate **Expanded API** key (<https://developer.clarivate.com>). Full abstracts + authoritative citation counts. |
| `PUBMED_API_KEY` | PubMed | optional | NCBI E-utilities key; only raises the rate limit (3→10 req/s). PubMed works without it. |
| `SCHOLAR_CONTACT_EMAIL` | OpenAlex/PubMed | optional | Polite-pool contact email. |

```dotenv
# .env (project root) — gitignored, never commit real keys
SCOPUS_API_KEY=...
IEEE_API_KEY=...
WOS_API_KEY=...
PUBMED_API_KEY=...
SCHOLAR_CONTACT_EMAIL=you@example.com
```

**Default sources** for `scholar_search` are now Semantic Scholar + OpenAlex + Scopus.
Pass `sources` explicitly to add `pubmed`, `arxiv`, `ieee`, or `wos`, or to drop Scopus.

## Install

Uses the `drug` conda env (Python 3.10) by default — adjust to taste.

```bash
conda run -n drug pip install -r tools/scholar_mcp/requirements.txt
```

## Run / smoke test

```bash
# Should import and start a stdio server (Ctrl-C to stop).
/opt/anaconda3/envs/drug/bin/python tools/scholar_mcp/server.py
```

> **Do not wrap the launch in `conda run`.** `conda run` buffers the child's stdout,
> which breaks the MCP stdio handshake — Claude Code will fail to connect. Point
> `command` straight at the env's interpreter (`/opt/anaconda3/envs/drug/bin/python`).

## Register with Claude Code

This repo ships a `.mcp.json` at the project root pointing at this server. With it,
Claude Code auto-discovers the four `scholar_*` tools when run from the project. To use
it from elsewhere, add the same block to your user `~/.claude.json` / project `.mcp.json`.

```jsonc
{
  "mcpServers": {
    "scholar": {
      "command": "/opt/anaconda3/envs/drug/bin/python",
      "args": ["/Users/kyc/PythonProject/forecasting_the_brain/tools/scholar_mcp/server.py"]
    }
  }
}
```

After editing `.mcp.json`, restart Claude Code (or run `/mcp` to check status). The tools
appear as `mcp__scholar__scholar_search`, etc.

## Notes / limits

- Four sources (SS, OpenAlex, PubMed, arXiv) need no keys. Scopus + IEEE + WoS need keys
  (see [API keys](#api-keys)); a keyless source is skipped, not fatal. Polite-pool rate
  limits apply; the server retries once on 429.
- Scopus STANDARD view: first author only and no abstract per record (the abstract is
  often recoverable when the same paper also turns up in SS/OpenAlex during dedup).
- IEEE free-tier and Scopus standard cap at 25 records/request; WoS Expanded caps at 100;
  the adapters clamp `limit` accordingly.
- **WoS query semantics**: all terms inside `TS=(...)` are implicitly ANDed — long
  multi-word queries often return 0 hits. Keep WoS queries to 2–4 core terms, or pass
  explicit WoS field syntax (`TS=(a OR b)`); the adapter passes field-tagged queries
  through untouched. The Expanded API is rate-limited to ~2 req/s with a yearly record
  quota — don't hammer it.
- Set `SCHOLAR_CONTACT_EMAIL` for OpenAlex's polite pool and PubMed etiquette.
- Citation-network analysis and screening are intentionally **not** here — those are
  judgment calls the skill drives. This server only fetches, parses, dedups, snowballs.
