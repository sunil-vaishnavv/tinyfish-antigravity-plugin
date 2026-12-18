---
name: tinyfish-search
description: >-
  Search the live web, news, and research papers using TinyFish's free MCP
  search tool with recency, date-window, country, and language filters. Use when
  the user needs up-to-date web results, documentation URLs, news coverage, or
  academic papers.
---

# TinyFish Search

Use the `tinyfish` MCP server's `search` tool for fast, structured web search (free within TinyFish's daily allowance).

## When to Use

- Finding current facts, product releases, docs, or competitor URLs.
- Filtering by freshness (`recency_minutes` or `after_date` / `before_date`).
- Scoping specifically to `"news"` or `"research_paper"` results.

## Tool Parameters (`search`)

- `query` (required): Search query string.
- `domain_type`: `"web"` (default), `"news"`, or `"research_paper"`. Do not combine temporal filters (`recency_minutes`, `after_date`, `before_date`) with `"research_paper"`.
- `recency_minutes`: Limit results to the past N minutes (`1` to `5256000`). Do not combine with `after_date` / `before_date`.
- `after_date` / `before_date`: `YYYY-MM-DD` date window.
- `location`: Country code for geo-targeted results (e.g. `"US"`, `"IN"`, `"GB"`).
- `language`: Language code (e.g. `"en"`).
- `page`: 0-indexed pagination (max `10`).
- `include_thumbnail`: `"true"` or `"false"`.
- `purpose`: Optional brief description of search intent to improve ranking.

## Workflow

1. Call `search` with focused keywords and any relevant recency or domain filters.
2. Summarize the top results with source links.
3. If the user needs the actual contents of one or more returned URLs, escalate to the `tinyfish-fetch` skill (`fetch_content`).
4. If the user needs to click through pages, apply interactive UI filters, or fill forms, escalate to `tinyfish-agent` (`run_web_automation`).

## Examples

```text
search(query="Google Antigravity plugin specification 2026")
search(query="EU AI Act enforcement updates", domain_type="news", recency_minutes=1440)
search(query="speculative decoding survey", domain_type="research_paper")
```
