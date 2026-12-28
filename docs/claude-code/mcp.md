---
sidebar_position: 10
sidebar_label: MCP Servers
description: MCP (Model Context Protocol) lets Claude Code connect to external services like databases, APIs, and browsers through a standardized client-server interface.
keywords:
  [
    MCP,
    Model Context Protocol,
    MCP servers,
    Claude Code integrations,
    external tools,
    database access,
    browser tools,
    API integration,
  ]
---

# MCP Servers

MCP (Model Context Protocol) is an open standard that lets AI coding tools connect to external services: file systems, databases, APIs, browsers, and more. Each MCP server exposes a set of tools the AI can call during a session, extending what it can do without you having to copy-paste content or context manually.

Claude Code has first-class MCP support. The same servers also work in Claude Desktop, Cursor, and any other MCP-compatible client.

## How MCP works

MCP follows a client-server model:

- **Server**: a local process or remote service that exposes tools, resources, and prompts
- **Client**: the AI tool (Claude Code, Claude Desktop, Cursor) that connects to the server and invokes its tools
- **Tools**: callable functions the server exposes (e.g. `search_web`, `query_database`, `screenshot`)
- **Resources**: data the server makes available as context (e.g. file trees, database schemas, API responses)

When you ask Claude to query a database, take a screenshot, or search the web, it calls the appropriate tool on the relevant MCP server. The server executes the action and returns the result directly into the conversation.

Servers can run locally (as a child process started by Claude Code) or remotely. Claude Code supports four transports: **stdio** for local processes, **HTTP** (recommended for remote servers), **SSE** (deprecated, use HTTP where available), and **WebSocket** (`"type": "ws"`).

## Configuring MCPs in Claude Code

MCP servers are not defined in `settings.json`. They have their own configuration, stored at one of three scopes:

| Scope               | Storage                                   | Availability      | Shared with               |
| ------------------- | ----------------------------------------- | ----------------- | ------------------------- |
| **Local** (default) | `~/.claude.json` (under the project path) | This project only | Just you                  |
| **Project**         | `.mcp.json` in the project root           | This project only | Team, via version control |
| **User**            | `~/.claude.json`                          | All your projects | Just you                  |

### Adding servers with the CLI

The primary way to add a server is `claude mcp add`. For a local stdio server, everything after the `--` separator is passed to the server command untouched:

```bash
claude mcp add --env API_KEY=your-key airtable -- npx -y airtable-mcp-server
```

For a remote server, choose the transport with `--transport` (`http` is recommended; `sse` is deprecated):

```bash
claude mcp add --transport http notion https://mcp.notion.com/mcp \
  --header "Authorization: Bearer your-token"
```

Common flags: `--scope`/`-s` (`local`, `project`, or `user`), `--env`/`-e` (repeatable), `--header`/`-H`, and `--transport`/`-t`. Using `--scope project` creates or updates `.mcp.json` so the server is shared through git.

Manage configured servers with:

```bash
claude mcp list             # List servers with health status
claude mcp get <name>       # Show one server's configuration (secret headers and env values print as [REDACTED], v2.1.346+)
claude mcp remove <name>    # Remove a server (also clears its OAuth tokens)
claude mcp add-json <name> '<json>'          # Add from a JSON snippet
claude mcp add-json <name> -              # Read the JSON from stdin (keeps tokens off the command line)
claude mcp add-from-claude-desktop           # Import servers from Claude Desktop (macOS/WSL)
```

### Adding a server as a claude.ai connector

To add a remote server to your claude.ai account as a connector instead of to your Claude Code configuration, use `--web` with a name and the server's `https://` address. It requires a claude.ai login on a paid plan (v2.1.330+ on Pro, Max, or Ultra; v2.1.332+ on Team or Enterprise):

```bash
claude mcp add --web notion https://mcp.notion.com/mcp
```

