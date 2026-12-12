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

Then run `/mcp`, choose the drawpilot server and sign in with your DrawPilot account. One address,
`https://drawpilot.ai/mcp`, covers all your workspaces.

**Turn on updates** (once): `/plugin`, Marketplaces, drawpilot, Enable auto-update. Claude Code
does not update plugins from this marketplace by itself until you do. Without it, update by hand
with `/plugin marketplace update drawpilot`.

You get:
- the DrawPilot tools, once you have signed in;
- a skill that knows the diagram language and your workspace's diagram types;
- `/drawpilot:new`, `/drawpilot:check`, `/drawpilot:open` and `/drawpilot:types`.

## Claude Desktop

**In the Code tab**, add the plugin the same way as in Claude Code: open the **+** menu, then
Plugins, add the marketplace `drawpilot-ai/drawpilot-ai-claude-plugin` (GitHub) and install
drawpilot, then run `/mcp` to sign in. It shares its plugins and settings with Claude Code on the same computer.

**In a chat**, connect DrawPilot as a connector: Settings → Connectors, add a custom connector with
the address `https://drawpilot.ai/mcp` (it is also shown under Settings → Assistants in DrawPilot). That gives the DrawPilot tools, and the server sends the diagram language with them. Uploading this repository as a zip also works, but an uploaded plugin does not update: upload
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
| `list_workspaces` | The workspaces you can use, with their codes and names. |
| `set_default_workspace` | Make a workspace your default, used when a call names none (when you ask). |
| `list_types`, `get_diagram_type`, `get_component_type` | Read the workspace's diagram types and building blocks. |
| `save_diagram_type`, `save_component_type` | Create or change a diagram type or building block. |
| `save_brand_colours` | Set the workspace's brand colours (Pro, workspace owner). |

## When the server is not connected

- The server shows as needing sign-in: run `/mcp`, choose drawpilot and sign in with your DrawPilot account.
- On the Free plan one assistant is connected at a time: signing in again replaces the other.

## Updates

Each release raises the plugin's version, which is how Claude Code knows there is an update. With
auto-update on, it is installed at the next start; otherwise run
`/plugin marketplace update drawpilot`. To see the version you have: `/plugin`, Installed.

## Which workspace

At the start of a conversation Claude calls `list_workspaces` and shows you your workspaces, the
one it will use and how to change it. The workspace is the one the project names, else your
default. A workspace is a separate context: a team's, or another you keep apart.

- For one conversation: ask for it ("use the Acme workspace"). Claude confirms with "Using <name>
  for this conversation. Say 'make <name> my default' to keep it for new chats."
- For a folder: say so in its `CLAUDE.md`:

```text
Use the DrawPilot workspace <name>
```

- From now on: say "make <name> my default" (Claude calls `set_default_workspace`), or choose it in
  DrawPilot, Your settings → Assistants.

Every result names its workspace.

### Bind a folder to one workspace (Pro)

To make a folder work in one workspace only, whatever else you can reach, use an API token made
for that workspace. Create it in DrawPilot, in the workspace's settings → API tokens (or Your
settings → Assistants, choosing the workspace).
Then, in that folder:

```text
claude mcp add --scope local --transport http drawpilot https://drawpilot.ai/mcp --header "Authorization: Bearer <token>"
```

Or share the setup with the team in the folder's `.mcp.json`, with the token in your environment
(`DRAWPILOT_TOKEN`), never in the file:

```json
{
  "mcpServers": {
    "drawpilot": {
      "type": "http",
      "url": "https://drawpilot.ai/mcp",
      "headers": { "Authorization": "Bearer ${DRAWPILOT_TOKEN}" }
    }
  }
}
```

Never use `--scope project` with the token itself in the command: that writes it into a file you
commit. Then disable the plugin's drawpilot server in that folder (`/mcp`), so the two do not
compete. `list_workspaces` then shows only that workspace. More in
[the workspaces guide](https://drawpilot.ai/docs/workspaces).

## About this repository

This repository is published from DrawPilot's own source after each release. Changes made here
are overwritten. Questions and problems: https://drawpilot.ai.
