# Moonlings — Local Business Intelligence (MCP server)

A hosted [Model Context Protocol](https://modelcontextprotocol.io) server that gives AI
agents the local-business answers that need **live legwork** — not model memory.

**Endpoint:** `https://moonlings.ai/api/mcp` (streamable HTTP)
**Docs:** [moonlings.ai/mcp](https://moonlings.ai/mcp) · **Registry:** `ai.moonlings/moonlings`

Pay per delivered call, no subscription. A free `ping` tool works unauthenticated, and
signing in seeds a **$2.40 starter grant** so an agent can try the cheap tools before its
human pays anything.

---

## Why this exists

People increasingly ask ChatGPT and Perplexity for local recommendations instead of
searching. That creates two questions a business can't answer alone:

1. **Do the assistants recommend me** — or a competitor?
2. **Is what they say about me even correct?**

Moonlings answers both by asking the assistants live (with web search on) and verifying
against Google Business data. It reports **honest observed counts, never an invented
0–100 "AI visibility score."** If a check can't be verified, it says so.

## Tools

| Tool | Price | Time | What it does |
|---|---|---|---|
| `ping` | free | instant | Server status, live price list, and your credit balance. Works without auth. |
| `check_visibility` | $0.79 | ~10–30 s | Asks ChatGPT and Perplexity live who they'd recommend in a category and city, and whether this business appears. Returns appearance counts per engine, who got named instead, and which local sites the answers cited. |
| `check_facts` | $1.49 | ~15–30 s | Asks the assistants about a business, then verifies every fact they state — hours, address, phone, category — against Google Business data. Returns a severity-ranked list of what AI got wrong. Conservative by design: a conflict only counts as an error when it reproduces across both engines. |
| `review_gap` | $0.39 | seconds | Google rating and review count vs the top same-category rivals nearby, with the gap math done: leader, rating delta, review-volume ratio, verdict. Address-pinnable for chains. |
| `run_scan` | $1.99 | 2–4 min (blocking) | A research agent finds and scouts the strongest local rival while AI-visibility sampling and a ground-truth review snapshot run in parallel. Findings carry verified source URLs. |
| `deep_report` | $9.99 | 10–20 min (async) | A full research crew: competitive landscape, web presence, ads and AI visibility, delivered as a long-form graded report plus structured findings. Start with `start_deep_report`, poll `check_report_status`, fetch with `get_report_result` — both polls are free. |

## Connect

No token to paste — the first connection opens your browser to sign in (OAuth 2.1 with
dynamic client registration).

**Any MCP client:**
```json
{
  "mcpServers": {
    "moonlings": {
      "url": "https://moonlings.ai/api/mcp"
    }
  }
}
```

**Claude Code:**
```bash
claude mcp add --transport http moonlings https://moonlings.ai/api/mcp
```

**claude.ai:** Settings → Connectors → Add custom connector → `https://moonlings.ai/api/mcp`

Also listed on [Smithery](https://smithery.ai/servers/moonlings/moonlings) and the
official MCP registry.

## How billing works

- **Prepaid credits, spent per delivered call.** A failed lookup, empty sample, or engine
  error is **never charged**.
- `deep_report` is the one exception in direction: it charges at launch (a graded research
  session spends real compute from minute one) and **refunds automatically if it fails**.
- Every paid response carries a `_billing` block — what the call charged and the balance
  remaining — so an agent can warn you before hitting the wall instead of after.
- Top up at [moonlings.ai/credits](https://moonlings.ai/credits).

## Honesty rules

These are product constraints, not marketing copy:

- **Counts, never invented metrics.** Visibility results say "appeared in N of M sampled
  answers," because that's what was actually observed. There is no fabricated score.
- **Live lookups over model memory.** Ratings and review counts come from Google Places at
  call time, not from what a model remembers.
- **Unverifiable is said out loud.** A fact with no trusted source is reported as
  unverifiable — never silently counted as an error.
- **AI answers vary between runs.** A single check is a snapshot, not a stable
  measurement; re-check over time for the real picture.

## Support

[hi@moonlings.ai](mailto:hi@moonlings.ai) · [moonlings.ai/mcp](https://moonlings.ai/mcp)

## License

Documentation in this repository is MIT licensed. The hosted service itself is
proprietary; this repo documents the public MCP interface.
