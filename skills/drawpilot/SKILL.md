---
name: drawpilot
description: Draw, change, check and explain DrawPilot architecture diagrams (.ga source), including diagrams of the workspace's own diagram types (integration landscape, application detail …) and the types themselves. Use when the user asks for an architecture or system diagram, a diagram of a particular kind, mentions DrawPilot, or works on a .ga file.
---

# DrawPilot

DrawPilot draws architecture diagrams from short `.ga` source. The author places every box on a
grid by coordinates. DrawPilot routes the connections and keeps the diagrams in the user's
workspace, with a web editor, SVG and PNG.

## Workflow

1. Call `get_instructions` once per conversation before writing source. It returns the current
   language guide from the server you are connected to, and lists the workspace's diagram types.
2. **A diagram of a particular kind.** When the user asks for one (an integration landscape, an
   application detail …) or names a diagram type, call `get_instructions` with `type` (names come
   from `list_types` or from the list in step 1). You get what the type is for, its arrangement and
   starting groups, every building block with its look, its explanation and where it may go, which
   blocks connect with which lines, which blocks must explain themselves, and the starting snippet.
   Start from that snippet, keep its first line `type <name>`, and use only the type's building
   blocks by their names. If no type fits, draw without one and say so.
3. Write the source. Plan the grid first: rows for layers, columns for flow, zones around what
   belongs together. Read [the language reference](reference/language.md) when unsure.
   Boxes may carry an `icon=` and `tags=`: take icon names only from the `get_instructions`
   result (Pro; never invent one), and tags on every plan.
4. **Explain the diagram.** Add a `context "…"` line saying what the diagram shows and why, and
   `context="…"` on the boxes and connections whose choice is not obvious (why this integration is
   asynchronous, why this system owns that data). A diagram type or building block may require it:
   the guide from step 2 says which, and `check_diagram` warns when it is missing.
5. Call `check_diagram` and fix every error. Warnings are worth fixing (a type's rules show up as
   warnings); info is optional. [Diagnostics](reference/diagnostics.md) explains each code.
6. Save with `save_diagram`:
   - a new diagram: pass a `title`;
   - a change to a saved diagram: call `get_diagram` first, then pass its `diagram_id` and its
     `revision` as `based_on`. If the diagram changed in the meantime, nothing is saved and you
     get the current source: merge your change into it and save again. Keep its `type` line.
7. Give the user the links from the result: the editor, SVG and PNG. Do not paste SVG. You cannot
   open the links yourself; they open for the signed-in user.
8. To save the drawing to a file, call `get_diagram_image` (`format` `svg` or `png`) and run the
   `command` it returns with Bash straight away: it downloads the file to `filename`, and the link
   expires after a few minutes.

## Tools

| Tool | Use it to |
|---|---|
| `get_instructions` | read the language guide; with `type`, everything for one diagram type |
| `list_types` | list the workspace's diagram types and building blocks |
| `check_diagram` | check source without saving anything |
| `list_diagrams` | find saved diagrams by name |
| `get_diagram` | fetch a saved diagram's source and revision |
| `get_diagram_image` | get a short-lived download link and `curl` command for a saved version's SVG or PNG |
| `save_diagram` | create a diagram, or save a new version of one |
| `get_diagram_type`, `save_diagram_type` | read or change a diagram type (only when the user asks to) |
| `get_component_type`, `save_component_type` | read or change a building block (only when the user asks to) |
| `save_brand_colours` | set the workspace's brand colours: a preview first, then the save with its `based_on` (only when the user asks to; owner on Pro) |

## Diagram types and building blocks

A workspace defines its own diagram language. A **building block** is a box, a group or a line
with one look and an explanation. A **diagram type** says which building blocks it uses, where each
may go, what may connect to what with which lines, which blocks must explain themselves, and the
groups a new diagram starts with. A diagram follows a type through its `type <name>` line.

Change types only when the user asks for it. To change one, read it with `get_diagram_type` or
`get_component_type`, edit the fields, and save it back with its `version`: a save replaces every
field and becomes a new version. A building block's kind (box, group or line) is fixed once it
exists. The user can see what the assistant gets for a diagram type in DrawPilot, Types, "What the
assistant gets", or with `/drawpilot:types`.

## Reference

- [Language](reference/language.md): every statement, shape, colour and option.
- [Geometry](reference/geometry.md): how grid coordinates become boxes.
- [Routing](reference/routing.md): how connections are routed and where ports go.
- [Rendering](reference/rendering.md): what the drawing looks like.
- [Diagnostics](reference/diagnostics.md): every error, warning and info.

Examples of good source:
- [Minimal](examples/minimal.md)
- [Order integration](examples/order-integration.md)
- [Event platform](examples/event-platform.md)

## When the DrawPilot server is not connected

If the DrawPilot tools are missing or fail with an authentication error, you can still write and
explain `.ga` source from the reference above. Tell the user how to connect:

- Run `/mcp` and sign in to DrawPilot under its drawpilot server.
- If `/mcp` shows the plugin's server failing with "URL is unset or invalid", the plugin setting
  is empty. Ask the user to copy the workspace's MCP address from DrawPilot,
  Settings → Workspace → Assistants (it looks like `https://drawpilot.ai/mcp/<code>`), and paste
  it into the plugin's setting: `/plugin configure drawpilot@drawpilot`, or the plugin's Configure options in `/plugin`. Then
  restart Claude Code and run `/mcp` to sign in.
- To use another workspace in one folder, for this user only: `/drawpilot:workspace <address>` in
  that folder, then restart Claude Code and run `/mcp` to sign in.
- If a tool says a Free plan limit is reached (diagram types, building blocks, diagrams): tell
  the user; DrawPilot Pro has no limits. Editing what exists always works.
- If the tools stopped working after the user connected another assistant: the Free plan connects
  one assistant at a time. Run `/mcp` and sign in again, or keep both with Pro.

## Which workspace

An assistant works in exactly one workspace: the one whose address is in the plugin's setting,
unless the user linked this folder to another with `/drawpilot:workspace <address>` (for that
user only; `/drawpilot:workspace --remove` puts the folder back on the setting). There is no tool
to list or switch workspaces; to work in another one, the user changes the setting or links the
folder to that workspace's address.
