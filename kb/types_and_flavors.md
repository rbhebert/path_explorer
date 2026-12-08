# Product types and flavors

Which product types (devices, forms) and which flavors the questionnaire items ask about, by survey and wave, with which use of the product an item refers to, how it measures use, and the nicotine attributes it asks about. Codes were assigned by a Claude model reading each item's label, question text and response options [model tag] ; the words that name each type and flavor were copied from the item and checked against its text in code. Counts are variables.

Source: ICPSR 36498 (PATH Study public-use files), version V25, and ICPSR 37786 (Special Collection public-use files: Waves 4.5, 5.5, 7.5, PATH-ATS), version V10; documentation-only bundles. Built on 2026-12-07; see README.md for provenance labels.

## How to read the counts

- `product_types` and `flavors` are what the item asks about: its subject, a response option, or the one option a
  variable records. Types or flavors named only in a definition or as examples (e.g. 'Was your regular brand
  flavored to taste like menthol, mint, clove, ...?') are kept apart (`definition_types`, `definition_flavors`);
  such yes/no items are counted under 'asks about flavor in general' below, not under each flavor.
- Compare flavor items across surveys and waves only with the same use reference. For example, the adult
  'regular or last brand' flavor items and the youth past-30-day flavor items ask different questions, and the
  Wave 8 e-product flavor item asks about the flavor used most often in the past 30 days.
- Each code is given at the most specific level the wording allows; a family's general code
  (e.g. ecig_unspecified) means the item names the product but not the kind.

## Notes for analysis

- Cigars: PATH asks about traditional cigars, cigarillos and filtered cigars. US tax law instead splits cigars
  into little, large and premium cigars by weight and price; cigarillos are generally large cigars for tax, and
  the codebooks never use 'premium cigar' or 'little cigar'. Don't map PATH's cigar types onto tax categories
  without checking the definitions.
- Cannabis: the past-30-day 'way used marijuana' items (AX0290/YX0290) pair a mode of use with a form: smoked
  flower (joint, pipe, bong), flower in a blunt, vaped liquids or oils, some other way (Wave 6); eaten or drunk
  (from Wave 7); dabbed concentrates in a dab pen or electronic product (Wave 8). A dab pen is also a way of
  vaping concentrates, so the Wave 8 options overlap. Vaping flower is not asked separately.
- Flavor groups are applied in code, not by the model. The two-group split (tobacco/unflavored vs everything else, menthol counted as
  flavored) follows Friedman & Xu (2020) and Brouwer, Hartmann-Boyce & Friedman (2024); the three-group split
  (mint/menthol, other non-tobacco, tobacco/unflavored) follows retail sales studies (Friedman, Liber, Crippen & Pesko 2026). Cooling flavors (ice) are
  put with mint/menthol, a choice made for this knowledge base.

References:

- Friedman AS, Xu S. Associations of flavored e-cigarette uptake with subsequent smoking initiation and cessation. JAMA Network Open. 2020;3(6):e203826. https://doi.org/10.1001/jamanetworkopen.2020.3826
- Brouwer AF, Hartmann-Boyce J, Friedman AS. Potential policy targets to reduce vaping among youths. JAMA Network Open. 2024;7(12):e2451685. https://doi.org/10.1001/jamanetworkopen.2024.51685
- Friedman AS, Liber AC, Crippen A, Pesko MF. E-cigarette flavor restrictions' effects on tobacco product sales. American Journal of Health Economics. 2026;12(2):377-411. https://doi.org/10.1086/734689

## adult survey

### Product types asked about [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cigarette_manufactured | 223 | 244 | 199 | 220 |  | 235 | 248 | 127 | 251 | 273 | 277 | 286 |
| cigarette_roll_your_own | 14 | 20 | 23 | 32 |  | 20 | 20 |  | 28 | 23 | 24 | 24 |
| cigar_unspecified | 13 | 5 | 8 | 13 |  | 8 | 7 | 7 | 11 | 11 | 2 | 12 |
| cigar_traditional | 119 | 174 | 190 | 191 |  | 216 | 220 | 92 | 224 | 231 | 238 | 238 |
| cigarillo | 119 | 178 | 194 | 197 |  | 223 | 220 | 92 | 230 | 237 | 238 | 244 |
| filtered_cigar | 119 | 177 | 193 | 197 |  | 222 | 220 | 92 | 230 | 237 | 238 | 244 |
| cigar_tipped | 1 | 5 | 5 | 4 |  | 4 | 4 | 4 | 4 | 4 | 5 | 4 |
| cigar_with_filter | 1 | 3 | 3 | 4 |  | 4 | 4 | 3 | 4 | 4 | 4 | 4 |
| cigar_no_tip_or_filter | 1 | 5 | 5 | 4 |  | 4 | 4 | 4 | 4 | 4 | 5 | 4 |
| pipe_tobacco | 103 | 130 | 119 | 119 |  | 128 | 131 | 70 | 133 | 136 | 137 | 145 |
| hookah_shisha | 115 | 142 | 128 | 135 |  | 159 | 162 | 67 | 171 | 168 | 169 | 177 |
| hookah_non_tobacco |  |  | 1 | 1 |  | 1 | 1 |  | 1 | 1 | 1 | 1 |
| ecig_unspecified | 214 | 265 | 290 | 296 |  | 311 | 291 | 120 | 344 | 349 | 351 | 331 |
| ecig_disposable | 3 | 2 |  | 2 |  | 3 | 3 | 1 | 6 | 6 | 6 | 6 |
| ecig_cartridge_pod_unspecified | 12 | 36 | 41 | 29 |  | 31 | 28 | 16 | 37 | 37 | 35 | 37 |
| ecig_prefilled_pod_cartridge |  |  |  | 2 |  | 3 | 3 | 1 | 6 | 6 | 6 | 6 |
| ecig_refillable_pod_cartridge |  |  | 1 |  |  |  |  |  | 1 | 1 | 1 | 1 |
| ecig_tank_mod |  | 2 | 5 | 4 |  | 4 | 4 | 1 | 7 | 8 | 6 | 5 |
| ecig_e_liquid | 6 | 31 | 46 | 41 |  | 62 | 57 | 27 | 82 | 94 | 90 | 95 |
| e_cigar |  | 5 | 12 | 5 |  | 5 | 5 |  | 4 | 3 | 2 |  |
| e_pipe |  | 5 | 12 | 5 |  | 6 | 5 |  | 4 | 3 | 2 |  |
| e_hookah |  | 5 | 12 | 5 |  | 5 | 5 |  | 4 | 3 | 2 |  |
| heated_tobacco |  |  |  |  |  |  | 2 | 2 | 53 | 171 | 176 | 168 |
| smokeless_unspecified | 118 | 145 | 141 | 143 |  | 155 | 161 | 72 | 158 | 155 | 158 | 174 |
| smokeless_moist_snuff_dip | 8 | 1 | 1 | 3 |  | 2 | 2 |  | 3 | 3 | 3 | 7 |
| smokeless_chewing | 5 | 1 | 1 | 3 |  | 2 | 2 |  | 3 | 3 | 4 | 3 |
| smokeless_dry_snuff | 1 | 1 |  |  |  |  |  |  |  |  |  |  |
| snus_unspecified | 39 | 2 | 9 | 126 |  | 127 | 158 | 72 | 156 | 154 | 158 | 176 |
| snus_pouch | 80 | 133 | 135 | 23 |  | 32 | 3 |  | 5 | 5 | 3 | 3 |
| snus_loose | 1 |  |  | 2 |  | 2 | 2 |  | 2 | 2 | 2 | 2 |
| nicotine_pouch |  |  |  |  |  |  |  |  |  | 48 | 52 | 183 |
| synthetic_nicotine_product |  |  |  |  |  |  |  |  |  |  |  | 8 |
| tobacco_free_nicotine_product |  |  |  |  |  |  |  |  |  |  |  | 8 |
| dissolvable | 108 | 133 | 5 | 7 |  | 9 | 9 | 2 | 9 | 4 | 2 | 2 |
| oral_nicotine_other |  |  |  |  |  |  |  |  |  | 41 | 45 | 55 |
| cannabis_unspecified | 6 | 4 | 4 | 6 |  | 4 | 4 | 2 | 6 | 7 | 7 | 7 |
| cannabis_smoked_flower |  | 1 | 1 | 1 |  | 1 | 1 |  | 3 | 3 | 3 | 3 |
| cannabis_blunt | 44 | 112 | 167 | 182 |  | 179 | 179 | 38 | 186 | 191 | 190 | 195 |
| cannabis_mixed_with_tobacco |  |  |  |  |  |  |  |  | 1 | 1 | 1 | 1 |
| cannabis_vaped |  |  | 4 | 5 |  | 5 | 5 | 3 | 10 | 8 | 9 | 10 |
| cannabis_concentrate_dab |  |  |  |  |  |  |  |  |  |  |  | 1 |
| cannabis_edible_drink |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |
| cannabis_other_form |  |  |  |  |  |  |  |  | 1 | 1 | 1 | 1 |
| nrt_unspecified | 9 | 10 | 15 | 10 |  | 3 | 7 |  | 4 | 3 | 5 | 21 |
| nrt_patch | 21 | 20 | 30 | 39 |  | 43 | 43 | 5 | 45 | 44 | 43 | 11 |
| nrt_gum | 21 | 20 | 30 | 39 |  | 41 | 41 | 5 | 41 | 41 | 41 | 10 |
| nrt_lozenge | 21 | 20 | 30 | 39 |  | 41 | 41 | 5 | 41 | 41 | 41 | 10 |
| nrt_inhaler_spray | 23 | 22 | 32 | 40 |  | 45 | 45 | 5 | 45 | 45 | 45 | 12 |
| cessation_medication | 35 | 34 | 59 | 64 |  | 36 | 38 | 2 | 36 | 36 | 38 | 36 |

### Product types named only in a definition or example list [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cigarette_manufactured | 1 | 1 | 3 | 3 |  | 3 | 2 |  | 3 | 4 | 4 | 5 |
| cigar_unspecified | 1 | 1 | 2 | 2 |  | 2 | 2 |  | 2 | 3 | 3 | 6 |
| cigar_traditional |  |  | 1 | 1 |  | 1 |  |  | 1 | 1 | 1 | 2 |
| cigarillo |  |  | 1 | 1 |  | 1 |  |  | 1 | 1 | 1 | 2 |
| filtered_cigar |  |  | 1 | 1 |  | 1 |  |  | 1 | 1 | 1 | 2 |
| pipe_tobacco | 1 | 1 | 3 | 3 |  | 3 | 2 |  | 3 | 4 | 4 | 8 |
| hookah_shisha | 1 | 1 | 3 | 3 |  | 3 | 2 |  | 3 | 4 | 4 | 8 |
| ecig_unspecified | 1 | 1 | 3 | 3 |  | 6 | 6 | 1 | 10 | 10 | 9 | 8 |
| ecig_disposable |  |  |  |  |  |  |  |  |  |  |  | 1 |
| ecig_cartridge_pod_unspecified |  |  |  |  |  |  |  |  | 6 | 9 | 7 | 7 |
| ecig_tank_mod |  | 2 | 3 | 6 |  | 7 | 6 | 3 | 8 | 10 | 8 | 7 |
| ecig_e_liquid |  |  |  |  |  |  |  |  |  |  |  | 1 |
| e_cigar |  | 2 | 3 | 4 |  | 5 | 5 | 2 | 7 | 9 | 7 |  |
| e_pipe |  | 2 | 3 | 4 |  | 5 | 5 | 2 | 7 | 9 | 7 |  |
| e_hookah |  | 2 | 3 | 6 |  | 7 | 6 | 3 | 7 | 9 | 7 | 6 |
| heated_tobacco |  |  |  |  |  | 1 |  |  | 1 | 2 | 2 | 3 |
| smokeless_unspecified | 1 | 1 | 3 | 3 |  | 3 | 2 |  | 3 | 3 | 3 | 7 |
| smokeless_moist_snuff_dip | 5 | 7 | 18 | 27 |  | 27 | 24 | 5 | 27 | 28 | 27 | 31 |
| smokeless_chewing | 5 | 7 | 18 | 27 |  | 27 | 24 | 5 | 27 | 28 | 27 | 31 |
| smokeless_dry_snuff | 1 | 1 |  |  |  |  |  | 1 |  |  |  | 5 |
| snus_unspecified | 1 | 1 | 1 | 3 |  | 3 | 2 |  | 3 | 3 | 3 | 7 |
| snus_pouch | 2 | 1 | 2 |  |  |  |  |  |  |  |  |  |
| snus_loose | 2 | 4 | 3 |  |  |  |  |  |  |  |  |  |
| nicotine_pouch |  |  |  |  |  |  |  |  |  | 2 | 2 | 5 |
| dissolvable | 1 | 1 | 2 | 2 |  | 2 | 1 |  | 2 | 1 | 1 |  |
| oral_nicotine_other |  |  |  |  |  |  |  |  |  | 2 | 2 | 3 |
| nrt_unspecified |  |  |  |  |  |  |  |  |  |  |  | 1 |
| nrt_patch |  |  |  | 1 |  | 1 | 1 |  | 1 | 1 | 1 | 3 |
| nrt_gum |  |  |  | 1 |  | 1 | 1 |  | 1 | 1 | 1 | 3 |
| nrt_lozenge |  |  |  | 1 |  | 1 | 1 |  | 1 | 1 | 1 | 3 |
| nrt_inhaler_spray |  |  |  | 1 |  | 1 | 1 |  | 1 | 1 | 1 | 3 |

### Flavors asked about [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| tobacco |  |  | 4 | 5 |  | 6 | 6 | 5 | 9 | 10 | 10 | 8 |
| menthol | 3 | 39 | 40 | 41 |  | 52 | 52 | 30 | 56 | 58 | 58 | 64 |
| mint | 3 | 39 | 46 | 47 |  | 58 | 58 | 30 | 55 | 55 | 55 | 64 |
| cooling |  |  | 6 | 6 |  | 8 | 8 | 6 | 8 | 8 | 8 | 60 |
| fruit |  | 38 | 34 | 33 |  | 44 | 44 | 26 | 46 | 46 | 46 | 50 |
| candy_dessert_sweets |  | 38 | 36 | 33 |  | 44 | 44 | 26 | 46 | 46 | 46 | 50 |
| chocolate |  | 38 | 34 | 33 |  | 44 | 44 | 26 | 46 | 46 | 46 | 50 |
| clove_spice |  | 38 | 34 | 33 |  | 44 | 44 | 26 | 46 | 46 | 46 | 50 |
| alcoholic_drink |  | 38 | 34 | 33 |  | 44 | 44 | 26 | 46 | 46 | 46 | 50 |
| non_alcoholic_drink |  |  | 4 | 3 |  | 4 | 4 | 5 | 6 | 6 | 6 | 5 |
| other_flavor |  | 38 | 37 | 33 |  | 44 | 44 | 26 | 46 | 46 | 46 | 50 |
| unflavored |  |  | 2 | 2 |  | 5 | 5 |  | 6 | 6 | 6 | 6 |

### Flavors named only as examples [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| menthol | 18 | 38 | 30 | 30 |  | 65 | 34 | 15 | 34 | 34 | 34 | 39 |
| mint | 18 | 38 | 30 | 30 |  | 65 | 34 | 15 | 35 | 35 | 35 | 40 |
| cooling |  |  | 6 | 6 |  | 7 | 6 | 4 | 6 | 6 | 6 | 41 |
| fruit | 20 | 38 | 30 | 32 |  | 67 | 36 | 15 | 36 | 36 | 36 | 41 |
| candy_dessert_sweets | 20 | 38 | 30 | 32 |  | 67 | 36 | 15 | 36 | 36 | 36 | 41 |
| chocolate | 20 | 38 | 30 | 32 |  | 67 | 36 | 15 | 36 | 36 | 36 | 41 |
| clove_spice | 20 | 38 | 30 | 32 |  | 68 | 36 | 15 | 36 | 36 | 36 | 41 |
| alcoholic_drink | 20 | 38 | 30 | 32 |  | 65 | 36 | 15 | 36 | 36 | 36 | 41 |
| non_alcoholic_drink |  |  |  | 2 |  | 3 | 3 | 1 | 3 | 3 | 3 | 3 |

### Flavor groups, two-way (of the flavors asked about) [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| tobacco_unflavored |  |  | 6 | 5 |  | 9 | 9 | 5 | 12 | 13 | 13 | 11 |
| non_tobacco | 3 | 267 | 259 | 248 |  | 259 | 259 | 153 | 300 | 302 | 302 | 366 |

### Flavor groups, three-way (of the flavors asked about) [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| tobacco_unflavored |  |  | 6 | 5 |  | 9 | 9 | 5 | 12 | 13 | 13 | 11 |
| mint_menthol | 3 | 39 | 46 | 47 |  | 58 | 58 | 48 | 92 | 94 | 94 | 141 |
| other_non_tobacco |  | 228 | 213 | 201 |  | 212 | 212 | 114 | 220 | 220 | 220 | 238 |

### Flavor items by use reference [model tag]

Variables that ask about a named flavor, about flavor in general, or list flavors as examples, by which use they refer to.

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ever_used |  |  |  |  |  |  |  |  |  |  |  | 5 |
| first_used | 11 | 112 | 102 | 92 |  | 93 | 93 | 75 | 102 | 103 | 103 | 124 |
| past_30_days |  | 80 | 96 | 104 |  | 115 | 115 | 91 | 127 | 127 | 127 | 150 |
| regular_or_last_brand | 12 | 56 | 68 | 61 |  | 93 | 28 |  | 67 | 67 | 67 | 75 |
| usual_product |  | 56 | 28 | 32 |  |  | 65 |  | 35 | 35 | 35 | 48 |
| most_often |  |  |  |  |  | 11 | 11 | 9 | 12 | 12 | 12 | 13 |
| last_used |  | 56 | 28 | 32 |  |  | 65 |  | 35 | 35 | 35 | 48 |
| quit_attempt |  |  |  |  |  |  |  | 11 | 11 | 11 | 11 | 10 |
| not_own_use |  | 1 | 1 | 3 |  | 6 | 6 |  | 7 | 8 | 8 | 8 |
| not_stated | 9 | 9 | 8 | 8 |  | 8 | 8 |  | 8 | 8 | 8 | 9 |

Of these, asking about flavor in general (no flavor asked about one by one): 544 variables.

### Use measures (items measuring the respondent's own use) [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ever_use | 46 | 8 | 32 | 36 |  | 31 | 59 | 20 | 40 | 32 | 62 | 56 |
| lifetime_threshold | 23 | 12 | 13 | 12 |  | 12 | 13 | 10 | 10 | 12 | 12 | 15 |
| fairly_regular | 44 | 29 | 48 | 46 |  | 48 | 51 | 21 | 30 | 38 | 44 | 36 |
| past_30_day_any | 20 | 10 | 22 | 22 |  | 23 | 23 | 20 | 17 | 33 | 43 | 46 |
| days_past_30 | 9 | 9 | 11 | 11 |  | 21 | 21 | 21 | 23 | 25 | 25 | 27 |
| every_day_some_days | 56 | 28 | 58 | 59 |  | 55 | 66 | 15 | 28 | 45 | 49 | 30 |
| past_12_month_any | 2 | 16 | 20 | 19 |  | 36 | 36 | 27 | 38 | 43 | 47 | 40 |
| time_since_last_use | 70 | 74 | 120 | 105 |  | 118 | 121 | 75 | 118 | 127 | 137 | 120 |
| amount_per_day | 55 | 57 | 67 | 73 |  | 69 | 63 | 44 | 71 | 91 | 78 | 90 |
| derived_use_status | 111 | 133 | 129 | 127 |  | 151 | 148 | 145 | 151 | 162 | 146 | 158 |

### Nicotine attributes [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| nicotine_content | 3 | 3 | 4 | 3 |  | 2 | 2 |  | 3 | 3 | 2 | 3 |
| nicotine_strength | 3 | 2 | 3 | 4 |  | 9 | 9 |  | 10 | 10 | 10 | 14 |
| nicotine_salt |  |  |  |  |  |  |  |  | 1 | 1 | 1 | 1 |
| nicotine_source |  |  |  |  |  |  |  |  |  |  |  | 16 |

## youth survey

### Product types asked about [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cigarette_manufactured | 155 | 168 | 152 | 159 | 161 | 173 | 187 |  | 195 | 201 | 202 | 218 |
| cigarette_roll_your_own |  |  | 2 | 2 | 2 | 2 | 2 |  | 2 | 2 | 2 | 2 |
| bidi | 69 | 38 | 35 | 34 | 37 | 36 | 36 |  | 38 | 36 | 36 |  |
| kretek | 70 | 38 | 35 | 34 | 37 | 36 | 36 |  | 38 | 4 |  |  |
| cigar_unspecified | 15 | 2 | 1 | 1 | 1 | 1 | 3 |  | 1 | 2 | 2 | 2 |
| cigar_traditional | 80 | 125 | 131 | 141 | 145 | 161 | 161 |  | 172 | 168 | 168 | 184 |
| cigarillo | 80 | 130 | 137 | 148 | 149 | 166 | 163 |  | 177 | 173 | 173 | 189 |
| filtered_cigar | 80 | 128 | 134 | 146 | 146 | 166 | 163 |  | 177 | 173 | 173 | 189 |
| cigar_tipped | 1 | 4 | 4 | 4 | 3 | 4 | 2 |  | 4 | 4 | 2 | 4 |
| cigar_with_filter | 1 | 2 | 2 | 2 | 2 | 2 | 2 |  | 2 | 2 | 2 | 2 |
| cigar_no_tip_or_filter | 1 | 4 | 4 | 4 | 3 | 4 | 2 |  | 4 | 4 | 2 | 4 |
| pipe_tobacco | 65 | 43 | 41 | 41 | 48 | 50 | 52 |  | 56 | 53 | 53 | 63 |
| hookah_shisha | 80 | 99 | 102 | 108 | 111 | 132 | 134 |  | 142 | 131 | 131 | 145 |
| hookah_non_tobacco | 1 | 1 | 2 | 2 | 2 | 2 | 2 |  | 2 | 2 | 2 | 2 |
| ecig_unspecified | 88 | 117 | 162 | 178 | 182 | 199 | 186 |  | 223 | 224 | 226 | 218 |
| ecig_disposable | 1 |  |  |  |  | 1 | 1 |  | 2 | 2 | 2 | 2 |
| ecig_cartridge_pod_unspecified | 9 | 25 | 30 | 25 | 25 | 26 | 26 |  | 29 | 30 | 30 | 30 |
| ecig_prefilled_pod_cartridge |  |  |  |  |  | 1 | 1 |  | 3 | 3 | 3 | 3 |
| ecig_refillable_pod_cartridge |  |  | 1 |  |  |  |  |  | 1 | 1 | 1 | 1 |
| ecig_tank_mod |  | 2 | 5 | 3 | 4 | 4 | 4 |  | 6 | 6 | 6 | 4 |
| ecig_e_liquid | 8 | 23 | 28 | 27 | 28 | 37 | 38 |  | 38 | 42 | 43 | 44 |
| e_cigar |  | 1 | 6 | 5 | 5 | 5 | 4 |  | 3 | 2 | 2 |  |
| e_pipe |  | 1 | 6 | 5 | 5 | 5 | 4 |  | 3 | 2 | 2 |  |
| e_hookah |  | 1 | 6 | 5 | 5 | 5 | 4 |  | 3 | 2 | 2 |  |
| heated_tobacco |  |  |  |  |  |  | 2 |  | 50 | 119 | 122 | 122 |
| smokeless_unspecified | 80 | 100 | 97 | 99 | 103 | 115 | 121 |  | 124 | 115 | 114 | 132 |
| smokeless_moist_snuff_dip | 7 | 2 | 2 | 2 | 3 | 3 | 4 |  | 2 | 2 | 2 | 7 |
| smokeless_chewing | 4 | 2 | 1 | 2 | 3 | 3 | 4 |  | 2 | 2 | 3 | 3 |
| snus_unspecified | 34 | 2 | 8 | 92 | 93 | 102 | 118 |  | 121 | 111 | 112 | 132 |
| snus_pouch | 34 | 80 | 94 | 10 | 12 | 15 | 3 |  | 5 | 5 | 5 | 6 |
| snus_loose | 1 | 2 | 1 | 2 | 2 | 2 | 2 |  | 2 | 2 | 2 | 3 |
| nicotine_pouch |  |  |  |  |  |  |  |  |  | 43 | 50 | 143 |
| synthetic_nicotine_product |  |  |  |  |  |  |  |  |  |  |  | 8 |
| tobacco_free_nicotine_product |  |  |  |  |  |  |  |  |  |  |  | 8 |
| dissolvable | 71 | 36 | 30 | 30 | 33 | 35 | 35 |  | 37 | 6 | 2 | 2 |
| oral_nicotine_other |  |  |  |  |  |  |  |  |  | 36 | 42 | 58 |
| cannabis_unspecified | 6 | 7 | 7 | 7 | 7 | 7 | 7 |  | 8 | 8 | 9 | 9 |
| cannabis_smoked_flower |  | 1 | 1 | 1 | 1 | 1 | 1 |  | 3 | 3 | 3 | 3 |
| cannabis_blunt | 26 | 97 | 106 | 113 | 113 | 119 | 122 |  | 117 | 126 | 123 | 129 |
| cannabis_mixed_with_tobacco |  |  |  |  |  |  |  |  | 1 | 1 | 1 | 1 |
| cannabis_vaped |  |  | 1 | 5 | 5 | 5 | 5 |  | 7 | 7 | 8 | 7 |
| cannabis_concentrate_dab |  |  |  |  |  |  |  |  |  |  |  | 1 |
| cannabis_edible_drink |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |
| cannabis_other_form |  |  |  |  |  |  |  |  | 1 | 1 | 1 | 1 |
| nrt_unspecified |  |  |  | 3 | 5 | 1 | 1 |  | 1 | 1 | 1 | 6 |
| nrt_patch |  |  |  | 8 | 8 | 11 | 12 |  | 11 | 11 | 11 | 4 |
| nrt_gum |  |  |  | 8 | 8 | 11 | 12 |  | 11 | 11 | 11 | 4 |
| nrt_lozenge |  |  |  | 8 | 8 | 11 | 12 |  | 11 | 11 | 11 | 4 |
| nrt_inhaler_spray |  |  |  | 8 | 8 | 13 | 14 |  | 13 | 13 | 13 | 5 |
| cessation_medication |  |  |  | 14 | 12 | 4 | 4 |  | 4 | 4 | 4 | 4 |

### Product types named only in a definition or example list [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cigarette_manufactured | 1 | 1 | 2 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 | 2 |
| bidi | 1 | 1 | 1 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 |  |
| kretek | 1 | 1 | 1 | 1 | 1 | 1 | 1 |  | 1 |  |  |  |
| cigar_unspecified | 1 | 2 | 1 |  |  |  |  |  |  |  |  | 4 |
| cigar_traditional | 1 |  | 1 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 | 1 |
| cigarillo | 1 |  | 1 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 | 1 |
| filtered_cigar | 1 |  | 1 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 | 1 |
| pipe_tobacco | 2 | 2 | 2 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 | 5 |
| hookah_shisha | 2 | 2 | 2 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 | 5 |
| ecig_unspecified | 1 |  | 2 | 3 | 3 | 4 | 4 |  | 4 | 4 | 4 | 3 |
| ecig_disposable | 1 |  |  |  |  |  |  |  |  |  |  | 1 |
| ecig_cartridge_pod_unspecified | 1 |  |  |  |  |  |  |  | 4 | 4 | 6 | 6 |
| ecig_tank_mod |  | 3 | 4 | 6 | 7 | 7 | 7 |  | 6 | 6 | 7 | 7 |
| ecig_e_liquid | 1 |  | 1 | 1 | 1 | 1 |  |  | 1 | 1 |  | 1 |
| e_cigar |  | 3 | 4 | 4 | 5 | 5 | 5 |  | 5 | 5 | 6 |  |
| e_pipe |  | 3 | 4 | 4 | 5 | 5 | 5 |  | 5 | 5 | 6 |  |
| e_hookah |  | 3 | 4 | 6 | 7 | 7 | 7 |  | 5 | 5 | 6 | 6 |
| heated_tobacco |  |  |  |  |  | 1 | 1 |  | 1 | 1 | 1 | 1 |
| smokeless_unspecified | 1 | 1 | 2 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 | 5 |
| smokeless_moist_snuff_dip | 5 | 3 | 17 | 20 | 19 | 20 | 16 |  | 23 | 22 | 22 | 22 |
| smokeless_chewing | 5 | 3 | 17 | 20 | 19 | 20 | 16 |  | 23 | 22 | 22 | 22 |
| smokeless_dry_snuff |  |  |  |  |  |  |  |  |  |  |  | 1 |
| snus_unspecified | 4 | 3 | 1 | 1 |  | 1 | 1 |  | 1 | 1 | 1 | 5 |
| snus_pouch | 1 | 2 | 1 |  | 1 |  |  |  |  |  |  |  |
| snus_loose | 1 | 1 | 11 |  |  |  |  |  |  |  |  |  |
| nicotine_pouch |  |  |  |  |  |  |  |  |  | 1 | 1 | 2 |
| dissolvable | 1 |  | 1 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 |  |
| oral_nicotine_other |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |
| nrt_unspecified |  |  |  |  |  |  |  |  |  |  |  | 1 |
| nrt_patch |  |  |  | 1 | 1 | 1 |  |  | 1 | 1 | 1 | 2 |
| nrt_gum |  |  |  | 1 | 1 | 1 |  |  | 1 | 1 | 1 | 2 |
| nrt_lozenge |  |  |  | 1 | 1 | 1 |  |  | 1 | 1 | 1 | 2 |
| nrt_inhaler_spray |  |  |  | 1 | 1 | 1 |  |  | 1 | 1 | 1 | 2 |

### Flavors asked about [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| tobacco |  |  | 3 | 5 | 5 | 7 | 7 |  | 9 | 10 | 10 | 9 |
| menthol | 3 | 24 | 26 | 27 | 28 | 37 | 38 |  | 40 | 42 | 42 | 47 |
| mint | 3 | 24 | 30 | 31 | 32 | 41 | 42 |  | 39 | 39 | 39 | 47 |
| cooling |  |  | 4 | 4 | 4 | 6 | 6 |  | 6 | 6 | 6 | 40 |
| fruit |  | 22 | 21 | 20 | 20 | 29 | 30 |  | 30 | 30 | 30 | 33 |
| candy_dessert_sweets |  | 22 | 21 | 20 | 20 | 29 | 30 |  | 30 | 30 | 30 | 33 |
| chocolate |  | 22 | 21 | 20 | 20 | 29 | 30 |  | 30 | 30 | 30 | 33 |
| clove_spice |  | 22 | 21 | 20 | 20 | 29 | 30 |  | 30 | 30 | 30 | 33 |
| alcoholic_drink |  | 22 | 21 | 20 | 20 | 29 | 30 |  | 30 | 30 | 30 | 33 |
| non_alcoholic_drink |  |  | 3 | 2 | 2 | 3 | 3 |  | 3 | 3 | 3 | 3 |
| other_flavor |  | 22 | 21 | 20 | 20 | 30 | 30 |  | 30 | 30 | 30 | 33 |
| unflavored |  |  |  | 3 | 3 | 13 | 13 |  | 15 | 15 | 15 | 16 |

### Flavors named only as examples [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| tobacco |  |  | 1 |  |  |  |  |  |  |  |  |  |
| menthol | 33 | 28 | 25 | 18 | 18 | 25 | 25 |  | 25 | 25 | 25 | 30 |
| mint | 33 | 28 | 25 | 18 | 18 | 25 | 25 |  | 26 | 26 | 26 | 31 |
| cooling |  |  | 6 | 4 | 4 | 6 | 6 |  | 6 | 6 | 6 | 32 |
| fruit | 34 | 28 | 25 | 19 | 19 | 27 | 27 |  | 27 | 27 | 27 | 32 |
| candy_dessert_sweets | 34 | 28 | 25 | 19 | 19 | 27 | 27 |  | 27 | 27 | 27 | 32 |
| chocolate | 34 | 28 | 25 | 19 | 19 | 27 | 27 |  | 27 | 27 | 27 | 32 |
| clove_spice | 34 | 28 | 25 | 19 | 19 | 27 | 27 |  | 27 | 27 | 27 | 32 |
| alcoholic_drink | 34 | 28 | 25 | 19 | 19 | 27 | 27 |  | 27 | 27 | 27 | 32 |
| non_alcoholic_drink |  |  | 1 | 1 | 1 | 3 | 3 |  | 3 | 3 | 3 | 3 |

### Flavor groups, two-way (of the flavors asked about) [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| tobacco_unflavored |  |  | 3 | 5 | 5 | 16 | 16 |  | 18 | 19 | 19 | 19 |
| non_tobacco | 3 | 156 | 159 | 153 | 154 | 164 | 164 |  | 185 | 187 | 187 | 229 |

### Flavor groups, three-way (of the flavors asked about) [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| tobacco_unflavored |  |  | 3 | 5 | 5 | 16 | 16 |  | 18 | 19 | 19 | 19 |
| mint_menthol | 3 | 24 | 30 | 31 | 32 | 41 | 42 |  | 63 | 65 | 65 | 95 |
| other_non_tobacco |  | 132 | 129 | 122 | 122 | 132 | 132 |  | 132 | 132 | 132 | 145 |

### Flavor items by use reference [model tag]

Variables that ask about a named flavor, about flavor in general, or list flavors as examples, by which use they refer to.

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ever_used |  |  |  |  |  |  |  |  |  |  |  | 5 |
| first_used | 14 | 88 | 93 | 84 | 84 | 85 | 85 |  | 93 | 94 | 94 | 114 |
| past_30_days | 12 | 88 | 85 | 96 | 96 | 106 | 106 |  | 117 | 117 | 117 | 139 |
| most_often |  |  |  |  |  | 10 | 10 |  | 10 | 10 | 10 | 11 |
| not_own_use | 12 | 8 | 9 | 5 | 5 | 15 | 15 |  | 17 | 18 | 18 | 19 |
| not_stated | 11 | 7 | 7 | 7 | 7 | 7 | 7 |  | 7 | 7 | 7 | 8 |

Of these, asking about flavor in general (no flavor asked about one by one): 476 variables.

### Use measures (items measuring the respondent's own use) [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ever_use | 23 | 51 | 42 | 28 | 43 | 54 | 60 |  | 26 | 30 | 37 | 32 |
| lifetime_threshold | 13 | 9 | 10 | 9 | 8 | 9 | 9 |  | 9 | 10 | 10 | 11 |
| fairly_regular |  | 23 | 24 | 23 | 16 | 23 | 23 |  | 23 | 26 | 26 | 29 |
| past_30_day_any |  | 1 | 10 | 10 | 19 | 18 | 18 |  | 8 | 23 | 32 | 14 |
| days_past_30 | 11 | 11 | 11 | 11 | 20 | 21 | 21 |  | 23 | 25 | 25 | 27 |
| every_day_some_days | 1 | 1 | 1 | 1 |  | 1 | 1 |  | 1 | 1 | 1 | 1 |
| past_12_month_any | 1 | 15 | 16 | 17 | 19 | 32 | 32 |  | 35 | 32 | 32 | 34 |
| time_since_last_use | 13 | 15 | 15 | 36 | 38 | 39 | 41 |  | 38 | 41 | 53 | 39 |
| amount_per_day | 16 | 16 | 16 | 35 | 34 | 35 | 37 |  | 37 | 39 | 38 | 40 |
| derived_use_status | 44 | 45 | 47 | 47 | 56 | 63 | 60 |  | 67 | 61 | 70 | 77 |

### Nicotine attributes [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| nicotine_content |  |  | 2 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 | 1 |
| nicotine_strength |  |  | 1 | 1 | 1 | 3 | 3 |  | 3 | 4 | 5 | 11 |
| nicotine_source |  |  |  |  |  |  |  |  |  |  |  | 16 |

## parent survey

### Product types asked about [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cigarette_manufactured | 5 | 4 | 2 | 2 | 2 | 2 | 3 |  | 3 | 2 | 2 | 2 |
| cigar_unspecified | 1 | 1 | 1 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 | 1 |
| cigar_traditional | 1 |  | 1 | 1 | 1 | 1 | 2 |  | 2 | 1 | 1 | 1 |
| cigarillo | 1 |  | 1 | 1 | 1 | 1 | 2 |  | 2 | 1 | 1 | 1 |
| filtered_cigar | 1 |  | 1 | 1 | 1 | 1 | 2 |  | 2 | 1 | 1 | 1 |
| pipe_tobacco | 2 | 1 | 2 | 2 | 2 | 2 | 3 |  | 3 | 2 | 2 | 2 |
| hookah_shisha | 2 | 1 | 2 | 2 | 2 | 2 | 3 |  | 3 | 2 | 2 | 2 |
| ecig_unspecified | 2 | 1 | 6 | 6 | 6 | 6 | 7 |  | 7 | 6 | 6 | 4 |
| heated_tobacco |  |  |  |  |  |  |  |  |  | 4 | 4 | 4 |
| smokeless_unspecified | 2 | 1 | 3 | 3 | 3 | 3 | 4 |  | 4 | 3 | 3 | 2 |
| snus_unspecified | 1 |  | 1 | 2 | 2 | 2 | 3 |  | 3 | 2 | 2 | 2 |
| snus_pouch |  |  | 1 |  |  |  |  |  |  |  |  |  |
| nicotine_pouch |  |  |  |  |  |  |  |  |  | 1 | 1 | 2 |
| dissolvable | 2 | 1 | 1 | 1 | 1 | 1 | 1 |  | 1 |  |  |  |
| oral_nicotine_other |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |
| nrt_unspecified |  |  |  |  |  |  |  |  |  |  |  | 1 |

### Product types named only in a definition or example list [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cigarette_manufactured | 1 | 1 | 3 | 3 | 3 | 3 | 3 |  | 3 | 3 | 3 | 3 |
| bidi | 1 | 1 |  |  |  |  |  |  |  |  |  |  |
| kretek | 1 | 1 |  |  |  |  |  |  |  |  |  |  |
| cigar_unspecified | 2 | 2 | 3 | 3 | 3 | 3 | 3 |  | 3 | 3 | 3 | 3 |
| pipe_tobacco | 2 | 2 | 3 | 3 | 3 | 3 | 3 |  | 3 | 3 | 3 | 3 |
| hookah_shisha | 2 | 2 | 3 | 3 | 3 | 3 | 3 |  | 3 | 3 | 3 | 3 |
| ecig_unspecified | 2 | 2 | 1 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 | 1 |
| ecig_cartridge_pod_unspecified |  |  |  |  |  |  |  |  | 1 | 1 | 1 | 1 |
| ecig_tank_mod |  |  | 1 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 | 1 |
| e_cigar |  |  | 1 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 |  |
| e_pipe |  |  | 1 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 |  |
| e_hookah |  |  | 1 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 | 1 |
| heated_tobacco |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |
| smokeless_unspecified | 2 | 2 | 1 | 2 | 2 | 2 | 2 |  | 2 | 2 | 2 | 3 |
| smokeless_moist_snuff_dip | 1 | 1 | 3 | 3 | 3 | 3 | 3 |  | 3 | 2 | 2 |  |
| smokeless_chewing | 1 | 1 | 3 | 3 | 3 | 3 | 3 |  | 3 | 2 | 2 |  |
| smokeless_dry_snuff |  | 1 |  |  |  |  |  |  |  |  |  |  |
| snus_unspecified | 1 | 1 | 1 | 2 | 2 | 2 | 2 |  | 2 | 2 | 2 | 3 |
| snus_pouch |  |  | 2 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 |  |
| snus_loose |  |  | 2 | 1 | 1 | 1 | 1 |  | 1 | 1 | 1 |  |
| nicotine_pouch |  |  |  |  |  |  |  |  |  | 1 | 1 | 3 |
| dissolvable | 2 | 2 | 1 | 1 | 1 | 1 | 1 |  | 1 |  |  |  |
| oral_nicotine_other |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 |

### Use measures (items measuring the respondent's own use) [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| past_30_day_any | 6 | 3 | 10 | 10 | 10 | 10 | 10 |  | 10 | 12 | 12 | 13 |
| derived_use_status | 3 |  |  |  |  |  |  |  |  |  |  |  |

## ever/never reference survey

### Product types asked about [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cigarette_manufactured |  |  | 2 | 2 | 2 | 2 | 2 |  | 2 |  | 2 |  |
| bidi |  |  | 1 | 1 | 1 | 1 | 1 |  | 1 |  |  |  |
| kretek |  |  | 1 | 1 | 1 | 1 | 1 |  |  |  |  |  |
| cigar_unspecified |  |  | 1 | 1 | 1 | 1 | 1 |  | 1 |  |  |  |
| cigar_traditional |  |  | 2 | 2 | 2 | 2 | 2 |  | 2 |  | 2 |  |
| cigarillo |  |  | 2 | 2 | 2 | 2 | 2 |  | 2 |  | 2 |  |
| filtered_cigar |  |  | 2 | 2 | 2 | 2 | 2 |  | 2 |  | 2 |  |
| pipe_tobacco |  |  | 2 | 2 | 2 | 2 | 2 |  | 2 |  | 2 |  |
| hookah_shisha |  |  | 2 | 2 | 2 | 2 | 2 |  | 2 |  | 2 |  |
| ecig_unspecified |  |  | 2 | 3 | 2 | 3 | 3 |  | 2 |  | 2 |  |
| heated_tobacco |  |  |  |  |  |  |  |  |  |  | 2 |  |
| smokeless_unspecified |  |  | 2 | 2 | 2 | 2 | 2 |  | 2 |  | 3 |  |
| snus_unspecified |  |  |  |  |  |  |  |  | 2 |  | 2 |  |
| snus_pouch |  |  | 2 | 2 | 2 | 2 | 2 |  |  |  |  |  |
| nicotine_pouch |  |  |  |  |  |  |  |  |  |  | 1 |  |
| dissolvable |  |  | 1 | 1 | 1 | 1 | 1 |  | 1 |  |  |  |
| cannabis_blunt |  |  | 1 | 1 | 1 | 1 | 1 |  | 1 |  |  |  |

### Use measures (items measuring the respondent's own use) [model tag]

| code | W1 | W2 | W3 | W4 | W4.5 | W5 | W5.5 | ATS | W6 | W7 | W7.5 | W8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ever_use |  |  | 13 | 14 | 13 | 14 | 14 |  | 12 |  | 12 |  |
| lifetime_threshold |  |  | 1 | 1 | 1 | 1 | 1 |  | 1 |  | 1 |  |
| fairly_regular |  |  | 8 | 8 | 8 | 8 | 8 |  | 8 |  | 9 |  |
| derived_use_status |  |  | 22 | 23 | 22 | 23 | 23 |  | 21 |  | 22 |  |

## Codes

### Product types

| code | meaning |
|---|---|
| cigarette_manufactured | manufactured cigarettes (or 'cigarettes' with no other qualifier) |
| cigarette_roll_your_own | roll-your-own cigarettes or loose tobacco for them (including RYO tobacco 'pouches') |
| bidi | bidis |
| kretek | kreteks or clove cigarettes |
| cigar_unspecified | cigars in general, not said which kind |
| cigar_traditional | traditional or premium cigars |
| cigarillo | cigarillos |
| little_cigar | little cigars, named as such |
| filtered_cigar | filtered cigars or little filtered cigars (the product) |
| blunt_wrap | blunt wraps or cigar wraps sold or used empty |
| cigar_tipped | cigars or cigarillos asked about as having a plastic or wooden tip |
| cigar_with_filter | cigars or cigarillos asked about as having a filter (a tip type; not the product 'filtered cigars') |
| cigar_no_tip_or_filter | cigars or cigarillos asked about as having no tip or filter |
| pipe_tobacco | pipe tobacco or pipes |
| hookah_shisha | hookah, waterpipe or shisha tobacco |
| hookah_non_tobacco | herbal or tobacco-free hookah products, steam stones |
| ecig_unspecified | e-cigarettes, vapes or electronic nicotine products in general, no device type named |
| ecig_disposable | disposable e-cigarettes or vapes |
| ecig_cartridge_pod_unspecified | e-cigarette cartridges or pods, without saying whether prefilled or refillable |
| ecig_prefilled_pod_cartridge | e-cigarettes using prefilled or replaceable pods or cartridges (closed systems), said as such |
| ecig_refillable_pod_cartridge | e-cigarettes using pods or cartridges the user refills with e-liquid |
| ecig_tank_mod | tank systems, mods, personal vaporizers, vape pens (open systems) |
| ecig_e_liquid | e-liquid or e-juice itself |
| e_cigar | e-cigars |
| e_pipe | e-pipes |
| e_hookah | e-hookahs or hookah pens |
| heated_tobacco | heated tobacco devices or their sticks (IQOS, HeatSticks) |
| smokeless_unspecified | smokeless tobacco in general, not said which kind |
| smokeless_moist_snuff_dip | moist snuff or dip |
| smokeless_chewing | chewing tobacco (loose leaf, plug or twist) |
| smokeless_dry_snuff | dry snuff |
| snus_unspecified | snus, not said whether pouched or loose |
| snus_pouch | snus in pouches |
| snus_loose | loose snus |
| nicotine_pouch | nicotine pouches (tobacco-leaf-free oral pouches such as Zyn, On!, Velo); never snus |
| synthetic_nicotine_product | products with synthetic (lab-made) nicotine, asked about as a category of product |
| tobacco_free_nicotine_product | 'tobacco-free nicotine' products, asked about as a category of product |
| dissolvable | dissolvable tobacco (strips, sticks, orbs) |
| oral_nicotine_other | oral nicotine products other than pouches and not for quitting (lozenges, gums, tablets, toothpicks) |
| cannabis_unspecified | marijuana, cannabis, hash, THC in general, no form named |
| cannabis_smoked_flower | marijuana smoked in a joint, pipe, bong or similar (not a blunt) |
| cannabis_blunt | marijuana smoked in a cigar, cigarillo or filtered cigar (blunt) |
| cannabis_mixed_with_tobacco | marijuana mixed with tobacco other than a blunt (e.g. spliff, mulled) |
| cannabis_vaped | marijuana, THC, concentrates, waxes or hash oils used in an e-cigarette or vaporizer |
| cannabis_concentrate_dab | marijuana concentrates, waxes or hash oils used by dabbing or not said to be vaped |
| cannabis_edible_drink | marijuana eaten or drunk |
| cannabis_other_form | marijuana in another named form (e.g. topical, tincture, pill) |
| nrt_unspecified | nicotine replacement products in general |
| nrt_patch | nicotine patch |
| nrt_gum | nicotine gum |
| nrt_lozenge | nicotine lozenge |
| nrt_inhaler_spray | nicotine inhaler or nasal spray |
| cessation_medication | prescription cessation medicine (varenicline/Chantix, bupropion/Zyban) |

### Flavors and flavor groups

| code | meaning |
|---|---|
| tobacco | tobacco flavor |
| menthol | menthol |
| mint | mint, wintergreen, spearmint, peppermint |
| cooling | ice, frost, cool, arctic or other cooling flavors |
| fruit | fruit (any fruit) |
| candy_dessert_sweets | candy, desserts or other sweets (including vanilla, honey, cream) |
| chocolate | chocolate |
| clove_spice | clove, cinnamon or other spice |
| alcoholic_drink | an alcoholic drink (wine, cognac, margarita, cocktails) |
| non_alcoholic_drink | a non-alcoholic drink (coffee, soda, energy drinks, tea) |
| other_flavor | a flavor named only as 'some other flavor' or a specific flavor not covered above |
| unflavored | unflavored or no flavor |

| flavor | two groups | three groups |
|---|---|---|
| tobacco | tobacco_unflavored | tobacco_unflavored |
| menthol | non_tobacco | mint_menthol |
| mint | non_tobacco | mint_menthol |
| cooling | non_tobacco | mint_menthol |
| fruit | non_tobacco | other_non_tobacco |
| candy_dessert_sweets | non_tobacco | other_non_tobacco |
| chocolate | non_tobacco | other_non_tobacco |
| clove_spice | non_tobacco | other_non_tobacco |
| alcoholic_drink | non_tobacco | other_non_tobacco |
| non_alcoholic_drink | non_tobacco | other_non_tobacco |
| other_flavor | non_tobacco | other_non_tobacco |
| unflavored | tobacco_unflavored | tobacco_unflavored |

### Use references

| code | meaning |
|---|---|
| ever_used | any use ever ('ever used', 'have you ever') |
| first_used | the product or flavor first used, or when first started using |
| past_30_days | use in the past 30 days (any of the products or flavors used in that period) |
| past_12_months | use in the past 12 months |
| regular_or_last_brand | the regular or usual brand, or the last brand used (PATH asks current users about the regular brand and former users about the last brand in one item) |
| usual_product | the product or kind usually used or used most of the time, not tied to a brand (e.g. the device type usually used) |
| most_often | the product or flavor used most often in a stated period |
| last_used | the last time used, or the product used the last time |
| quit_attempt | use during or for a quit attempt |
| not_own_use | not about the respondent's own use (awareness, perceptions, ads, purchase by others, policies) |
| not_stated | about the respondent's use, with no reference period or occasion stated |

### Use measures

| code | meaning |
|---|---|
| ever_use | ever used, even once or twice |
| lifetime_threshold | a lifetime amount (e.g. 100 cigarettes, 50 cigars, number of times used in entire life) |
| fairly_regular | ever used 'fairly regularly' |
| past_30_day_any | any use in the past 30 days |
| days_past_30 | number of days used in the past 30 days |
| every_day_some_days | now use every day, some days or not at all |
| past_12_month_any | any use in the past 12 months |
| time_since_last_use | how long since last used, or when last used |
| amount_per_day | amount used per day or per occasion (cigarettes per day, puffs, pouches, sessions) |
| derived_use_status | a derived use-status variable (e.g. current established user, former experimental user) |

### Nicotine attributes

| code | meaning |
|---|---|
| nicotine_content | whether the product contains nicotine at all (nicotine vs nicotine-free, zero nicotine) |
| nicotine_strength | nicotine strength, concentration or level (mg, %, low/medium/high), including patch strength |
| nicotine_salt | nicotine salts, salt-based e-liquids or pods with nicotine salts |
| nicotine_source | where the nicotine comes from: synthetic (lab-made), tobacco-free or tobacco-derived nicotine |

