# Backspin MCP Plugin & Agent Skills

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-854labs-backspin-mcp-4c083f01/badge.svg)](https://www.tensorblock.co/mcp/servers/github-854labs-backspin-mcp-4c083f01)

**Backspin** provides a hosted Streamable HTTP Model Context Protocol (MCP) server (`https://mcp.backspin.io/mcp/oauth`) connecting AI assistants and coding agents directly to employer applicant tracking systems across **68 hiring platforms** (65 ATS connectors plus Y Combinator's Work at a Startup, Wellfound employer-posted roles, and USAJOBS) — with zero LinkedIn or Indeed scraping, **40 model-visible MCP tools**, **19 app-only UI tools**, **3 interactive SEP-1865 MCP Apps**, **5 prompts**, and **7 resources**.

![Backspin MCP Server — Filter Workbench, Job Explorer & Evidence Inspector, and Feed Control Center](assets/mcp-banner.png)

This public repository contains plugin manifests, icons, and reusable agent skills for **Antigravity**, **ChatGPT**, **Claude**, **Claude Code**, **Cursor**, **VS Code**, **Gemini CLI**, **Kiro**, **Kilo Code**, and **Grok Build**. The hosted Backspin crawler, Jobs API (`/v1`), and dashboard remain proprietary at [backspin.io](https://backspin.io).

## Authentication & Pricing

- **OAuth 2.1 (Recommended):** Point your client at `https://mcp.backspin.io/mcp/oauth` (PKCE `S256` + RFC 9728/8414 discovery + Dynamic Client Registration + Client ID Metadata Document / CIMD). Sign in via Google or email code on `app.backspin.io` and choose scopes (`jobs:read`, `account:read`, `filters:write`, `feeds:write`). Revoke any connection at [app.backspin.io/keys](https://app.backspin.io/keys).
- **Direct `/v1` API Key (Read-Only / CI / Headless):** Point at `https://mcp.backspin.io/mcp` with `Authorization: Bearer bsk_live_YOUR_KEY` for read-only `/v1` job & company tools (`jobs:read`) plus keyless edge tools.
- **Keyless Edge Mode:** Call `https://mcp.backspin.io/mcp` with no auth header for free taxonomy lookups (`lookup_occupations`, `lookup_metros`, `list_platforms`), filter validation (`explain_and_validate_filter`), sync code generation (`generate_integration_code`), and the `backspin://` documentation resources.
- **Count-Once-Ever Pricing:** Every unique job counts against your quota **once ever** per account across `/v1`, CSV downloads, hosted feeds, and MCP. Re-fetching jobs, updates, closures, `count_jobs`, `compare_filter_variants`, `preview_jobs`, and `check_closed_jobs` are **free**.
  - **Free Trial:** up to 1,000 jobs within 14 days (no card required), including 1 hosted feed (up to 500 jobs).
  - **Paid Plans:** Starter (\$29/mo, 25,000 jobs/mo, 1 feed), Growth (\$79/mo, 100,000 jobs/mo, 3 feeds), Pro (\$149/mo, 300,000 jobs/mo, 10 feeds). See [backspin.io/docs/usage](https://backspin.io/docs/usage/).

## Quick Install

### Antigravity

Clone or copy this repository into your local plugins directory (or install from the Antigravity Marketplace once listed):

```bash
git clone https://github.com/854Labs/backspin-mcp.git ~/.gemini/config/plugins/backspin
```

Then authenticate Backspin inside Antigravity:
- **Antigravity App:** open **Plugins → Installed → MCP Servers → Authenticate**
- **Antigravity IDE:** open **… → MCP Servers** and sign in to Backspin
- **Antigravity CLI:** run `/mcp` and authenticate Backspin

### Claude (Web & Desktop)

1. Open **Settings → Connectors** in Claude Web or Claude Desktop.
2. Click **Add custom connector**, set **Name** to `Backspin`, and set **Remote MCP server URL** to:
   ```text
   https://mcp.backspin.io/mcp/oauth
   ```
3. Click **Connect** and approve scopes on `app.backspin.io`.

### Claude Code

Add the hosted MCP server directly:

```bash
claude mcp add --transport http backspin https://mcp.backspin.io/mcp/oauth
```

Or add this repository as a Claude Code plugin marketplace to get both the MCP server and all 3 workflow skills:

```bash
/plugin marketplace add 854Labs/backspin-mcp
/plugin install backspin-jobs@854labs-backspin
```

### ChatGPT

1. Open **Settings → Apps & Connectors** (with Developer Mode / custom MCP connectors enabled).
2. Click **Create**, set **Name** to `Backspin`, **MCP Server URL** to `https://mcp.backspin.io/mcp/oauth`, and **Authentication** to `OAuth`.
3. Sign in on `app.backspin.io` (leave `filters:write` and `feeds:write` unchecked for read-only usage).

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "backspin": {
      "url": "https://mcp.backspin.io/mcp/oauth"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "backspin": {
      "type": "http",
      "url": "https://mcp.backspin.io/mcp/oauth"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/854Labs/backspin-mcp
```

### Headless / CI Read-Only API Key

```json
{
  "mcpServers": {
    "backspin": {
      "url": "https://mcp.backspin.io/mcp",
      "headers": {
        "Authorization": "Bearer bsk_live_YOUR_KEY"
      }
    }
  }
}
```

## Capabilities

### Model-Visible MCP Tools (40)

| Group | Auth | Plan Jobs | Tools |
|---|---|---|---|
| **Discovery, Taxonomy & Codegen** | Keyless (`lookup_companies`, `get_company` need auth) | 0 | `lookup_occupations`, `lookup_metros`, `list_platforms`, `explain_and_validate_filter`, `lookup_companies`, `get_company`, `generate_integration_code` |
| **Free Sizing & What-If** | OAuth or API key | 0 | `count_jobs`, `compare_filter_variants`, `open_workbench` |
| **Metered Search & Sync** | OAuth or API key | Counts new jobs once (`check_closed_jobs` is 0) | `search_jobs`, `get_job`, `list_role_locations`, `check_changes`, `check_closed_jobs` |
| **Account, Preview, Filters & Feeds** | OAuth 2.1 | 0 (feeds meter when your importer fetches) | `preview_jobs`, `estimate_feed_usage`, `get_account_usage`, `list_saved_filters`, `save_filter`, `update_saved_filter`, `delete_saved_filter`, `list_feeds`, `create_feed`, `update_feed`, `set_feed_status`, `get_feed_fetches`, `check_export_usage`, `open_feeds` |
| **Watchlists & Shortlist** | OAuth 2.1 | Counts new watch matches once | `list_watches`, `create_watch`, `update_watch`, `set_watch_status`, `delete_watch`, `get_watch_digest`, `run_watch_now`, `list_shortlist`, `save_to_shortlist`, `update_shortlist_item`, `remove_from_shortlist` |

An additional **19 app-only tools** (`visibility: ["app"]`) power interactive clicks inside the 3 sandboxed MCP App iframes (`ui://backspin/workbench.html`, `ui://backspin/jobs.html`, `ui://backspin/feeds.html`).

### Included Agent Skills (3)

- **`backspin-job-search`** — Quota-safe employer ATS job discovery, company hiring dossiers (`get_company`), fresh posting filtering (`max_age_days`), and verbatim pay/benefits evidence inspection.
- **`backspin-feed-builder`** — Zero-quota filter sizing, free 10-job redacted previews, monthly XML/CSV feed forecasting, hosted feed management, and job board importer setup guides (Cavuno, SmartJobBoard, JBoard, Job Boardly).
- **`backspin-job-watches`** — Recurring `MonitorAgent` job watchlists, incremental `/v1/changes` + free `/v1/closed` cursor sync, `X-Backspin-Signature` webhook hygiene, and persistent job shortlisting.

### Prompts (5) & Resources (7)

- **Prompts:** `translate_job_search`, `audit_company_hiring`, `generate_v1_sync_client`, `plan_job_board_feed`, `diagnose_feed_health`
- **Data Resources:** `backspin://taxonomy/families`, `backspin://taxonomy/enums`, `backspin://platforms/stats`, `backspin://docs/sync-guide`
- **MCP App UI Resources:** `ui://backspin/workbench.html`, `ui://backspin/jobs.html`, `ui://backspin/feeds.html`

## Security & Secret Hygiene

- **No third-party job board scraping or candidate PII:** Backspin indexes public employer career-page postings from 68 ATS/employer platforms — never LinkedIn/Indeed scraping and never personal applicant PII or resumes.
- **Secret feed URLs never enter model text:** Hosted XML/CSV feed URLs (`https://feeds.backspin.io/...`) are stripped from all model-visible tool responses. Copy them directly inside the sandboxed **Backspin Feeds** MCP App or at `https://app.backspin.io/feeds`.
- **Untrusted employer text:** Job descriptions and employer profiles originate on external ATS pages and are treated strictly as untrusted data by all included skills.

## Documentation, Legal & Support

- **MCP Documentation:** [https://backspin.io/docs/mcp](https://backspin.io/docs/mcp)
- **OpenAPI 3.1 Spec:** [https://backspin.io/openapi/v1.json](https://backspin.io/openapi/v1.json)
- **Privacy Policy:** [https://backspin.io/legal/privacy](https://backspin.io/legal/privacy)
- **Terms of Service:** [https://backspin.io/legal/terms](https://backspin.io/legal/terms)
- **Support:** [support@backspin.io](mailto:support@backspin.io)

## License

Plugin manifests, assets, and agent skills in this repository are licensed under the [MIT License](LICENSE). The hosted Backspin platform, API, and job index are proprietary and governed by the [Backspin Terms of Service](https://backspin.io/legal/terms).
