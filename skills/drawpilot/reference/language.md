<!-- Generated from DrawPilot's own spec/LANGUAGE. Edit the source, not this copy. -->
# Language reference (normative)

Version 0.7. This file defines the language. The section between the markers is
written to be pasted verbatim into the system prompt of a model that authors
diagrams, so keep it self-contained and free of implementation detail.

A diagram source is a text file with the extension `.drawpilot`.

<!-- spec:start -->
A diagram language where YOU place every box on a grid.
One statement per line. `#` or `//` starts a comment. Indentation is free.

## Header and canvas

```text
diagram "Title" grid COLSxROWS
eyebrow "small line above the title"          (optional)
subtitle "second half of the headline"        (optional)
spacing tight|normal|wide                     (gap between cells, default normal)
cell WxH                                      (cell size in px, default 190x120)
```

`grid` is optional; without it the canvas is sized from the content. Content
larger than the declared grid is drawn but reported as a warning.

## Boxes and groups

```text
zone ID "Label" ["subtitle"] X,Y WxH [color=...] [shape=...] [context="..."] {
node ID [TYPE] "Title" ["body"] X,Y [WxH] [color=...] [shape=...] [align=center|left] [icon=NAME] [tags="..."] [context="..."]
A -> B ["label"] [sync|async|batch] [color=...] [S:T] [via X,Y ...] [context="..."]
```

A zone line ends with `{`; its children follow, one per line; `}` closes it on its
own line. `{ }` ends the line of an empty zone.

## Grid

- Whole cells, `0,0` is top-left. A node fills one cell unless `WxH` is given.
- Inside a zone, `X,Y` are relative to the zone's top-left cell. Zones nest.
- Nodes never share a cell. A node drawn inside a zone's area must be declared
  inside that zone, or the linter warns.
- Connections run in the gutters between cells and along the middles of empty
  cells. They never pass through a node.
- Leave an empty column or row where connection labels need room. At `tight`
  spacing a gutter is about 22px, which is not enough for a label.

## Shapes

`shape=tint` (default) `card` `band` `softband` `panel` `pill` `plain` `dashed`

- `card` — white box with a coloured border. Use inside a tinted zone.
- `band` — coloured title bar across the top, body beneath.
- `softband` — the same in the pale shade of the colour.
- `panel` — flat tinted block, title and subtitle centred, no border.
- `pill` — rounded capsule with one line of bold text.
- `plain` — text only, no fill or border.
- `dashed` — zones only: a dashed boundary with the label sitting on the border.
- A zone with no shape draws a tinted area with its label in a white chip.
- `band`, `softband` and `panel` work on both nodes and zones. A zone band is a
  header across the whole group; leave the zone's first row free for it.

## Colours

`color=blue navy slate rose amber green violet teal note`

One token sets fill, border, title, band and connection colour together.
`purple`, `rust`, `grey` and `gray` are accepted aliases.

A workspace may also have **brand colours**, named like `petrol-blue`: write them
the same way (`color=petrol-blue`). When you are given a list of brand colours,
prefer them where the diagram should follow the house style; the built-ins stay
usable. An unknown colour name is a warning and draws the default colour.

## Icons and tags

```ga
node erp core-system "SAP S/4" 2,1 icon=sap tags="PCI,EU,icon:lock"
```

- `icon=NAME` puts one icon on a `node`. The names you may use come from the
  workspace's definitions (built-in icons, plus the workspace's own); never
  invent one. An unknown name is a warning and the box draws without an icon.
- `tags="a,b,c"` puts small labels on a `node`: comma separated, at most 3 are
  drawn (more is a warning), a text tag at most 16 characters (longer is cut). An
  entry `icon:NAME` is a tag drawn as an icon. Write `tags="..."` with no space
  around `=`.
- Both are for `node` lines only, not zones or connections. A building block's
  snippet may have them; your own `icon=` replaces the block's icon and your own
  `tags=` replaces the block's tags.
- Tags take the bottom row of a box, so a box with tags needs 2 rows at normal spacing
  (a 1-row box drawn with a building block has no room and drops them).
- Where icons are not available, they are left out and the diagram says so once.

## Body text

The second quoted string is the body:

- `|` starts a new line, an empty segment is a blank line.
- `_underscores_` make a line italic.
- `[brackets]` make a line a small outlined badge.
- Long lines wrap to the box width; text that does not fit the box height is
  dropped, so keep bodies short.