Claude Code opens claude.ai in your browser (or prints the link, for example over SSH) so you can connect the server there, then waits until the connector is connected. Run `/reload-plugins` in an open session, or start a new one, to load its tools. Because the connector lives on your account, `claude mcp remove` cannot remove it: manage it at claude.ai/customize/connectors. On Team and Enterprise plans, an Owner may need to add the connector for the organization first. `--web` takes no scope, header, or OAuth options, and is not available on third-party providers; use `--transport http` in those cases.

### Sending files to a connector (beta)

Claude can send a file from your computer to a connector that supports file transfers. Ask for it and name the file:

```text
Attach ./reports/q3-summary.pdf to the ticket I opened today
```

You approve the first transfer to each connector, even in auto or `bypassPermissions` mode. After that, files can go to the same connector without a prompt, as your permission mode and rules allow, including in later sessions. Google Drive, Gmail, and Microsoft 365 use their own file tools and skip that first-transfer prompt.

This requires Claude Code v2.1.333 or later, an interactive local session in the terminal or VS Code with Code Mode off, no custom `ANTHROPIC_BASE_URL`, and a connector added in claude.ai from the Anthropic Directory. Files can be up to 499 MiB. On Team and Enterprise plans, an Owner must first turn on **File uploads to connectors** in the organization's connector settings.

### Configuration format

