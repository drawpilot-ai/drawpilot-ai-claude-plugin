# DrawPilot for Claude Code

Draw, check and save [DrawPilot](https://drawpilot.ai) architecture diagrams from Claude Code, in
your own DrawPilot workspace. Works on every plan; the Free plan connects one assistant at a time.

## Install

```text
/plugin marketplace add drawpilot-ai/drawpilot-ai-claude-plugin
/plugin install drawpilot@drawpilot
```

Then link a workspace. In DrawPilot, Settings → Workspace → Assistants shows the workspace's MCP
address (`https://drawpilot.ai/mcp/<code>`). In your project folder run:

```text
/drawpilot:workspace <address>
```

To use one workspace in every folder that has no link of its own, run it once with `--default`:

```text
/drawpilot:workspace --default <address>
```

Restart Claude Code, approve the drawpilot server when asked, then run /mcp to sign in.

**Turn on updates** (once): `/plugin`, Marketplaces, drawpilot, Enable auto-update. Claude Code
does not update plugins from this marketplace by itself until you do. Without it, update by hand
with `/plugin marketplace update drawpilot`.

You get:
- the DrawPilot tools, once a workspace is linked;
- a skill that knows the diagram language and your workspace's diagram types;
- `/drawpilot:new`, `/drawpilot:check`, `/drawpilot:open`, `/drawpilot:types` and `/drawpilot:workspace`.

## Claude Desktop

**In the Code tab**, add the plugin the same way as in Claude Code: open the **+** menu, then
Plugins, add the marketplace `drawpilot-ai/drawpilot-ai-claude-plugin` (GitHub) and install
drawpilot. Link a workspace with `/drawpilot:workspace <address>`. It shares its plugins and settings with Claude Code on the same computer.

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

- **One folder:** `/drawpilot:workspace <address>` (project scope, saved in the folder's `.mcp.json`).
- **Every folder:** `/drawpilot:workspace --default <address>` (user scope). A folder's own link
  wins over it.
- **Updating from an earlier version** (which asked for the address when installing): run
  `/drawpilot:workspace --default <address>` once, copying the address from Settings → Workspace →
  Assistants in DrawPilot.

After linking, restart Claude Code, approve the drawpilot server when asked, then run /mcp to sign in.

## About this repository

This repository is published from DrawPilot's own source after each release. Changes made here
are overwritten. Questions and problems: https://drawpilot.ai.
