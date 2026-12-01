<!-- Generated from spec/ROUTING.md by bin/rails plugin:build. Edit the source, not this copy. -->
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
3. Offset track `t` of a cluster of `n` by `(t - (n-1)/2) * track` pixels,
   where `track` is 6px at `tight` spacing and 8px otherwise. Both endpoints of
   the segment move, so the path stays connected and orthogonal.
4. Where several connections leave the same side of a node, fan their
   attachment points along that side, ordered by where each one goes next, so
   they do not emerge from one point.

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
middle of that segment and avoiding the stubs at either end. A candidate
position is rejected if its box overlaps a node, a zone's label, or a label
already placed; if every candidate is rejected, the best one is used and a
diagnostic is raised. Labels are drawn with a halo (the text stroked in the
background colour beneath itself) so a line passing behind stays readable.

Crossings between connections are counted and reported as information, never as
an error: some crossings are inherent to the author's layout.
