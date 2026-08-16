# SheetsData MCP (preferred spec source)

Reference doc for the [SheetsData MCP server](https://github.com/octoco-ltd/sheetsdata-mcp)
(`octoco-ltd/sheetsdata-mcp`) — a hosted service that returns structured
component facts (pinouts, electrical characteristics, absolute-max ratings,
package data) without a local PDF. When it is reachable it is the **first**
source this skill consults for per-MPN specs; see SKILL.md § "Spec source
resolution order" for the full ladder.

## Why it comes first

- No PDF download, no page selection, no extraction dispatch — one tool call
  returns the section a detector needs.
- Sections map cleanly onto the v1.4 base schema (`pinout`, `absolute_max`,
  `recommended_operating`, `thermal`, `package`).
- It covers parts whose PDFs are not in `<project>/datasheets/` at all, which
  is the common case when an analyzer hits an MPN mid-review.

It is **not** a replacement for the local cache. SheetsData is in public beta
and its own docs say extracted data may differ from the manufacturer PDF, so
treat its values as `medium` confidence unless the response carries an explicit
page/section citation, and never let it silently overwrite a locally extracted
fact (see "Provenance" below).

## Detecting availability

Availability means *the tools are present in the current tool list*. Host
prefixes vary (`mcp__sheetsdata__search_parts`,
`mcp__claude_ai_SheetsData__search_parts`, …), so match on the bare tool name
suffix, not the full string. Do not "probe" by calling a tool and catching an
error — a failed call still costs a turn and may bill a credit.

If the tools are absent, fall to tier 2 (distributor API download, then the
local extraction pipeline) — do not stop and ask the user to install the server
mid-task; report the tier you used in the findings instead. An API key changes
nothing here: a `SHEETSDATA_API_KEY` Bearer header is just how the same server
gets authenticated when OAuth isn't available, so it either puts the tools in
the list (tier 1) or it doesn't.

## Tools

| Tool | Use it for |
|------|-----------|
| `search_parts` | Resolve a keyword or partial number to a real MPN before any other call |
| `search_datasheets` | Semantic search across parts ("LDO with PSRR > 70 dB") — discovery, not verification |
| `read_datasheet` | The workhorse — `section` ∈ `summary` / `pinout` / `electrical` / `abs_max` / `package` / `all`, or `mode="search"` for a targeted question |
| `get_part_details` | Parameters, pricing, stock, lifecycle |
| `compare_parts` | 2–5 candidates side by side |
| `check_design_fit` | Validate operating conditions against datasheet limits (PASS/FAIL/WARNING per parameter) |
| `find_alternative` | Second-source / substitute search |
| `analyze_image` | Vision read of a graph, package drawing, or pin diagram (`image_key` from a `read_datasheet` image URL) |
| `prefetch_datasheets` | Batch warm-up for up to 20 MPNs — call this once with the whole BOM before a review |
| `check_extraction_status` | Poll after `prefetch_datasheets` / a cold `read_datasheet` |
| `request_datasheet_upload` / `confirm_datasheet_upload` | Push a local PDF when `datasheet_status` is `no_source` / `unsupported` (confirm charges a fee — ask the user first) |

**Argument hygiene** (the server rejects or wastes credits otherwise): pass
manufacturer part numbers or LCSC numbers only — `TPS54302DDCR`, `C2837938`.
Never pass bare values (`100nF`, `10K`), reference designators (`R1`, `U3`),
test points, fiducials, mounting holes, board/module names, or an MPN
concatenated with an LCSC number. Resolve those through `search_parts` first,
or skip them — mechanical BOM lines have no datasheet.

First extraction for a cold part takes 10–20 s; subsequent calls are cached
server-side.

## Setup

Hosted endpoint: `https://mcp.sheetsdata.com/mcp`. Both auth paths below land at
the same tier 1 — how the server is authenticated doesn't change its position in
the ladder.

OAuth (recommended) in Claude Code:

```bash
claude mcp add sheetsdata --transport http "https://mcp.sheetsdata.com/mcp"
```

API key (CI, headless agents, clients without MCP OAuth). Create a key
at [sheetsdata.com/dashboard/keys](https://sheetsdata.com/dashboard/keys) after
signing up at [sheetsdata.com/signup](https://sheetsdata.com/signup), then
either register it as a header:

```bash
claude mcp add sheetsdata --transport http "https://mcp.sheetsdata.com/mcp" \
  --header "Authorization: Bearer ${SHEETSDATA_API_KEY}"
```

or run the stdio proxy for clients that only speak stdio:

```bash
SHEETSDATA_API_KEY=your_key npx @sheetsdata/mcp
```

The env var is `SHEETSDATA_API_KEY`. If credentials live in a central secrets
file, load them first — same convention as the distributor skills:

```bash
export $(grep -v '^#' ~/.config/secrets.env | grep -v '^$' | xargs)
```

There is no separate REST API — SheetsData is MCP-protocol only, so the API-key
path is "same server, Bearer auth instead of OAuth", not a different client and
not a lower tier.

## Mapping responses onto the v1.4 schema

| SheetsData `read_datasheet` section | v1.4 target |
|---|---|
| `pinout` | `base.pinout[]` (`pinout.schema.json` — `number`, `name`, `type`, `alt_functions[]`) |
| `abs_max` | `base.absolute_max` — dict keyed by parameter name, values `SpecValue[]` |
| `electrical` | `base.recommended_operating` for guaranteed-operating conditions; category extension (`regulator`, `mcu`, `opamp`, `diode`, `transistor`, `crystal`) for part-class parameters |
| `package` | `base.package`, plus `base.thermal` for θJA / θJC / ψJT |
| `summary` | `base.family`, `base.description` |

Unit discipline is unchanged: convert to the canonical units in
`spec_value.schema.json` (µA → A, mV → V, kΩ → Ω, 0.6 V/µs → `6e5` `V/s`)
before anything is cached or compared. SheetsData returns datasheet-native
units.

## Provenance and caching

The v1.4 cache format assumes a local PDF: `source.sha256` is required and must
match `^sha256:<64 hex>$`, and every `SpecValue.evidence` requires an integer
`page`. So:

- **Write MCP-derived facts to `datasheets/extracted/<MPN>.json` only when**
  the PDF for that MPN is present under `<project>/datasheets/` (so `sha256`
  can be computed) **and** the response carries page numbers. Set
  `extraction.extractor_scout` to `"sheetsdata-mcp"` so the origin is auditable,
  and cap `evidence.confidence` at `medium` with `evidence.method` = `table` or
  `prose` as reported.
- **Otherwise do not write the cache.** Use the facts in-session, label them
  `source: sheetsdata` in the finding's evidence, and treat them as
  `trust_level: mixed` — page-anchored manufacturer evidence is what earns
  `high`.
- **Never overwrite a locally extracted fact with an MCP value.** A local
  extraction is anchored to a specific PDF revision; SheetsData's is not. On
  conflict, keep the cached value and report the discrepancy — a mismatch
  usually means the cached PDF is a different silicon revision.

Caching MCP-only facts (no local PDF) would need `source.sha256` and
`evidence.page` relaxed to nullable — a v1.5 schema change, not something to
work around by inventing a fake hash or `page: 1`.

## Falling through to tiers 2–3

When the SheetsData tools aren't in the tool list at all, drop to the existing
PDF path:

- **Tier 2 — distributor API.** `digikey` (default), `mouser`, `element14`, or
  `lcsc` download the PDF using their own credentials
  (`DIGIKEY_CLIENT_ID`/`DIGIKEY_CLIENT_SECRET`, `ELEMENT14_API_KEY`, … — `lcsc`
  needs none). Their APIs return direct PDF links for the exact orderable MPN.
- **Tier 3 — web.** No distributor credentials, or the part isn't stocked:
  search for `"<MPN>" datasheet filetype:pdf`, preferring the manufacturer
  domain over mirrors and aggregators.

Either way the PDF then goes through this skill's own pipeline
(`plan_extraction.py` → dispatch → `merge_results.py`) and lands in the cache at
full `high`-confidence, page-anchored quality. Facts read off a vendor product
page or a search snippet — never off the PDF itself — are `low` confidence and
must not be cached.
