---
sidebar_position: 11
sidebar_label: Plugins
description: Plugins are installable packages that bundle multiple skills, agents, hooks, and tool integrations into versioned shareable units for Claude Code.
keywords:
  [
    Claude Code plugins,
    plugin marketplace,
    installable extensions,
    skills bundle,
    agent integrations,
    versioned packages,
    community plugins,
  ]
---

# Plugins

Plugins are installable packages that extend Claude Code with additional skills, agents, hooks, and tool integrations. Where a skill is a single reusable prompt you keep in your project, a plugin bundles multiple components together into a versioned, shareable unit that can be discovered and installed from a marketplace.

## Plugins vs. skills vs. standalone config

All three mechanisms add capabilities to Claude Code, but they serve different scopes:

|                     | Standalone (`.claude/`)                   | Skills                    | Plugins                                     |
| ------------------- | ----------------------------------------- | ------------------------- | ------------------------------------------- |
| Skill command names | `/skill-name`                             | `/skill-name`             | `/plugin-name:skill-name`                   |
| Scope               | One project                               | One project               | Any project                                 |
| Distribution        | Manual copy                               | Manual copy               | Marketplace install                         |
| Versioning          | Not tracked                               | Not tracked               | Semantic versioning                         |
| Best for            | Personal experiments, project conventions | Reusable prompt templates | Shared team tooling, community distribution |

Use standalone config and skills for things that are specific to a project or your own workflow. Use plugins when you want to share capabilities across projects, distribute to your team, or publish to the community.

## Installing plugins

Plugins are installed via the `/plugin` command. The official Anthropic marketplace is available by default.

```bash
# Install a plugin from the official marketplace
/plugin install skill-creator@claude-plugins-official

# Browse available plugins interactively
/plugin
```

By default plugins install at user scope (available in all your projects). You can also install at project scope so the plugin is tracked in version control and shared with your team:

```bash
/plugin install formatter@claude-plugins-official --scope project
```

