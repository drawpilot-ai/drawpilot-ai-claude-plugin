<!-- Generated from DrawPilot's own spec/GEOMETRY. Edit the source, not this copy. -->
# Geometry (normative)

Everything in the drawing derives from one integer grid. An implementation may
choose its own units internally, but the observable behaviour below is fixed:
the same source must produce the same arrangement anywhere.

## Cells and nodes

- A cell is `cell.w x cell.h` pixels, default `190 x 120`, set by `cell WxH`.
- `spacing` sets the gap left around a node inside its cell:

  ```text
  spacing   gap x   gap y
  tight      22      26
  normal     56      38
  wide       78      86
  ```

  At `normal` spacing a one-row box is therefore 82px tall (120 - 38): room for a title and
  two lines of body at the default text size. (Before 2026-12-14 the gap was 62 and a one-row
  box 58px, which held a title and no body. 40 was tried first: the second body line then sits
  half a pixel below the body limit, 10px above the bottom edge, and is dropped.)
- A node occupying cells `(x,y)` to `(x+w-1, y+h-1)` is drawn as a rectangle of
  `w*cell.w - gap.x` by `h*cell.h - gap.y`, centred horizontally in its cells.
- Vertically the node is **not** centred: its top edge sits `round(gap.y*0.61)`
  below the top of its first cell, the rest of the gap falls below it. The
  asymmetry leaves room for a zone's label to sit on its top border without
  touching the first row of nodes.
- The canvas has a margin of 34px on every side, plus a header block above the
  grid when `diagram` has a title: 78px, or 104px when `eyebrow` is set.

## Text inside a box

Text positions in a box of the default shapes, with `k` the box's text factor, shared by
the boxes of its component type or look (spec/RENDERING.md, "Text grows inside its box"; `k = 1`
at the base size) and `y0` the top of the
box. Every `+` distance below is multiplied by `k` except where it says fixed.

- Title above a body: first baseline at `y0 + 14 + 13k` (so the capitals' top is `16.6px` below
  the border at `k = 1`), further title lines every `19k`; the first body baseline is `27k` below the last title
  baseline (`19k` for the title's own line, then `8k`), its lines every `16.5k`, an empty line is `0.55` of that. Title lines are
  wrapped at `(width - 32 - icon) / k` of the base width estimate, body lines at the body width
  estimate for the size `12.5k`. The body stops at 10px above the bottom border (6px above the tag
  row when there are tags), measured at the baseline of a line.
- Title alone, centred between the top and bottom: the first baseline is `6k` below the middle of the
  box for one line, `-1k` for two lines; under a type name `11k` and `5k`. Lines are `16k` apart. The
  type name is fixed: 11px, baseline 19px below the top.
- An icon is 18px square, centred on the first title line at any `k`; tags are 16px high at the
  bottom row at any `k`.

## Zones

- A zone covers whole cells. Its rectangle is inset from the cell boundary by
  `5 + 7*(depth-1)` pixels, so a nested zone's border is visible inside its
  parent's.
- Child coordinates are relative to the zone's top-left cell. Nesting is
  unlimited in principle; beyond depth 3 the insets make labels crowded and an
  implementation may warn.

## The fine grid (routing space)

Routing happens on a grid of half-cells. Cell `(x,y)` spans fine coordinates
`[2x, 2x+2]` by `[2y, 2y+2]`, so:

- **even** fine coordinates are cell boundaries — the gutters between nodes;
- **odd** fine coordinates are cell middles.

A node blocks the strict interior of its fine rectangle: fine points `i` with
`2x < i < 2(x+w)` and `j` with `2y < j < 2(y+h)`. Its edges stay free, which is
what lets a line slide along a node's side but never cross it.

Port points, where a connection meets a node:

```text
  north  (2x + w,      2y)
  south  (2x + w,      2(y+h))
  west   (2x,          2y + h)
  east   (2(x+w),      2y + h)
```

`via X,Y` is expressed in absolute cell coordinates and maps to fine `(2X, 2Y)`;
`.5` values are allowed and land on cell middles, e.g. `via 6.5,2` is fine
`(13,4)`.

## Fine to pixel

Horizontally the mapping is linear: `px(i) = margin + i * cell.w / 2`.

Vertically it is not. Even `j` maps to the cell boundary
`margin + j/2 * cell.h`; odd `j` maps to the **vertical middle of a node in
that row**, which is lower than the middle of the cell because of the
asymmetric gap above. Both mappings must agree with the node rectangles, or
lines will not meet the boxes they point at.
