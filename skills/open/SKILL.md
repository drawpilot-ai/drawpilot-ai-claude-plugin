---
name: open
description: Find a saved DrawPilot diagram and bring its source into the conversation to change it
argument-hint: "[diagram name]"
disable-model-invocation: true
---

Find the saved DrawPilot diagram: $ARGUMENTS

`list_diagrams` returns only the 20 most recent diagrams. With a name given, call it with the name
as `query`, pick the best match and ask if more than one fits; without one, call it plain, show
the list and ask. Then call `get_diagram` and show the source.

Remember its `diagram_id` and `revision`. If the source starts with a `type <name>` line, call
`get_workspace_guide` with that `type` (and its version, if the line has one) before changing it, so the changes follow the type's rules. When the user asks for changes, edit the source, run
`check_diagram`, and save with `save_diagram`, giving `diagram_id` and the revision as `based_on`.

Before the first DrawPilot call of the conversation, follow the drawpilot skill's "Which workspace": show the workspaces and the one in use. Use the workspace the project names (in its project instructions: "Use the DrawPilot workspace <name>"), else the one in use, and give a named workspace as `workspace` on every call.
