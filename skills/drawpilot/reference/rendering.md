<!-- Generated from DrawPilot's own spec/RENDERING. Edit the source, not this copy. -->
# Rendering (normative appearance)

The target look is a printed architecture sheet: white paper, boxes with quiet
borders, colour used to classify rather than to decorate. Vector output (SVG or
equivalent) is required; raster export is optional.

## Palette

Each colour name is a complete set. `purple`, `rust`, `grey`, `gray` are
aliases of `violet`, `rose`, `slate`, `slate`.

| name   | fill    | border  | title   | body    | line    | strong (band) | soft (softband) | tint (zone) |
|--------|---------|---------|---------|---------|---------|---------------|-----------------|-------------|
| blue   | #FFFFFF | #AFC8E8 | #1A4C8B | #6A7B93 | #8CA6C9 | #2E6FC0       | #DCE8F7         | #EEF3FB     |
| navy   | #FFFFFF | #B5C3D6 | #16375F | #5D6B80 | #7D93B0 | #16375F       | #D7E0EC         | #EBF0F7     |
| slate  | #F1F4F9 | #DCE3EE | #24405F | #6E7C91 | #8CA6C9 | #5A6B84       | #E4E9F1         | #F2F5F9     |
| rose   | #FDF3EC | #E0A47C | #B0481E | #96684A | #BF5326 | #B4401C       | #F8DCCB         | #FDF2E9     |
| amber  | #FDF6E6 | #E6C77C | #8A6A1C | #877650 | #C09227 | #D0A02A       | #F7E7BE         | #FDF7E9     |
| green  | #FFFFFF | #A6D4BA | #1D6B46 | #5F7E6E | #3E9B6E | #2E7D5B       | #DCEFE4         | #EDF7F1     |
| violet | #F5F1FC | #C7B2E8 | #5B2FA0 | #77698F | #8A5BD0 | #7A5CA8       | #E7DCF6         | #F3EFFA     |
| teal   | #EDF7F8 | #A1D0D7 | #136B75 | #5E7E83 | #2E98A3 | #2E98A3       | #D7EDF0         | #EDF7F8     |
| note   | #F8FAFD | #C9D3E0 | #3A4A61 | #6E7C91 | #8CA6C9 | #5A6B84       | #E4E9F1         | #F8FAFD     |

Sheet background `#FFFFFF`. Header title `#17304F`, header subtitle `#2E6FC0`,
eyebrow `#5B85C2`. Zone default tint `#ECF3FC` with border `#A6C4E8`; a dashed
zone border is `#AEBACB`, dash `7 5`.

## Brand colours

A brand colour (`spec/LANGUAGE.md`, "Brand colours") is one `#RRGGBB`; its set is
derived from it by this rule, exactly, so every implementation draws it alike. A
band (`band` node or zone) writes its title in the set's **ink** instead of white.

Arithmetic is on integers 0–255 per channel:

- **mix(a, b, p)** — per channel `(a·p + b·(100 − p) + 50) div 100`, i.e. p % of
  `a`, rounded half up.
- **luminance** — each channel value `v` maps to its linear value
  `c = v/255`, `c ≤ 0.04045 ? c/12.92 : ((c + 0.055)/1.055)^2.4`, multiplied
  by 1 000 000 and rounded to an integer (no value lies near a rounding
  boundary, so double precision suffices); luminance is
  `2126·R + 7152·G + 722·B` of those integers (units of 1e-10).
- **darken(x, max)** — `x` when its luminance is at most `max`, else the first of
  mix(x, black, 95), mix(x, black, 90), … mix(x, black, 0) whose luminance is.

The limits are the luminances at which contrast with white, `1.05 / (L + 0.05)`,
is exactly a ratio: 7:1 at 1 000 000 000 (L 0.10), 3:1 at 3 000 000 000 (L 0.30),
1.5:1 at 6 500 000 000 (L 0.65). A colour whose luminance exceeds 6 500 000 000
is **light**.

| shade  | value |
|--------|-------|
| fill   | `#FFFFFF` |
| border | darken(mix(colour, white, 35), 6 500 000 000) |
| title  | darken(colour, 1 000 000 000) — at least 7:1 on white |
| body   | mix(title, `#6E7C91`, 25) |
| line   | darken(mix(colour, white, 70), 3 000 000 000) — at least 3:1 on white |
| strong | the colour |
| soft   | mix(colour, white, 16); a light colour: the colour |
| tint   | mix(colour, white, 8); a light colour: mix(colour, white, 50) |
| ink    | `#FFFFFF` when `(luminance + 500 000 000)² ≤ 5.25·10^18` (white contrasts at least as much as black), else `#000000` |

Worked examples (implementations must reproduce them):

