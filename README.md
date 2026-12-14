# Shipbook MCP

Connect [Shipbook](https://shipbook.io) to any AI coding assistant to investigate issues using real application logs. Shipbook's Loglytics engine automatically classifies errors and provides structured insights, while powerful log search lets AI agents explore runtime events. Logs include rich context — severity, user, device, session, and the exact file and code location — giving your assistant the ground truth it needs to debug effectively.

**Prerequisites:** A [Shipbook](https://shipbook.io) account. [Get started here](https://www.shipbook.io/docs).

## Supported Platforms

Works with any MCP-compatible AI assistant:

- [Cursor](#cursor)
- [Claude Code](#claude-code)
- [Claude.ai](#claudeai)
- [ChatGPT](#chatgpt)
- [VS Code (Copilot)](#vs-code-copilot)
- [Copilot CLI](#copilot-cli)
- [Codex](#codex)
- [Google Antigravity](#google-antigravity)
- [Windsurf](#windsurf)
- [Generic MCP Client](#generic-mcp-client)

## MCP Tools

| Tool | Description |
|------|-------------|
| **get-account-apps** | List all apps in your account (name, appId, platform, key, integration) |
| **create-app** | Create a new app and get its credentials (name, appId, key) |
| **get-loglytics-errors** | Retrieve grouped/classified errors with occurrence counts |
| **get-logs** | Search logs with 20+ filters (severity, user, device, time, etc.) |
| **get-alerts** | List the alerts that fired for an app, most recent first: custom log-filter alerts and automatic Loglytics alerts |
| **get-alert** | Get one fired alert by its ID, e.g. the `id` from a Shipbook webhook payload |
| **get-daily-stats** | Daily stats per version (sessions, users, devices, logs by severity) with crash-free, error-free and warning-free rates |
| **get-releases** | Release health, newest first: adoption, crash-free sessions, and new and regressed issues per version, with deploy markers |

## AI Skills

Pre-built investigation and integration workflows for Claude Code, ChatGPT, Codex, GitHub Copilot and Cursor. In Cursor, the Marketplace plugin installs the MCP server only; [add the skills](#cursor-with-skills) from this repository.

| Skill | Description |
|-------|-------------|
| **install-shipbook** | Full SDK integration assistant — installs package, detects wrappers, sets log levels, integrates Crashlytics, adds API logging, audits for PII |
| **audit-logs** | Scan codebase for PII in logs, incorrect log levels, and sensitive data leaks |
| **list-issues** | List and analyze classified errors/warnings from Loglytics, group by root cause |
| **debug-session** | Trace a user's session to understand what happened |
| **search-logs** | Search logs using natural language queries |

## Installation

### Cursor

**From the Cursor Marketplace:**
Open [Shipbook in the Cursor Marketplace](https://cursor.com/marketplace/shipbook) and add it to Cursor, or run `/add-plugin shipbook` in the Cursor chat. Then log in to Shipbook when Cursor asks you to. This installs the MCP server.

**Manual Configuration:**
Open Cursor Settings → Tools & MCP → Add MCP server:
```json
{
  "mcpServers": {
    "shipbook": {
      "url": "https://api.shipbook.io/mcp",
      "auth": {
        "CLIENT_ID": "a1db8df5-ceb5-4013-8c35-af9e457c69b5"
      }
    }
  }
}
```

#### Cursor with skills

To get the AI skills together with the MCP server, use this repository as a local plugin instead of the Marketplace one:

```terminal
git clone https://github.com/ShipBook/shipbook-mcp.git ~/.cursor/plugins/local/shipbook
```

Then run **Developer: Reload Window** from the Command Palette.

### Claude Code

```terminal
claude mcp add --transport http shipbook-mcp https://api.shipbook.io/mcp
```

On first use, Claude Code opens your browser to log in and authorize access.

### Claude.ai

Shipbook is listed in Claude's connector directory. It works in Claude on the web, in Claude Desktop and on mobile.

1. Open the [Shipbook connector](https://claude.ai/directory/connectors/shipbook), or in Claude go to **Settings** → **Connectors**, browse the directory and search for **Shipbook**
2. Click **Connect** — you'll be redirected to Shipbook to authorize access

On a Claude Team or Enterprise plan, an Owner may need to allow the connector first. You can also add it as a custom connector with `https://api.shipbook.io/mcp`.

### ChatGPT

Shipbook is listed in ChatGPT's plugin directory. The plugin installs the MCP server and the AI skills.

1. Open [Shipbook in ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b0546bbb38081919a398dde9d39d20d), or in ChatGPT open **Plugins** and search for **Shipbook**
2. Click **Connect** — you'll be redirected to Shipbook to log in and authorize access

### VS Code (Copilot)

**One-Click Install:**

<a href="vscode:mcp/install?%7B%22name%22%3A%22shipbook%22%2C%22config%22%3A%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//api.shipbook.io/mcp%22%7D%7D">
  <img src="https://img.shields.io/badge/Install_MCP_Server-VS_Code-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white" alt="Install Shipbook MCP in VS Code" height="32" />
</a>

**Manual:** Open Command Palette → MCP: Add Server → HTTP → `https://api.shipbook.io/mcp`

### Copilot CLI

Install this repository as a plugin to get the MCP server and the AI skills:

```terminal
copilot plugin install ShipBook/shipbook-mcp
```

### Codex

**Plugin (ChatGPT desktop app and Codex CLI):**
ChatGPT and Codex share one plugin directory, so you can install [the same Shipbook plugin](https://chatgpt.com/plugins/plugin_asdk_app_6b0546bbb38081919a398dde9d39d20d) in Codex. The Codex IDE extension doesn't support plugins; use the manual configuration there.

**Manual Configuration:**
Add to `~/.codex/config.toml`:
```toml
[mcp_servers.shipbook]
url = "https://api.shipbook.io/mcp"
```

Then: `codex mcp login shipbook`

### Google Antigravity

Open MCP store → Manage MCP Servers → View raw config → Add:
```json
{
  "mcpServers": {
    "shipbook": {
      "url": "https://api.shipbook.io/mcp"
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:
```json
{
  "mcpServers": {
    "shipbook": {
      "url": "https://api.shipbook.io/mcp"
    }
  }
}
```

### Generic MCP Client

MCP endpoint: `https://api.shipbook.io/mcp`

Standard `mcpServers` configuration:
```json
{
  "mcpServers": {
    "shipbook": {
      "url": "https://api.shipbook.io/mcp"
    }
  }
}
```

## Authentication

Shipbook MCP uses **OAuth 2.1** for secure authentication. On first use, you'll be redirected to Shipbook to log in and authorize access. Your credentials are never shared with the AI assistant.

For MCP clients that don't support OAuth, you can use an API key from the [Authentication Keys](https://www.shipbook.io/docs/account_preferences/authentication-keys) section in the Shipbook console:
```json
{
  "mcpServers": {
    "shipbook": {
      "url": "https://api.shipbook.io/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_AUTH_TOKEN"
      }
    }
  }
}
```

## Usage Examples

- "Install Shipbook in my project"
- "Audit my logs for PII and incorrect log levels"
- "Find errors in my app and suggest fixes"
- "What happened to the user with email test@example.com?"
- "Show me logs from the last hour with severity Error"
- "Investigate the most common crash in my iOS app"
- "Debug the session where user X reported a problem"
- "Fix the issues found in Shipbook Loglytics"

## Documentation

- [Shipbook MCP Documentation](https://www.shipbook.io/docs/mcp)
- [Shipbook Website](https://shipbook.io)

## Support and Privacy

- Support: [support@shipbook.io](mailto:support@shipbook.io)
- [Privacy Policy](https://www.shipbook.io/shipbook-privacy-policy)

## License

MIT
