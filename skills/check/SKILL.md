---
name: check
description: Check a local .ga file with DrawPilot and list its problems
argument-hint: "[path/to/file.ga]"
disable-model-invocation: true
---

Check the DrawPilot source in: $ARGUMENTS

If no file was given, use the .ga file this conversation is about. If there is none, or more than
one could be meant, ask which file.

Read the file and pass its whole content to `check_diagram`. List the problems as
`line N: severity, message`, errors first. Offer to fix them. Do not save anything: this command
only checks.