| colour | fill | border | title | body | line | strong | soft | tint | ink |
|--------|------|--------|-------|------|------|--------|------|------|-----|
| #000000 | #FFFFFF | #A6A6A6 | #000000 | #535D6D | #4D4D4D | #000000 | #D6D6D6 | #EBEBEB | #FFFFFF |
| #FFFFFF | #FFFFFF | #CCCCCC | #595959 | #697383 | #8C8C8C | #FFFFFF | #FFFFFF | #FFFFFF | #000000 |
| #ECEAE6 | #FFFFFF | #C6C6C5 | #535251 | #677281 | #91908F | #ECEAE6 | #ECEAE6 | #F6F5F3 | #000000 |
| #1B436A | #FFFFFF | #AFBDCB | #1B436A | #596E87 | #5F7B97 | #1B436A | #DBE1E7 | #EDF0F3 | #FFFFFF |
| #6E1C3B | #FFFFFF | #CCB0BA | #6E1C3B | #6E647C | #9A6076 | #6E1C3B | #E8DBE0 | #F3EDEF | #FFFFFF |
| #D2B37C | #FFFFFF | #D7CDBC | #5F5138 | #6A717B | #9D8D72 | #D2B37C | #F8F3EA | #FBF9F5 | #000000 |

A brand colour's connections use its `line`, and their arrowhead marker is
`ga-arr-<name>` like a built-in's; `ga-arr-failed` is the failed connections'
marker, which is why `failed` is not a brand colour name.

## Typography

A humanist sans throughout; the reference uses Lato with a system fallback
stack. Sizes in pixels:

