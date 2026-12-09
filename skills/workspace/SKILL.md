---
name: workspace
description: Link this folder, for you only, to another DrawPilot workspace than the plugin's setting, or with --remove put it back on the setting
argument-hint: "<address> | --remove"
disable-model-invocation: true
---

Link this folder to one DrawPilot workspace, for this person only: $ARGUMENTS

An assistant works in exactly one workspace, the one whose address it is given. Every folder uses
the address in the plugin's setting (`/plugin configure drawpilot@drawpilot`). This command overrides it in
the current folder only, and only for this person: nothing it writes is meant to be committed. The
address is on DrawPilot, Settings → Workspace → Assistants, and looks like
`https://drawpilot.ai/mcp/<code>`.

The plugin's own server is called `plugin:drawpilot:drawpilot`. A folder with its own `drawpilot`
server must block the plugin's by that full name, or Claude Code connects both and Claude sees two
workspaces. Blocking the short name `drawpilot` would block the folder's server instead.

## `--default`

If the arguments contain `--default`, do nothing. Say that the plugin setting has replaced it: set
the address for every folder with `/plugin configure drawpilot@drawpilot`, or the plugin's Configure options
in `/plugin`. Then stop.

## The settings file

Both paths below change `.claude/settings.local.json` in the current folder. Read it first, before
any `claude mcp` command, so that nothing has changed when it cannot be used:

- If it does not exist, note that; it is created when needed.
- If it is not valid JSON, is not a JSON object, or its `deniedMcpServers` exists but is not a list, say what you found
  and stop. Never replace or rewrite the file in that case.

When you write it, keep every other key and every other entry exactly as they are, and keep it
valid JSON.

## `--remove`

If the arguments are `--remove`, take this folder's override away:

1. Read `.claude/settings.local.json` as described above; stop if it cannot be used.
2. Run `claude mcp remove drawpilot --scope local`. If it reports that there is none, carry on.
3. If the file exists, remove the entry `{"serverName": "plugin:drawpilot:drawpilot"}` from its
   `deniedMcpServers` list. Remove the `deniedMcpServers` key only if the list is then empty.
4. Finish with exactly: "This folder uses the workspace in the plugin's setting again. Restart Claude Code, then run /mcp to sign in."

## `<address>`

1. Take the address from the arguments. It must match `https://<host>/mcp/<code>`, where `<host>`
   matches `[A-Za-z0-9.-]+(:[0-9]+)?` and `<code>` is exactly 10 characters matching
   `[a-z2-7]{10}`. If it does not (anything else at all: a space, quote, `;`, `$`, a path or query
   beyond that), or no address was given, say what an address looks like and where to copy it, and
   stop. Do not guess a code.
2. Read `.claude/settings.local.json` as described above; stop if it cannot be used.
3. Take away this folder's earlier link, if any: run `claude mcp remove drawpilot --scope local`.
   If it reports that there is none, carry on.
4. Run, with the address in place of `<address>` as one single-quoted argument (the address is
   text from the user, so the shell must never interpret it):
   `claude mcp add --scope local --transport http drawpilot '<address>'`
5. Block the plugin's own server in this folder by making `.claude/settings.local.json` contain
   `"deniedMcpServers": [{"serverName": "plugin:drawpilot:drawpilot"}]`:
   - if the file does not exist, create it (and the `.claude` folder) with only that key;
   - if it exists, add `{"serverName": "plugin:drawpilot:drawpilot"}` to `deniedMcpServers`
     (creating the list if the key is missing) only if it is not there yet.
6. If the folder is inside a git repository, run `git check-ignore -q .claude/settings.local.json`.
   If it exits non-zero, the file is not ignored: warn the user not to commit it, since the link
   is for them only.
7. Finish with exactly: "Restart Claude Code, then run /mcp to sign in."

Never list, search for or guess other workspaces: you only ever know the address you were given.
