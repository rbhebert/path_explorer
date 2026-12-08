# Skip patterns and their changes

How the item universes ('ASK:' text in the codebooks) were compared across waves, and how many changed. Per-item texts and changes are in products/<code>_skip_patterns.md.

Source: ICPSR 36498 (PATH Study public-use files), version V25, and ICPSR 37786 (Special Collection public-use files: Waves 4.5, 5.5, 7.5, PATH-ATS), version V10; documentation-only bundles. Built on 2026-12-07; see README.md for provenance labels.

## Method

- An item is a survey (adult or youth/parent file) x stem. Its ASK text in each wave comes from the codebook;
  texts are compared after removing wave prefixes and normalizing case, spacing and
  a final period. Consecutive waves in which the item appears are compared, along
  Waves 1-8. Each special collection is compared separately with the primary waves before and after it
  (4.5 with 4 and 5; 5.5 and ATS with 5 and 6; 7.5 with 7 and 8); those changes are in their own table.
- Each distinct pair of texts was classified by a Claude model [model tag]:
  wording_only (same people asked), longitudinal_routing (panel-design wording only), narrowed, broadened,
  redefined (neither clearly narrower nor broader) or mixed (opposite directions), with a one-line description.
- A change between waves with no ASK text in one of them is not counted (the item has no universe in that wave).
- Where the codebook has no ASK text, the products/<code>_skip_patterns.md files give the routing from the
  annotated instrument. Changes between two waves where either lacks codebook
  ASK text compare the instrument texts of both waves and are classified the same way;
  they are counted separately below, not in the tables above.

## Changes in the instrument routing, by type [model tag]

| change_type | adult | youth |
|---|---|---|
| broadened |  2 | 1 |
| mixed |  3 | 0 |
| narrowed | 16 | 9 |
| redefined | 20 | 0 |
| wording_only |  1 | 0 |

## Skip errors and data errors noted in the annotated instruments

Variables (not items) with a note, by wave and file. Per-item notes are in products/<code>_skip_patterns.md.

| wave | audience | variables matched | skip error | data error |
|---|---|---|---|---|
| 1 | adult | 1398 | 404 | 261 |
| 2 | adult | 1889 | 264 | 852 |
| 3 | adult | 1870 | 418 | 218 |
| 4 | adult | 1888 | 143 | 121 |
| 5 | adult | 2018 |  32 | 192 |
| 6 | adult | 2272 | 102 | 353 |
| 7 | adult | 2473 |  54 | 130 |
| 8 | adult | 2723 | 432 | 127 |
| 1 | youth_parent | 1005 |  11 |  14 |
| 2 | youth_parent | 1200 |  48 |  98 |
| 3 | youth_parent | 1212 |  60 | 263 |
| 4 | youth_parent | 1271 |   5 |  35 |
| 5 | youth_parent | 1398 |   0 |  66 |
| 6 | youth_parent | 1681 |  25 |  20 |
| 7 | youth_parent | 1732 |   1 |  50 |
| 8 | youth_parent | 1950 |  23 |  44 |

## Changes by type and survey [model tag]

| change_type | adult | youth | parent |
|---|---|---|---|
| broadened | 1021 | 530 | 12 |
| longitudinal_routing |  739 |  43 |  0 |
| mixed |  812 | 277 |  2 |
| narrowed | 1324 | 564 | 23 |
| redefined |  862 | 394 | 21 |
| wording_only | 1064 | 609 | 49 |

## Changes by type and wave pair [model tag]

| change_type | W1 to W2 | W1 to W3 | W1 to W5 | W1 to W6 | W1 to W8 | W2 to W3 | W2 to W4 | W2 to W6 | W2 to W7 | W3 to W4 | W3 to W5 | W4 to W5 | W4 to W6 | W4 to W7 | W5 to W6 | W6 to W7 | W7 to W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| broadened | 278 |  0 | 0 | 0 | 0 | 301 | 14 | 0 | 0 | 177 |  3 | 120 | 1 |  0 | 312 | 307 |  50 |
| longitudinal_routing |  70 |  0 | 0 | 0 | 0 |   8 |  0 | 0 | 0 | 104 |  0 |  95 | 0 |  0 |  38 | 239 | 228 |
| mixed | 336 |  4 | 0 | 1 | 0 | 201 |  0 | 8 | 3 | 206 |  3 |  52 | 0 |  3 | 167 |  60 |  47 |
| narrowed | 338 |  7 | 1 | 9 | 1 | 250 |  2 | 0 | 0 | 234 | 17 | 694 | 0 | 10 | 142 |  75 | 131 |
| redefined | 221 |  5 | 8 | 0 | 0 | 233 |  0 | 0 | 2 | 263 |  0 |  54 | 0 |  0 | 199 |  96 | 196 |
| wording_only | 287 | 14 | 0 | 0 | 0 | 168 |  0 | 0 | 0 | 325 |  7 | 369 | 1 |  1 | 336 |  94 | 120 |

## Special collections: changes against the primary waves around them [model tag]

| change_type | W4 to W4.5 | W4.5 to W5 | W5 to W5.5 | W5 to ATS | W5.5 to W6 | ATS to W6 | W7 to W7.5 | W7.5 to W8 |
|---|---|---|---|---|---|---|---|---|
| broadened | 21 |  21 | 209 | 40 | 335 |  90 |   17 | 1763 |
| longitudinal_routing |  0 |   8 | 887 | 69 | 480 |  57 |  125 |    4 |
| mixed |  0 |  11 |  17 |  3 | 115 |  95 |  340 |  431 |
| narrowed |  1 | 291 | 315 | 76 | 185 | 104 | 1802 |   46 |
| redefined |  0 |  17 | 352 | 30 | 338 | 102 |  168 |   57 |
| wording_only | 13 | 182 |  57 | 27 | 436 |  25 |   68 |   48 |

Items with a skip pattern: 8750; items whose skip pattern changes at least once along Waves 1-8: 3610; changes along Waves 1-8: 8346; special-collection comparisons with a change: 9878; texts flagged as possibly cut off: 50.