- Body text is centred in `band`, `softband`, `panel` and `pill` boxes and in
  any box whose body has more than one line. `align=left|center` overrides.
- A one-row node holds a title and two lines of body at `normal` spacing (82px
  tall): 1x1 cells fit a title and a short line such as a team name, 2x1 a
  sentence. Only a body with a badge line, or three or more lines, needs a
  second row.

## Types

`app service gw queue topic db store fn saas sys ext user plane note`

A type is only used when a node has **no** body: its name is printed in small
caps above the title, and it picks a default colour. Leave the type out for a
plain box.

## Diagram types

A diagram may start with `type NAME` (e.g. `type landscape`), or `type NAME 3`
to pin version 3 of it. The line comes first, before any zone, node or
connection, and appears at most once. It names the diagram type; the
definitions of that type come from DrawPilot, not from this text.

A diagram with a `type` line uses building blocks, written in the type slot of
a node, of a zone and after a connection's endpoints. A block is a box (a
`node`), a group (a `zone`) or a line (after the endpoints). The diagram type
says where each block goes (in which group, or at the top) and which blocks may
connect, with which lines:

```ga
node erp core-system "SAP" 2,1
zone layer1 layer "Channels" 0,0 6x2 {
a -> b "label" event
```

In a diagram with a `type` line, use only that type's blocks, or a
plain `node`/`zone`; the built-in types above (`app`, `service`, ...) give a
warning there.

A type decides how its element looks: shape, colour, size, alignment and line
style. Do not write `color=`, `shape=` or a size for an element that has a
type. Putting a block where the diagram type does not allow it, or connecting
blocks it does not list, gives a warning. A type's style can be overridden on the
element, but don't: that is what the type is for.

A type can require a context: the diagram type a `context "..."` line, a
block a `context="..."` on each of its elements and connections. A
missing one gives a warning.

## Connections

- Arrows: `->` one way, `<->` both ways, `--` no arrowhead. `A <- B` is `B -> A`.
- Kinds: `sync` (solid, default), `async` (dashed), `batch` (dotted).
- Ports: `S:T` fixes the side each end leaves from, each of `n e s w`; either
  half may be empty (`e:` or `:n`). Omit to let the router choose.
- `via X,Y ...` forces the path through points, in **absolute** grid
  coordinates. Whole numbers are the corner of cell X,Y; `.5` is the middle of
  a row or column, e.g. `via 6.5,2.5`.
- Connections attach to nodes only. A zone is not a valid endpoint.

## Context

```ga
context "What the diagram shows and what it wants to make clear."
node web app "Web shop" 1,1 context="Owns the basket, not the order."
web -> esb "orders" async context="Async, so an outage never blocks checkout."
```

Always give the diagram a context: what it shows and what it wants to make clear. Give a component or a connection a context when the reason for it, or for how it is built, is not obvious from the picture.

- `context "..."` is a line of its own, anywhere in the diagram. Several lines
  are paragraphs, kept in order. It is always the diagram's, also inside a
  zone's braces: a zone's own context is `context="..."` on its line.
- `context="..."` goes on a `zone`, `node` or connection line. Write it with no
  space around `=`; the text may hold spaces. Only one per line: with two, the
  last is used.
- There are no escapes inside the quotes: write typographic quotes (“ ”) in the
  text. An empty context is ignored.

## Writing a good layout

- Main flow left to right; consumers left or top, external systems right.
- Align nodes that talk to each other on the same row or column.
- Group with zones rather than with proximity.
- Keep node titles under about 16 characters per cell of width.
- Size a box to its text: a title and two lines of body fit one row at
  `normal` spacing, 2x1 cells for a sentence. A box larger than its text needs
  makes the drawing larger and leaves the box mostly empty.
- Pack the grid: leave an empty column or row only where a connection label
  needs room, never as padding.
- Read the problems list after every render and fix every error and warning by
  moving nodes, widening zones, setting ports, or adding via points. A crossing
  count above zero is worth looking at but is not always avoidable.

## Worked example

