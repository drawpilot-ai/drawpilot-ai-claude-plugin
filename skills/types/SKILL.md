---
name: types
description: Show the workspace's diagram types, or what the assistant gets for one of them
argument-hint: "[diagram type name]"
disable-model-invocation: true
---

Show DrawPilot diagram types: $ARGUMENTS

Without a name, call `list_types` and show the diagram types (name, title, one line each) and the
building blocks grouped as groups, boxes and lines. Say that `/drawpilot:types <name>` shows what
the assistant gets for one type, and `/drawpilot:new` draws a diagram of it.

With a name, call `get_workspace_guide` with it as `type` and summarise the type's part for the user:
what it is for, its arrangement and starting groups, each building block and where it may go, the
connections and their lines, which blocks and whether the diagram must explain themselves, and the
starting snippet. Offer the full text if they want it. Change nothing.

Before the first DrawPilot call of the conversation, follow the drawpilot skill's "Which workspace": show the workspaces and the one in use. Use the workspace the project names (in its project instructions: "Use the DrawPilot workspace <name>"), else the one in use, and give a named workspace as `workspace` on every call.
