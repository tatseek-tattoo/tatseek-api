# Changelog

## 2026-12-22 — Claude connector directory

- TatSeek is listed in the [Claude connector directory](https://claude.ai/directory/tatseek):
  Claude users can add the MCP server in one click. README and MCP guide say so.
- The hosted server and its tools are unchanged.

## 2026-12-10 — Snapshot refresh

- Refreshed `openapi.json` from the live schema: 14 paths (was 7). New since the
  first snapshot: `/check`, `/symbols`, `/perception`, `/countries`, `/tools`,
  `/health`, `/ink-check`.
- `SOURCE.json` records the new digest, date and the list of paths.
- README: a table of what each endpoint is for.
- MCP guide: the tool table now matches `tools/list` on 10 December 2026.

This documents the existing hosted service; it is not a new API version.

## 2026-11-02 — Initial public documentation

- Published the live OpenAPI 3.0.3 source snapshot (API version 1.0).
- Added Python, JavaScript and shell examples for search and attribution.
- Explained composition filtering, unknown data and search fallback handling.
- Added an AI-agent guide, provenance record and feedback instructions.

This is a documentation/example publication, not a new hosted API release.
