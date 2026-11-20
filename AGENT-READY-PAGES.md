# Designing a useful For Agents page

## A TatSeek case study in evidence-aware search and recommendations

A For Agents page gives an AI assistant the information it needs to choose an entry point, understand results, inspect evidence and compose a recommendation. TatSeek’s page brings these steps together for a catalogue of real tattoo work, artists, studios and guides.

This case study examines the public page as a reusable documentation pattern for other websites. Its central design choice is to put interpretation rules beside the interfaces that return the data. A developer adopting this pattern should describe their own domain, provenance and limitations with the same care.

Reviewed 20 November 2026 against the live For Agents page, updated 19 November, and its linked methodology, source and trust documentation. The examples combine JSON observations from 18 November with MCP and Markdown checks on 20 November. [TatSeek For AI Agents](https://tatseek.com/for-ai-agents/)

## 1. Give the agent a complete working route

TatSeek starts with Search → Inspect → Recommend. Each step has a concrete destination. An agent can search in natural language, browse an entity list, open one record, follow narrowing links and return a human-facing page.

A useful opening answers five questions immediately.

- What does this site contain?
- Where should an agent begin for a particular task?
- How does it inspect a specific result?
- What checks must it perform before recommending it?
- Which page should it cite to a person?

For another website, write this route around a real task. A product catalogue might use find → compare specifications → check availability → recommend. A research index might use search → inspect the paper → assess evidence → cite. Make every step navigable.

## 2. Support both browsing and application clients

TatSeek exposes agent-readable HTML, JSON, Markdown and a hosted MCP endpoint. Browser-based assistants can read HTML or request Markdown. Applications can consume JSON, and tool-enabled clients can connect through MCP. These entry points serve a shared catalogue, with examples that show how a task maps to an interface. Read the [MCP integration guide](MCP-GUIDE.md) for setup and tool workflows.

The site also provides OpenAPI, llms.txt, llms-full.txt, a discoverable agent-skills index, a public MCP server card, vocabulary pages and links between human and agent views. This gives different clients several ways to discover the same service. The technical API guide can remain a separate reference, while the For Agents page explains how to use its results responsibly. [OpenAPI](https://tatseek.com/for-ai-agents/openapi/)

For your own page, include a small task-to-interface table. Give stable URLs and distinguish the address an agent reads from the address it presents to a user. Link deeper schemas where field-level detail would interrupt the main route.

### Put discovery and task instructions within reach

TatSeek’s [skills index](https://tatseek.com/.well-known/agent-skills/index.json) points to three focused guides: finding tattoo work, checking a design’s meaning and choosing a studio while interpreting price. The [MCP server card](https://tatseek.com/.well-known/mcp/server-card.json) describes the endpoint, transport, authentication and tools. These machine-readable entry points complement the human-readable page.

For another website, provide a maintained discovery route and task-sized instructions. Specify where the current schema and full reference live. Keep the main page readable while allowing clients to retrieve the additional detail a task needs.

## 3. Make search interpretation visible

Natural-language search can understand some conditions and miss others. TatSeek returns an interpretation alongside its results. Fields such as `understood`, `dropped`, `place_not_covered`, `exact_match` and `status.message` let a client inspect what happened.

A live request for `dragon bishkek` returned `status.match = closest`, an uncovered-place explanation and results from other cities. This creates a specific obligation for the answering agent to disclose the geographic gap before suggesting alternatives. A search result can therefore carry both useful matches and a clear description of unmet requirements.

For another service, expose which requirements were applied, excluded, relaxed, unsupported or unresolved. Include the reason and the scope of any fallback. Define how clients should handle empty results and unfamiliar status values. A machine-readable explanation makes this behaviour testable.

## 4. Explain why an individual result qualifies

TatSeek’s `match_evidence` connects a requested condition to the data supporting it. A match can come from a tag or a scanned composition element with a visual share and confidence. Artist results also include information about matching published work and a stated ranking basis.

This enables a recommendation grounded in examples. An assistant can inspect a tattoo, follow its artist and studio, and explain why that particular work is relevant. The evidence chain extends beyond a general profile description.

For your domain, expose the object behind a claim. A marketplace can link a capability to a specific product specification. A software directory can link compatibility to a documented version. A portfolio service can connect a claimed specialism to individual projects. Keep the explanation close to the result.

## 5. Separate provenance, estimates and recommendations

TatSeek’s documentation distinguishes studio-provided information, AI readings of photographs, calculated estimates and placement reference data. A full tattoo record includes `sources`, a source legend, caveats, publication/update dates and links to the original photo source.

Prices illustrate the need for precise labels. A studio may publish a rate. TatSeek may calculate hours and a resulting range from that rate. Another range may use estimated local pricing. These paths support different wording in an answer. The page tells an agent to preserve the source and currency when quoting a price.

For another website, document the origin and transformation of important fields. Keep a supplied fact, a derived value and the assistant’s own recommendation identifiable. Attach dates at the level they describe. An overall catalogue update date has a different scope from a record update or the verification date of one field. TatSeek’s [source table](https://tatseek.com/data-sources/) identifies origins field by field. Its [trust page](https://tatseek.com/trust/) explains that verification dates apply to particular groups of fields. These definitions let a client preserve the scope of a source claim.

A recommendation should explain how the evidence fits the person’s request and carry forward the uncertainties that affect the decision. This is a practical way to reduce unsupported claims in the final answer.

## 6. Define numbers before asking an agent to use them

TatSeek distinguishes published-work counts, overlapping portfolio proportions, estimated visual shares, scores, confidence and estimated dimensions. Each has its own denominator or meaning.

For example, an element can be the largest element in a composition while still occupying less than half its estimated visual weight. TatSeek reserves the main-element interpretation for the Lead tier. A score on a detail scale expresses a different property from the percentage occupied by a subject. The page explains both and links the deeper reference.

In the published reference, composition tiers are documented as Lead 50–100, Major 25–49, Supporting 10–24 and Accent 5–9. Visual shares are estimates in five-point steps. Confidence describes the reading or estimate. For developers, the transferable lesson is to publish units, denominators, thresholds, overlap rules and confidence scope next to the fields that use them. [Detailed reference](https://tatseek.com/for-ai-agents/reference/)

The same care applies to ranking. Explain the documented basis for ordering results and the evidence available to the client. Publish the integration semantics that consumers need, while linking maintained references for changing implementation details.

## 7. Represent missingness and conflicts explicitly

A full TatSeek record can explain missing fields through `absent`. In the inspected record, the reasons included an indeterminate healed state, undetected features and fields awaiting a newer scan. These reasons describe different gaps in the evidence.

The guide also explains language assumptions, booking links versus contact channels and conflicts between titles and tags. Its current instruction for a title conflict is to keep that point uncertain. This helps an agent avoid turning a convenient label into a stronger assertion.

For your own service, define missingness states and their consequences. Give clients an explicit way to preserve contradictions. Document which inferences are permitted, which need verification and when an agent should ask the person to clarify.

## 8. Use hard questions as executable documentation

TatSeek’s expanded examples address common interpretation failures.

| Person’s request | What the example teaches |
|---|---|
| A dragon excluding Japanese and traditional styles | Inspect exclusions and the exact vocabulary of neighbouring styles. |
| A small wolf as the main element | Express the size and main-element requirements through explicit filters. |
| A realism artist with a USD 500 budget | Preserve the starting-price semantics of the directory budget filter. |
| Dragon tattoos in an uncovered city | Disclose the coverage gap and name the actual result locations. |

A useful example includes the request, URL, relevant response fields, interpretation rule and an acceptable user-facing answer. An example of a rejected or qualified recommendation can teach as much as a successful search.

For another website, include exclusions, multiple constraints, unsupported locations, missing values, stale data, empty results and thresholds whose meaning is easy to misread. Keep examples runnable and date any recorded outputs.

## 9. Inspect a concrete work before recommending its creator

A checked request for a small wolf with `min_share=50` and `min_conf=sure` returned one matching tattoo. Its compact record reported a 55% estimated wolf share and the Lead tier. Opening the full record exposed the composition, artist, studio, source photo, size uncertainty, pricing provenance and missingness explanations.

This demonstrates a complete path from a request to a particular work and its supporting context. It also lets a client notice relevant aspects of the composition that a profile-level search could overlook.

For another service, provide a stable detail view for the object a recommendation depends on. Let the agent move between a summary and its evidence without reconstructing identifiers or searching again. [Inspected tattoo](https://tatseek.com/tattoo-photo/wolf-and-girl-illustrative-forearm/)

## 10. Make navigation and response size part of the design

TatSeek supplies real narrowing and widening links, vocabulary navigation, per-record agent URLs and pagination. These links reduce the amount of URL construction an agent needs to improvise.

The documentation also describes JSON `compact=1` and field selection. Compact records retain important interpretation labels and link to the full JSON record. In one checked search, compact output was 33,965 bytes and the corresponding full output was 105,443 bytes. That observation supports a response-size benefit for this request. Token usage and latency depend on the client and need their own measurements.

For your page, give the agent a concise first route and deeper detail on demand. Preserve caveats and provenance in summaries. Treat payload size, pagination and navigation as parts of the integration experience.

## 11. Tell the agent how to form and cite a recommendation

A source becomes easier to use when it explains the expected answer structure. A portable pattern is:

1. State whether the essential requirements were met.
2. Identify the relevant results and the evidence for each.
3. Carry forward the estimates, dates and unresolved points that affect the choice.
4. Cite the specific object, profile or guide page.
5. Offer a next step appropriate to the person’s task.

For TatSeek, a worked example can say that the catalogue contains a relevant tattoo by a named artist, explain the matching composition and link the photograph and artist page. Any stated price should retain its documented source and estimate label.

The same structure helps readers verify an answer and reach the source directly. It gives the agent a clear route for using the site as evidence and recommending relevant pages.

## 12. Define the boundaries of context-sensitive tools

TatSeek’s newer Symbol Check and Meaning interfaces document the place, setting, basis, date and type of a reviewed note. The instructions distinguish an unassessed design from a reviewed result. They also prohibit inferring a wearer’s affiliations or beliefs from a design. This is part of the consumer-facing meaning of the data. [Meaning methodology](https://tatseek.com/methodology/#meaning)

For another service, explain what a context-sensitive score measures, the cases it covers and the decisions it supports. Carry unresolved states through to the answer. Give clients enough context to distinguish an editorial indicator from a probability, a personal judgement or professional advice.

## 13. Evaluate the page through agent tasks

Assess a For Agents page by running tasks against it. Include exact matches, fallback searches, missing facts, ambiguous numbers and evidence that contradicts an attractive recommendation.

Measure request count, success at opening records, correctness of requirement handling, preservation of caveats and accuracy of citations. Measure input/output tokens and latency with the actual clients you intend to support. Repeat across several models and keep prompts, model versions, dates and outputs.

The checks behind this article examined selected documentation and API behaviours. On 20 November, MCP initialization and tool discovery succeeded, and a search for fine line rose forearm returned two records with an exact-match status. The Markdown representation of the For Agents page also returned readable text. A broader evaluation can measure how different models apply the instructions, preserve evidence and cite the results.

TatSeek’s [public statistics](https://tatseek.com/stats/) distinguish automated activity, live answer fetches and referred visitors. This provides a separate observation layer for adoption. For your own project, name the event each metric counts and keep published performance claims tied to the measurements that support them.

## A reusable For Agents page outline

- Service scope and suitable tasks.
- A short search, inspection and recommendation route.
- Stable HTML and structured-data entry points.
- Search interpretation and fallback semantics.
- Per-result evidence and detail views.
- Sources, dates and derived-value labels.
- Units, confidence, thresholds and missingness.
- Difficult worked examples and answer rules.
- Citation links, pagination and response-size controls.
- Access policy, operational limits and a feedback channel.

TatSeek shows how these elements can fit into one maintained page with a deeper reference. Developers can adapt the structure to their own data and user decisions. [Explore the live example](https://tatseek.com/for-ai-agents/)
