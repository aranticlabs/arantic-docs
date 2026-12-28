---
sidebar_position: 14
sidebar_label: Debugging
description: Troubleshoot Claude Code issues using /doctor diagnostics, background terminal tasks, screenshots, and MCP server connection checks.
keywords:
  [
    Claude Code debugging,
    /doctor,
    diagnostics,
    troubleshooting,
    MCP connections,
    environment tips,
    Claude Code issues,
    debug mode,
  ]
---

# Debugging

When things are not working as expected:

- **Run `/doctor`** for diagnostics. It checks your installation, configuration, and common issues.
- **Use background terminal tasks** for processes that produce logs (dev servers, watchers). This gives Claude better visibility into what is happening.
- **Provide screenshots** when debugging visual issues. Claude Code can read images.
- **Check `/mcp`** to verify MCP server connections if external tools are not responding.

## Environment tips

- **Use a standalone terminal** (iTerm2, Alacritty, Windows Terminal) rather than your IDE's built-in terminal. IDE terminals can cause stability issues with long-running sessions.
- **Enable the status line** to monitor context usage, active model, and session cost at a glance.
- **Use `/fast` mode** for quick, straightforward tasks. It keeps the same model quality at a higher cost per token, and on subscription plans it bills to usage credits only. On the Anthropic API it works on Fable 5.2, Opus 5.5, and Opus 5, but isn't generally available for Opus 5.6: with fast mode on, new sessions that would default to Opus 5.6 start on Opus 5.5 instead, and if you select Opus 5.6 it runs at standard speed even though `/fast` shows **ON**. Run `/model claude-opus-5-5` to return to fast mode. Fast mode for Opus 4.8 was removed on November 30, 2026, and the API rejects those requests.
