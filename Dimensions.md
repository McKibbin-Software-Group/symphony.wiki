Dimensions are represented as a list of [[Dimension]]s.

Dimensions must not be empty.

Each [[Dimension]] in a Dimensions must have a different name but they may have some or all of their members in common.

The order of [[Dimension]]s in a [[Dimensions]] is strict. Two Dimensions that include the same [[Dimension]]s, but in a different order, are not equivalent.

Examples:

- `[all_regions, all_sectors]` is a valid Dimensions of consisting of a [[Dimension]] called `all_regions` followed by a [[Dimension]] called  `all_sectors`.

- `[all_regions, region_1]` is a valid Dimensions consisting of a [[Dimension]] called `all_regions` followed by a [[Dimension]] called  `region_1`.
