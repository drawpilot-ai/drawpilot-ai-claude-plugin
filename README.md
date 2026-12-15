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
drawpilot, then run `/mcp` to sign in. It shares its plugins with Claude Code on the same computer.

**In a chat**, connect DrawPilot as a connector: on Claude's Connectors page, add a custom connector with
the address `https://drawpilot.ai/mcp` (DrawPilot also shows it under Assistants). That gives the DrawPilot tools, and the server sends the diagram language with them. Uploading this repository as a zip also works, but an uploaded plugin does not update: upload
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

1. calls `get_language_guide` for the language, then `get_workspace_guide` for the Solution outline
   type, which returns your rules for that kind of diagram;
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
- **Pro:** no limits, several workspaces, brand colours, icons and more assistants.

See [drawpilot.ai/pricing](https://drawpilot.ai/pricing).

## The tools

| Tool | What it does |
| --- | --- |
| `get_language_guide` | The language guide. Called before drawing. |
| `get_workspace_guide` | Your colours, icons and diagram types, and a type's rules when you name one. |
| `check_diagram` | Compiles source and lists its problems. Saves nothing. |
| `save_diagram` | Saves source as a new version and returns links. |
| `get_diagram`, `list_diagrams` | Read one diagram, or list the workspace's diagrams. |
| `get_diagram_image` | A download link for a saved version as SVG or PNG. |
| `list_workspaces` | The workspaces you can use, with their codes and names. |
| `set_default_workspace` | Make a workspace your default, used when a call names none (when you ask). |
| `list_types`, `get_diagram_type`, `get_component_type` | Read the workspace's diagram types and building blocks. |
| `save_diagram_type`, `save_component_type` | Create or change a diagram type or building block. |
| `save_brand_colours` | Set the workspace's brand colours (Pro, workspace owner). |

## What the plugin sends and fetches

The plugin is text only: skills and a language reference. It contains no program. Claude writes a
file on your computer only when you ask it to save a drawing, and it contacts no other service
than DrawPilot, the one you sign in to.

**Sent to DrawPilot**

- The diagram source and its title, and a note if you give one, when Claude checks or saves a
  diagram. For `/drawpilot:check` that is the whole content of the `.drawpilot` file you name. When you ask
  Claude to draw your repository, Claude reads it and writes the diagram; what is sent is that
  diagram's source, with the names and descriptions Claude put in it, not your files.
- A name to search for, when Claude looks up a saved diagram.
- The name or code of the workspace, on each call.
- Your choice of default workspace, when you ask Claude to change it.
- A diagram type, a building block or brand colours, only when you ask Claude to create or change
  one.

**Fetched from DrawPilot**

- The basic language for diagrams, with `get_language_guide`, before Claude writes source: the
  statements, shapes and colours every DrawPilot diagram is written in, and the order in which to
  use the tools.
- Your own definitions, with `get_workspace_guide`: the diagram types and building blocks you defined in
  your workspace, with your colours and icon names. They are your preferences for how your
  diagrams look and what they contain, and Claude follows them so that a diagram comes out the
  way you set it up. You see and change types and building blocks in DrawPilot under Types, and
  colours and icons in the workspace's settings.
- The list of your workspaces.
- Your saved diagrams, the checker's findings, and links to the drawings; and a drawing itself (PNG
  or SVG) through a link on DrawPilot, when you ask to save it.

The guide comes from the server so that it always matches the version that checks and draws your
diagram. How DrawPilot handles what it stores is in the [privacy policy](https://drawpilot.ai/privacy).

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
- For a project: say so in its project instructions:

```text
Use the DrawPilot workspace <name>
```

- From now on: say "make <name> my default" (Claude calls `set_default_workspace`), or choose it in
  DrawPilot, under Assistants.

Every result names its workspace.

### Keep a project to one workspace (Pro)

With Pro, a project can be kept to one workspace only, whatever else you can reach. How is in
[the workspaces guide](https://drawpilot.ai/docs/workspaces).

## About this repository

This repository is published from DrawPilot's own source after each release. Changes made here
are overwritten, but issues are read: questions and problems go to
[this repository's issues](https://github.com/drawpilot-ai/drawpilot-ai-claude-plugin/issues).

Security problems: `drawpilotai@delperdange.eu`.
