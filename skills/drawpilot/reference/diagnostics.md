<!-- Generated from spec/DIAGNOSTICS.md by bin/rails plugin:build. Edit the source, not this copy. -->
# Diagnostics (normative)

The problem list is a first-class output, not a debugging aid. It is how an
authoring model learns what to fix, so every message names the element, the
line, and the change to make.

```text
Node "crm" at 4,2 sticks out of zone "azure" (3x3). Coordinates inside a
zone are relative to its top-left cell.
```

Levels:

- **error** — the input is broken or ambiguous. Something is missing from the
  drawing.
- **warning** — it renders, but it looks wrong or will be misread.
- **info** — advisory; never a failure.

Required checks:

| level | condition |
|-------|-----------|
| error | statement cannot be parsed, or an unknown keyword, shape or option (an unknown colour is a warning, below) |
| error | duplicate id, naming the line of the first use |
| error | zone missing a position or size; zone never closed; stray `}` |
| error | connection endpoint not found, with a distinct message when the name is a zone |
| error | two nodes overlapping, naming both and the first shared cell |
| warning | unknown colour name, listing the built-in colours then the brand colours (spec/LANGUAGE.md, "Brand colours"); the element draws in its default colour. In a building block's snippet: once per block, naming it (`Building block "X" uses unknown color "c"; it is drawn in its default colour. Use ...`); the block keeps the rest of its look |
| warning | unknown icon name in `icon=` or an `icon:` tag, listing the built-in icons then the others (spec/LANGUAGE.md, "Icons"); the box draws without it. In a building block's snippet: once per block, naming it (`Building block "X" uses unknown icon "i"; it is drawn without it. Use ...`); the block keeps the rest of its look |
| warning | `icon=` or `icon:` with a name that is not a valid icon name (ignored) |
| warning | a second `icon=` or `tags=` on a node, naming it (the last one is used) |
| warning | an empty `tags=""` (ignored) |
| warning | more than 3 tags on a node; the extra ones are not drawn, each named |
| warning | node or zone outside its parent zone, restating that child coordinates are relative |
| warning | content larger than the declared grid |
| warning | node drawn inside a zone's area but not declared inside it |
| warning | connection that could not be routed, suggesting a move or a via point |
| warning | `via` point inside a node or off the grid (the point is ignored) |
| warning | label that could not be placed without overlapping |
| warning | node title too long for its width |
| warning | connection from a node to itself (not drawn) |
| warning | `type` line after an element, or a second `type` line (ignored) |
| warning | building block whose box, group or link snippet cannot be read (its style is dropped) |
| warning | `type` line naming a diagram type or version that is not available (the diagram is drawn without types) |
| warning | type word that is not a box, group or line of the diagram type, or a line type used on a box, or a box or group building block used on a connection (drawn without a style; the known names are listed) |
| warning | block used in a form it does not have, e.g. a box block as a `zone` (`"X" cannot be drawn as a zone in "T"; it is drawn without its style.`) |
| warning | block without a snippet (`"X" has no snippet in "T"; it is drawn without its look.`) |
| warning | typed element placed or connected against its type's rules: a block outside the groups its `inside` or the group's `holds` allow, or at the top when it may not be, a connection the diagram type's `connections` list does not allow (still drawn; one warning per element or connection) |
| error | a `context` line without a quoted text, e.g. `context "what the diagram shows"` |
| error | `context=` without a quoted text, e.g. `context="why it is built this way"` |
| warning | an empty `context ""` or `context=""` (ignored) |
| warning | a second `context=` on a line, naming the element (the last one is used) |
| warning | a diagram type that requires a context, on a diagram without a `context` line (on the `type` line) |
| warning | an element or connection drawn with a building block that requires a context, without `context=` (one warning per element or connection) |
| info | element that writes an attribute its type also sets, naming the attributes |
| info | icons not available (`icons` absent) and a node has `icon=` or an icon tag: once per diagram; the boxes draw without icons |
| info | a box too narrow for its icon (narrower than the icon plus 3 characters of title): the icon is not drawn, naming the box |
| info | a box with no room for some of its tags: too short for title and tags (all dropped), or too narrow (dropped from the last), naming the box and the count |
| info | a text tag longer than 16 characters (drawn cut with "…") |
| info | node auto-placed because it had no coordinates, naming the cell chosen |
| info | connection crossing others, with the count |

Ordering: errors, then warnings, then info; by line within each.

An implementation should also expose the list as plain text for pasting back
into a conversation, one problem per line, `line N level: message`, prefixed by
a summary line with the crossing count.
