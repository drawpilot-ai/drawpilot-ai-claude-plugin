<!-- Generated from DrawPilot's own spec/ROUTING. Edit the source, not this copy. -->
# Connection routing (normative behaviour, free implementation)

Routing is the one thing the author does not control cell by cell, so it has to
be good. The algorithm below is what the reference implementation does; another
implementation may differ as long as it satisfies the invariants.

## Invariants

1. A connection never passes through a node rectangle.
2. Segments are orthogonal; diagonals are not produced.
3. A connection honours any `S:T` ports and passes through every valid `via`
   point in order.
4. Two connections never run on top of each other for any visible distance.
5. Given the same source, the same picture comes out — no randomness, no
   dependence on iteration order of hash maps.

## Search

A* over the fine grid, with state `(point, incoming direction)`:

- step cost 1 per fine unit;
- `+3` per turn;
- `+0.8` per previous use of that fine segment by an already routed connection,
  which spreads parallel lines apart;
- `+0.25` for a step along a cell middle, which biases lines into the gutters;
- arriving at the target from a direction other than straight into the chosen
  side costs one extra turn.

Blocked fine points are the node interiors from GEOMETRY.md. Zones never block.

## Ports

If the author did not fix a side, try all four on each free end and keep the
cheapest complete path; ties break towards `e`/`w`. With `via` points, the path
is routed leg by leg, the incoming direction carrying over between legs, and
only the first and last legs vary their side.

If no path exists, the connection is drawn as a straight line between box
centres, marked as failed, and a diagnostic is raised naming the connection.

## Spreading and nudging

After all connections are routed:

1. Collect maximal straight segments and group them by the line they lie on.
2. Within a group, cluster segments that overlap, and assign each cluster's
   members to tracks by greedy interval colouring.
3. Offset track `t` of a cluster of `n` by `(t - (n-1)/2) * track` pixels, where
   `track` is the **distance between tracks**: the largest the channel allows, between
   the base and 24 px. Both endpoints of the segment move, so the path stays connected and
   orthogonal.

   - The base is 8 px, 6 px at `tight` spacing: the closest the compiler ever puts two lines
     (routing must still succeed). The distance it aims for is 12 px (6 px at `tight`), and
     with more room it spreads the lines up to 24 px apart.
   - Each track keeps `clear` from the boxes beside its channel: 12 px, 4 px at `tight`. With
     `room` the distance from the line to the nearest box beside it over the segment's
     extent (nothing beside it: unlimited) and `reach` the distance of the track from the
     middle of the cluster, `track <= (room - clear) / reach`. In a gutter between two boxes
     the room is half the gap (GEOMETRY.md), so for the outermost tracks
     `track = (gap - 2 * clear) / (n - 1)`: in a normal-spacing column gutter (gap 56) two
     lines are 24 px apart, three 16, four 10.7, and five or more 8 (the base). A line centred on a
     row gutter has the smaller of the two sides as its room, because the cluster is centred
     on the line, not on the channel: at normal spacing the boxes are 15 px above and 23 px
     below a row gutter's line, so two lines side by side there stay 8 px apart. A line
     through empty cells has no box beside it and gets 24 px.
   - The edge of the canvas limits a channel like a box does, 18 px from it instead of `clear`:
     a line is never drawn outside the canvas (the header is above its top edge), and keeps
     the 18 px from it that lines kept before these distances. It limits the spread of a
     cluster and the shift of step 5, and is not reported by `crowded_channel`.
   - A crowded channel is never drawn closer than the base, except where a box beside the
     channel or the side a stub meets leaves less, down to 1 px. It is reported
     (`crowded_channel`, DIAGNOSTICS.md) whenever lines are under 12 px apart, or a line under
     12 px from a box or the border of a group.
4. Where several connections leave the same side of a node, fan their
   attachment points along that side, ordered by where each one goes next, so
   they do not emerge from one point. The fan uses the same distance, within
   the length of the side: its outermost point stays 6 px (a quarter of the side on a
   shorter one) from the corners.
5. Keep clear of group borders. Lines run on cell boundaries, and a group's
   rectangle is inset from them by only 5 px (GEOMETRY.md, "Zones"), so a line along a
   group's edge would sit 5 px from it. A cluster (a line alone on its line counts as a cluster
   of one) with a track within 12 px of the edge of a group (10 px at `tight`), over the span
   where the cluster and that edge overlap, is shifted across its line as a whole, every
   track by the same amount, until its nearest track is that far from the border. It moves
   away from the border, to the side its middle is on: out of the group for a line on a cell
   boundary. A line that crosses a border at a right angle is not along it and is left alone.
   - The shift stops where the outermost track would come closer than `clear` to a box
     beside the channel, or off the side of a box a stub of the cluster leaves; with
     less room than that the cluster gets what there is, down to none.
   - With borders on both sides of the line within reach (two groups side by side, only
     about 10 px apart at the cell boundary), neither side can have 12 px: the cluster is
     centred between the nearest border on each side, within the same limit.
   - Nested groups: the border that asks for the largest shift decides.
   - Nothing else about the path changes: it still attaches to its boxes, its segments are
     orthogonal and its ends stay connected, since the shifted segment's neighbours stretch
     or shrink with it.

The routes (which cells a line passes) never depend on any of this: steps 3 to 5 only move
lines inside their channel, so a limit that cannot be kept for lack of room is kept as far as
the room goes and reported, never bought with a longer route or a different crossing count.

## Crossing reduction (required)

Greedy track assignment produces crossings that a different order within the
same cluster would avoid. After nudging, count crossings; then, for each
cluster, try reversing its track order, keep the arrangement if it lowers the
total, and repeat for at most two passes.

This is not optional polish: without it, two lines leaving the same side of one
node and turning in the same direction cut across each other's stubs, which is
the most common ugly artefact in generated diagrams.

## Labels

A connection label is placed on the longest segment of its path, preferring the
middle of that segment and avoiding the stubs at either end (then 30% and 70%
along it; only when all of those are rejected, other points along the lines: 40%, 60%, 20%,
80%, 10% and 90% of each segment). A candidate
position is rejected if its box overlaps a node, a zone's label, or a label
already placed. The header bar of a `band` or `softband` group (its whole width, the height
of the bar) is an obstacle in the same way, as long as some position avoids it, tested on the
label's box less its padding (6 px at the sides, 4 above and below, as for a box below), so a
box that only touches the bar with its padding is not moved. Where the bar is in the way of the
position the label would have, it goes to the first free position off the bars on the longest
segment (the positions above in order, then the others), and to a segment shorter than another
only when every position on the longer ones is taken or on a bar: not from the middle of a long
run to a stub because a bar is there. A label is put on a bar only when every position along the
line is either on a bar or otherwise rejected, and that is not an overlap to report. If every candidate is rejected, the positions
are tried once more with the 16 px of padding around the label's text counted as free: a
node, or a label already placed, may reach 6 px into it at the sides and 4 px at the top and bottom
(a label is 19 px high, the text 3 to 3.5 px from its top and bottom edge: more would put the text
over the box with no warning). If every candidate is
still rejected, the best one is used and a diagnostic is raised. Labels are drawn with a halo (the text stroked in the
background colour beneath itself) so a line passing behind stays readable.

Crossings between connections are counted and reported as information, never as
an error: some crossings are inherent to the author's layout.
