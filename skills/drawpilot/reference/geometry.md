<!-- Generated from spec/GEOMETRY.md by bin/rails plugin:build. Edit the source, not this copy. -->
# Geometry (normative)

Everything in the drawing derives from one integer grid. An implementation may
choose its own units internally, but the observable behaviour below is fixed:
the same source must produce the same arrangement anywhere.

## Cells and nodes

- A cell is `cell.w x cell.h` pixels, default `190 x 120`, set by `cell WxH`.
- `spacing` sets the gap left around a node inside its cell:

      spacing   gap x   gap y
      tight      22      26
      normal     56      62
      wide       78      86

- A node occupying cells `(x,y)` to `(x+w-1, y+h-1)` is drawn as a rectangle of
  `w*cell.w - gap.x` by `h*cell.h - gap.y`, centred horizontally in its cells.
- Vertically the node is **not** centred: its top edge sits `round(gap.y*0.61)`
  below the top of its first cell, the rest of the gap falls below it. The
  asymmetry leaves room for a zone's label to sit on its top border without
  touching the first row of nodes.
- The canvas has a margin of 34px on every side, plus a header block above the
  grid when `diagram` has a title: 78px, or 104px when `eyebrow` is set.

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

      north  (2x + w,      2y)
      south  (2x + w,      2(y+h))
      west   (2x,          2y + h)
      east   (2(x+w),      2y + h)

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
