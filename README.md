# TinyFish Plugin for Google Antigravity

An Antigravity plugin bundle connecting your agent to [TinyFish](https://www.tinyfish.ai/) over its hosted Streamable HTTP MCP server (`https://agent.tinyfish.ai/mcp`).

## What's Included

| Component | Path | Purpose |
| :--- | :--- | :--- |
| Manifest | `plugin.json` | Antigravity v1 plugin metadata, icon, and starter prompts |
| MCP Server | `mcp_config.json` | Hosted TinyFish Streamable HTTP MCP server with OAuth 2.1 |
| Rules | `rules/AGENTS.md` | Cost-aware tool escalation ladder, timeout idempotency, and credential/safety guardrails |
| Skill | `skills/tinyfish-search/SKILL.md` | Free live web, news, and research paper search (`/tinyfish-search`) |
| Skill | `skills/tinyfish-fetch/SKILL.md` | Free JS-rendered parallel URL extraction for up to 10 URLs (`/tinyfish-fetch`) |
| Skill | `skills/tinyfish-agent/SKILL.md` | Multi-step browser automation, batches, saved login profiles, monitors, and CDP sessions (`/tinyfish-agent`) |
| Skill | `skills/tinyfish-doctor/SKILL.md` | Connectivity, OAuth/API-key, and wallet/usage diagnostics (`/tinyfish-doctor`) |

## Installation

### Option 1: Antigravity CLI (Recommended)

Validate and install the plugin locally:

```bash
agy plugin validate --strict ./tinyfish
agy plugin install ./tinyfish
agy plugin list
```

Or install directly from GitHub:

```bash
agy plugin install https://github.com/sunil-vaishnavv/tinyfish-antigravity-plugin
```

### Option 2: Manual Directory Placement (Antigravity App & IDE)

- **Global (all workspaces)**: Copy the `tinyfish/` folder to `~/.gemini/config/plugins/tinyfish/`.
- **Workspace-scoped (single repo)**: Copy the `tinyfish/` folder to `.agents/plugins/tinyfish/` at your project root.

Start a **new conversation** after installing so Antigravity loads the MCP tools.

## Authentication

### Default: OAuth 2.1 (No API Key Required)

`mcp_config.json` points directly to `https://agent.tinyfish.ai/mcp`. On first tool use, Antigravity opens your default browser so you can sign in to `agent.tinyfish.ai` and approve access.

### Optional: API Key Authentication (Headless / Non-OAuth)

If your environment cannot open a browser for OAuth, create an API key in the TinyFish dashboard and update `mcp_config.json` locally (do not commit raw keys to version control):

```json
{
  "mcpServers": {
    "tinyfish": {
      "url": "https://agent.tinyfish.ai/mcp",
      "headers": {
        "X-API-Key": "sk-tinyfish-YOUR_KEY"
      }
    }
  }
}
```

## Verify It Works

In a new Antigravity chat, run `/tinyfish-doctor` or try a free search prompt:

> Use TinyFish to search for this week's top open-source AI projects and summarize the top 3 with links.

## Pricing Notes

- **TinySearch (`search`)** and **TinyFetch (`fetch_content`)** are free within TinyFish's daily allowance.
- **TinyAgent**, **TinyBrowser**, and **TinyMonitor** are metered against your TinyFish wallet.

## License

MIT — see [LICENSE](./LICENSE).