If you prefer to edit `.mcp.json` (project scope) directly, servers use the same `mcpServers` shape. Use `${VAR}` and `${VAR:-default}` expansion in `command`, `args`, `env`, `url`, and `headers` rather than hardcoding secrets:

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "@scope/package-name", "optional-arg"],
      "env": {
        "API_KEY": "${API_KEY}"
      }
    },
    "remote-server": {
      "type": "http",
      "url": "https://your-server/mcp",
      "headers": {
        "Authorization": "Bearer ${API_TOKEN}"
      }
    }
  }
}
```

A project-scoped server from `.mcp.json` prompts for a one-time trust approval before it is used; run `claude mcp reset-project-choices` to reset those approvals.

### Output limits

MCP tool output is capped at 25,000 tokens by default, with a warning at 10,000 tokens. Raise the cap with the `MAX_MCP_OUTPUT_TOKENS` environment variable when a server returns large results.

### Verifying the connection

After adding a server, confirm it loaded and see what tools it exposes:

```text
/mcp
```

Claude Code lists all active servers and their available tools.

### Authenticating servers from the CLI

For MCP servers that use OAuth, you can run the authentication flow directly from your shell instead of opening the `/mcp` panel inside a session (requires Claude Code v2.1.186 or later):

```bash
claude mcp login <name>     # Run the configured server's OAuth flow
claude mcp logout <name>    # Clear the stored credentials
```

For example, `claude mcp login sentry` opens the browser flow for a server named `sentry`. On a machine with no browser available (such as an SSH session or a Linux host with no display server), the command prints the authorization URL instead: open it on your local machine and paste the full redirect URL back at the prompt. Pass `--no-browser` to force this URL prompt even when a local browser is detected.

### Skills from MCP servers

An MCP server can also provide [skills](./skills) alongside its tools, through Skills over MCP (generally available since v2.1.353). This works for claude.ai connectors, servers you add, and servers from plugins. It requires Claude Code v2.1.331 or later, and v2.1.347 or later for skills from claude.ai connectors. Type `/` (or run `/skills`) to find them. A server skill's name is `<server>:<skill>`, so a `pdf` skill on a server named `docs` runs as:

```text
/docs:pdf report.pdf
```

What to know before you rely on them:

- **Approvals:** in auto mode the classifier decides whether a skill loads; in Manual or `acceptEdits` mode you get a prompt, and **Allow this version** skips it until the server changes the skill. Permission rules such as `Skill(mcp__docs__*)` (deny, ask, or allow) or `Skill(docs:pdf)` (deny one skill) control a server's skills.
- **Availability:** on by default for Pro, Max, and Ultra logins, and with an API key or Console login; off for Team and Enterprise until an admin turns them on (the **Skills over MCP** connector setting, plus `disableDirectMcpSkills: false` in managed settings for other servers). On **January 21, 2027** they turn on by default for Team and Enterprise members (except organizations with HIPAA, zero data retention, or customer-managed keys); admins who want them off must select **Keep disabled** and set `disableDirectMcpSkills: true` before then. They need a Fable model, or Opus 4.8, Sonnet 5, Haiku 5.5, or later. They work in the terminal, VS Code, local Desktop sessions, and cloud sessions started at claude.ai/code, but not in `claude -p`, GitHub Actions, the Agent SDK, or through a custom `ANTHROPIC_BASE_URL`, `apiKeyHelper`, or `ANTHROPIC_AUTH_TOKEN`. On Bedrock, Vertex (Agent Platform), and Foundry they are off until an admin sets `disableDirectMcpSkills: false` (v2.1.347+).
- **Trust:** skills can direct Claude to run code and servers can change them at any time. Only Directory and (on Enterprise, when enabled) custom connectors are security-scanned, so add only servers you trust.

### Subscribing to MCP events (beta)

If a connected server offers MCP events (for example, a finished build), Claude can subscribe to one and start working when it arrives. This public beta requires Claude Code v2.1.345 or later, a claude.ai login on Pro, Max, or Ultra, a local interactive terminal session with Code Mode off, no LLM gateway, a model that supports auto mode, and an HTTP or stdio server you added yourself (claude.ai connectors are not supported yet). Turn it on at launch:

```bash
CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1 claude
```

Then ask Claude which events it can subscribe to and approve the permission prompt for one. Stop a subscription by asking Claude, or in `/tasks` (select it and press `x`); exiting or `/clear` also ends it. Claude stops responding to events after 20 responses without a message from you. Subscribing is not available in `bypassPermissions` or `dontAsk` mode.

> **Only subscribe to events from servers you trust.** Event content can carry prompt injection, and Claude acts on it with your current permissions while you are away.

## Recommended daily-use servers

If you are new to MCP, start with these five servers. They cover the most common needs and work well together in a **Research, Debug, Document** workflow:

| Server               | What it does                                                                | Workflow phase |
| -------------------- | --------------------------------------------------------------------------- | -------------- |
| **Context7**         | Fetches current library documentation to prevent hallucinated APIs          | Research       |
| **Playwright**       | Browser automation for UI testing and interaction                           | Debug          |
| **Claude in Chrome** | Connects to your actual Chrome browser for console, network, and DOM access | Debug          |
| **DeepWiki**         | Structured wiki-style documentation for any GitHub repository               | Research       |
| **Excalidraw**       | Generates architecture diagrams and flowcharts from natural language        | Document       |

### Context7

Fetches up-to-date library documentation so Claude does not hallucinate outdated or non-existent APIs. Especially useful when working with fast-moving libraries.

```json
{
  "context7": {
    "command": "npx",
    "args": ["-y", "@context7/mcp-server"]
  }
}
```

### Excalidraw

Generates architecture diagrams, flowcharts, and system diagrams from natural language descriptions. Useful for documenting designs during planning phases.

```json
{
  "excalidraw": {
    "command": "npx",
    "args": ["-y", "@excalidraw/mcp-server"]
  }
}
```

### DeepWiki

Provides structured, wiki-style documentation for any public GitHub repository. Useful when you need to understand how an external dependency works without reading raw source code.

```json
{
  "deepwiki": {
    "command": "npx",
    "args": ["-y", "@deepwiki/mcp-server"]
  }
}
```

### Suggested workflow

Use these servers together in phases:

1. **Research**: use Context7 and DeepWiki to understand the libraries and patterns you will use
2. **Debug**: use Playwright or Claude in Chrome to test UI behavior, inspect console errors, and verify network requests
3. **Document**: use Excalidraw to generate diagrams of the system you built

This pattern keeps each phase focused and avoids overwhelming Claude with too many tools at once.

## All available MCP servers

Copy any configuration block below into your `.mcp.json` file (in the project root) under the `mcpServers` key. Each entry is also available as a downloadable JSON file.

---

### Universal

These servers are useful in almost any project regardless of stack or team size.

#### filesystem

[Download filesystem.json](pathname:///mcps/filesystem.json): read and write files outside the current project directory

Gives Claude access to arbitrary directories on your machine. Useful when you need it to read a config file, reference documentation, or write output to a location outside the project root.

```json
{
  "filesystem": {
    "command": "npx",
    "args": [
      "-y",
      "@modelcontextprotocol/server-filesystem",
      "/Users/yourname/projects",
      "/Users/yourname/documents"
    ]
  }
}
```

Key tools: `read_file`, `write_file`, `list_directory`, `move_file`, `search_files`

#### memory

[Download memory.json](pathname:///mcps/memory.json): persistent knowledge graph that survives across sessions

Lets Claude store and recall facts, decisions, and notes between separate sessions. Useful for ongoing projects where you want it to remember architectural decisions, your personal preferences, or recurring context without re-explaining every time.

```json
{
  "memory": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-memory"]
  }
}
```

Key tools: `create_entities`, `create_relations`, `search_nodes`, `open_nodes`, `add_observations`

#### fetch

[Download fetch.json](pathname:///mcps/fetch.json): HTTP requests and web page retrieval

Lets Claude fetch any URL and read the response: API documentation, a JSON endpoint, an HTML page, a raw file from GitHub. Useful when you want it to look something up without leaving the terminal. Requires [uv](https://docs.astral.sh/uv/): `pip install uv` or `brew install uv`.

```json
{
  "fetch": {
    "command": "uvx",
    "args": ["mcp-server-fetch"]
  }
}
```

Key tools: `fetch` (GET any URL, returns parsed text or raw content)

---

### Code & version control

For teams working with git and GitHub-hosted repositories.

#### git

[Download git.json](pathname:///mcps/git.json): deep git history, blame, log, and diff operations (requires `uv`)

Extends Claude's git awareness beyond what it can run via Bash. Provides structured access to commit history, blame annotations, and diffs, which is more token-efficient than parsing raw git output.

Requires [uv](https://docs.astral.sh/uv/): `pip install uv` or `brew install uv`.

```json
{
  "git": {
    "command": "uvx",
    "args": ["mcp-server-git", "--repository", "/path/to/your/repo"]
  }
}
```

Key tools: `git_log`, `git_diff`, `git_blame`, `git_show`, `git_status`, `git_commit`

#### github

[Download github.json](pathname:///mcps/github.json): GitHub API access for issues, PRs, workflows, and repositories

Lets Claude read and create issues, review and comment on pull requests, trigger workflows, and search across repositories. Requires a GitHub personal access token with appropriate scopes.

```json
{
  "github": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-github"],
    "env": {
      "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_your_token_here"
    }
  }
}
```

Key tools: `create_issue`, `list_issues`, `create_pull_request`, `list_pull_requests`, `get_file_contents`, `push_files`, `search_repositories`, `list_workflows`

Token scopes needed: `repo`, `workflow` (add `read:org` for organization repositories).

---

### Web & research

For workflows that require fetching live information, scraping, or visual inspection of web pages.

#### brave-search

[Download brave-search.json](pathname:///mcps/brave-search.json): real-time web search via the Brave Search API

Gives Claude live web search without opening a browser. Useful for looking up library documentation, checking for breaking changes in recent releases, or researching unfamiliar APIs. Requires a free [Brave Search API key](https://api.search.brave.com/).

```json
{
  "brave-search": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-brave-search"],
    "env": {
      "BRAVE_API_KEY": "your_brave_api_key_here"
    }
  }
}
```

Key tools: `brave_web_search` (returns titles, URLs, and snippets), `brave_local_search`

#### puppeteer

[Download puppeteer.json](pathname:///mcps/puppeteer.json): full browser automation and screenshot capture

Lets Claude control a Chromium browser: navigate to pages, take screenshots, click elements, fill forms, and extract content from JavaScript-rendered pages that plain HTTP fetching cannot read. Useful for visual debugging and testing.

```json
{
  "puppeteer": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-puppeteer"]
  }
}
```

Key tools: `puppeteer_navigate`, `puppeteer_screenshot`, `puppeteer_click`, `puppeteer_fill`, `puppeteer_evaluate`, `puppeteer_select`

---

### Databases

For projects with relational databases. Both servers are read/write, so scope access to non-production databases or use read-only credentials when auditing.

#### sqlite

[Download sqlite.json](pathname:///mcps/sqlite.json): query and inspect local SQLite databases (requires `uv`)

Gives Claude direct access to a SQLite file. Useful for exploring a local development database, running ad-hoc queries, or generating migrations without switching to another tool.

Requires [uv](https://docs.astral.sh/uv/): `pip install uv` or `brew install uv`.

```json
{
  "sqlite": {
    "command": "uvx",
    "args": ["mcp-server-sqlite", "--db-path", "/path/to/your/database.db"]
  }
}
```

Key tools: `read_query` (SELECT), `write_query` (INSERT, UPDATE, DELETE), `create_table`, `list_tables`, `describe_table`

#### postgres

[Download postgres.json](pathname:///mcps/postgres.json): read-only access to a PostgreSQL database

Lets Claude inspect schemas, run SELECT queries, and reason about your data model. The official server runs in read-only mode by default, making it safe to point at a staging or production replica.

```json
{
  "postgres": {
    "command": "npx",
    "args": [
      "-y",
      "@modelcontextprotocol/server-postgres",
      "postgresql://localhost:5432/your_database"
    ]
  }
}
```

Replace the connection string with your actual database URL. To use credentials separately:
`postgresql://user:password@host:port/database`

