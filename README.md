# DrawPilot for Claude Code

Draw, check and save [DrawPilot](https://drawpilot.ai) architecture diagrams from Claude Code, in
your own DrawPilot workspace. Works on every plan; the Free plan connects one assistant at a time.

## Install

    /plugin marketplace add drawpilot-ai/drawpilot-ai-claude-plugin
    /plugin install drawpilot@drawpilot

When asked for the **DrawPilot workspace address**, paste the MCP address from DrawPilot,
Settings → Assistants (`https://drawpilot.ai/mcp/<code>`). Then run `/mcp` and sign in under
"drawpilot".

**Turn on updates** (once): `/plugin`, Marketplaces, drawpilot, Enable auto-update. Claude Code
does not update plugins from this marketplace by itself until you do. Without it, update by hand
with `/plugin marketplace update drawpilot`.

You get:
- the DrawPilot tools;
- a skill that knows the diagram language and your workspace's diagram types;
- `/drawpilot:new`, `/drawpilot:check`, `/drawpilot:open` and `/drawpilot:types`.

## Claude Desktop

**In the Code tab**, add the plugin the same way as in Claude Code: open the **+** menu, then
Plugins, add the marketplace `drawpilot-ai/drawpilot-ai-claude-plugin` (GitHub) and install
drawpilot. Paste the workspace address when asked, and turn on auto-update for the marketplace as
above. It shares its plugins and settings with Claude Code on the same computer.

**In a chat**, connect DrawPilot as a connector: Settings → Connectors, add a custom connector with
the workspace address. That gives the DrawPilot tools; the server sends the diagram language with
them. Uploading this repository as a zip also works, but an uploaded plugin does not update: upload
the new zip again for each release.

## Updates

Each release raises the plugin's version, which is how Claude Code knows there is an update. With
auto-update on, it is installed at the next start; otherwise run
`/plugin marketplace update drawpilot`. To see the version you have: `/plugin`, Installed.

## Another workspace

- **Switch:** `/plugin configure drawpilot`, paste the other workspace's address,
  `/reload-plugins`, then `/mcp` to sign in again.
- **Use two at once,** for example a team workspace in one project:

      claude mcp add --transport http --scope project drawpilot-acme https://drawpilot.ai/mcp/<code>

## About this repository

This repository is published from DrawPilot's own source after each release. Changes made here
are overwritten. Questions and problems: https://drawpilot.ai.
