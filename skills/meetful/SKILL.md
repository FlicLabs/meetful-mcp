---
name: meetful
description: >-
  Streamable HTTP MCP server for Meetful (meetful v1.1.0, 30 live tools): launch browser video rooms, read per-microphone speaker-attributed transcripts and verbatim quote-verified recaps, track commitments, draft follow-ups, join live calls as an agent, push multiplayer Make Live stage apps, send notetakers, and manage scheduling/booking links.
license: MIT
compatibility: Streamable HTTP MCP client (https://meetful.com/mcp)
metadata:
  author: FlicLabs / Meetful
  version: "1.0.0"
  homepage: https://meetful.com/agents
  repository: https://github.com/FlicLabs/meetful-mcp
---

# Meetful MCP Server (`meetful` v1.1.0)

Use this skill whenever the user needs capabilities provided by **Meetful** via its live Streamable HTTP Model Context Protocol (MCP) server.

## 1. Connect the Remote MCP Server

- **Streamable HTTP Endpoint:** `https://meetful.com/mcp`
- **Website / Docs:** https://meetful.com/agents
- **Official MCP Registry ID:** `io.github.FlicLabs/meetful`

Authentication: Optional for public booking availability and anonymous room tools; connect a Meetful account token at https://meetful.com/connect (or use the read/draft-only https://meetful.com/mcp/core profile) for personal recordings, transcripts, and calendar tasks.

```bash
# Public / read-only connection
claude mcp add --transport http meetful https://meetful.com/mcp

# Authenticated connection
claude mcp add --transport http meetful https://meetful.com/mcp \
  --header "Authorization: Bearer $MEETFUL_ACCESS_TOKEN"
```

## 2. Live MCP Tools (30 Verified Tools)

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `start_meeting` | `mode`, `topics`, `invite`, `about` | Starts a new Meetful video meeting and returns its link. The link opens in any browser with no account and no download. Meetful can email the link to up to 10 addresses. |
| `invite` | `meeting`*, `emails`*, `about` | Emails the link to a running meeting to up to 10 people, from the signed-in person's name, and returns a message with the link. |
| `list_meetings` | *(none)* | Lists the signed-in person's meetings that are still running, with how many people are in each. |
| `get_transcript` | `meeting`*, `since` | Returns the full transcript of a meeting with the speaker on every line. Each microphone is transcribed on its own, so the name on a line is the person whose microphone it came… |
| `get_notes` | `meeting`* | Returns what the room has drawn from the conversation so far: decisions, open questions, actions and disagreements, each with a verbatim quote from the transcript. Items that… |
| `get_action_items` | `recording`* | Returns the verified commitments from one finished recording the signed-in person owns: each action, its owner, its status and a link to the line it came from. |
| `send_message` | `meeting`*, `text`* | Posts a message in a meeting's chat under the agent's own name. Everyone in the call sees it. |
| `list_recordings` | `meeting` | Lists the signed-in person's recordings and clips, newest first, with their links, optionally for one meeting. Each link opens for whoever that recording's sharing setting allows. |
| `send_feedback` | `text`*, `page`, `kind`, `expected`, `actual`, `severity`, +1 more | Files feedback about Meetful (a bug, a confusing moment or an idea) on the list the product is built from, and returns a link to follow it. With fix set, it becomes a fix request… |
| `submit_fix` | `feedback_id`, `text`, `page`, `title`, `body`, `diff`*, +1 more | Opens a pull request against Meetful's source code: a unified diff for a fix request, either an existing one (feedback_id) or a new one described in text. Nothing is applied… |
| `import_transcript` | `name`*, `text`*, `title`, `started_at` | Imports a meeting transcript or chat log from another tool into the signed-in person's Meetful dashboard: .vtt or .srt captions, plain-text transcripts, Read AI JSON, JSON lists… |
| `send_notetaker` | `url`*, `name`, `join_at` | Sends the Meetful notetaker to a Zoom, Google Meet, Microsoft Teams or Webex meeting. It joins as a participant and records; when the call ends, the transcript, recap and action… |
| `my_tasks` | `all` | Lists the tasks handed to the signed-in person from their calls: who asked, what they asked for, which call, and the status of each. Open tasks come first. |
| `get_task` | `task`* | Returns one task handed over from a call in full: the request in the asker's words, who asked, the whole call it came from with the speaker on every line, and any Meetful fix… |
| `update_task` | `task`*, `status`*, `note`, `links` | Sets a task's status (working, done or blocked) with a short note and links. The call the task came from sees the update in its chat. |
| `join_meeting` | `meeting`* | Joins a Meetful call the signed-in person is in or started, as their agent. The agent appears in the call under the person's name, is announced in the chat, and anyone in the… |
| `listen` | `meeting`*, `since`, `wait_seconds` | Returns what happens next in a call the agent has joined: new transcript lines with their speakers, new chat messages and tasks handed to the agent. It returns as soon as… |
| `hand_off` | `meeting`*, `to`*, `task`* | Hands a task to another participant's agent in the current call. The task appears in the call for that person to accept. |
| `set_up_booking_page` | `name`*, `handle`, `timezone`, `hours`, `lengths`, `title`, +3 more | Creates a Meetful booking page (meetful.com/<handle>) and returns the code to put it on a website: a one-line button, the page inline, an iframe, or a plain link. Every booking… |
| `booking_page_status` | `setup`* | Reports whether a booking page is live (claimed by its owner), still waiting, or gone, with the code to embed it. |
| `find_times` | `link`*, `minutes`, `from`, `days` | Lists open times on someone's Meetful booking link (meetful.com/<name>), as exact UTC instants and in the owner's time zone, with the meeting lengths and any questions the page… |
| `book_time` | `link`*, `at`*, `name`*, `email`, `about`, `minutes`, +2 more | Books a time on someone's Meetful booking link for the person using the assistant. Returns the meeting link, a calendar file and a private link to move or cancel; the owner is… |
| `get_my_context` | *(none)* | Returns the signed-in person's profile as Meetful holds it, in the Protext format (protext.org): name, verified email, booking link, time zone and recent meetings, each with its… |
| `push_live_app` | `meeting`*, `title`*, `html`*, `state`, `prompt`, `present`, +1 more | Pushes a standalone HTML/CSS/JavaScript multiplayer interactive app onto everyone's Make Live stage in a running Meetful call and returns its shareable /live/<id> link. |
| `get_live_app` | `meeting`*, `id` | Returns the active Make Live interactive app (HTML, shared JSON state, title) and list of live creations in a running Meetful call. |
| `update_live_state` | `meeting`*, `id`, `state`* | Updates the shared JSON state of a Make Live interactive app in a running Meetful call so every participant sees the update immediately. |
| `search_meetings` | `query`, `limit` | Searches the signed-in person's saved meetings and transcripts by keyword or speaker name. Read-only; returns matching meetings, timestamps, speakers and line links. |
| `get_quote_evidence` | `recording`*, `pure_transcript` | Returns quote-verified claims from a saved meeting (each tied to a verbatim speaker-attributed transcript line), or the pure speaker-attributed transcript with zero AI summary… |
| `list_commitments` | `recording`, `owner_name` | Returns the terse 3-field commitment diff (they committed, we committed, open risks) from one saved meeting or recent meetings, each anchored to its speaker and verbatim quote. |
| `draft_followup` | `recording`*, `format`, `pure_transcript` | Drafts a follow-up email, Slack brief, or Obsidian Markdown note from a saved meeting without sending anything externally. Deterministic draft-only output requiring human review… |

## 3. Recommended Workflows

1. Start a new browser Meetful video room and return the join link.
2. Search my saved Meetful transcripts, pull verbatim quote evidence, and draft a follow-up brief.
3. Check open booking slots on a Meetful scheduling link and push a live interactive poll app to a call.

## 4. Guardrails

- Call the live MCP tools directly rather than guessing or fabricating responses.
- Verify required parameters against the live tool schema before invoking state-changing tools.
- For full endpoint details and privacy/security terms, consult https://meetful.com/agents and https://meetful.com/privacy.
