---
name: drawpilot
description: Draw, change, check and explain DrawPilot architecture diagrams (.drawpilot source), including diagrams of the workspace's own diagram types (integration landscape, application detail …) and the types themselves. Use when the user asks for an architecture or system diagram, a diagram of a particular kind, mentions DrawPilot, or works on a .drawpilot file.
---

# DrawPilot

DrawPilot draws architecture diagrams from short `.drawpilot` source. The author places every box on a
grid by coordinates. DrawPilot routes the connections and keeps the diagrams in the user's
workspace, with a web editor, SVG and PNG.

## Workflow

1. Call `get_language_guide` and `get_workspace_guide` (without `type`) once per conversation
   before writing source. The first returns the diagram language, the second the workspace's own
   diagram types, colours and icon names.
2. **A diagram of a particular kind.** When the user asks for one (an integration landscape, an
   application detail …) or names a diagram type, call `get_workspace_guide` with `type` (names come
   from `list_types` or from `get_workspace_guide` without `type`). You get what the type is for, its arrangement and
   starting groups, every building block with its look, its explanation and where it may go, which
   blocks connect with which lines, which blocks must explain themselves, and the starting snippet.
   Start from that snippet, keep its first line `type <name>`, and use only the type's building
   blocks by their names. If no type fits, draw without one and say so.
3. Write the source. Plan the grid first: rows for layers, columns for flow, zones around what
   belongs together. Read [the language reference](reference/language.md) when unsure.
   Boxes may carry an `icon=` and `tags=`: take icon names only from the `get_workspace_guide`
   result (Pro; never invent one), and tags on every plan.
4. **Explain the diagram.** Add a `context "…"` line saying what the diagram shows and why, and
   `context="…"` on the boxes and connections whose choice is not obvious (why this integration is
   asynchronous, why this system owns that data). A diagram type or building block may require it:
   the guide from step 2 says which, and `check_diagram` warns when it is missing.
5. Call `check_diagram` and fix every error. Warnings are worth fixing (a type's rules show up as
   warnings); info is optional, except the advice on space: when the result says a box is larger
   than its text needs, a group is tight or loose, rows or columns are empty, lines run close
   together or the drawing is wide, change the source as it says and check again. The result also gives the drawing's `size`.
   [Diagnostics](reference/diagnostics.md) explains each code.
6. Save with `save_diagram`:
   - a new diagram: give a `title`;
   - a change to a saved diagram: call `get_diagram` first, then give its `diagram_id` and its
     `revision` as `based_on`. If the diagram changed in the meantime, nothing is saved and you
     get the current source: merge your change into it and save again. Keep its `type` line.
7. Give the user the links from the result: the editor, SVG and PNG. Do not paste SVG. You cannot
   open the links yourself; they open for the signed-in user.
8. To see the drawing yourself, call `get_diagram_image` (`format` `png`). Its `download_url` is a
   link that can be fetched without signing in, for a few minutes: fetch it and look at the
   drawing, and fix what looks wrong (overlapping lines, a cramped label, a box in the wrong place).
   If the user wants the drawing as a file, give them the links from step 7: the diagram in
   DrawPilot, and its SVG and PNG. If they ask you to save it, save it in the folder they name
   (the current folder if they name none) under the result's `filename`, and skip a name that
   contains a slash.

## Tools

| Tool | Use it to |
|---|---|
| `list_workspaces` | see the workspaces you can use; give a workspace's code or name as `workspace` |
| `set_default_workspace` | make a workspace the default, when the user asks |
| `get_language_guide` | read the language guide |
| `get_workspace_guide` | read the workspace's colours, icons and types; with `type`, everything for one diagram type |
| `list_types` | list the workspace's diagram types and building blocks |
| `check_diagram` | check source without saving anything |
| `list_diagrams` | find saved diagrams by name |
| `get_diagram` | fetch a saved diagram's source and revision |
| `get_diagram_image` | a short-lived link to a saved version's drawing (SVG or PNG), and a file name |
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

## When the DrawPilot server is not connected

If the DrawPilot tools are missing or fail with an authentication error, you can still write and
explain `.drawpilot` source from the reference above. Tell the user how to connect: run `/mcp`, choose the
drawpilot server and sign in to DrawPilot. One sign-in covers all their workspaces.

- If a tool says a Free plan limit is reached (diagram types, building blocks, diagrams): tell
  the user; DrawPilot Pro has no limits. Editing what exists always works.
- If the tools stopped working after the user connected another assistant: the Free plan connects
  one assistant at a time. Run `/mcp` and sign in again, or keep both with Pro.

## Which workspace

At the start of a conversation, before any other DrawPilot call, call `list_workspaces` and show
the user their workspaces, the one you will use and its `how_to_change` lines. With only one
workspace, just say which. Do not ask the user to choose.

The workspace you use is the one the project names (in its project instructions, with
the line `Use the DrawPilot workspace <name>`), else `in_use` (the user's default). Give a named
workspace as `workspace` on every call; a call with a `diagram_id` works in that diagram's
workspace. If the user asks for another workspace for this
conversation, use that one; for this project, add the line to the project's instructions; from
now on, call `set_default_workspace`. Every result names its workspace.

When the user switches workspace for the conversation, confirm it in one line: "Using <name> for
this conversation. Say 'make <name> my default' to keep it for new chats."

When `list_workspaces` says this connection works in one workspace only, say so and do not offer the
other ways to change.