Key tools: `query` (read-only SQL), `list_tables`, `describe_table`

---

### Productivity & collaboration

For teams using project management, documentation, and communication tools alongside their code.

#### notion

[Download notion.json](pathname:///mcps/notion.json): read and write Notion pages, databases, and blocks

Lets Claude read your Notion documentation and write new pages or database entries. Useful for keeping technical specs, ADRs, or meeting notes in sync with code changes. Requires a [Notion integration token](https://www.notion.so/my-integrations) with access to the relevant pages.

```json
{
  "notion": {
    "command": "npx",
    "args": ["-y", "@notionhq/notion-mcp-server"],
    "env": {
      "OPENAPI_MCP_HEADERS": "{\"Authorization\": \"Bearer ntn_your_token_here\", \"Notion-Version\": \"2022-06-28\"}"
    }
  }
}
```

Key tools: `notion_retrieve_page`, `notion_query_database`, `notion_create_page`, `notion_update_block`, `notion_search`

#### slack

[Download slack.json](pathname:///mcps/slack.json): post messages, read channels, and look up user information

Lets Claude read recent messages in channels and post updates. Useful for posting deployment summaries, PR notifications, or standup notes without leaving the terminal. Requires a Slack app with `channels:read`, `chat:write`, and `users:read` scopes.

```json
{
  "slack": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-slack"],
    "env": {
      "SLACK_BOT_TOKEN": "xoxb-your-bot-token",
      "SLACK_TEAM_ID": "T0000000000"
    }
  }
}
```

Key tools: `slack_post_message`, `slack_list_channels`, `slack_get_channel_history`, `slack_reply_to_thread`, `slack_get_users`

#### linear

[Download linear.json](pathname:///mcps/linear.json): create and update Linear issues and cycles

Lets Claude create issues directly from code review findings, update issue status as work progresses, and look up what is planned in the current cycle. Requires a [Linear API key](https://linear.app/settings/api).

```json
{
  "linear": {
    "command": "npx",
    "args": ["-y", "linear-mcp-server"],
    "env": {
      "LINEAR_API_KEY": "lin_api_your_key_here"
    }
  }
}
```

Key tools: `create_issue`, `update_issue`, `list_issues`, `get_issue`, `list_teams`, `list_cycles`

#### google-drive

[Download google-drive.json](pathname:///mcps/google-drive.json): search and read files from Google Drive

Lets Claude search for and read documents, spreadsheets, and other files stored in Google Drive. Useful when your team keeps specs or runbooks in Drive alongside code. Requires a GCP OAuth2 credentials file and initial browser-based authorization.

```json
{
  "google-drive": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-gdrive"],
    "env": {
      "GDRIVE_CREDENTIALS_PATH": "/path/to/gcp-credentials.json",
      "GDRIVE_TOKEN_PATH": "/path/to/token.json"
    }
  }
}
```

Follow the [setup guide](https://github.com/modelcontextprotocol/servers/tree/main/src/gdrive) to create a GCP project, enable the Drive API, and generate credentials.

Key tools: `search`, `read_file`

---

### DevOps & infrastructure

For teams managing containers, CI pipelines, and cloud resources alongside their application code.

#### docker

[Download docker.json](pathname:///mcps/docker.json): manage containers, images, volumes, and networks via the Docker socket

Lets Claude list running containers, inspect logs, start and stop services, and manage images. Useful for debugging container issues, generating Compose files, or automating local environment setup.

Requires Docker Desktop or Docker Engine running locally, with the `docker-mcp` CLI plugin installed (`~/.docker/cli-plugins/docker-mcp`).

```json
{
  "docker": {
    "command": "docker",
    "args": ["mcp", "gateway", "run"]
  }
}
```

Key tools: `list_containers`, `inspect_container`, `container_logs`, `run_container`, `stop_container`, `list_images`, `pull_image`, `list_volumes`

---

## MCP support in other tools

MCP is an open standard. While Claude Code was the first major AI coding tool to support it, most others have added support.

| Tool                  | MCP support                     | Configuration location                   | Notes                                                      |
| --------------------- | ------------------------------- | ---------------------------------------- | ---------------------------------------------------------- |
| **Claude Code**       | Full, stable                    | `.mcp.json` / `~/.claude.json`           | First-class; multi-server, stdio, HTTP, SSE, and WebSocket |
| **Claude Desktop**    | Full, stable                    | `claude_desktop_config.json`             | Same servers, different config file path                   |
| **Cursor**            | Yes (experimental)              | Cursor settings UI or `mcp.json`         | Supports stdio and SSE; enable in Settings > MCP           |
| **Gemini CLI**        | Yes                             | `settings.json`                          | Growing server compatibility                               |
| **Codex CLI**         | Partial                         | CLI flags or config file                 | Tool call compatibility varies by server                   |
| **VS Code + Copilot** | Yes (GitHub Copilot agent mode) | `mcp.json` in workspace or user settings | Supported in agent mode only                               |

### Using MCP with Claude Desktop

Claude Desktop uses the same server packages but a different config file:

- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

The `mcpServers` format is the same as Claude Code's `.mcp.json`, so you can share MCP server configs between the two. To import Desktop's servers into Claude Code directly, run `claude mcp add-from-claude-desktop` (macOS/WSL).

### Using MCP with Cursor

In Cursor, go to **Settings > MCP** and add server configurations through the UI, or place an `mcp.json` file in your project root:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "~/projects"]
    }
  }
}
```

Not all MCP tools map cleanly to Cursor's agent model. Servers that expose many tools can slow down Cursor's context loading; prefer targeted single-purpose servers.

## Tips

- **Scope filesystem access carefully.** Only pass the directories the server actually needs. Giving access to `/` is a security risk if a prompt injection attack ever reaches Claude.
- **Use project-level config for team servers.** Commit `.mcp.json` with servers that every team member should have (GitHub, Linear, your database). Leave personal credentials out: use environment variables or `.env` files that are gitignored.
- **Check `/mcp` after adding a server.** It confirms the server started and shows which tools are available. If a server fails to start, Claude Code shows the error there.
- **Prefer read-only credentials for database servers.** Create a dedicated read-only database user for MCP access, especially for staging or production replicas.
- **Start with one or two servers.** Each server adds to Claude's context about available tools. Adding a dozen servers at once can make it harder for Claude to pick the right tool. Add servers as you need them.
