---
sidebar_position: 7
sidebar_label: CLI Flags
description: Complete reference for Claude Code CLI flags covering session management, model selection, output formatting, and headless/CI mode options.
keywords:
  [
    Claude Code CLI flags,
    command line options,
    --continue,
    --resume,
    --model,
    headless mode,
    CI integration,
    CLI reference,
  ]
---

# CLI Flags

## Session management

To delete all local state for a project (transcripts, task lists, debug logs, file-edit history, and prompt history), run `claude purge [path]`. Use `--dry-run` to preview. It was renamed from `claude project purge` in v2.1.288.

| Flag                          | Purpose                                                                                                |
| ----------------------------- | ------------------------------------------------------------------------------------------------------ |
| `--continue` / `-c`           | Resume the most recent session                                                                         |
| `--resume [id]` / `-r`        | Resume a specific session by ID, or open a picker                                                      |
| `-n <name>` / `--name <name>` | Name the session for easy retrieval later (e.g. `claude -n auth-refactor`)                             |
| `--fork-session`              | Branch off from a resumed session without modifying the original (use with `--resume` or `--continue`) |
| `--from-pr [number]`          | Start a session from a GitHub pull request                                                             |
| `--teleport`                  | Pull a session started on the web or iOS app into the local terminal                                   |
| `--session-id <uuid>`         | Use a specific session ID (must be a valid UUID)                                                       |
| `--desktop`                   | Open the Claude Desktop app on the current directory and exit (macOS, Windows, and Linux desktops outside WSL; requires a Claude subscription and v2.1.285 or later, with v2.1.334+ on ARM64 Windows and v2.1.335+ on Linux) |

## Model and effort

| Flag                       | Purpose                                                                                                                                                                                                     |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--model sonnet`           | Use a specific model (aliases like `sonnet`, `opus`, or full model IDs)                                                                                                                                     |
| `--fallback-model <model>` | Automatic fallback when the primary model is overloaded or unavailable. Applies to both interactive and headless sessions. Configure up to three fallbacks tried in order with the `fallbackModel` setting. |
| `--effort <level>`         | Set reasoning depth: `low`, `medium`, `high`, `xhigh`, `max`, or `ultracode`. Available levels depend on the model. `ultracode` requests `xhigh` effort with ultracode turned on.              |
| `--max-budget-usd 5`       | Set a spending cap for the session (headless mode only)                                                                                                                                                     |
| `--max-turns 20`           | Limit the number of agentic turns                                                                                                                                                                           |
| `--autocompact <auto\|tokens>` | Set the auto-compact window for this session only, without changing saved settings (e.g. `claude --autocompact 500k`). Accepts the same values as `/autocompact` (v2.1.221+) |

## Permissions and tool control

| Flag                                               | Purpose                                                                                                                                                                                                                                                                                           |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--permission-mode <mode>`                         | Permission mode: `default` (also accepted as `manual`), `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`                                                                                                                                                                             |
| `--allowedTools <tools>` / `--allowed-tools`       | Allow specific tools (e.g. `"Bash(git:*) Edit Read"`)                                                                                                                                                                                                                                             |
| `--disallowedTools <tools>` / `--disallowed-tools` | Deny specific tools (e.g. `"Bash(rm:*)"`)                                                                                                                                                                                                                                                         |
| `--tools <tools>`                                  | Restrict the available tool set entirely (`""` to disable all, `"default"` for all)                                                                                                                                                                                                               |
| `--dangerously-skip-permissions`                   | Bypass all permission checks (sandboxed environments only). Equivalent to `--permission-mode bypassPermissions`                                                                                                                                                                                   |
| `--allow-dangerously-skip-permissions`             | Add `bypassPermissions` to the Shift+Tab mode cycle without starting in it                                                                                                                                                                                                                        |
| `--restricted`                                     | Start in restricted mode (v2.1.248+): drop the built-in tools that run commands or code, remove `WebFetch`, confine the file tools to the working directories, load only managed settings and `--settings`, and refuse the `bypassPermissions` mode. Also settable via `CLAUDE_CODE_RESTRICTED=1` |

