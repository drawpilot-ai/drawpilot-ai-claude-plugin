---
name: check
description: Check a local .drawpilot file with DrawPilot and list its problems
argument-hint: "[path to a .drawpilot file]"
disable-model-invocation: true
---

Check the DrawPilot source in: $ARGUMENTS

If no file was given, use the .drawpilot file this conversation is about. If there is none, or more than
one could be meant, ask which file.

Before the first DrawPilot call of the conversation, follow the drawpilot skill's "Which workspace": show the workspaces and the one in use. Use the workspace the project names (in its project instructions: "Use the DrawPilot workspace <name>"), else the one in use, and give a named workspace as `workspace` on every call.

Read the file and send its whole content to `check_diagram`. List the problems as
`line N: severity, message`, errors first. Offer to fix them. Do not save anything: this command
only checks.
