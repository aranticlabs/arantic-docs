---
sidebar_position: 6
sidebar_label: Auto Mode
description: Use Claude Code auto mode for AI-driven permission decisions that automatically approve safe actions and block risky ones.
keywords:
  [
    Claude Code auto mode,
    enable-auto-mode,
    permission classifier,
    auto approve,
    safe actions,
    auto mode configuration,
    permission modes,
    Claude Code security,
  ]
---

# Auto Mode

Auto mode is a permission mode that uses a separate **classifier model** to evaluate each tool call before execution. Safe actions proceed automatically, risky ones get blocked. It sits between Manual mode (asks every time) and `--dangerously-skip-permissions` (no checks at all). Requires Claude Code v2.1.83 or later.

With Claude Code v2.1.283 or later, auto mode is the built-in **starting permission mode** for interactive terminal and VS Code sessions on every plan and provider, once your account and model support it. On earlier versions, it is the starting mode only on Pro, Max, and Team plans (v2.1.228 or later on macOS, Linux, and WSL, and v2.1.233 or later on native Windows); elsewhere those sessions start in Manual mode.

:::warning
Auto mode reduces permission prompts but does not guarantee safety. Use it for tasks where you trust the general direction, not as a replacement for review on sensitive operations. Anthropic recommends running auto mode inside a [sandboxed environment](#caveats) for defense in depth.
:::

## How sessions start in auto mode

With v2.1.283 or later, new interactive terminal and [VS Code](https://code.claude.com/docs/en/vs-code) sessions start in auto mode automatically once your account meets the [availability requirements](#availability), on every plan and provider. The first time this happens, Claude Code shows a one-time notice linking to the docs. You can switch to another mode at any time with **Shift+Tab**.

Before v2.1.283, sessions on **Enterprise** plans, the **Anthropic API**, and cloud providers (Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry) started in **Manual** mode, with auto mode only in the Shift+Tab cycle. Set `permissions.defaultMode` to choose the starting mode yourself.

**Shift+Tab cycle:** from auto, the first press switches to Manual (`default`); the cycle then runs `default → acceptEdits → plan` and back, with `auto` slotting in after `plan`.

**Persistent default via settings:** set `defaultMode` in your **user** settings (`~/.claude/settings.json`) to pin the starting mode:

```json
{
  "permissions": {
    "defaultMode": "auto"
  }
}
```

As of v2.1.142, Claude Code ignores `defaultMode: "auto"` in project and local settings (`.claude/settings.json`, `.claude/settings.local.json`) so a repository cannot grant itself auto mode. Set it in user settings instead. If you set a `defaultMode` other than `auto` in your user settings on Pro, Max, or Team, your sessions keep starting in that mode, and Claude Code asks once whether to switch the setting to auto mode.

**VS Code / Desktop app:** select auto mode from the permission mode indicator, or leave the extension's `claudeCode.initialPermissionMode` unset so eligible sessions start in Auto.

**Team/Enterprise:** auto mode is available by default. An admin can turn it off for the organization by setting `permissions.disableAutoMode` to `"disable"` in [managed settings](https://code.claude.com/docs/en/managed-settings).

**Bedrock / Google Cloud's Agent Platform / Foundry:** From v2.1.207, auto mode is available by default on these providers, with no opt-in required. From v2.1.283 it is also the starting mode; before that it appeared only in the Shift+Tab cycle. (In v2.1.158 through v2.1.206 it was off until you set `CLAUDE_CODE_ENABLE_AUTO_MODE=1`; that variable is still accepted for compatibility but has no effect from v2.1.207 onward.) See [Availability](#availability).

## How it works

1. Before each tool call, a **classifier** (a server-configured model, independent of your `/model` selection) reviews the conversation context and proposed action.
2. **Safe actions** (file edits within the working directory, read-only operations) proceed automatically without prompting.
3. **Risky actions** (mass file deletions, data exfiltration attempts, malicious code execution, prompt injection patterns) get **blocked**, and Claude tries a different approach. This also covers destructive git commands such as `git reset --hard`, `git clean -fd`, and `git stash drop` when you did not ask to discard local work, and `terraform destroy` unless you asked for that specific stack.
4. Read-only actions and file edits in the working directory do **not** trigger a classifier call. Shell commands and network operations do. (Set `autoMode.classifyAllShell` to `true` to route every Bash and PowerShell command through the classifier instead.)

### Server-side classifier review

On a direct connection to the Anthropic API, cloud providers, and LLM gateways, Claude Code can ask the server to review auto mode actions as part of the session's model requests instead of sending its own classifier requests. Which sessions ask by default depends on the version and plan (see the [official permission modes page](https://code.claude.com/docs/en/permission-modes#server-side-classifier-review)). Set `CLAUDE_CODE_AUTO_MODE_SERVER=0` to always use Claude Code's own classifier requests. On a direct Anthropic API connection, this variable requires v2.1.281 or later.

> **Client-side fallback ends February 16, 2027.** From that date, auto mode's checks come only from server-side review: v2.1.345 or later ignores `CLAUDE_CODE_AUTO_MODE_SERVER=0` outside cloud sessions, and earlier versions can get permission prompts, denials, or request errors for actions auto mode would check. Sessions the server does not review (for example behind a gateway that drops the review request or results, with a non-Claude model, or in a region without the checks yet) get approval prompts or denials instead. To keep auto mode working, update to v2.1.345 or later and confirm that `/status` shows **Auto mode server** as `Enabled`. See [Keep auto mode's checks](https://code.claude.com/docs/en/auto-mode-classifier-billing#keep-auto-modes-checks).

### Critical-path removal prompts

In auto mode (and `bypassPermissions`), the terminal prompt for a removal of a critical path, such as a system directory, shows a two-minute countdown. If it runs out before you answer, Claude Code denies the command. Press any key to stop the countdown. After three unanswered prompts in a session, further critical-path removals are denied immediately. Requires v2.1.281 or later. Set `CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT=1` in the environment that launches Claude Code to turn off the time limit; in auto mode those removals then go to the classifier.

### Circuit breaker

If the classifier blocks an action **3 times in a row** or **20 times total** in one session, auto mode pauses and Claude reverts to prompting for each action. Approving the prompted action resumes auto mode. Any allowed action resets the consecutive counter, while the total counter persists for the session. These thresholds are not configurable. In non-interactive mode (`-p`), repeated blocks abort the session since there is no user to prompt.

### Unchecked actions in non-interactive runs

From v2.1.337, when auto mode denies an action because its safety check couldn't give a verdict, a `claude -p` or Agent SDK run ends with `is_error: true` in its result and `claude -p` exits with code 1. Each such denial in the result's `permission_denials` carries an `auto_mode_unchecked` field saying why (`no_check_in_session` or `no_verdict`). Set `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` in the launch environment to keep `is_error` false; with text or JSON output, `claude -p` can still exit with code 1 if the safety check doesn't run for the session.

## Comparison with other permission modes

| Mode                  | Flag                             | Behavior                                                                                                                                                       |
| --------------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **default** (Manual)  | (none)                           | Asks for confirmation on every sensitive operation                                                                                                             |
| **acceptEdits**       | `--permission-mode acceptEdits`  | Auto-approves file edits and common filesystem commands (`mkdir`, `touch`, `rm`, `mv`, `cp`, `sed`) in the working directory; other bash commands still prompt |
| **plan**              | `--permission-mode plan`         | Read-only; Claude can analyze but not make changes                                                                                                             |
| **auto**              | `--permission-mode auto`         | Classifier auto-approves safe actions, blocks risky ones                                                                                                       |
| **bypassPermissions** | `--dangerously-skip-permissions` | Auto-approves everything; no safety checks (hooks still run)                                                                                                   |
| **dontAsk**           | `--permission-mode dontAsk`      | Converts any permission prompt into a denial; only pre-approved tools run                                                                                      |

## Configuration

Auto mode behavior is customizable via four sections in your settings:

| Section       | Purpose                                                                                                                                                                                                                                         |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `environment` | An array of plain-English strings describing your org: company name, source control orgs, cloud providers, trusted buckets, trusted domains, compliance constraints. Write entries as you would describe your infrastructure to a new engineer. |
| `hard_deny`   | Unconditional security boundaries. These block even when user intent or an `allow` rule matches (replaces the entire default list if set).                                                                                                      |
| `soft_deny`   | Destructive actions the classifier should block unless the user's message specifically and directly describes that exact action (replaces the entire default list if set)                                                                       |
| `allow`       | Exceptions that override matching `soft_deny` rules (replaces the entire default list if set)                                                                                                                                                   |

### Configuration rules

- Setting any of `environment`, `hard_deny`, `soft_deny`, or `allow` **replaces the entire default list** for that section unless you include `"$defaults"` in the array.
- Include the literal string `"$defaults"` anywhere in an array to splice in the built-in default rules at that position. This keeps the built-in protections while adding your own. A `soft_deny` or `hard_deny` array without `"$defaults"` discards every built-in protection in that tier.
- Each section is evaluated independently, so setting `environment` alone leaves the default `allow`, `soft_deny`, and `hard_deny` lists intact.
- Precedence inside the classifier works in four tiers:
  1. `hard_deny` rules block unconditionally. User intent and `allow` exceptions do not apply.
  2. `soft_deny` rules block next. User intent and `allow` exceptions can override these.
  3. `allow` rules override matching `soft_deny` rules as exceptions.
  4. Explicit user intent overrides remaining soft blocks: if the user's message directly and specifically describes the exact action Claude is about to take, the classifier allows it even when a `soft_deny` rule matches. General requests (like "clean up the repo") do not count as explicit intent.

Use `claude auto-mode defaults` to print the built-in rules, and `claude auto-mode config` to see the effective configuration with your settings applied.

### Generate entries with `/auto-mode-setup`

Run `/auto-mode-setup` to have Claude Code draft `autoMode.environment` entries (and sometimes rule entries) from your project and your recent sessions in it. It reads the project's `CLAUDE.md`, `README.md`, config files, and git remotes, plus the hosts, buckets, and command names from commands Claude ran in recent sessions. You accept or discard the draft as a whole, and an accepted draft is written to `~/.claude/settings.json`. Since v2.1.304 the command also works on Bedrock, Vertex, Foundry, Claude apps gateway, and telemetry-disabled sessions. To hide both the command and the "Teach auto mode about your environment?" offer, set `"skillOverrides": { "auto-mode-setup": "off" }` in `~/.claude/settings.json`.

To choose the model for the classifier requests Claude Code sends itself, set `CLAUDE_CODE_AUTO_MODE_MODEL` to a full model ID (requires v2.1.302 or later). It does not change the model used by server-side auto mode.

Set `autoMode.classifyAllShell` to `true` to send every Bash and PowerShell command through the classifier, rather than only the shell and network operations that are not already recognized as safe. When the classifier blocks an action, the denial reason is shown in the transcript, the denial toast, and `/permissions`.

### Example configuration

```json
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Organization: Acme Corp. Primary use: software development",
      "Source control: github.com/acme-corp and all repos under it",
      "Cloud provider(s): AWS",
      "Trusted cloud buckets: s3://acme-build-artifacts",
      "Trusted internal domains: *.acme.internal, api.internal.acme.com"
    ],
    "allow": [
      "$defaults",
      "Run npm and node commands",
      "Read and write files in the project directory"
    ],
    "soft_deny": [
      "$defaults",
      "Delete more than 5 files at once",
      "Run commands that access production databases"
    ],
    "hard_deny": ["$defaults", "Never send repository contents to third-party code-review APIs"]
  }
}
```

For tool-pattern hard blocks that run _before_ the classifier and cannot be overridden, use [`permissions.deny`](./permissions.md) in managed settings instead.

## CLI inspection commands

Use these subcommands to inspect and validate your auto mode configuration:

```bash
# Print built-in default rules
claude auto-mode defaults

# Show effective config (your settings where set, defaults otherwise)
claude auto-mode config

# Get AI feedback on your custom rules
claude auto-mode critique

# Restore the default auto-mode configuration (add --yes to skip the prompt)
claude auto-mode reset
```

## Choose the classifier model

Set `CLAUDE_CODE_AUTO_MODE_MODEL` (v2.1.302 or later) to a full model ID to pick the model that runs the client-side auto mode classifier. Without it, classifier requests go to Claude Sonnet 5, or to a model chosen from your session's model and `ANTHROPIC_DEFAULT_SONNET_MODEL`.

```json
{
  "env": {
    "CLAUDE_CODE_AUTO_MODE_MODEL": "claude-sonnet-4-6"
  }
}
```

The variable is ignored in some cases: if you set Claude Opus 5 or later or Sonnet 5.5 or later, or your organization's model policy excludes the model, the default classifier model reviews instead. If your provider cannot serve the model, classifier checks fail and Claude Code denies each action it checks. To verify which model ran, start a session with `claude --permission-mode auto --debug-file classifier-debug.log` and search the log for `classifier_request_started`.

## Availability

| Requirement            | Detail                                                                                                                                                                                                                                                                                                                                                                             |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Plans**              | All plans (Pro, Max, Team, Enterprise, and the Anthropic API). On Team and Enterprise, auto mode is available by default and an admin can turn it off. From v2.1.283 it is the built-in starting permission mode for interactive terminal and VS Code sessions on every plan; before that, only on Pro, Max, and Team.                                                             |
| **Models**             | Claude Opus 4.6 or later, Sonnet 4.6 or later, Haiku 5.5, or a Fable model. The same models work on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, and signed-in Claude apps gateway sessions, where Opus 4.6 and Sonnet 4.6 need v2.1.328 or later and Haiku 5.5 needs v2.1.293 or later.                                                                         |
| **Providers**          | Available by default on the Anthropic API, Claude Platform on AWS, Amazon Bedrock, Google Cloud's Agent Platform, and Microsoft Foundry. From v2.1.207 no opt-in is required; in v2.1.158 through v2.1.206, Bedrock, Agent Platform, and Foundry needed `CLAUDE_CODE_ENABLE_AUTO_MODE=1`. The variable is still accepted for compatibility but has no effect from v2.1.207 onward. |
| **Not available**      | Sonnet 4.5, Opus 4.5, Haiku 4.5, and Claude 3 models on any provider                                                                                                                                                                                                                                                                                                                   |
| **Enterprise opt-out** | Admins can disable with `permissions.disableAutoMode` set to `"disable"` in managed settings                                                                                                                                                                                                                                                                                       |

### Keep auto mode working after February 16, 2027

Where server-side review is available, the server checks most auto mode actions as part of the session's own model requests. Claude Code's separate classifier requests are the fallback, and that fallback is being phased out. Before February 16, 2027:

1. Update every Claude Code install to v2.1.345 or later.
2. If you use an LLM gateway or proxy, have it pass the `anthropic-beta` header, the `safeguards` request field, and the `safeguard_results` response field through unchanged.
3. Remove `CLAUDE_CODE_AUTO_MODE_SERVER=0` if you set it. From that date, Claude Code ignores the `0` outside cloud sessions.

Then restart Claude Code and check that `/status` shows **Auto mode server** as **Enabled**. Sessions without server-side review can show a permission prompt, or deny the action, where auto mode would have checked it. See [Auto mode classifier request charges](https://code.claude.com/docs/en/auto-mode-classifier-billing) for the details.

## Caveats

- **Token usage:** On **Pro, Max, and Team** plans, the classifier calls auto mode makes do **not** count toward your usage limits. On **Enterprise** plans and on accounts that use the Claude API, Claude Platform on AWS, Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry, classifier calls count toward token usage, adding some cost and latency on shell and network operations. Reads and working-directory edits skip the classifier.
- **Not a hard sandbox:** The classifier uses in-context reasoning. Anthropic recommends using auto mode in **sandboxed environments** to limit potential damage.
- **Not a safety guarantee:** Auto mode reduces prompts but does not replace review on sensitive operations.