```ga
diagram "Order integration" grid 13x7
context "How a web order reaches the ERP and the CRM through Service Bus."

zone onprem "On-premises" 0,0 4x7 color=slate {
  node erp sys "SAP ERP" 1,1 2x1
  node db  db  "Orders DB" 1,3
}
zone azure "Azure" 5,0 6x7 color=blue {
  node web app "Webshop" 3,0
  zone int "Integration VNet" 0,2 6x3 color=violet {
    node apim gw    "API Management" 0,1
    node sb   queue "Service Bus"    2,1
  }
}
node crm saas "Salesforce" 12,3

web  -> apim "REST"
apim -> sb   "publish" async context="Async, so an ERP outage never blocks checkout."
sb   -> erp  "IDoc"
erp  -> db   "JDBC"
sb   -> crm  "upsert account"
```
<!-- spec:end -->

## Grammar (normative)

```text
file        := line*
line        := statement? comment?
comment     := ('#' | '//') any*
statement   := diagram | eyebrow | subtitle | spacing | cell | grid
             | typeline | context | zone | node | connection | '}'
diagram     := 'diagram' string ('grid' size)?
eyebrow     := 'eyebrow' string
subtitle    := 'subtitle' string
spacing     := 'spacing' ('tight' | 'normal' | 'wide')
cell        := 'cell' size
grid        := 'grid' size
typeline    := 'type' typename integer?    # at most once, before any zone, node or connection
context     := 'context' string             # anywhere, repeatable: one paragraph each
typename    := [a-z][a-z0-9-]*
name        := [a-z]+
zone        := 'zone' id typename? string string? point size (option | contextattr)* ('{' | '{' '}')?
node        := 'node' id nodetype? string? string? point? size? (option | iconopt | tagsattr | contextattr)*
               # a node without a point is auto-placed; one without a size is 1x1
nodetype    := any bare word without '=' that is not a point or size
               # built-in type, or (under a type line) a building block
connection  := id arrow id (string | kind | typename | option | ports | via | contextattr)*
               # typename here is the link type: only in a diagram with a type line,
               # and only a bare word that is not sync|async|batch, a port or via
arrow       := '->' | '<-' | '<->' | '--'
kind        := 'sync' | 'async' | 'batch'
ports       := side? ':' side?          side := 'n'|'e'|'s'|'w'
via         := 'via' point+
option      := 'color=' name | 'shape=' name | 'align=' ('center'|'left')
               # a color name is a built-in, an alias, or a brand colour name
iconopt     := 'icon=' iconname             # nodes only
iconname    := [a-z][a-z0-9-]{0,39}
tagsattr    := 'tags=' string               # nodes only; one token: no space around '='
               # the string is entries separated by ',' (trimmed, empty ones dropped);
               # an entry 'icon:' iconname is an icon tag, any other a text tag
contextattr := 'context=' string            # one token: no space around '='
point       := number ',' number        (number may end in .5 for via only)
integer     := [0-9]+
size        := integer 'x' integer
id          := [A-Za-z_][A-Za-z0-9_.-]*
string      := '"' [^"]* '"'
```

The `typename` slot of a zone, and the link type of a connection, are only open
in a diagram whose `type` line has been read; otherwise a bare word there is an
unexpected token.

Tokens are whitespace separated; order is free after the required ones. A
lower-case word, `=` and a string with nothing between them (`context="a b"`) is
one token whose value is the string's text; only `context` and (on a node) `tags`
take this form, and any other `key="..."` is an unexpected token. A second
`context=`, `tags=` or `icon=` on a line wins over the first, with a warning. A `}`
closes the innermost open zone and may be followed by another statement on the
same line. A line that ends in `{` and `}` with only whitespace between (`{ }` or
`{}`) opens a zone and closes it at once: a zone with no children, the same as `{`
ending the line and `}` alone on the next. Children never go inside braces on the
same line.

A parser MUST be tolerant: it reports a diagnostic and continues to the next
line rather than aborting, so that an author (or a model) always gets a render
plus a full problem list.

## Brand colours

