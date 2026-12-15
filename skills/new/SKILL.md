---
name: new
description: Draw a new DrawPilot diagram from a description, or from this repository, then check and save it
argument-hint: "[what to draw]"
disable-model-invocation: true
---

Draw a new DrawPilot diagram of: $ARGUMENTS

If nothing was given after the command, draw this repository's architecture. Read its structure
first: the apps and services, the datastores, the queues and the external systems it talks to.

Follow the drawpilot skill's workflow:
1. `get_language_guide` and `get_workspace_guide` (without `type`);
2. if the request names a kind of diagram, or one of the workspace's diagram types fits it, call
   `get_workspace_guide` with that `type` and start from its starting snippet; if more than one could
   fit, ask which;
3. plan the grid and write the source, with a `context "…"` line on what the diagram shows and why;
4. `check_diagram` until there are no errors;
5. `save_diagram` with a short title;
6. give the user the links.

Say in one or two sentences what the diagram shows, which diagram type it follows (if any), and
what you left out.

Before the first DrawPilot call of the conversation, follow the drawpilot skill's "Which workspace": show the workspaces and the one in use. Use the workspace the project names (in its project instructions: "Use the DrawPilot workspace <name>"), else the one in use, and give a named workspace as `workspace` on every call.