:::warning
**`--dangerously-skip-permissions` disables all safety prompts.** Claude Code will read, write, and execute anything without asking. Only use this inside a fully sandboxed environment with no internet access and no access to sensitive data (e.g. a disposable Docker container or CI job). Never use it on your main development machine. Prefer scoped `--allowedTools` rules to grant exactly the access you need instead.
:::

:::note
`--restricted` is the opposite trade-off from `--dangerously-skip-permissions`: it tightens the tool surface for evaluation harnesses that drive `claude` on a shared machine. To hand back one of the removed tools, list it explicitly with `--tools` alongside the other built-in tools you need (for example `--tools "Bash,Read,Edit"`); the `default` preset does not restore them.
:::

## Headless and scripting

| Flag                       | Purpose                                                                                                                                 |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `--print "prompt"` / `-p`  | Run a single prompt in headless mode (no interactive session)                                                                           |
| `--output-format <format>` | Output format with `--print`: `text`, `json`, or `stream-json`                                                                          |
| `--input-format <format>`  | Input format with `--print`: `text` or `stream-json`                                                                                    |
| `--forward-subagent-text`  | Include subagent text and thinking blocks in `stream-json` output (also settable via `CLAUDE_CODE_FORWARD_SUBAGENT_TEXT`)               |
| `--json-schema <schema>`   | Enforce structured output with a JSON Schema                                                                                            |
| `--no-session-persistence` | Do not save the session to disk (headless mode only)                                                                                    |
| `--bare`                   | Minimal mode: skip auto-discovery of hooks, skills, plugins, MCP servers, auto memory, and CLAUDE.md. Faster starts for scripted calls. |

When background work starts another turn in a `--output-format json` run, `result` holds only the last turn's text. Since v2.1.353, `earlier_results` lists Claude's answers from earlier turns, oldest first, and is present only when there are any:

```bash
claude -p "Run the test suite in the background and report the result" \
  --allowedTools "Bash" \
  --output-format json \
  | jq -r '.earlier_results[]?, .result'
```

## Background agents

| Flag                    | Purpose                                                                                                        |
| ----------------------- | -------------------------------------------------------------------------------------------------------------- |
| `--bg` / `--background` | Start the session as a background agent and return immediately. Prints the session ID and management commands. |
| `--exec`                | Run a shell command as a background job instead of starting a Claude session. Use with `--bg`.                 |

## System prompts

| Flag                                 | Purpose                                                   |
| ------------------------------------ | --------------------------------------------------------- |
| `--system-prompt <prompt>`           | Replace the default system prompt entirely                |
| `--system-prompt-file <path>`        | Replace the default system prompt with contents of a file |
| `--append-system-prompt <prompt>`    | Append instructions to the default system prompt          |
| `--append-system-prompt-file <path>` | Append file contents to the default system prompt         |

`--system-prompt` and `--system-prompt-file` are mutually exclusive. Append flags can be combined with either replacement flag. Use an append flag to preserve Claude's default coding assistant identity while adding extra rules; use a replacement flag when the identity or permission model differs from Claude Code's defaults.

## Agents and plugins

| Flag                     | Purpose                                                           |
| ------------------------ | ----------------------------------------------------------------- |
| `--agent <agent>`        | Use a named agent for the session                                 |
| `--agents <json>`        | Define custom agents inline as JSON. With `--print`, the value can be the path to a JSON file (v2.1.281+) |
| `--plugin-dir <paths>`   | Load plugins from directories or `.zip` archives for this session |
| `--plugin-url <urls>`    | Load a plugin from a hosted `.zip` URL for this session           |
| `--teammate-mode <mode>` | Set Agent Teams display mode: `auto`, `tmux`, or `in-process`     |

## MCP servers

| Flag                    | Purpose                                                           |
| ----------------------- | ----------------------------------------------------------------- |
| `--mcp-config <config>` | Load MCP servers from a JSON file or string                       |
| `--strict-mcp-config`   | Only use MCP servers from `--mcp-config`, ignore all other config |

## Files and directories

| Flag                      | Purpose                                                        |
| ------------------------- | -------------------------------------------------------------- |
| `--add-dir <directories>` | Grant tool access to directories outside the working directory |
| `--worktree [name]`       | Create a new git worktree for isolated work                    |
| `--tmux`                  | Create a tmux session for the worktree (requires `--worktree`) |

