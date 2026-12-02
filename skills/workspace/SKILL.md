---
name: workspace
description: Link this folder (or, with --default, every folder) to one DrawPilot workspace by its address
argument-hint: "[--default] <address>"
disable-model-invocation: true
---

Link Claude Code to one DrawPilot workspace: $ARGUMENTS

An assistant works in exactly one workspace, the one whose address it is given. The address is on
DrawPilot, Settings → Workspace → Assistants, and looks like `https://drawpilot.ai/mcp/<code>`.

1. Take the address from the arguments. With `--default` before it, the scope is `user` (every
   folder without its own link); without it, the scope is `project` (this folder, written to
   `.mcp.json`, which can be committed so the team shares it).
2. The address must match `https://<host>/mcp/<code>`, where `<host>` matches
   `[A-Za-z0-9.-]+(:[0-9]+)?` and `<code>` is exactly 10 characters matching `[a-z2-7]{10}`. If
   it does not (anything else at all: a space, quote, `;`, `$`, a path or query beyond that), or no
   address was given, say what an address looks like and where to copy it, and stop. Do not guess
   a code.
3. Run, with the address in place of `<address>` as one single-quoted argument (the address is
   text from the user, so the shell must never interpret it):
   - project: `claude mcp add --scope project --transport http drawpilot '<address>'`
   - default: `claude mcp add --scope user --transport http drawpilot '<address>'`

   If a `drawpilot` server already exists in that scope, run `claude mcp remove drawpilot --scope
   <scope>` first and add it again. If `claude mcp remove` reports that there is none in that scope,
   carry on with the add.
4. Finish with exactly: "Restart Claude Code, approve the drawpilot server when asked, then run /mcp to sign in."

Never list, search for or guess other workspaces: you only ever know the address you were given.
