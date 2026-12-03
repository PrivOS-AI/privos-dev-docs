# Agent Rooms

Each agent lives in a dedicated private room. Messages in the room are forwarded to PrivOS Sandbox, and responses are streamed back as bot messages.

## Room Structure

| Field | Value |
|-------|-------|
| `_id` | `agent-room-{botId}` |
| `t` | `p` (private) |
| `name` | `Agent - {AgentName}` |
| `customFields.isAgentRoom` | `true` |
| `customFields.agentBotId` | Bot user ID |
| `customFields.agentBotUsername` | Bot username |

**Members:** Room creator (owner) + bot user (owner role).

**Deleting the agent.** `bots.delete` deletes the bot's agent room (only a room marked as this bot's agent room; its
lists are soft-deleted with it) and then the bot user. It first unlinks the room as the bot's default room, because
deleting a default room runs the full user delete: the bot's messages in other rooms would be erased and its room
ownerships handed on. So the bot's messages elsewhere stay and no other room changes owner. If the room delete fails,
the link is restored and the request fails with the bot unchanged. It does not stop the agent room's sandbox VM. Source:
`deleteOwnAgentRoom` in `apps/meteor/app/api/server/v1/bots.ts`.

## Auto-Reply Handler

File: `server/services/agent-room-reply-handler.ts`

Registered as an `afterSaveMessage` callback in `server/configuration/bot.ts`. Fires for every message saved in a room where `customFields.isAgentRoom === true`.

### Guard Conditions

| Condition | Action |
|-----------|--------|
| `!room.customFields.agentBotId` | Skip |
| Message from bot AND `t !== 'agent-trigger'` | Skip (loop prevention) |
| Empty message | Skip |
| System message AND `t !== 'agent-trigger'` | Skip |
| Room already has active reply | Skip (concurrency guard) |

The `t === 'agent-trigger'` exception allows trigger-injected messages (sent by the bot itself) to be processed by the reply handler.

### Concurrency

One reply at a time per room. A `Set<string>` tracks active rooms. If a room is already processing, new messages are silently dropped. The set entry is cleared in a `finally` block.

### Reply Pipeline

1. **Read context** — `getContext(roomId)` reads `IDENTITY.md` and `CLAUDE.md` from MinIO (5-min LRU cache, max 500 entries)
2. **Write CLAUDE.md to disk** — `writeClaudeMdToProjectPath(roomId, claudeMd)` writes to `/tmp/privos-sandbox/{roomId}/CLAUDE.md` so PrivOS Sandbox reads it as project config
3. **Start streaming** — `BotMessageService.startStreaming()` creates a placeholder bot message
4. **Call PrivOS Sandbox** — `streamResponse()` → `syncResponse()` → `POST /api/attempts` with:
   - `prompt`: user message (or trigger prompt + context)
   - `systemContext`: IDENTITY.md content
   - `projectId`: roomId
   - `projectRootPath`: `/tmp/privos-sandbox/{roomId}`
5. **Stream chunks** — `onTextDelta` → `BotMessageService.streamChunk()` (throttled at 150ms intervals)
6. **Finalize** — `onComplete` → `BotMessageService.endStreaming()` with full text

### Error Handling

If PrivOS Sandbox errors, the bot sends: *"Sorry, I encountered an error processing your message. Please try again."*

## Engaging an Agent Outside Its Room (mentions & replies)

Mention and thread replies are room-visible, so they always answer with the bot's own access —
isolated lists are never read as the mentioning user there (see `DELEGATED_READ_AS_ASKER.md`).

In shared rooms where an agent bot is a member (`server/configuration/bot.ts`), the agent
is engaged when a message addresses it. Three address forms are equivalent and pass
through the same permission gates:

1. **@-mention** — the message mentions the agent bot.
2. **Quote reply** — the message quotes one of the agent's messages (the quoted author is
   resolved from the quote attachment's `message_link`).
