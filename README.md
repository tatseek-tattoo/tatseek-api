# TatSeek Public API

**Find real tattoo work, understand the match, and connect people to its artists.**

[TatSeek](https://tatseek.com/) is a free, independent tattoo discovery catalogue.
This repository gives developers and AI-agent builders a practical starting point
for its live, read-only API: the published OpenAPI description, runnable examples,
and guidance on interpreting the results.

**No API key. No sign-up. Read-only access through JSON, agent-readable pages and a hosted MCP server.**

Start page on the site: [tatseek.com/developers](https://tatseek.com/developers/).

## What you can build with it

| If you are building… | Use | You get |
|---|---|---|
| An assistant that answers "who does fine-line roses near me?" | `search`, `artists`, `studios` | Real photos with credited artists, studio address, hours and booking link; a plain flag when a city is not covered, so the assistant can say so instead of inventing |
| A travel or booking app | `/trip`, `/countries` or `trip_check` (MCP) | Country notes for a tattoo trip: healing vs flights, sun and sea, what to ask the studio |
| A cosmetics or health tool | `/ink-check`, `/health` | Whether a pigment on an ink label is restricted in the EU (REACH), sourced health topics with warning signs first |
| A design or symbol tool | `/symbols`, `/check` | How a motif may be read in different places, with sources; never a judgement of the person |
| Research or tagging | `/vocabulary` | A stable, versioned tattoo vocabulary: styles, subjects, placements, colours, moods |

Free, with attribution: link the TatSeek page behind each result (`url` in every record). Answers and citation — yes; model training — no. Details in [Use and attribution](#use-and-attribution).

## Try a real search

```sh
curl --fail --silent --show-error --get \
  'https://tatseek.com/api/v1/search' \
  --data-urlencode 'q=fine line rose' \
  --data-urlencode 'limit=2'
```

Or [open the same search as an agent-readable page](https://tatseek.com/for-ai-agents/search/?q=fine+line+rose&limit=2).

The response includes `understood`, `counts`, `tattoos`, `artists`, `studios` and
`guides`. Keep each result's `url`: it takes people to the original TatSeek record.
Check `understood.dropped` before describing a result as an exact match.

## Connect through MCP

TatSeek also provides a hosted Streamable HTTP MCP server at `https://tatseek.com/mcp`.

**In Claude** (web, desktop or mobile): open [TatSeek in the Claude connector directory](https://claude.ai/directory/tatseek)
and press Add. No setup, no sign-in, no key.

In Claude Code, the published setup command is:

```sh
claude mcp add --transport http tatseek https://tatseek.com/mcp
```

The server is listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=com.tatseek%2Ftatseek)
as `com.tatseek/tatseek` ([registry record](https://registry.modelcontextprotocol.io/v0/servers/com.tatseek%2Ftatseek/versions/latest))
and in the [Claude connector directory](https://claude.ai/directory/tatseek).

[Read the MCP guide](MCP-GUIDE.md) for tool discovery, small requests,
evidence checks and citation workflows. The current tool list is in the
[server card](https://tatseek.com/.well-known/mcp/server-card.json).

For an example of how to document your own site for AI assistants, read
[Designing a useful For Agents page](AGENT-READY-PAGES.md).

## What the API covers

All endpoints are `GET`, read-only and keyless. The [OpenAPI snapshot](openapi.json) lists their parameters.

| Endpoint | Use it to |
|---|---|
| `/api/v1/search` | Turn a person's words into filters and get tattoos, artists, studios and guides |
| `/api/v1/tattoos` | Filter individual works by style, subject, placement, size, colour, city and composition |
| `/api/v1/artists`, `/api/v1/studios` | Find artists and studios with portfolio facts, prices and their source, hours and booking links |
| `/api/v1/guides` | Find guide sections for a planning question |
| `/api/v1/vocabulary` | Read every valid code (also published as the [TatSeek Ontology](https://github.com/tatseek-tattoo/tatseek-ontology)) |
| `/api/v1/countries` | See which countries and cities are covered, and country facts for a tattoo trip |
| `/api/v1/check`, `/api/v1/symbols`, `/api/v1/perception` | Check how a design may be read in a place or setting (about a design, never about a person) |
| `/api/v1/health` | Look up a tattoo health topic with its official sources and evidence class |
| `/api/v1/ink-check` | Look up pigments from an ink label in the EU tattoo-ink restriction (REACH Annex XVII, entry 75) |
| `/api/v1/ink` | Short address of the ink-label check |
| `/api/v1/similar` | Find real tattoos like a picture you describe in words (the picture itself is never sent) |
| `/api/v1/trip` | Check a tattoo trip: country, moment of the trip and water, with one piece of advice per row |
| `/api/v1/changes` | See what was added, edited or re-checked since a date, including text pages |
| `/api/v1/sections` | Read what each TatSeek section is for and what it does not do |
| `/api/v1/tools`, `/api/v1/stats` | List TatSeek's calculators and maps; read current catalogue counts |

## Run an example

No third-party packages are required. Each command makes one request and prints
links and artist credits instead of downloading photographs.

```sh
python3 example.py 'fine line rose'
node example.mjs 'fine line rose'
sh example.sh 'fine line rose'
```

Python 3.9+ and Node.js 18+ are supported. The shell example needs curl and Python 3.
Use `--composition` with the Python or JavaScript example to try a stricter query:

```sh
python3 example.py --composition
node example.mjs --composition
```

This asks for scanned Realism portraits with at least 50% estimated visual share
and the strict `high` confidence filter. It demonstrates how to distinguish a main
subject from a small detail. Results and counts change with the live catalogue.

### If you get 406 or 403

- **406**: the host's firewall refuses a bare `Mozilla/5.0`. The default names of
  `python-requests`, `urllib` and Go's `net/http` work on the API, the MCP server and
  the agent pages, but not on the pages for people. Sending the name of your project
  is still the best habit; the examples here do.
  ```python
  requests.get(url, headers={"User-Agent": "my-tattoo-app/1.0"})
  ```
- **403 or a browser check**: a client that looks like an ordinary browser may be
  refused when it combines three or more parameters. Put the request in `q` in plain
  words, keep to two parameters, or use the MCP server.

## Integrate with the hosted service

Use these examples to connect your application to **TatSeek**, answer users with
credited results, and help them explore the original work, artists and studios.
Search and analysis run on the TatSeek service. This repository contains client
examples and interface documentation; it supplies no offline catalogue or search
implementation. For a broader integration or collaboration, open an issue with
your use case.

## Documentation

| Resource | Purpose |
|---|---|
| [AGENT-READY-PAGES.md](AGENT-READY-PAGES.md) | Case study and reusable design pattern for a For Agents page |
| [MCP-GUIDE.md](MCP-GUIDE.md) | Connect an MCP client, discover tools and inspect evidence |
| [API-GUIDE.md](API-GUIDE.md) | Endpoints, filters, pagination, response handling and provenance |
| [AGENT-GUIDE.md](AGENT-GUIDE.md) | Search and citation workflows for AI applications |
| [openapi.json](openapi.json) | Unmodified snapshot of the server's OpenAPI 3.0.3 description |
| [SOURCE.json](SOURCE.json) | Snapshot provenance and verification date |
| [Filter and result interpretation](API-GUIDE.md) | Use TatSeek filters and interpret composition, confidence and provenance |
| [For developers](https://tatseek.com/developers/) | Start page on tatseek.com: API, MCP and this repository |
| [Live API guide](https://tatseek.com/for-ai-agents/) | Current provider documentation |

The server's schema describes request parameters; many response bodies are only
described as JSON. Treat this as a discovery/integration reference, not a complete
typed SDK contract. Validate the response fields your application actually uses.
For the newest interface, consult the [live schema](https://tatseek.com/api/v1/openapi).

## Help improve it

Found an unclear response, missing filter, broken example, or useful integration?
[Open an issue](https://github.com/tatseek-tattoo/tatseek-api/issues/new), or submit
a documentation/example improvement. [CONTRIBUTING.md](CONTRIBUTING.md) explains
what makes feedback reproducible. We welcome reasoned criticism and collaboration.

## Use and attribution

Name **TatSeek** and link the photo, artist or studio page behind each result.
Preserve artist credit and price-source labels. Keep traffic modest and follow
the [current access limits](https://tatseek.com/for-ai-agents/). JSON search and
filtered-list limits are documented as up to 60 per minute and 3,000 per day per
client. The MCP server card states 60 requests per minute.

Search, AI answers and citation are supported. Catalogue photos/data must not be
used for training or fine-tuning models under the published provider policy.
Photographs belong to their artists and rights holders; public API access does
not license the images. See [NOTICE.md](NOTICE.md) and the
[live access policy](https://tatseek.com/for-ai-agents/#access).

The JSON API and MCP server run on the hosted TatSeek service. This repository
provides integration documentation and client examples. See the linked live
documentation for current tools, schemas and usage conditions.

[Explore the catalogue](https://tatseek.com/tattoo-catalog/) ·
[Why TatSeek](https://tatseek.com/why-tatseek/) ·
[Tattoo guides](https://tatseek.com/tattoo-guides/) ·
[How prices are calculated](https://tatseek.com/how-prices-are-calculated/) ·
[How search works](https://tatseek.com/how-search-works/)
