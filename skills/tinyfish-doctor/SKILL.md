---
name: tinyfish-doctor
description: >-
  Diagnose and verify the TinyFish Antigravity plugin setup, MCP server
  connectivity, OAuth or API-key authentication, and wallet/free-tier usage.
  Use when TinyFish tools are missing, return auth errors, or need verification
  after installation.
---

# TinyFish Doctor

Verify that the `tinyfish` Antigravity plugin and its hosted MCP server (`https://agent.tinyfish.ai/mcp`) are loaded, authenticated, and reachable.

## Diagnostic Checklist

1. **Check tool availability**: Verify whether TinyFish MCP tools (`search`, `fetch_content`, `run_web_automation`, `get_wallet`, `get_search_usage`, `list_fetch_usage`) are present in the active toolset.
   - If the tools are missing entirely, confirm the plugin is enabled (`agy plugin list` or **Customizations > Installed**) and start a **new conversation** so Antigravity loads the MCP server.
2. **Test live connectivity (free)**: Call `search(query="TinyFish AI documentation")` once.
   - If it succeeds, end-to-end MCP routing and authentication are healthy.
   - If it prompts for OAuth, ask the user to complete sign-in at `agent.tinyfish.ai` in their browser and retry.
3. **Check usage and credits**: Call `get_search_usage`, `list_fetch_usage`, and `get_wallet` to report remaining free daily allowances and wallet balance for paid automation/browser tools.
4. **Optional CLI inspection (local environments with Node.js)**: If running locally and config issues persist, suggest running:
   ```bash
   agy plugin validate --strict /path/to/tinyfish
   agy plugin list
   ```
   Or TinyFish's CLI diagnostic:
   ```bash
   npx -y @tiny-fish/cli@latest doctor --pretty
   ```

## Common Fixes

- **401 / OAuth stuck**: Sign in to `https://agent.tinyfish.ai` in the default browser first, restart Antigravity, and trigger authentication again.
- **Headless / non-OAuth environments**: Add an `X-API-Key: sk-tinyfish-...` header in `mcp_config.json` (using an environment variable or secret rather than committing raw keys to git).
- **Duplicate `tinyfish` servers**: Check global `~/.gemini/config/mcp_config.json` and workspace `.agents/` configs to ensure TinyFish isn't registered twice with stale credentials.