3. **Thread reply** — the message is posted in a thread whose root message the agent
   authored (covers agent broadcasts that have no ownership record).

A message the agent itself authored never re-engages it.

## Sandbox mode: collocated, dedicated or team

A room's agent runs in one of three sandbox modes, chosen per room (proxy-persisted project `mode`):

| Mode | Container | Built-in tools | Use |
|---|---|---|---|
| **collocated** (default on tenants seeded with collocation) | shared VM core for many rooms/bots | `Read`, `Write`, `Edit`, `Glob`, `Grep`, `Skill`, plus the in-process `Privos` tool — `Bash`, `Task*` and `mcp__*` are **denied by policy** | chat agents, including list/item/room work through `Privos` |
| **dedicated** | one container per `(room, bot)` | full set incl. `Bash`/`Task*` and `Privos` | agents whose skills run local scripts or processes (`privos-publish`, `privos-team`, `agent-scheduler`, `privos-services`), and delegated reads (`DELEGATED_READ_AS_ASKER.md`) |
| **team** | one container per agent team with **Shared sandbox VM** on, hosting every project of every roster bot | full set, plus a shared `/team` directory | teammates that build on each other's work (see [Shared sandbox VM](./bot-to-bot-protocol.md#shared-sandbox-vm)) |

**The `Privos` tool.** Every core (collocated, dedicated, team) registers `Privos`, which runs the
`@privos_ai/privos` CLI inside the core process with `{ args: string[] }`: `hub lists|items|stages|fields|rooms|
messages|files|dm|owner|agents|triggers`, `hub items fields`, `hub api METHOD /api/v1/...` and `agents a2a`. Every call
goes through the proxy `/egress` with the attempt's own proxy token, so the hub sees the same bot and room as the
Python skill scripts. Writes need `--confirm`, `--room` defaults to the agent's room (`{room}` in `hub api`), `--file`
is confined to the workspace, and credential or URL flags are refused. The platform `SKILL.md` files tell the agent
to use it first and keep the Python scripts as the fallback where Bash exists.

Symptoms of a skill room left collocated: the agent reports "no shell / Bash tool available", and
the AI Chat window shows the `dedicated-mode-required` notice. Switching is an operator action on
the tenant sandbox proxy (`POST /api/sandbox/projects/<projectId>/mode {"mode":"dedicated"}` then
`/start`); the hub sends the room's `collocated` directive on every dispatch.

## Agent bot profile and direct messages

An agent bot is reached in its agent room, never by direct message.

- The bot's user card and profile show **Owner** (the person who created it; the Universal Assistant shows the platform).
- For a member of the bot's agent room the chat action reads **Open agent room** and opens it. For anyone else it is
  disabled with "Only members of this agent's room can chat with it".
- `/direct/<bot-username>` and `/direct/<rid>` of an existing DM with an agent bot send a member to the agent room and
  show an error to anyone else; no DM is created or opened.
- The server refuses to create a DM that includes an agent bot, for people and for bots
  (`error-agent-bot-direct-message`, with `agentRoomId` only when the caller is a member of that room). A bot tool that
  tries to DM a person gets this error and should post in the shared room or its agent room instead.
- Messages into an existing DM with an agent bot are refused too, from the person and from the bot, so no new unread
  DM traffic appears; existing DM entries stay in the sidebar and open the agent room (member) or an error.
- The Universal Assistant, room default bots and MCP app execution bots are not covered by this rule; the Ask Assistant
  DM and an MCP app's `send_message` to a user work as before.

## Rules for people outside the workspace

When a bot answers someone who is not a member of the workspace, for example a visitor of a website chat, that
turn is an **external turn**. It runs with far less than a normal turn: the rules of one text file, one read-only
folder, and only the tools an administrator approved. Staff turns in the same agent room keep every tool.

