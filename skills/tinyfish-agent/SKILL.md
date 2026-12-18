---
name: tinyfish-agent
description: >-
  Run multi-step browser automations, parallel site batches, authenticated
  Browser Context Profiles, recurring page monitors, and remote CDP browser
  sessions via TinyFish MCP. Use when a task requires interacting with live
  websites beyond static reading.
---

# TinyFish Web Agent, Profiles, Monitors & Browser Sessions

Use the `tinyfish` MCP server's interactive browser tools when a web task requires clicking, navigating, filling forms, logging into portals, monitoring pages over time, or controlling a remote Chromium session. Note that these tools are metered against the user's TinyFish wallet.

## 1. Single-Site Automation (`run_web_automation`)

Use for multi-step interaction on one website:

- `url` (required): Starting URL.
- `goal` (required): Explicit natural-language goal including the exact JSON fields to return and clear stop conditions (e.g., "Do not add to cart or submit checkout").
- `session_id` (required): Fresh random UUID v4 per call; never reuse across calls.
- `output_schema`: Optional JSON Schema for predictable structured output.
- `browser_profile`: `"lite"` (default) or `"stealth"` for bot-protected sites.
- `use_profile` / `profile_id`: Attach a saved Browser Context Profile for authenticated sites.
- `use_vault` / `credential_item_ids`: Allow TinyFish Vault to inject credentials without exposing secrets to the model.
- `agent_config`: Optional settings such as `max_duration_seconds` or `mode: "strict"`. Omit `max_steps` unless the user's account has beta access.

### Timeout & Run Management

- If a call times out client-side, **do not immediately retry**—the run may still be active server-side.
- Inspect status with `get_run(id)` or locate the run with `list_runs(status, goal, limit)`.
- Use `get_steps(runId)` to inspect step history or screenshots, and `cancel_run(id)` to stop an active run.
- Only use `run_web_automation_async` when the user explicitly requests background execution; poll `get_run` every 30–60 seconds.

## 2. Multi-Site Batch Automation (`batch_create`)

When running the same extraction or workflow across 2–8 independent URLs, use `batch_create` instead of sequential `run_web_automation` calls:

1. Call `batch_create(runs=[{url, goal}, ...])` (up to 8 runs per batch).
2. Poll `batch_status(run_ids)` every 30–60 seconds until all runs reach a terminal state.
3. Cancel remaining jobs if needed with `batch_cancel(run_ids)`.

## 3. Authenticated Workflows (Browser Context Profiles)

Never ask the user to paste raw credentials in chat:

1. Check existing profiles with `list_profiles`.
2. Create a profile with `create_profile` if needed.
3. Call `start_profile_setup_session` and give the user the returned viewer URL so they can sign in directly.
4. Once the user confirms login is complete, call `save_profile_setup_session` (or `cancel_profile_setup_session` to abort).
5. Reuse the saved `profile_id` on subsequent `run_web_automation` calls.

## 4. Recurring Page Monitors

For scheduled checks on a webpage or topic:

- Create a monitor with `create_monitor` and inspect with `list_monitors` / `get_monitor`.
- Trigger an on-demand check with `run_monitor`.
- Pause, resume, or stop monitors with `pause_monitor`, `resume_monitor`, and `cancel_monitor`.

## 5. Remote CDP Browser Sessions (Playwright / Puppeteer / Selenium)

When deterministic script control is required:

1. Start a managed remote Chromium session with `create_browser_session`.
2. Connect Playwright (`playwright-core` `connectOverCDP`), Puppeteer, or Selenium to the returned `cdp_url`.
3. Inspect active sessions with `list_browser_sessions`.
4. **Always** call `close_browser_session` when done so billing stops immediately.
