# DrawPilot for Claude Code

Draw, check and save [DrawPilot](https://drawpilot.ai) architecture diagrams from Claude Code, in
your own DrawPilot workspace. Works on every plan; the Free plan connects one assistant at a time.

## Install

```text
/plugin marketplace add drawpilot-ai/drawpilot-ai-claude-plugin
/plugin install drawpilot@drawpilot
```

Then set your workspace. In DrawPilot, Settings → Workspace → Assistants shows the workspace's MCP
address (`https://drawpilot.ai/mcp/<code>`). Paste it into the plugin's setting:

```text
/plugin configure drawpilot@drawpilot
```

(or `/plugin`, the drawpilot plugin, Configure options). Restart Claude Code, then run /mcp to sign
in. Until the address is set, /mcp shows the plugin's server with "URL is unset or invalid".

Teammates who work in the same workspace paste the same address, and each signs in with their own
account.

**Turn on updates** (once): `/plugin`, Marketplaces, drawpilot, Enable auto-update. Claude Code
does not update plugins from this marketplace by itself until you do. Without it, update by hand
with `/plugin marketplace update drawpilot`.

You get:
- the DrawPilot tools, once the address is set;
- a skill that knows the diagram language and your workspace's diagram types;
- `/drawpilot:new`, `/drawpilot:check`, `/drawpilot:open`, `/drawpilot:types` and `/drawpilot:workspace`.

## Claude Desktop

**In the Code tab**, add the plugin the same way as in Claude Code: open the **+** menu, then
Plugins, add the marketplace `drawpilot-ai/drawpilot-ai-claude-plugin` (GitHub) and install
drawpilot, then set the address with `/plugin configure drawpilot@drawpilot`. It shares its plugins and settings with Claude Code on the same computer.

**In a chat**, connect DrawPilot as a connector: Settings → Connectors, add a custom connector with
the workspace address (Settings → Workspace → Assistants in DrawPilot). That gives the DrawPilot tools; the server sends the diagram language with
them. Uploading this repository as a zip also works, but an uploaded plugin does not update: upload
the new zip again for each release.

## Updates

Each release raises the plugin's version, which is how Claude Code knows there is an update. With
auto-update on, it is installed at the next start; otherwise run
`/plugin marketplace update drawpilot`. To see the version you have: `/plugin`, Installed.

## Which workspace

An assistant works in exactly one workspace, the one whose address you give it. A workspace is a
separate context: a team's, your personal one, or another you keep apart.

- **Every folder:** the address in the plugin's setting (`/plugin configure drawpilot@drawpilot`).
- **One folder, for you only:** run `/drawpilot:workspace <address>` in that folder. It adds a
  local `drawpilot` server and blocks the plugin's own server there, in
  `.claude/settings.local.json`; nothing is meant to be committed. `/drawpilot:workspace --remove`
  puts the folder back on the setting.

After changing either, restart Claude Code, then run /mcp to sign in.

## About this repository

This repository is published from DrawPilot's own source after each release. Changes made here
are overwritten. Questions and problems: https://drawpilot.ai.
