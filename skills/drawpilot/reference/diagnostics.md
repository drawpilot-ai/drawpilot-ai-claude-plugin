<!-- Generated from DrawPilot's own spec/DIAGNOSTICS. Edit the source, not this copy. -->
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
| info | `oversized_box`: a box whose size is written in the source (not set by a building block) has text that fills less than half of its inner width, or of its inner height, at its final text size, and a smaller size holds the text uncut; names the box, its size, the share filled and the smallest size |
| info | `group_tight`: a box is less than 16px from the left, right or top border of its group; one message for the diagram, on the `spacing` line (line 1 without one): the smallest distance, the group and its depth, the spacing, the minimum, how many groups are affected, and the spacing or nesting that reaches 16px |
| info | `group_loose`: whole rows or columns with no box lie between a group's border and what it holds; names the group and how many, per side |
| info | `empty_run`: two or more adjacent columns, or rows, hold no box inside the area the boxes span; names them (as grid columns or rows of the whole diagram) and says one is enough for line labels, and what to move and shrink |
| info | `wide_drawing`: the drawing is wider than 1800px; gives its width, the size 12.5px body text has when it is shown 1000px wide, and the remedies (fewer columns, smaller boxes) |
| info | `crowded_channel`: lines in a channel end up under 12px apart, or a line under 12px from a box it runs alongside or from the border of a group it runs along (6px, 4px and 10px at `tight` spacing, whose gutters cannot give 12); one message per channel: how many lines and the first three, where (between which columns or rows of the whole diagram, or in which one), over which rows or columns, the closest distance measured and the minimum, and the remedy (below) |

## Advice on space

The six codes above (`oversized_box`, `group_tight`, `group_loose`, `empty_run`, `wide_drawing`,
`crowded_channel`)
return the minimum and maximum spaces of a drawing as advice, where the author controls the
space (where a box is, how many cells it takes) and the compiler therefore cannot keep the limit
itself. They are always level info, never change the drawing, and are measured on the finished
layout, so the same source gives the same advice everywhere. A fault in the advice gives no advice
and no `internal` error: advice is never a reason for an error badge.

- **Box to the border of its group**: 16px at least on the left, right and top, measured from the
  drawn rectangles. The bottom is not measured: a box in a group's last row is 10px from it at
  `normal` spacing, and a row more would leave the group loose. How close a box sits depends on
  the spacing and the group's nesting depth only (a box fills its cells), so moving boxes does
  not cure it: it is **one message per diagram**, on the `spacing` line (line 1 without one),
  naming the smallest distance measured, its side, the group and its depth, the spacing, the
  16px minimum and how many groups are affected. The remedy is the next larger spacing at which
  every box that is too close reaches 16px and no group becomes loose (a larger spacing frees
  the first row a group's name needs at a smaller one); where none does, a level of nesting less
  (more levels when one is not enough), with the spacing it then needs. It never asks for a
  column or a row more. Where nothing helps, nothing is said.
- **Loose group**: a group is loose where a whole row or column between its border and its boxes
  (and child groups) holds none. The first row is not counted when the group's name needs it:
  the name reaches into the group by 34 to 46px for `band` and `softband` (`normal` spacing: 39),
  15px for the chip of an unshaped group, 7px for a `plain` or `dashed` label and 0 for a `panel`;
  a box must start 8px below it, so at `normal` spacing a band, softband or unshaped group keeps
  its first row and a plain or dashed one does not. A group with no boxes and no groups is not
  reported. A free top row is reported only where the first row the group uses holds boxes only:
  a child group starting there draws its own name, which the free row keeps apart from the
  group's. Free columns of a `panel` group are never counted: a panel centres its title in the
  horizontal space its boxes leave free.
- **Roomy box**: text fills less than half (`0.5`) of the box's inner width (its width minus 12px
  each side) or of its inner height, and the smallest size in cells at which the title and body
  show uncut at the diagram's spacing (title and body not cut or dropped, no icon or tag lost) is
  smaller in that direction. Pills, panels, bands and softbands are not measured.
- **Empty run**: a group's first row, where its name sits (above), counts as used, and so do the
  cells of a group that holds no box. A run is reported only if taking the surplus out is safe for
  every group: each group lies wholly before the run, wholly after it, or spans all of it (and
  then only gets narrower); a run that cuts into a group's edge is not reported. The message
  names grid columns or rows of the whole diagram (boxes inside a group are written relative to
  the group) and says what to do with groups too: remove the surplus, move everything beyond the
  run that many columns or rows, and make a group that spans the run that much narrower.
- **Wide drawing**: more than 1800px, the width at which body text falls under 7px at 1000px wide.
- **Crowded channel**: the compiler spreads the lines of a channel as far as its room goes
  (ROUTING.md, "Spreading and nudging", steps 3 to 5), at least 12px apart and 12px from a box
  or a group border where there is room for that, and never closer than the base distance (8px)
  where there is not. What remains under 12px is measured on the drawn lines and reported once
  per channel (the line of cells between two columns or two rows, or in one): the closest of
  three distances (between lines, to a box beside the line, to the border of a group along it),
  how many lines are involved, and the remedy, only if one is known to work. It is measured after crossing
  reduction on the lines as they are drawn, so it holds whatever the compiler did, and it is
  buffered and rescued like the other advice (a fault gives no advice and no `internal`
  error). The remedies, each named only where it is verified: **one more free column** (a channel
  between columns) or **row** there, where no empty one is beside the line already (the cluster
  stays centred on its line, so another empty cell beside it gains nothing, and the advice on
  empty runs asks to take surplus ones out) and a trial routing of the diagram with the new
  column or row leaves the channel without the advice and every line drawn (at most two trials a
  compile, counted, for the worst channels first, so the same source always gives the same advice);
  and **a larger spacing**, named where it is worked out to be enough for every line of the
  channel: not along a border of a group (a larger spacing leaves the border where it was, and
  the shift away from it takes the room), and counting the room to the edge of the canvas, which
  does not grow with it. Where neither is known to work the message still gives the measured
  distance, says that the lines are close there and names no remedy. Lines leaving one side of a
  box that is too short to fan
  them 12px apart are reported with the remedy **a box with more cells on that side**, named
  (a free column does not help there). A line that is alone on its line and keeps 12px from
  everything gets nothing; a dense diagram whose channels have the room gets nothing.

The "body does not fit" message names a size that holds the whole body, found the same way, and
only one that keeps the box inside its group and the grid and clear of every other box and group:
the width is kept and rows are added first, then the smallest area. Where none qualifies it says
only "Shorten it." The size `oversized_box` names is smaller than the box in both cells it keeps,
so it fits where the box now is. Without a `grid` line the grid grows with the box.

The search is bounded, not timed: all the boxes it builds in one compile (the box built for
comparison included) come out of one budget of 3000, shared by the "body does not fit" checks and
this advice, and a larger size is tried for at most six sizes per box (after one build at the
largest, which settles a box nothing fits); a box left without an answer gets none.

Ordering: errors, then warnings, then info; by line within each.

An implementation should also expose the list as plain text for pasting back
into a conversation, one problem per line, `line N level: message`, prefixed by
a summary line with the crossing count.