Since v2.1.339, typing `/plugin install <name>@<marketplace>` yourself (or picking the plugin from the command's suggestion list) installs at user scope without a confirmation step.

### Installing from a git address

In a terminal session (v2.1.337+), you can install a plugin straight from its repository with a GitHub `owner/repo`, an `https://` clone URL, or a `git@` address:

```text
/plugin install your-org/deploy-helper
```

There is no confirmation step, so read the plugin's source before you install it. A repository with one plugin installs at user scope; with several, Claude Code lists their names so you can pick one with `/plugin install <plugin>@<marketplace>`.

### Managing installed plugins

```bash
/plugin uninstall plugin-name@marketplace
/plugin enable plugin-name@marketplace
/plugin disable plugin-name@marketplace
/plugin update plugin-name@marketplace
```

To show an installed plugin's `userConfig` options and which are set, or to save values piped in on stdin, run `claude plugin configure plugin-name@marketplace` from your shell (requires v2.1.285 or later; it takes only the qualified `name@marketplace` form).

### Adding more marketplaces

The official Anthropic marketplace comes pre-configured. You can add others, including private or self-hosted ones:

```bash
# GitHub repository
/plugin marketplace add your-org/your-plugins

# Git URL (GitLab, Bitbucket, etc.)
/plugin marketplace add https://gitlab.com/company/plugins.git

# Local path (useful during development)
/plugin marketplace add ./my-local-marketplace
```

## Types of plugins

### Language intelligence (LSP)

LSP plugins connect Claude Code to a language server, giving it real-time access to type information, go-to-definition, find-references, and live diagnostics for a specific language. Available for C/C++, C#, Go, Java, Kotlin, Lua, PHP, Python, Rust, Swift, and TypeScript.

These require the corresponding language server binary to be installed separately on your system.

### External service integrations (MCP)

Integration plugins connect Claude Code to external tools and services via the Model Context Protocol. Claude can then call those services directly as tools during a session.

Available integrations include:

- **Source control:** GitHub, GitLab
- **Project management:** Atlassian (Jira + Confluence), Asana, Linear, Notion
- **Design:** Figma
- **Infrastructure:** Vercel, Firebase, Supabase
- **Communication:** Slack
- **Monitoring:** Sentry

### Development workflow plugins

Workflow plugins bundle agents, skills, and hooks for specific development tasks. Examples from the official marketplace:

- `commit-commands`: Git commit workflow skills
- `pr-review-toolkit`: Pull request review agents
- `plugin-dev`: Toolkit for building your own plugins
- `skill-creator`: Create, refine, and benchmark new skills (see also [GitHub Repos](../resources/github-repos))

### Output style plugins

Output style plugins adjust how Claude formats and presents its responses. For example, `explanatory-output-style` adds educational context to responses, and `learning-output-style` turns interactions into a more guided learning experience.

## What a plugin contains

A plugin is a directory with a `plugin.json` manifest inside a `.claude-plugin/` folder. Beyond the manifest, it can include any combination of:

- **Skills** (`skills/`): Prompt templates Claude loads when invoked. (The legacy `commands/` directory holds flat Markdown skills; use `skills/` for new plugins.)
- **Agents** (`agents/`): Subagent definitions with specialized roles and preloaded skills
- **Hooks** (`hooks/hooks.json`): Event handlers that run on Claude Code lifecycle events (tool use, session start/end, etc.)
- **MCP server config** (`.mcp.json`): External service connections that start automatically when the plugin is enabled
- **LSP server config** (`.lsp.json`): Language server connections for code intelligence
- **Background monitors** (`monitors/monitors.json`): Commands that run in the background and stream output to Claude as notifications
- **Executables** (`bin/`): Binaries added to the Bash tool's `PATH` while the plugin is enabled
- **Default settings** (`settings.json`): Configuration applied when the plugin is enabled. The `agent` key is deprecated as of v2.1.323 (it still applies but warns at startup and in `claude plugin validate`), and the `subagentStatusLine` key was removed

A minimal plugin needs only the manifest. You add components based on what the plugin should do.

**Important:** Do not put `commands/`, `agents/`, `skills/`, or `hooks/` inside the `.claude-plugin/` directory. Only `plugin.json` goes inside `.claude-plugin/`. All other directories must be at the plugin root level.

Plugin components reference their own bundled files and scripts through environment variables rather than hardcoded paths: `${CLAUDE_PLUGIN_ROOT}` is the absolute path to the plugin's installation directory (for example `"command": "${CLAUDE_PLUGIN_ROOT}/scripts/format.sh"`), and `${CLAUDE_PLUGIN_DATA}` is a persistent per-plugin data directory that survives updates.

### Publishing a marketplace

To distribute plugins, a marketplace repository needs a `.claude-plugin/marketplace.json` at its root listing the plugins it offers:

```json
{
  "name": "your-marketplace-name",
  "owner": {"name": "Your Name"},
  "plugins": [{"name": "plugin-name", "source": "./plugins/plugin-name"}]
}
```

Each entry's `source` can be a relative path or a remote source (GitHub repo, git URL, npm package, or archive). Others add your marketplace with `/plugin marketplace add <org>/<repo>`.

## Recommended plugins for AI coding

These are the most practical plugins from the official marketplace for day-to-day AI-assisted development. Install at user scope unless your whole team should share the same setup.

### Code quality and review

**[`code-review`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review)**

Adds review agents and skills that analyse code for bugs, security issues, and style problems. A good complement to the built-in review skills if you want more opinionated or structured output.

```bash
/plugin install code-review@claude-plugins-official
```

**[`code-simplifier`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-simplifier)**

Identifies over-engineered code and suggests simpler alternatives. Useful after an AI coding session where Claude may have written more code than necessary to solve the problem.

```bash
/plugin install code-simplifier@claude-plugins-official
```

**[`security-guidance`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance)**

Adds security-focused agents that check for common vulnerabilities (injection, auth issues, secrets in code) and explain how to fix them. Worth installing on any project that handles user data or external input.

```bash
/plugin install security-guidance@claude-plugins-official
```

**[`pr-review-toolkit`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pr-review-toolkit)**

Bundles pull request review agents that summarise diffs, flag regressions, and generate review comments in a structured format. Useful if you use Claude Code to assist with code reviews.

```bash
/plugin install pr-review-toolkit@claude-plugins-official
```

### Git workflow

**[`commit-commands`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/commit-commands)**

Adds skills for writing commit messages, checking staged diffs before committing, and enforcing commit conventions. Reduces the back-and-forth of asking Claude to write a commit message manually each time.

```bash
/plugin install commit-commands@claude-plugins-official
```

**[`hookify`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/hookify)**

Connects Claude Code to Git hooks so you can trigger skills or agents automatically on pre-commit, post-commit, or push events. For example, run a security check before every commit without invoking it manually.

```bash
/plugin install hookify@claude-plugins-official
```

### Language intelligence

Install the LSP plugin for your primary language. Each one connects Claude Code to the language's official language server, giving it access to real-time diagnostics, type information, and cross-file references.

| Language                | Plugin                                                                                                           | Language server                                                                                        |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| TypeScript / JavaScript | [`typescript-lsp`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/typescript-lsp)       | [typescript-language-server](https://github.com/typescript-language-server/typescript-language-server) |
| Python                  | [`pyright-lsp`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pyright-lsp)             | [Pyright](https://github.com/microsoft/pyright)                                                        |
| Go                      | [`gopls-lsp`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/gopls-lsp)                 | [gopls](https://pkg.go.dev/golang.org/x/tools/gopls)                                                   |
| Rust                    | [`rust-analyzer-lsp`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/rust-analyzer-lsp) | [rust-analyzer](https://rust-analyzer.github.io/)                                                      |
| C#                      | [`csharp-lsp`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/csharp-lsp)               | [csharp-language-server](https://github.com/razzmatazz/csharp-language-server)                         |

```bash
/plugin install typescript-lsp@claude-plugins-official
/plugin install pyright-lsp@claude-plugins-official
/plugin install gopls-lsp@claude-plugins-official
/plugin install rust-analyzer-lsp@claude-plugins-official
/plugin install csharp-lsp@claude-plugins-official
```

Each LSP plugin requires the corresponding language server binary to be installed on your system first. Check the plugin README for setup instructions.

### Feature development

**[`feature-dev`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/feature-dev)**

A workflow plugin for structured feature development. Provides agents that help plan, scaffold, implement, and verify a feature end-to-end rather than handling each step ad hoc.

```bash
/plugin install feature-dev@claude-plugins-official
```

**[`ralph-loop`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop)**

Implements an iterative development loop where Claude proposes a solution, evaluates it, and refines it autonomously before presenting the result. Based on the [Ralph Wiggum Loop](https://ghuntley.com/ralph/) pattern for reducing back-and-forth on complex tasks.

```bash
/plugin install ralph-loop@claude-plugins-official
```

### External service integrations

**[`github`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/github)** / **[`gitlab`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/gitlab)**

Let Claude Code interact with your repository directly: read issues, create pull requests, post comments, trigger workflows. Install whichever matches your source control host.

```bash
/plugin install github@claude-plugins-official
/plugin install gitlab@claude-plugins-official
```

**[`playwright`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/playwright)**

Adds browser automation tools so Claude can write, run, and debug end-to-end tests using Playwright. Useful if you want Claude to verify UI behaviour as part of a feature implementation.

```bash
/plugin install playwright@claude-plugins-official
```

**[`linear`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/linear)** / **[`supabase`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/supabase)** / **[`firebase`](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/firebase)**

Service-specific integrations for teams already using these platforms. Linear lets Claude read and update issues; Supabase and Firebase give Claude access to your backend services during development.

```bash
/plugin install linear@claude-plugins-official
/plugin install supabase@claude-plugins-official
/plugin install firebase@claude-plugins-official
```

### Skill management

**[`skill-creator`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator)**

Helps you build and evaluate new skills. Useful once you outgrow the ready-to-use skills and want to create project-specific or team-specific ones. See also the [GitHub Repos](../resources/github-repos) page for the source.

```bash
/plugin install skill-creator@claude-plugins-official
```

## Creating a plugin

Use the `claude plugin init` command to scaffold a new plugin in your skills directory:

```bash
claude plugin init my-tool
```

This creates `~/.claude/skills/my-tool/` with a `.claude-plugin/plugin.json` manifest and a starter `SKILL.md`. The plugin loads automatically on the next session with no marketplace or install step required.

You can also test a plugin directory locally without installing it:

```bash
claude --plugin-dir ./my-plugin
```

The `--plugin-dir` flag also accepts a `.zip` archive of the plugin directory (requires Claude Code v2.1.128 or later):

```bash
claude --plugin-dir ./my-plugin.zip
```

To load a plugin from a hosted `.zip` URL (for example, a CI build artifact), use `--plugin-url`:

```bash
claude --plugin-url https://example.com/my-plugin.zip
```

Before submitting a plugin, validate it by pointing the validator at the plugin (or marketplace) directory. Add `--strict` to treat warnings as errors:

```bash
claude plugin validate ./my-plugin
```

This checks `plugin.json` / `marketplace.json` JSON syntax, duplicate plugin names, and source paths.

To declare the Claude Code versions a plugin works on, add an `engines` field with a semver range to `plugin.json`, such as `"engines": { "claude-code": ">=2.1.400" }` (v2.1.323+). Omit `engines` if the plugin must load on v2.0.15 through v2.1.75, which reject the field.

The [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) repository on GitHub is the best reference for structure and conventions. The internal plugins developed by Anthropic follow the same specification that community plugins use.

To offer a plugin to everyone, submit it to [Anthropic's directory](https://claude.ai/directory) through the developer portal at [claude.ai/directory/manage](https://claude.ai/directory/manage). Submitting requires a paid claude.ai plan, and on Team and Enterprise a role that can submit, such as Owner. If your organization isn't verified, the directory refuses plugins that include certain components, such as a hook or a local MCP server. To find problems that would get a submission refused, run the directory checks first (v2.1.305 or later):

```bash
claude plugin validate ./my-plugin --profile directory --strict
```

The official marketplace (`claude-plugins-official`) doesn't take submissions through the portal. See [Submit to Anthropic's directory](https://code.claude.com/docs/en/plugins/publish#submit-to-anthropics-directory) for the full process.

:::warning
The community marketplace (`claude-community`, from `anthropics/claude-plugins-community`) is deprecated, and plugins you installed from it may stop loading. If you sign in with a claude.ai account, add the plugin at [claude.ai/plugins](https://claude.ai/plugins), restart Claude Code, and check that `claude plugin list` shows `<plugin>@synced`. Then run `claude plugin disable <plugin>@claude-community`. Otherwise, look for the plugin in the official marketplace or its author's own marketplace.
:::
