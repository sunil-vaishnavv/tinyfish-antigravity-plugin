---
name: tinyfish-fetch
description: >-
  Fetch and extract clean Markdown, HTML, or JSON content from 1 to 10 URLs in
  parallel using TinyFish's free JS-rendered MCP fetch_content tool. Use when
  reading documentation, articles, pricing pages, or SPA pages that require
  full browser rendering.
---

# TinyFish Fetch

Use the `tinyfish` MCP server's `fetch_content` tool to retrieve clean, full page content rendered in a real browser (free within TinyFish's daily allowance).

## When to Use

- Reading 1–10 specific URLs in parallel in a single call.
- Extracting content from JavaScript-heavy sites or SPAs where plain HTTP fetch returns empty shells.
- Pulling structured metadata, outbound links, or specific page sections via CSS selectors.

## Tool Parameters (`fetch_content`)

- `urls` (required): Array of 1–10 URLs fetched concurrently; one failed URL does not fail the rest.
- `format`: `"markdown"` (default, recommended for LLM reading), `"html"` (cleaned semantic HTML), or `"json"` (structured document tree).
- `include_selectors` / `exclude_selectors`: Arrays of CSS selectors to scope extraction or strip navigation/boilerplate.
- `links`: Boolean; include outbound links from each page.
- `image_links`: Boolean; include image URLs from each page.
- `if_none_match` / `if_modified_since`: Conditional-request validators (single URL only, fast non-browser path; if TinyFish returns `conditional_unsupported`, retry without validators).
- `include_etag_and_last_modified`: Boolean; return validators for future conditional checks.
- `per_url_timeout_ms`: Per-URL timeout budget in milliseconds.
- `purpose`: Optional short note describing what you are looking for.

## Workflow

1. Batch up to 10 target URLs into a single `fetch_content` call with `format: "markdown"`.
2. Use `include_selectors` (for example `["main", "article"]`) when scraping long documentation or blog pages to save tokens.
3. If the information sits behind tabs, toggles, login walls, pagination, or form interactions, escalate to the `tinyfish-agent` skill (`run_web_automation`).

## Examples

```text
fetch_content(
  urls=["https://docs.stripe.com/api/charges"],
  format="markdown",
  include_selectors=["main"]
)

fetch_content(
  urls=[
    "https://vercel.com/pricing",
    "https://www.netlify.com/pricing/",
    "https://developers.cloudflare.com/pages/platform/limits/"
  ],
  format="markdown"
)
```