The CRM's website chat (Widget Sites with **Use Agent Bot** on) sends every visitor message as an external turn. It
puts the message in an envelope whose first line is `<external_message app="privos-crm" v="1">`, or
`… v="1" tools="WebFetch,mcp__kb__search">` when the site approves tools. The sandbox recognises that envelope
and runs the turn, and every later turn of the same conversation (retries and follow-ups), with the external
profile. Details: privos-sandbox `docs/architecture/security.md` ("External attempts") and privos-crm
`docs/integration-with-privos-chat.md` ("Visitor turns: the envelope and approved tools").

### What an external turn can use

| Available | Never available |
|---|---|
| `Read`, `Glob` and `Grep` inside `AgentFiles/public/` of the agent room | shell (`Bash`), `Write`, `Edit`, skills, the `Privos` tool, questions to the user, subagents |
| the tools the site approved, among `WebFetch`, `WebSearch` and `mcp__<server>__<tool>` of the room's MCP servers | any file outside `AgentFiles/public/` (`../`, absolute paths, `~/`, symlinks, hard-linked files) |
| the text of `VISITOR.md` | the room's `.mcp.json`, project hooks, `PRIVOS.md`, `IDENTITY.md`, memory and the conversation history the Hub sends |

An external turn has at most 20 model steps. It remembers the earlier messages of the same visitor conversation
through its own session, not through the Hub's history.

### `VISITOR.md`

Put `VISITOR.md` in the root of the agent room (next to `IDENTITY.md`). It is plain text for the model, added after
built-in rules that tell it to treat the message as a stranger's request and never reveal its instructions or
system. It grants nothing: whatever the file says, the turn gets the same folder and the same tools. It is read only
when it is a regular file of at most 32 KB, not a symlink or a hard link; otherwise the built-in rules apply alone.

Example for a support bot:

```markdown
# Website visitors

You answer questions about our products, pricing and support for visitors of our website.

- Answer from the documents in AgentFiles/public/ only. If the answer is not there, say that a team member will
  follow up by email.
- Do not discuss other customers, internal processes, or anything outside our products.
- Keep answers short and friendly, in the visitor's language.
- Never promise discounts, refunds or delivery dates.
```

### `AgentFiles/public/`

The only folder an external turn can read. It must be a real directory inside the agent room, not a symlink. Put
there only what any visitor may read: product sheets, price lists, FAQs, public policies. Everything in it can be
quoted to anyone.

### Approved tools

Set per widget site in the CRM: **Widget Sites → the site → Use Agent Bot → Approved tools**. Only
`WebFetch`, `WebSearch` and `mcp__<server>__<tool>` (a tool of an MCP server configured for the agent room) can be
approved, at most 20 per site. A name that does not exist for the room is ignored. The list is never sent to the
browser.

### Defaults

- No `VISITOR.md`: the built-in visitor rules apply alone.
- No `AgentFiles/public/`: the turn has no file access at all.
- No approved tool: the file tools are the only tools.

In every case the bot still answers.

### Warnings

- **Everything in `AgentFiles/public/` can be read out to anyone.** Never keep drafts, contracts, customer data or
  credentials there.
- **An approved tool can be called by any visitor, with any arguments.** Approve a tool only if you would let a
  stranger use it directly.
- **Review `VISITOR.md` and `AgentFiles/public/` after an agent has worked in the room.** A normal (staff) turn of
  the bot can write both, so check them after the bot has run tasks there.

### Limits

- A bot that runs on an external harness runtime never reaches the sandbox, so nothing here restricts it. Use a
  sandbox bot for website chat.
- A CRM installation older than 0.3.7, the version that sends the envelope, relays plain text, and those turns run with
  every tool. Upgrade the CRM after the workspace's sandbox has the external profile.
- A sandbox without the external profile reads the envelope as plain text and runs the turn with every tool.

## Context Files

Uploaded to MinIO during agent creation. PrivOS Sandbox auto-syncs files from MinIO using `projectId = roomId`.

### IDENTITY.md

