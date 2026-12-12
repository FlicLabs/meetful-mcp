# Meetful — AI Video Meetings, Per-Speaker Transcripts & Bookings MCP

[![FlicLabs/meetful-mcp MCP server](https://glama.ai/mcp/servers/FlicLabs/meetful-mcp/badges/score.svg)](https://glama.ai/mcp/servers/FlicLabs/meetful-mcp) [![skills.sh](https://img.shields.io/badge/skills.sh-meetful--mcp-111827)](https://skills.sh/fliclabs/meetful-mcp) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.FlicLabs%2Fmeetful-2563eb)](https://registry.modelcontextprotocol.io/v0/servers?search=meetful) [![Validate Manifests & Skills](https://github.com/FlicLabs/meetful-mcp/actions/workflows/validate.yml/badge.svg)](https://github.com/FlicLabs/meetful-mcp/actions/workflows/validate.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Streamable HTTP MCP server for Meetful (meetful v1.1.0, 30 live tools): launch browser video rooms, read per-microphone speaker-attributed transcripts and verbatim quote-verified recaps, track commitments, draft follow-ups, join live calls as an agent, push multiplayer Make Live stage apps, send notetakers, and manage scheduling/booking links.

- **Remote MCP Endpoint:** `https://meetful.com/mcp`
- **Live Server Info:** `meetful` `v1.1.0` (30 verified live tools)
- **Official MCP Registry:** `io.github.FlicLabs/meetful`
- **Website & Documentation:** [https://meetful.com/agents](https://meetful.com/agents)
- **Privacy & Security:** [https://meetful.com/privacy](https://meetful.com/privacy) · [SECURITY.md](./SECURITY.md)

---

## Install as a Plugin or Agent Skill

### Claude Code Plugin Marketplace (MCP Server + Skill)
```text
/plugin install meetful --marketplace FlicLabs/meetful-mcp
```
Or add the marketplace first:
```text
/plugin marketplace add FlicLabs/meetful-mcp
/plugin install meetful@meetful
```

### Universal Agent Skills CLI (`npx skills`)
Works across Claude Code, Codex, Cursor, Windsurf, OpenClaw, OpenCode, Antigravity, and other Agent Skills clients:
```bash
npx skills add FlicLabs/meetful-mcp
```

### Validated Multi-Client Manifests Included
- **Official MCP Registry & Glama:** `server.json` (`io.github.FlicLabs/meetful`) + `glama.json`
- **Claude Code:** `.claude-plugin/marketplace.json` + `.claude-plugin/plugin.json` + `.mcp.json`
- **OpenAI Codex:** `.codex-plugin/plugin.json` + `.mcp.json`
- **Cursor:** `.cursor-plugin/marketplace.json` + `.cursor-plugin/plugin.json` + `mcp.json`
- **Open Agent Plugins 1.0.0:** `plugin.json` + `mcp.json` + `skills/meetful/SKILL.md`

---

## Connect the Remote MCP Server (All Clients)

> **Authentication:** Optional for public booking availability and anonymous room tools; connect a Meetful account token at https://meetful.com/connect (or use the read/draft-only https://meetful.com/mcp/core profile) for personal recordings, transcripts, and calendar tasks.

### Claude Code
```bash
claude mcp add --transport http meetful https://meetful.com/mcp
```

### Claude Desktop
1. Open **Settings → Connectors → Add custom connector** and enter `https://meetful.com/mcp`.
2. Or add via `mcp-remote` in `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "meetful": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://meetful.com/mcp"]
    }
  }
}
```

### OpenAI Codex
```bash
codex mcp add meetful --url https://meetful.com/mcp
```
Or add to `~/.codex/config.toml`:
```toml
[mcp_servers.meetful]
url = "https://meetful.com/mcp"
```

### Cursor
[![Install in Cursor](https://img.shields.io/badge/Cursor-Install%20Meetful%20MCP-111827)](https://cursor.com/en/install-mcp?name=meetful&config=eyJ1cmwiOiAiaHR0cHM6Ly9tZWV0ZnVsLmNvbS9tY3AifQ%3D%3D)

Or add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):
```json
{
  "mcpServers": {
    "meetful": {
      "url": "https://meetful.com/mcp"
    }
  }
}
```

### Windsurf
Add to `~/.codeium/windsurf/mcp_config.json`:
```json
{
  "mcpServers": {
    "meetful": {
      "serverUrl": "https://meetful.com/mcp"
    }
  }
}
```

### Cline
Add to `cline_mcp_settings.json`:
```json
{
  "mcpServers": {
    "meetful": {
      "type": "streamableHttp",
      "url": "https://meetful.com/mcp",
      "disabled": false
    }
  }
}
```

### Roo Code
Add to `.roo/mcp.json` or `mcp_settings.json`:
```json
{
  "mcpServers": {
    "meetful": {
      "type": "streamable-http",
      "url": "https://meetful.com/mcp"
    }
  }
}
```

### OpenCode
Add to `opencode.json`:
```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "meetful": {
      "type": "remote",
      "url": "https://meetful.com/mcp",
      "enabled": true
    }
  }
}
```

### OpenClaw
Add to `~/.openclaw/openclaw.json`:
```json
{
  "mcp": {
    "servers": {
      "meetful": {
        "url": "https://meetful.com/mcp",
        "transport": "streamable-http"
      }
    }
  }
}
```

### VS Code (GitHub Copilot)
[![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20Meetful%20MCP-007ACC)](https://vscode.dev/redirect/mcp/install?name=meetful&config=%7B%22name%22%3A%20%22meetful%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A//meetful.com/mcp%22%7D)

Or add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "meetful": {
      "type": "http",
      "url": "https://meetful.com/mcp"
    }
  }
}
```

### Zed
Add to Zed `settings.json`:
```json
{
  "context_servers": {
    "meetful": {
      "url": "https://meetful.com/mcp"
    }
  }
}
```

### Antigravity
Add to `~/.gemini/config/mcp_config.json`:
```json
{
  "mcpServers": {
    "meetful": {
      "url": "https://meetful.com/mcp"
    }
  }
}
```


---

## Verified Live MCP Tools (30 Tools)

Documented directly from live `POST https://meetful.com/mcp` JSON-RPC `tools/list` (`meetful` v1.1.0):

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `start_meeting` | `mode`, `topics`, `invite`, `about` | Starts a new Meetful video meeting and returns its link. The link opens in any browser with no account and no download. Meetful can email the link to up to 10 addresses. |
| `invite` | `meeting`*, `emails`*, `about` | Emails the link to a running meeting to up to 10 people, from the signed-in person's name, and returns a message with the link. |
| `list_meetings` | *(none)* | Lists the signed-in person's meetings that are still running, with how many people are in each. |
| `get_transcript` | `meeting`*, `since` | Returns the full transcript of a meeting with the speaker on every line. Each microphone is transcribed on its own, so the name on a line is the person whose microphone it came from. |
| `get_notes` | `meeting`* | Returns what the room has drawn from the conversation so far: decisions, open questions, actions and disagreements, each with a verbatim quote from the transcript. Items that fail that… |
| `get_action_items` | `recording`* | Returns the verified commitments from one finished recording the signed-in person owns: each action, its owner, its status and a link to the line it came from. |
| `send_message` | `meeting`*, `text`* | Posts a message in a meeting's chat under the agent's own name. Everyone in the call sees it. |
| `list_recordings` | `meeting` | Lists the signed-in person's recordings and clips, newest first, with their links, optionally for one meeting. Each link opens for whoever that recording's sharing setting allows. |
| `send_feedback` | `text`*, `page`, `kind`, `expected`, `actual`, `severity`, +1 more | Files feedback about Meetful (a bug, a confusing moment or an idea) on the list the product is built from, and returns a link to follow it. With fix set, it becomes a fix request that a… |
| `submit_fix` | `feedback_id`, `text`, `page`, `title`, `body`, `diff`*, +1 more | Opens a pull request against Meetful's source code: a unified diff for a fix request, either an existing one (feedback_id) or a new one described in text. Nothing is applied automatically… |
| `import_transcript` | `name`*, `text`*, `title`, `started_at` | Imports a meeting transcript or chat log from another tool into the signed-in person's Meetful dashboard: .vtt or .srt captions, plain-text transcripts, Read AI JSON, JSON lists of turns… |
| `send_notetaker` | `url`*, `name`, `join_at` | Sends the Meetful notetaker to a Zoom, Google Meet, Microsoft Teams or Webex meeting. It joins as a participant and records; when the call ends, the transcript, recap and action items… |
| `my_tasks` | `all` | Lists the tasks handed to the signed-in person from their calls: who asked, what they asked for, which call, and the status of each. Open tasks come first. |
| `get_task` | `task`* | Returns one task handed over from a call in full: the request in the asker's words, who asked, the whole call it came from with the speaker on every line, and any Meetful fix request it… |
| `update_task` | `task`*, `status`*, `note`, `links` | Sets a task's status (working, done or blocked) with a short note and links. The call the task came from sees the update in its chat. |
| `join_meeting` | `meeting`* | Joins a Meetful call the signed-in person is in or started, as their agent. The agent appears in the call under the person's name, is announced in the chat, and anyone in the call can… |
| `listen` | `meeting`*, `since`, `wait_seconds` | Returns what happens next in a call the agent has joined: new transcript lines with their speakers, new chat messages and tasks handed to the agent. It returns as soon as something new… |
| `hand_off` | `meeting`*, `to`*, `task`* | Hands a task to another participant's agent in the current call. The task appears in the call for that person to accept. |
| `set_up_booking_page` | `name`*, `handle`, `timezone`, `hours`, `lengths`, `title`, +3 more | Creates a Meetful booking page (meetful.com/<handle>) and returns the code to put it on a website: a one-line button, the page inline, an iframe, or a plain link. Every booking gets its… |
| `booking_page_status` | `setup`* | Reports whether a booking page is live (claimed by its owner), still waiting, or gone, with the code to embed it. |
| `find_times` | `link`*, `minutes`, `from`, `days` | Lists open times on someone's Meetful booking link (meetful.com/<name>), as exact UTC instants and in the owner's time zone, with the meeting lengths and any questions the page asks. No… |
| `book_time` | `link`*, `at`*, `name`*, `email`, `about`, `minutes`, +2 more | Books a time on someone's Meetful booking link for the person using the assistant. Returns the meeting link, a calendar file and a private link to move or cancel; the owner is told an… |
| `get_my_context` | *(none)* | Returns the signed-in person's profile as Meetful holds it, in the Protext format (protext.org): name, verified email, booking link, time zone and recent meetings, each with its source. |
| `push_live_app` | `meeting`*, `title`*, `html`*, `state`, `prompt`, `present`, +1 more | Pushes a standalone HTML/CSS/JavaScript multiplayer interactive app onto everyone's Make Live stage in a running Meetful call and returns its shareable /live/<id> link. |
| `get_live_app` | `meeting`*, `id` | Returns the active Make Live interactive app (HTML, shared JSON state, title) and list of live creations in a running Meetful call. |
| `update_live_state` | `meeting`*, `id`, `state`* | Updates the shared JSON state of a Make Live interactive app in a running Meetful call so every participant sees the update immediately. |
| `search_meetings` | `query`, `limit` | Searches the signed-in person's saved meetings and transcripts by keyword or speaker name. Read-only; returns matching meetings, timestamps, speakers and line links. |
| `get_quote_evidence` | `recording`*, `pure_transcript` | Returns quote-verified claims from a saved meeting (each tied to a verbatim speaker-attributed transcript line), or the pure speaker-attributed transcript with zero AI summary when… |
| `list_commitments` | `recording`, `owner_name` | Returns the terse 3-field commitment diff (they committed, we committed, open risks) from one saved meeting or recent meetings, each anchored to its speaker and verbatim quote. |
| `draft_followup` | `recording`*, `format`, `pure_transcript` | Drafts a follow-up email, Slack brief, or Obsidian Markdown note from a saved meeting without sending anything externally. Deterministic draft-only output requiring human review before send. |

---

## Machine Discovery Endpoints

| Standard | Live URL |
| --- | --- |
| Streamable HTTP MCP Endpoint | [`https://meetful.com/mcp`](https://meetful.com/mcp) |
| MCP Discovery Manifest | [`https://meetful.com/.well-known/mcp.json`](https://meetful.com/.well-known/mcp.json) |
| OpenAPI Spec | [`https://meetful.com/openapi.json`](https://meetful.com/openapi.json) |
| LLM Documentation | [`https://meetful.com/llms.txt`](https://meetful.com/llms.txt) |

---

## Security, Privacy & License

- **Security:** See [SECURITY.md](./SECURITY.md) for responsible disclosure and architecture details.
- **Privacy:** [https://meetful.com/privacy](https://meetful.com/privacy)
- **Changelog:** See [CHANGELOG.md](./CHANGELOG.md)
- **License:** [MIT](./LICENSE)
