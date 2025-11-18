Dimensions are represented as a list of [[Dimension]]s.

Dimensions may be empty. Empty Dimensions are used for global variables.

Each [[Dimension]] in a [[Dimensions]] must have a different name but they may have some or all of their members in common.

The order of [[Dimension]]s in a [[Dimensions]] is strict. Two [[Dimensions]] that include the same [[Dimension]]s but in a different order are not equivalent.

Examples:

- `[]` is an valid empty [[Dimensions]].

- `[all_regions, all_sectors]` is a valid [[Dimensions]] of all_regions, and all_sectors.

- `[all_regions, region_1]` is a valid [[Dimensions]]: `all_regions`, and `region_1`.
