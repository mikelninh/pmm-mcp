# Public Money MCP

**Model Context Protocol tools for grounded questions about the German federal budget.**

Public Money MCP exposes structured budget data and curated Bundesrechnungshof findings so AI clients can answer questions about public spending with inspectable numbers and source links.

## What it can answer

- How is the federal budget distributed?
- Which categories changed most between years?
- Which areas look unusual and deserve investigation?
- What has the Bundesrechnungshof published on a topic?
- How can the data be turned into Sankey-style visualisations?

## Tools

- `get_budget(year)` — budget summary by Einzelplan
- `compute_distribution(year, top_n)` — ranked shares
- `detect_anomalies(year)` — transparent heuristic flags
- `lookup_brh_findings(keyword)` — curated audit findings
- `compare_years(category, year_a, year_b)` — year-over-year change
- `compose_sankey_data(year)` — visualisation-ready nodes and links

## Quickstart

```bash
git clone https://github.com/mikelninh/pmm-mcp
cd pmm-mcp
pip install -e .
```

The bundled tools work without an LLM API key.

## Proof

- **19 automated tests**
- hermetic: no network or LLM calls required
- structured Bundeshaushalt data for 2024 and 2025
- curated Bundesrechnungshof findings with official source URLs
- explicit limits around data freshness and anomaly heuristics

## Honest limits

This is a compact public-data tool, not a complete public-finance database.

- current granularity is mainly Einzelplan-level
- bundled years are limited
- anomaly flags are heuristics, not findings of wrongdoing
- upstream data is not yet continuously synchronised
- Bundesrechnungshof coverage is curated rather than exhaustive

## Why MCP

Budget data becomes more useful when agents can call a small, testable tool instead of improvising numbers from prose. The goal is simple:

**make public-money questions easier to ask without making the evidence harder to inspect.**

## Related work

- [Citizen Agents](https://github.com/mikelninh/citizen-agents)
- [Digital Democracy Studio](https://github.com/mikelninh/digital-democracy-studio)
- [GitLaw](https://github.com/mikelninh/gitlaw)
- [judge-mcp](https://github.com/mikelninh/judge-mcp)

## License

MIT.
