# Adflitz: AI ad manager for Meta Ads, Google Ads, TikTok Ads, Pinterest Ads and more

[Adflitz](https://adflitz.com) is an AI ad manager and ads MCP server for PPC and performance marketing. It connects Claude and other AI assistants to your paid-ads accounts: Meta Ads (Facebook and Instagram), Google Ads, TikTok Ads, Pinterest Ads, Microsoft Ads, LinkedIn Ads, ChatGPT Ads, Snapchat, Reddit and X. Your assistant audits ad accounts against best practice, reports performance across platforms, researches keywords and targeting, searches the ads library (Meta and Google) and tracks competitors. It creates and optimizes campaigns by filing change drafts, and every change is published only after you approve it.

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=adflitz&config=eyJ1cmwiOiJodHRwczovL2FkZmxpdHouY29tL2FwaS9tY3AifQ%3D%3D)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Adflitz-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=adflitz&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fadflitz.com%2Fapi%2Fmcp%22%7D)
[![Install in VS Code Insiders](https://img.shields.io/badge/VS_Code_Insiders-Install_Adflitz-24bfa5?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=adflitz&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fadflitz.com%2Fapi%2Fmcp%22%7D)

This repository contains the client configuration only. The server is hosted by Adflitz:

| | |
|---|---|
| MCP endpoint | `https://adflitz.com/api/mcp` (Streamable HTTP) |
| Sign-in | OAuth 2.1 with PKCE and dynamic client registration, or an `apk_…` API key as Bearer token |
| Scopes | `adflitz.read`, `adflitz.draft`, `adflitz.publish` |
| Docs | https://adflitz.com/docs/mcp |
| Claude setup | https://adflitz.com/docs/mcp/claude-ai |
| Website | https://adflitz.com |
| Server card | https://adflitz.com/.well-known/mcp/server-card.json |
| Privacy policy | https://adflitz.com/privacy |
| Terms of service | https://adflitz.com/terms |
| License | [MIT](LICENSE) |
| Support | https://adflitz.com/support · contact@adflitz.com |

## Add it to your client

**Claude (claude.ai, Desktop, mobile):** Settings → Connectors → Add custom connector → `https://adflitz.com/api/mcp`.

**Claude Code:** `claude mcp add --transport http adflitz https://adflitz.com/api/mcp`

**ChatGPT:** Settings → Apps → Create (developer mode) → MCP server URL `https://adflitz.com/api/mcp`, authentication OAuth.

**Cursor:** [one-click install](https://cursor.com/en/install-mcp?name=adflitz&config=eyJ1cmwiOiJodHRwczovL2FkZmxpdHouY29tL2FwaS9tY3AifQ%3D%3D) (deep link: `cursor://anysphere.cursor-deeplink/mcp/install?name=adflitz&config=eyJ1cmwiOiJodHRwczovL2FkZmxpdHouY29tL2FwaS9tY3AifQ%3D%3D`), or add to `~/.cursor/mcp.json` (or install this repository as a plugin):

```json
{ "mcpServers": { "adflitz": { "url": "https://adflitz.com/api/mcp" } } }
```

**Gemini CLI:** `gemini extensions install https://github.com/Performancebude-PEBU-GmbH/adflitz-mcp`

**VS Code / Copilot:** [one-click install](https://vscode.dev/redirect/mcp/install?name=adflitz&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fadflitz.com%2Fapi%2Fmcp%22%7D) (deep link: `vscode:mcp/install?%7B%22name%22%3A%22adflitz%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fadflitz.com%2Fapi%2Fmcp%22%7D`), or add an HTTP MCP server with the URL above.

**Grok, Perplexity, Mistral Le Chat:** add a custom MCP connector with the URL above.

## Claude skill and plugin

The plugin includes the **adflitz-ads** skill (`skills/adflitz-ads/`). It gives Claude guided workflows for the Adflitz connector: auditing an ad account, creating and optimizing campaigns on Google Ads, Meta, TikTok and Pinterest, performance reports, ads library search, competitor research and turning competitor ads into on-brand drafts. Changes stay drafts and are published only after you approve.

**Claude Code:**

```
/plugin marketplace add Performancebude-PEBU-GmbH/adflitz-mcp
/plugin install adflitz@adflitz
```

**claude.ai, Claude Desktop:** add the plugin, or download the skill as a ZIP from https://adflitz.com/skills/adflitz-ads.zip and upload it under Customize, then Skills. Then connect the Adflitz connector (`https://adflitz.com/api/mcp`).

Some Adflitz actions use credits from your Adflitz workspace, the same as on the website. You can top up credits under Settings, then Billing, at https://adflitz.com.

## Tools

47 tools over OAuth: workspace overview, projects, connection status, ad accounts, campaigns, ad groups, ads, cross-platform performance reports, Google Ads search terms, keyword quality and conversion actions, keyword research, targeting lookup, platform options and reference, drafts (create a whole campaign, create, list, get, update, approve, reject, publish, delete), ads library search (Meta and Google), saved-ads boards, competitor watchlists, activity feed and autopilot rules. Every tool declares `readOnlyHint`, `destructiveHint` and `openWorldHint`. All changes go through drafts and are published only after your approval. See the [server card](https://adflitz.com/.well-known/mcp/server-card.json) for the full list.

Agents installing Adflitz: see [llms-install.md](llms-install.md).

Licensed under the [MIT License](LICENSE). © 2026 PEBU GmbH. Adflitz is a service of PEBU GmbH. [Privacy](https://adflitz.com/privacy) · [Terms](https://adflitz.com/terms)
