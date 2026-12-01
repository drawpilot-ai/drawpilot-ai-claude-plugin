<!-- Generated from spec/RENDERING.md by bin/rails plugin:build. Edit the source, not this copy. -->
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

## Typography

A humanist sans throughout; the reference uses Lato with a system fallback
stack. Sizes in pixels:

- header eyebrow 13 bold, letter-spacing 1.6, upper-cased;
- header title and subtitle 29 bold on one line;
- zone band title 15.5 bold, centred, shrinking to 11.5 to fit;
- zone chip label 12.5 bold (11.5 when nested), letter-spacing 0.9, upper-cased;
- node title 14.5 bold with a body, 13.5 bold without, shrinking to 11 in a band;
- node type name 11 semibold, letter-spacing 0.4, in the body colour;
- body text 12.5, line height 16.5;
- connection label 12.5 bold, in the connection colour's title shade.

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