## Configuration

| Flag                      | Purpose                                                                                                                                                                                  |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--settings <path\|json>` | Path to a settings JSON file or an inline JSON string. Values set here override the same keys in your `settings.json` files for this session; omitted keys keep their file-based values. |

## Debug

| Flag               | Purpose                                                                                                                                                                                                                                                                                                                |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--debug [filter]` | Enable debug mode with optional category filtering (e.g. `"api,hooks"`)                                                                                                                                                                                                                                                |
| `--verbose`        | Enable verbose output                                                                                                                                                                                                                                                                                                  |
| `--safe-mode`      | Launch with all customizations disabled (`CLAUDE.md`, skills, plugins, hooks, MCP servers, custom commands and agents do not load) to isolate a broken configuration. Authentication, model selection, built-in tools, and permissions still work. Also settable via the `CLAUDE_CODE_SAFE_MODE` environment variable. |

## Accessibility

| Flag                 | Purpose                                                                                                                                                                                                                                                                                                                                             |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--ax-screen-reader` | Start the session in screen reader mode: replace the visual terminal interface (boxes, spinners, in-place redraws) with plain, linear labeled lines that a screen reader such as VoiceOver or NVDA reads in order. Also settable per shell with the `CLAUDE_AX_SCREEN_READER` environment variable or everywhere with the `axScreenReader` setting. |

## Environment variables

| Variable                                   | Purpose                                                                                                                                                                              |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `CLAUDE_CODE_EFFORT_LEVEL`                 | Set effort level: `low`, `medium`, `high`, `xhigh`, or `max`                                                                                                                         |
| `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH`   | Cap the length in characters of each MCP tool description and server instructions sent to the model (default `2048`; requires v2.1.280 or later)                                     |
| `CLAUDE_CODE_AUTO_MODE_SERVER`             | Set to `0` to make auto mode use Claude Code's own classifier requests instead of asking the server to review actions (direct API connections need v2.1.281+). From February 16, 2027, v2.1.345 or later ignores the `0` outside cloud sessions |
| `CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT` | Set to `1` to turn off the time limit on critical-path removal prompts (requires v2.1.281 or later)                                                                                  |
| `CLAUDE_CODE_RESTRICTED`                   | Set to `1` to start in restricted mode without the command- and code-running tools (equivalent to the `--restricted` flag; requires v2.1.248 or later)                               |
| `MAX_THINKING_TOKENS`                      | Control how many tokens the model uses for reasoning (set to `0` to disable thinking on models that allow it; Opus 5.5 and later, Sonnet 5.5 and later, Haiku 5.5, and the Fable models do not)                                                                                               |
| `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING`    | Set to `1` to revert to a fixed thinking token budget instead of adaptive reasoning (applies to Sonnet 4.6 and Opus 4.6 only; Opus 4.7 and later, Sonnet 5 and later, Haiku 5.5, and the Fable models always use adaptive reasoning) |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY`          | Set to `1` to disable auto memory globally                                                                                                                                           |
| `CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION` | Tune the per-session cap on WebSearch calls (default `200`) that stops runaway loops                                                                                                 |
| `CLAUDE_CODE_WEB_SEARCH_MODEL`             | Choose the model that runs WebSearch searches and summarizes results in local sessions: an alias such as `sonnet`, a full model ID, or `inherit` (v2.1.349+)                         |
| `CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION`    | Tune the per-session cap on subagent spawns (default `200`) that stops runaway loops                                                                                                 |
| `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`     | Set how many layers of nested subagents can spawn below the main conversation (default `3` since v2.1.219)                                                                           |
| `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`       | Tune or disable the threshold after which a long-running MCP tool call moves to the background automatically (default two minutes) so the session stays usable                       |
| `CLAUDE_CODE_SUBAGENT_EFFORT`              | Set the effort level subagents run at when nothing else specifies one                                                                                                                |
| `CLAUDE_CODE_DISABLE_ULTRATHINK`           | Set to `1` to turn off the `ultrathink` keyword                                                                                                                                      |
| `CLAUDE_CODE_DISABLE_MCP_TASKS`            | Set to `1` to turn off MCP tasks (`CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` makes an MCP task wait inside its tool call instead of moving to the background)                          |
| `CLAUDE_CODE_LOOP_KEEPALIVE`               | Set to `1` to keep the old self-paced `/loop` behavior (otherwise a self-paced loop ends when a turn finishes without rescheduling)                                                  |
| `CLAUDE_CODE_AUTO_MODE_MODEL`                 | Set the model (full model ID) for the classifier requests Claude Code sends in auto mode; does not change server-side auto mode (requires v2.1.302 or later)                              |
| `CLAUDE_CODE_DISABLE_FILE_MENTIONS`           | Set to `1` so `@` file mentions give Claude the paths to read instead of expanding file contents (ignored in project and local settings; requires v2.1.299 or later)                      |
| `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS`         | Change the context size at which idle compaction applies (default `200000`, minimum `100000`). Turn idle compaction off with `"idleCompaction": false` in `settings.json`                 |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW`             | Set the auto-compact window from `100000` to `1000000` tokens; suffixes such as `200k` need v2.1.304 or later                                                                             |
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS`              | Override the context window Claude Code assumes for the active model, for example when routing through `ANTHROPIC_BASE_URL` to a model whose window differs from the built-in size for its name. Also applies to unrecognized `claude-` model IDs (v2.1.325+) |
| `CLAUDE_CODE_DISABLE_FEATURE_FLAGS`           | Set to `1` to stop feature-flag fetching without turning off telemetry (Remote Control and other features that need feature flags become unavailable; requires v2.1.319 or later) |
| `CLAUDE_CODE_DISABLE_AGENT_PROGRESS_SUMMARIES` | Set to `1` to turn off subagent progress summaries (v2.1.323+) |
| `CLAUDE_CODE_RESUME_HINT_COMMAND`             | Let a wrapper program set its own resume command in the exit hint (v2.1.323+) |
| `CLAUDE_CODE_PLUGIN_DIR_WATCH`                | Set to `0` to turn off reloading of mods in `.claude/skills` in headless sessions (v2.1.321+) |
| `CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK` | Set to `1` so `claude ultrareview` does not exit with a workspace-not-trusted error where it cannot ask (such as CI); alternatively pass `--trust-workspace` (requires v2.1.309 or later) |
| `CLAUDE_CODE_GZIP_REQUEST_BODIES`             | Set to `0` to turn off gzip compression of large requests to `api.anthropic.com`                                                                                                          |
| `CLAUDE_CODE_FORK_SUBAGENT`                   | Set to `0` to turn off fork mode, which is also on by default in `claude -p`, the Agent SDK, the desktop app, and VS Code (v2.1.302+)                                                     |
| `CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS` | Set the starting backoff delay (500 to 32000 ms, default 500) between automatic retries after a `529` overloaded error (requires v2.1.292 or later)                                  |
| `CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS`     | Set to `1` to stop sending the structured-output `output_config.format` field, for LLM gateways whose upstream rejects it (requires v2.1.288 or later)                               |
| `CLAUDE_CODE_DISABLE_WEB_FETCH`            | Set to `1` to turn off the WebFetch tool; WebSearch stays available (requires v2.1.285 or later) |
| `CLAUDE_CODE_NONSTREAMING_TIMEOUT_RETRIES` | Limit how many times a timed-out non-streaming request is re-sent; `0` fails on the first timeout (requires v2.1.285 or later) |
| `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` | Set to `1` to start interactive terminal sessions in Code Mode, an experimental feature in which Claude writes JavaScript that makes several tool calls in one step; `0` keeps it off, and managed settings can block it (requires v2.1.323 or later; ignored in project settings) |
| `CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION` | Set to `1` to request uncompressed model responses when a proxy leaves compressed ones unfinished; not recommended for self-hosted runners or Remote Control (requires v2.1.331 or later) |
| `CLAUDE_CODE_DISABLE_1M_CONTEXT` | Set to `1` to turn off 1M context window support: `[1m]` variants leave the model picker and models that default to 1M are held to 200K |
| `ANTHROPIC_MODEL`                          | Override the default model for all sessions                                                                                                                                          |