An application may hand the compiler a **palette** next to the types: up to 32
brand colours, each a name and one `#RRGGBB` (JSON `{ "petrol-blue": "#1B436A" }`;
`ga --palette` reads that file). A name matches `[a-z][a-z0-9-]{0,39}` and is never
a built-in colour or alias (`blue navy slate rose amber green violet teal note
purple rust grey gray`), nor `failed`, which the renderer keeps for the marker of
a connection that could not be routed. `color=<name>` then accepts it on zones, nodes,
connections and in building-block snippets; its shades are derived from the one
HEX (spec/RENDERING.md, "Brand colours"). The palette is not source: an entry
that breaks these rules is skipped without a diagnostic (an application refuses
it before saving), and entries are used in name order, so the same source and
the same palette draw the same picture. A name not in the built-ins or the
palette is a warning listing the built-ins, then the brand names, and the
element draws in its default colour. A building block whose snippet names such a
colour (a brand colour deleted or renamed after the block was written) keeps the
rest of its look, draws in its default colour and warns the same way, naming the
block; an application refuses to save a block like it.

## Icons

An application may hand the compiler **icons** next to the types: a map from a
name (`[a-z][a-z0-9-]{0,39}`) to an icon, `{ "view_box": "0 0 24 24", "elements":
[["path", {"d": "..."}], ["g", {...}, [children]]] }` (JSON; `ga --icons` reads a
folder of `.svg` files). The elements are `path circle ellipse rect line polyline
polygon g`, only `g` has children, at most 4 levels deep; attributes are an allow
list (geometry, `transform`, `stroke-width`, `stroke-linecap`, `stroke-linejoin`,
`fill-rule`, `opacity`, `fill`, `stroke`), a colour is `#RRGGBB`, `none` or
`currentColor`, and nothing that refers elsewhere (`url(`) is allowed. An entry
that breaks these rules, or beyond the first 32 in name order, is skipped without
a diagnostic (an application refuses it before saving), so the same source and
icons draw the same picture.

`icons` absent (`nil`) means icons are not available, which is not the same as an
empty map: any `icon=` or icon tag then gives one info for the diagram, the boxes
draw without them, and icon tags are dropped before the 3 tags are counted. With
a map, an `icon=` or icon tag naming no entry is a warning listing the built-in
names, then the others, and the box draws without it. A building block whose
snippet names such an icon keeps the rest of its look, draws without the icon and
warns once, naming the block.

Order of settling: the building block's icon and tags, replaced by the element's
own; then icons that are not available or not known are dropped; then at most 3
tags are kept. The built-in icons are Lucide (ISC licence, kept beside the data).

## Diagram type libraries

A diagram type and its building blocks reach the compiler as one JSON object
(the library an application hands to `compile`, and the file `ga --types`
reads): `diagram_type` and `component_types`. Each key is listed here; any other
is ignored.

A building block (`component_types[]`): `name`, `version`, `title`,
`description`, `kind` (`"box"`, `"group"` or `"line"`), `snippet` (how one
element is written; a block without one draws without its look) and `context`
(the text a model is told about the block, printed in the type's guide). A
block has one kind. Where it may go is not on the block but on the diagram type.

A diagram type (`diagram_type`): `name`, `version`, `title`, `description`,
`context`, `context_required`, `starting_snippet`, `example`, and the rules:

- `arrangement`: `"stacked"` (groups one above the other), `"side_by_side"` or
  `"free"` (default). `groups` lists the group blocks in that order, default
  `[]`.
- `blocks`: one entry per block the type uses: `name`; `inside`, the groups it
  may sit in (`null`: anywhere; `[]` with `top_level` true: only at the top);
  `top_level` (may sit outside every group); `holds`, for a group, the blocks
  that may sit in it (`null`: any); `context_required`. A box is allowed in a
  group when the box's `inside` allows that group and the group's `holds` (when
  given) names the box. With `blocks` absent every component is used, anywhere,
  with `top_level` true; in an entry, an absent `top_level` means true.
- `connections`: `null` means anything may connect; otherwise a list of
  `{ "from", "to", "lines" }`. `from` and `to` are block names or `"*"` (any
  block); `lines` lists the line blocks allowed, `null` any line. A connection
  written without a line word between a listed pair is allowed. With a list,
  every connection between typed elements needs a matching entry.

The rules apply only where both ends are typed. A breach is a warning
(spec/DIAGNOSTICS.md); the element is still drawn. `context_required` (`true`
or `false`, absent is `false`) asks for a context: on the diagram for a diagram
type, on every element and connection drawn with a block. Each one missing is a
warning.

Until version 0.5 the rules sat on each component type (`role`, `box`, `group`,
`link`, `inside`, `forms`, `layers`, `top_level`); a library with one of those
keys is refused, naming the new key, not read without its rules. Until 0.4
`context` was called `prompt`, refused the same way.
