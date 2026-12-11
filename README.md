# DrawPilot for Claude Code

[DrawPilot](https://drawpilot.ai) makes architecture diagrams in your own style, drawn by your AI
assistant.

- **Define once how you draw:** your diagram types, building blocks and brand colours. DrawPilot
  turns that into instructions your assistant follows, so every diagram looks the way your
  organisation draws.
- **From text to diagram:** paste a solution description (the applications, and what connects to
  what) and get the architecture diagram.
- **The context stays with it:** every diagram, and every connection on it, keeps the reason it
  exists.
- **Your assistant can set it up for you:** ask it to create the diagram types, building blocks
  and brand colours from a description of your notation or your style guide.

This plugin gives Claude Code and Claude Desktop the DrawPilot tools and a skill that knows the
diagram language.

More: [drawpilot.ai](https://drawpilot.ai),
[DrawPilot for enterprise architects](https://drawpilot.ai/enterprise-architecture) and the
[language guide](https://drawpilot.ai/docs). It works on every plan; see [Plans](#plans).

<!-- SCREENSHOT: plugin installed in Claude Code (docs/screenshots/01-plugin.png) -->

## Install and connect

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

## Example: from solution description to diagram

A fictitious bank wants its SEPA Instant payment flow drawn. In a workspace with a *Solution
outline* diagram type (layers Channels, Integration, Core systems and External parties), you paste
the solution description. (The Solution outline example has 11 building blocks, so it needs Pro; on
Free, set up a type of your own or use the C4 examples below.)

```text
Solution description: Instant payments (SEPA Instant)

Customers send an instant payment from Mobile Banking or Online Banking,
confirmed with strong authentication at the Identity Provider.
Both channels call the Payments API on the API Gateway.
Before the customer confirms, Verification of Payee checks the
beneficiary's name against the IBAN with the receiving bank.
The Payment Hub orchestrates the payment, synchronously, within the
10-second limit:
 - Fraud Detection scores it in real time;
 - Core Banking checks the balance and reserves the funds;
 - the Payment Hub sends it to the Clearing (CSM) and books it once
   the CSM confirms.
Sanctions Screening checks the customer base once a day, not each
payment, as the Instant Payments Regulation allows.
The Payment Hub publishes "Payment executed" on the Event Bus:
 - Notifications tells the customer;
 - the General Ledger books it;
 - the Data Platform feeds AML monitoring and reporting, asynchronously,
   because nothing may slow the payment down.
```

<!-- SCREENSHOT: the solution description pasted into Claude Code with the request "Draw this as a solution outline" (docs/screenshots/02-pasted-text.png) -->

You ask: *Draw this as a solution outline.* Claude then:

1. calls `get_instructions` for the Solution outline type, which returns the language guide and
   your rules for that kind of diagram;
2. places every system in its layer and writes the diagram, with a reason for each connection;
3. calls `check_diagram` until there are no problems;
4. calls `save_diagram` and gives you the link.

<!-- SCREENSHOT: the result in Claude Code, with the tool calls and the link (docs/screenshots/03-result.png) -->

The result is a diagram in your notation. The boxes are where Claude placed them, by meaning;
DrawPilot only routed the lines. The context is part of it: for example, the line from the Payment
Hub to the Clearing (CSM) says "The CSM confirms within seconds; only then is the payment booked",
and Sanctions Screening says it screens the customer base once a day rather than each payment.

<!-- SCREENSHOT: the instant-payments diagram in DrawPilot, with its context (docs/screenshots/04-diagram.png) -->

### The same text as C4

The example types in DrawPilot include C4's `c4-context` and `c4-container` (copy them into your
workspace with Types → Start from an example, then change them as you like). Ask *Make a C4 container diagram of
this* and the same solution description is drawn as containers, people and external systems. The
C4 model is by Simon Brown ([c4model.com](https://c4model.com)).

## Why not Mermaid or PlantUML?

They are fine for a sequence or a class diagram. For architecture they get in the way.

| | Mermaid, PlantUML | DrawPilot |
| --- | --- | --- |
| Who places the boxes | A layout algorithm decides where each box goes, so your channels and back ends end up wherever it likes. | Your assistant puts each box where you would put it (channels at the top, core systems in the middle, partners at the side). DrawPilot draws the lines between them. |
| Notation | A generic notation, styled per diagram. | Your building blocks and brand colours, defined once. |
| Context | A label at most; no reason behind a line. | Context on every element, shown in a legend on export. |

## Plans

- **Free:** 1 workspace, 3 diagram types, 10 building blocks, 25 diagrams, 1 assistant.
- **Pro:** no limits, several workspaces, brand colours, icons, API tokens and more assistants.

See [drawpilot.ai/pricing](https://drawpilot.ai/pricing).

## The tools

| Tool | What it does |
| --- | --- |
| `get_instructions` | The language guide, and your diagram type's rules when you name one. Called before drawing. |
| `check_diagram` | Compiles source and lists its problems. Saves nothing. |
| `save_diagram` | Saves source as a new version and returns links. |
| `get_diagram`, `list_diagrams` | Read one diagram, or list the workspace's diagrams. |
| `get_diagram_image` | A download link for a saved version as SVG or PNG. |
| `list_types`, `get_diagram_type`, `get_component_type` | Read the workspace's diagram types and building blocks. |
| `save_diagram_type`, `save_component_type` | Create or change a diagram type or building block. |
| `save_brand_colours` | Set the workspace's brand colours (Pro, workspace owner). |

## When the server is not connected

- `/mcp` shows the drawpilot server with "URL is unset or invalid": the workspace address is not
  set yet. Run `/plugin configure drawpilot@drawpilot` and paste it (DrawPilot, Settings →
  Workspace → Assistants).
- The server shows as needing sign-in: choose it in `/mcp` and sign in with your DrawPilot account.
- After changing the address, restart Claude Code, then run `/mcp` again.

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