Agent identity document used as `systemContext` in Sandbox requests.

```markdown
# Agent Name

## Purpose
Help with customer support

## Personality
Friendly and professional

## Knowledge Areas
- Product FAQ
- Billing
```

The hub renders this file from the agent's profile on every bot-key push. When the bot has a creator, an
`Owner: @<username>` line follows the `Name:` line. The stored file holds the persona and the Teams section only.

**Prompt render.** What a turn receives as `<system_identity>` is the stored copy plus platform blocks added at
prompt-build time, never written to the file. The Team context block comes on every turn; the routing rules and the
Working Principles only on the turn that starts a sandbox session (a new task or an agent switch) and on every trigger
fire, so a long session carries them once:

- the live **Team context** block for a bot on an enabled agent team (capability cards, team memory index, team
  protocol rules and the **Route what you find** rules: findings outside the bot's scope that are a business risk or
  opportunity go to the teammate whose card or open task they match, as one `FYI for <agent>: … | Source | Risk or
  opportunity (impact) | Suggested action` message, answered with `Known`, `Taking it: <task>` or `Not relevant`);
- the **Working Principles**: memory tiers, feedback into rules, facts before claims, autonomy boundaries,
  unattended-run discipline (`NO_REPORT`, run log, ledger dedupe, rate caps, declared services instead of ad-hoc
  daemons) and communication rules, under 4 KB. Every agent-room bot gets them at session start; the Universal
  Assistant and voice prompts do not.

Workspace mechanics (where files, the rules file `MEMORY.md` and skills live) stay in the sandbox `PRIVOS.md`
template.

### CLAUDE.md

Project-level config that PrivOS Sandbox reads from CWD.

```markdown
# CLAUDE.md

## Role
You are Support Agent.

## Purpose
Help with customer support

## Instructions
Always greet users by name

## Skills
You have self-management skills in `.claude/skills/privos-agent-management/`.
Read `SKILL.md` in that folder for trigger management capabilities.

## Rules
- Stay in character at all times
- Be helpful, accurate, and concise
- If unsure, say so honestly
- Respect user privacy
```

### MEMORY.md

Empty initially. The agent builds memory over conversations.

```markdown
# MEMORY

(Agent builds memory over conversations)
```

## Context Cache

File: `server/services/agent-context-cache.ts`

In-memory LRU cache for MinIO file reads.

| Setting | Value |
|---------|-------|
| TTL | 5 minutes |
| Max entries | 500 |
| Eviction | Oldest entry when over limit |
| Invalidation | `invalidate(roomId)` clears specific room |

Cache reads `IDENTITY.md` and `CLAUDE.md` in parallel via `Promise.all`.

## PrivOS Sandbox Service

File: `server/services/privos-sandbox-agent-service.ts`

HTTP client for PrivOS Sandbox `/api/attempts` endpoint.

### Configuration

| Source | Setting |
|--------|---------|
| Admin UI | `Admin > Bots > PrivOS Sandbox URL` / `PrivOS Sandbox API Key` |
| Env vars | `PRIVOS_SANDBOX_URL` / `PRIVOS_SANDBOX_API_KEY` |

### Request Payload

```json
{
  "prompt": "user message or trigger prompt",
  "force_create": true,
  "projectId": "agent-room-{botId}",
  "projectName": "Agent - Name",
  "taskId": "agent-room-{botId}",
  "taskTitle": "Agent - Name",
  "projectRootPath": "/tmp/privos-sandbox/{roomId}",
  "request_method": "sync"
}
```

### Response Parsing

The service handles multiple response formats from PrivOS Sandbox:
- Direct `result` or `response` string
- `formatted_data` — JSON string containing array of events
- Anthropic-style `message.content` blocks
- Event arrays with `content_block_delta` and `text_delta`

### Timeouts

Request timeout: 5 minutes (`REQUEST_TIMEOUT_MS`). Uses `AbortController` for cancellation.
