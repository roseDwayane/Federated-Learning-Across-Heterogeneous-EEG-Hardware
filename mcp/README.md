# 01_infra/mcp — local MCP servers (portable bundle)

The two local [MCP](https://modelcontextprotocol.io) servers that back the `rsrch-*`
research-pipeline skills. They live here (under version control) so the whole pipeline —
skills **and** their tooling — travels with the repo: `git clone` brings everything.

| Server | Folder | Backs | Tools (`mcp__<server>__*`) |
|--------|--------|-------|----------------------------|
| `scholar` | `scholar_mcp/` | `rsrch-C1-identify` | `scholar_search`, `scholar_dedup`, `scholar_snowball`, `scholar_recover_dois` |
| `paper_pdf` | `paper_pdf_mcp/` | `rsrch-C3-quality`, `rsrch-C4-extract` | `paper_pdf_download`, `paper_pdf_parse_candidates`, `paper_pdf_resolve_url` |

Both are registered in the project-root [`.mcp.json`](../../.mcp.json). Claude Code only
reads `.mcp.json` from the project root — it cannot live inside `.claude/` — so "take the
repo" (not "take `.claude/`") is what bundles the MCP. The `args` server paths in
`.mcp.json` are **relative to the project root**, so they survive a re-clone unchanged.

## Setup on a fresh machine

The server *paths* are portable; the **Python interpreter is not**. `.mcp.json` points
`command` at an absolute env interpreter on purpose — an stdio MCP server must NOT be
launched via `conda run` (it buffers stdout and breaks the MCP stdio handshake).

On a new machine:

1. Recreate the `drug` env (or any env) with the deps:
   ```sh
   conda create -n drug python=3.10
   conda run -n drug pip install -r 01_infra/mcp/scholar_mcp/requirements.txt \
                                   -r 01_infra/mcp/paper_pdf_mcp/requirements.txt
   ```
2. Edit the **one** machine-specific line in `.mcp.json` — the `"command"` interpreter
   path — to point at that env's `python` (e.g. `/opt/anaconda3/envs/drug/bin/python`).
   Find it with `conda run -n drug which python`.
3. Restart Claude Code. `/mcp` should show both servers **Connected**.

Everything else (the server code, the relative `args` paths) is machine-independent.

## Notes

- Server code contains **no hardcoded absolute paths** — verified.
- `scholar_search` degrades gracefully on Semantic Scholar 429 (other sources still
  return; the 429 surfaces in `source_errors`). Wait ~30s, re-run SS alone, merge via
  `scholar_dedup`.
- Capability gaps (still WebFetch-direct in the skills): ClinicalTrials.gov / WHO ICTRP /
  medRxiv/bioRxiv are not in `scholar`; `scholar_snowball` is backward-only (forward
  citations use the Semantic Scholar `/citations` endpoint).
