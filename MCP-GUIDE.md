# Connect an AI assistant to TatSeek with MCP

TatSeek provides a hosted Model Context Protocol server for finding real tattoo work, exploring the artists and studios behind it, and retrieving supporting guidance. This guide covers connection and practical use. For the design of the accompanying documentation, read the [For Agents case study](AGENT-READY-PAGES.md).

## Connection

| Setting | Value |
|---|---|
| Endpoint | `https://tatseek.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | No key required |
| Operations | Read-only catalogue and guidance tools |
| Discovery | [Server card](https://tatseek.com/.well-known/mcp/server-card.json) |
| Current instructions | [For AI Agents](https://tatseek.com/for-ai-agents/) |
| Directories | [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=com.tatseek%2Ftatseek) (`com.tatseek/tatseek`) · [Claude connector directory](https://claude.ai/directory/tatseek) |

In Claude (web, desktop or mobile), the simplest way is the [Claude connector directory](https://claude.ai/directory/tatseek): open it and press Add.

In any other client, add the endpoint to an MCP client that supports Streamable HTTP. The TatSeek documentation provides this Claude Code command:

```sh
claude mcp add --transport http tatseek https://tatseek.com/mcp
```

The client handles protocol negotiation and tool discovery. Check its connected-server view to confirm the available tools. The direct protocol checks below succeeded on 20 November 2026. The Claude Code application setup itself was not exercised in that check.

## Tools you can use

| Tool | Task |
|---|---|
| `search` | Search a person’s request and inspect how it was understood |
| `find_tattoos` | Find individual works through vocabulary filters |
| `get_tattoo` | Open one tattoo’s full record by its returned ID |
| `list_artists` | Find artists whose published work matches the request |
| `get_artist` | Read one artist’s portfolio facts and studio context |
| `list_studios` | Find studios by place, features and other supported conditions |
| `get_studio` | Inspect address, hours, prices, team and booking information |
| `vocabulary` | Discover supported slugs and filter values |
| `check_symbol` | Retrieve reviewed notes about a design in a place or setting |
| `body_map` | Read typical placement information |
| `guides` | Retrieve guide sections for a question |
| `countries` | Discover geographic coverage and country information |
| `trip_check` | Check a tattoo plan against a destination country's notes |
| `health_check` | Look up a tattoo health topic with its official sources |
| `check_ink_label` | Look up pigments from an ink label in the EU tattoo-ink restriction |
| `search_by_image` | Find similar catalogue work for an image URL |
| `show_tattoos` | Show a small set of works as cards in clients that support MCP Apps |
| `changes` | List what was added or changed since a date |
| `stats` | Retrieve current catalogue counts |

The tools below were returned by `tools/list` on 25 December 2026; the server adds tools over time, so call `tools/list` or read the [server card](https://tatseek.com/.well-known/mcp/server-card.json) for the current set. Let your client discover the current input schemas. JSON API parameters and MCP arguments have their own definitions, so check the relevant tool before composing arguments.

## First task

Ask your assistant:

> Find two real fine-line rose tattoos on the forearm. Explain the match, open a relevant work, credit its artist and link its TatSeek page. Preserve the source label on any price you mention.

A small search tool call can use:

```json
{
  "q": "fine line rose forearm",
  "include": ["tattoos"],
  "limit": 2
}
```

With these arguments, the tested search returned an exact-match status and two tattoo records. Results change as the catalogue grows. Take an ID from the response and pass it to `get_tattoo` for inspection. Return the human-facing `url` to the person.

## Search → inspect → recommend

1. Read the search interpretation and disclose dropped conditions or uncovered places.
2. Inspect the supporting work. Use composition, match evidence and source labels to explain its relevance.
3. Open the artist or studio when the person needs to choose whom to contact.
4. Keep estimated price and time labels, currencies and rating dates.
5. Cite the specific TatSeek work, artist, studio or guide that supports each recommendation.

When a person requires a subject to dominate the composition, check the documented share filter and Lead tier. Treat absent values according to their explanation. A contact channel and a booking link have different meanings. The [answering rules](https://tatseek.com/for-ai-agents/) explain these details.

## Three additional workflows

### Choose an artist from relevant work

Use `search` or `find_tattoos`, inspect individual works, then open their artists. Explain the evidence in the published portfolio and retain its coverage limits. Read the tool’s budget semantics before making a price-based shortlist.

### Understand a design in context

Use `check_symbol` with the design and any relevant place or setting. Preserve the note’s status, sources, date and risk type. An unassessed result remains unresolved. The notes describe designs and cannot establish the wearer’s beliefs or affiliations. [Context and interpretation](https://tatseek.com/for-ai-agents/)

### Find planning guidance

Use `guides` to retrieve relevant sections and `body_map` when typical placement information helps the question. Cite the returned guide sections and retain the limits of the information supplied. Booking and final quotes are handled directly by the studio.

## Keep requests focused

Start with a small limit and request the sections the task needs through `include`. For the `search` tool, `refine=true` requests narrowing and widening links. Open full records when detail becomes relevant.

If your client is written in Python or Go, send your own User-Agent: the host answers 406 to the default names of `python-requests`, `urllib` and Go's `net/http`.

The server card states a limit of 60 requests per minute. Follow the server’s current limits and response instructions. If you use the JSON API alongside MCP, consult its own rate-limit and pagination documentation. [Live operational guide](https://tatseek.com/for-ai-agents/)

## Inspect the protocol directly

The following command initializes the public server:

```sh
curl --fail --silent --show-error 'https://tatseek.com/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"tatseek-quickstart","version":"1.0"}}}'
```

A compliant MCP client completes its initialization flow and manages any negotiated session. For the current server, direct `tools/list` and `tools/call` checks also succeeded. Here is the checked search call:

```sh
curl --fail --silent --show-error 'https://tatseek.com/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'Mcp-Protocol-Version: 2025-06-18' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"search","arguments":{"q":"fine line rose forearm","limit":2,"include":["tattoos"]}}}'
```

The inspected response contains text content holding the structured search answer. Use your MCP client’s result handling and inspect `isError` and the search status before using its records.

## Attribution, access and feedback

Credit TatSeek and the named artist or studio, and link the original result pages. Photographs remain with their rights holders. Search and cited answers are supported uses under the published policy. Review the [access rules](https://tatseek.com/for-ai-agents/#access) and [image rights](https://tatseek.com/image-rights/) for reuse conditions.

For reproducible feedback, include the tool name, arguments, result URL, expected behaviour and observed behaviour. Remove personal data and credentials. Open an issue in this repository for integration questions or contact hello@tatseek.com about collaboration.

Verified 20 November 2026 through initialization, tool discovery and one search. The hosted server and its discovery documents remain the current source of tool definitions.