- header eyebrow 13 bold, letter-spacing 1.6, upper-cased;
- header title and subtitle 29 bold on one line;
- zone band title 15.5 bold, centred, shrinking to 11.5 to fit;
- zone chip label 12.5 bold (11.5 when nested), letter-spacing 0.9, upper-cased;
- node title 14.5 bold with a body, 13.5 bold without, shrinking to 11 in a band (both multiplied by the box's factor, see below);
- node type name 11 semibold, letter-spacing 0.4, in the body colour;
- body text 12.5, line height 16.5 (multiplied by the box's factor);
- connection label 12.5 bold, in the connection colour's title shade.

### Text grows inside its box

The sizes above are the base sizes (factor 1.0). A box of the default shapes (`tint`, `card`,
`plain`, `dashed`) with a title, or a title and a body, draws its text larger when it has room.
`pill`, `panel`, `band` and `softband` titles are not scaled, and neither are the node type
name, tags, icons, zone and connection text.

A box on its own allows the largest of 1.6, 1.5, 1.4, 1.3, 1.2, 1.1 at which all of this holds
(none holds: 1.0):

- nothing is lost that the box showed at 1.0: no more body lines or badges are dropped, no more
  lines are cut with `…`, no characters of a cut title are lost, no tag found room at 1.0 and
  lost it now. A title may wrap onto more lines if all of it still shows;
- every line keeps 12px from the box's left and right sides, measured with the width estimates
  (estimates are linear in the size, so wrapping is decided at the scaled size), and its lowest
  point (baseline plus 0.2 of the size) keeps 12px from the bottom side; a box with tags keeps the
  tag row and its 6px instead; with an icon, the margin counts from the icon;
- the top padding is not smaller than at 1.0: with a body the top of the first title line's
  capitals stays 16.6px below the border; a title alone keeps at least 12px, and under a type name
  its capitals stay clear of the name.

**One factor per component type.** Within one diagram, boxes that look alike show the same text
sizes: all boxes of the same component type (the type name a box is declared with) take one
factor, and boxes written without a type are grouped by shape, colour and size in cells (`WxH`)
and each group takes one. The group's factor is the largest of the list that every box of the
group allows on its own: the smallest of their own maxima, unless a wrap makes a box refuse a
size below its maximum, then the next one every box accepts (none: 1.0). A box of another type,
or of the same type in another diagram, is not affected. Shapes that do not grow stay out of
every group. The result does not depend on the order of the boxes.

The title size, the body size, the line heights (19 under a body title, 16 alone, 16.5 body),
the gap between title and body (8) all scale with the factor; a badge's height is its text size plus 12, so
its text scales and its 12px of padding does not; the blank
line between body blocks scales too. Deterministic: a fixed list of factors, tried from the
largest. Text placement is in spec/GEOMETRY.md, "Text inside a box".

Text fitting may be estimated from character counts, but every estimate must be
tuned to the font actually used. Text that does not fit a box is dropped; an
implementation should prefer to warn rather than silently truncate.

## Shapes

- `tint` (default) — filled rounded rectangle, radius 10, 1.3px border, subtle
  drop shadow (`0 2px 3.2px` at 10% of a dark blue).
- `card` — as `tint` but white filled: for cards inside a tinted zone.
- `band` — title bar across the top of the box, height 22% of the box clamped
  to 30–42px, rounded on its top corners only, filled `strong` with white text;
  body beneath.
- `softband` — as `band` with the `soft` fill and the title in the title shade.
- `panel` — flat `tint` rectangle, radius 12, no border and no shadow, title
  and subtitle centred.
- `pill` — capsule, one line of bold centred text.
- `plain` — text only.
- `dashed` — zones only: no fill, dashed border, label on the border with a
  halo instead of a chip.
- A zone with no shape is a tinted area with its label in a white chip that
  straddles the top border, offset 14px from the left edge.

A `panel` zone centres its title over the horizontal space its child nodes
leave free, not over its whole width.

## Icons and tags

A `node` may carry an icon and up to 3 tags (spec/LANGUAGE.md, "Icons and tags"). Both are
drawn per element, with colours on the elements, so an export stands alone.

**Icon.** 18px square, centred vertically on the first title line, 6px left of it. The icon and
title are centred together: a centred title moves right by 12px, half of the icon plus gap; a
left-aligned title moves right 24px. The title wraps and cuts as before in the width that is left.
In `pill` and `plain` boxes it stands in front of the text; in `band` and `softband` boxes it
is in the band. It is drawn as a nested `<svg>` with the icon's `viewBox`. A built-in icon is
drawn in the box's title colour, in the band's text colour (white for the built-in colours) on
a `band`; an uploaded icon keeps its own colours and only its `currentColor` takes the title
colour. "Built-in" means the name is one of the built-in icons and the icon is the built-in one.
A box narrower than the icon, 3 title characters (8px each) and 8px at each side (64px) draws
no icon (info).

**Tags.** Capsules 16px high with 9px bold text in the title colour, 1.1px outline in the title
colour on a white fill, 4px apart, right-aligned along the bottom row of the box: the last
capsule ends 8px from the right border and the row's bottom is 8px above the bottom border. A
text capsule is as wide as its text (0.56 of the size per character) plus 7px on each side; an
icon tag is a 24px wide capsule holding a 12px icon in the title colour. Tags reserve the
bottom row (16px plus 8px): body text stops 6px above it, as overflowing body text does. A box
with a title and no body moves its title up to make room, as far as its top allows; a box too
short for title and tags (or where title and tags would meet) draws no tags (info), and tags
that do not fit the width are dropped from the last (info).

## Body text blocks

`|` splits the body into blocks rendered top to bottom: an empty block is a
half-height gap, `_text_` is italic, `[text]` is a badge — a white capsule
outlined in the title colour with the text in bold. Other blocks wrap to the
box width. Blocks are centred in `band`, `softband`, `panel` and `pill` boxes
and in any box whose body has more than one block, unless `align` says
otherwise.

## Connections

Line width 1.9 (2.4 for `batch`), colour from the connection's palette entry.
`async` dashes `7 5`; `batch` dots `1.6 4.5` with round caps. Arrowheads are a
solid triangle about 10px long in the line's colour, at the target end, at both
ends for `<->`, absent for `--`. A failed connection is drawn in `#C0392B`.

## Context

The plain drawing does not show context: an element with a context only
carries an invisible `data-context="<number>"` attribute on its group. An
implementation also offers an SVG **with context** (the compiler's
`context: true`, `ga render --context`). A diagram with no context at all
draws it exactly as the plain one. Otherwise:

- The drawing above keeps its exact coordinates and the canvas keeps its
  width; it grows in height by the legend's height.
- **Markers.** Every element with a context that is drawn gets a marker with
  its number: a capsule 18 high, radius 9, as wide as the number needs (at
  least 18, so one digit is a circle; 6.2 per digit plus 8), filled with the
  marker colour `#16375F` (navy's `strong`), a 1.5 white ring, the number
  10.5 bold white and centred. Markers are drawn after everything else, in
  number order. A box or group's marker is centred on the top-right corner of
  its rectangle; a connection's on the top-right corner of its label, or,
  without a label, on the point halfway along its route (by length). An
  element that is not drawn (a group without a position and size, a
  connection to an unknown id or to itself) gets no marker, but keeps its
  number and its legend entry.
- **Legend.** Below the drawing: a 1 px rule `#DCE3EE` across the drawing's
  width minus its margins (34 on each side), then, 26 below it, the diagram's
  context paragraphs (13, line height 18, 6 between paragraphs, `#17304F`),
  then, 10 further down, one entry per number in number order: the number's
  marker, then `label (type) — text` (12.5, line height 16.5, 6 between
  entries, `#17304F`; the label bold, `(type)` in `#6E7C91`, and left out when
  there is no type). Entries hang: every line of an entry starts at the same
  indent, the widest marker plus 8. The label is the box or group label, a
  connection's label or else `from -> to`; a label or type that wraps keeps
  its bold or colour on every line. All legend text wraps at word boundaries
  to the width with the same text estimates as box bodies, with no line
  limit, and nothing is cut: a word longer than a line (a URL) is broken into
  line-sized pieces instead of ending in `…` as in a box. 24 under the last
  line ends the canvas.

## Portability of output

The exported drawing must stand alone: styling applied per element, fonts
embedded or falling back gracefully, no dependency on the viewer's stylesheet
or colour scheme. In particular the sheet stays light when the surrounding
application is dark — it is a document, not a UI.
