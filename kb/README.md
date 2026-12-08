# PATH Study documentation knowledge base

Reference notes on the Population Assessment of Tobacco and Health (PATH) Study public-use files, built from the documentation only (no microdata). Read this before searching or analyzing the PATH data: it says which waves and surveys ask about a topic, under which variable names, who was asked (skip patterns), how that changed between waves, and what the public-use files leave out.

Source: ICPSR 36498 (PATH Study public-use files), version V25, and ICPSR 37786 (Special Collection public-use files: Waves 4.5, 5.5, 7.5, PATH-ATS), version V10; documentation-only bundles. Built on 2026-12-07; see README.md for provenance labels.

## Provenance labels

- Lines that cite a file and page (e.g. `36498-7001-Codebook.pdf p. 186`) restate the documentation.
- `[model tag]`: assigned by a Claude model reading item text (product/topic codes, skip-change types and their one-line descriptions). Useful for finding items; check the codebook before relying on it.
- Facts in study_design.md were extracted by a Claude model with a verbatim quote; only facts whose quote
  was found on the cited page by a text search are listed.

## What is and is not covered

- Questionnaire data codebooks: Waves 1-8 (ICPSR 36498) and the special collections, Waves 4.5, 5.5, and 7.5 and the PATH Adult Telephone Survey (ATS; ICPSR 37786; variables prefixed X04_, X05_, X07_, and T05_); 106 datasets in all, including weights and ever/never reference files.
- Skip-pattern changes are counted along Waves 1-8. Each special collection is compared separately with
  the primary waves before and after it (4.5 with 4 and 5; 5.5 and ATS with 5 and 6; 7.5 with 7 and 8);
  those comparisons are listed with the items, marked (special collection), and counted separately.
- The annotated instruments (instrument ASK text, skip errors, data errors) cover Waves 1-8 only.
- No geography below the national level, and some questionnaire items, are withheld from the
  public-use files; see excluded_and_outliers.md and study_design.md (restricted_use).

## Naming conventions

- Datasets: `DS<wave><nnn>`, e.g. DS7001 = Wave 7 adult questionnaire data, DS7002 = Wave 7 youth/parent
  data, DSx503 = ever/never reference data (all participants); DSx1xx/x2xx/x3xx are weights files
  (see waves_and_files.md).
- Variables: wave prefix + stem. `R07_AA0100NP` = Wave 7 (`R07_`) item `AA0100NP`. The stem is the
  same item across waves. Prefixes: `R0n_` main waves, `X0n_` Waves 4.5/5.5/7.5, `T05_` PATH-ATS;
  an `R` after the wave number (`R07R_A_...`) marks a derived variable.
- Stems: first letter A = adult instrument, Y = youth, P = parent; the second letter is the section
  (e.g. C cigarettes, E e-products, G cigars, A nicotine pouches/other products in later waves).
  Check the codebook label: section letters are not stable across all waves.

## Files

| File | Contents |
|---|---|
| waves_and_files.md | Waves, datasets, variable counts, crosswalk notes |
| topic_grid.md | Number of variables per product and per topic domain, by wave and survey |
| products/<code>.md | Per product overview: coverage by survey and wave, topic domains, brand variables, withheld items |
| products/<code>_items.md | Per product: every item by topic domain (waves, variable name, valid N, codebook page) |
| products/<code>_skip_patterns.md | Per product: who was asked each item and how that changed between waves |
| study_design.md | Design, weights, linking, response and nonresponse facts with page and quote |
| skip_patterns.md | How skip patterns were compared, change counts, and skip and data errors noted in the annotated instruments |
| brands.md | Tobacco Brand and Product Guide summary |
| excluded_and_outliers.md | Items withheld from the public-use files, and variables with coded outliers |
| types_and_flavors.md | Product types (devices, forms), flavors, flavor groups, which use an item refers to, use measures and nicotine attributes, by survey and wave |

## Product codes

| code | meaning |
|---|---|
| cigarettes | manufactured cigarettes |
| roll_your_own | roll-your-own cigarettes or loose tobacco for them |
| e_cigarettes | e-cigarettes, vapes and other electronic nicotine products (incl. e-hookah, vape pens, pods) |
| traditional_cigars | traditional/premium cigars |
| cigarillos | cigarillos and little cigars (incl. blunts made from them) |
| filtered_cigars | filtered cigars |
| pipe | pipe tobacco |
| hookah | hookah/waterpipe tobacco |
| smokeless | smokeless tobacco other than snus: moist snuff, dip, spit, chewing tobacco |
| snus | snus (including snus pouches) |
| nicotine_pouches | nicotine pouches (tobacco-leaf-free oral pouches such as Zyn, On!, Velo) |
| dissolvables | dissolvable tobacco |
| heated_tobacco | heated tobacco products (e.g., IQOS) |
| bidis_kreteks | bidis or kreteks |
| nicotine_replacement | nicotine replacement therapy and cessation medications |
| any_tobacco | tobacco or nicotine products in general, not one product |
| marijuana | marijuana/cannabis (any form) |
| alcohol | alcohol |
| other_substances | other drugs or substances |
| none | no tobacco, nicotine or substance product |

## Topic domain codes

| code | meaning |
|---|---|
| use_status | ever/current use, frequency, amount, recency |
| initiation | first use, age or circumstances of first use |
| brand | brand used, usual/regular/favorite brand, brand loyalty |
| flavor | flavors, menthol |
| device_product_features | device type, nicotine strength, packaging, product characteristics |
| purchase_source | where or how obtained or bought |
| price | price paid, coupons, discounts, cost |
| harm_perception | perceived harm, risk, relative risk, beliefs |
| dependence | addiction, dependence symptoms, craving, time to first use |
| cessation | quitting, quit attempts, intentions, cessation methods |
| product_switching | switching between products, considering other products, using several products (dual or poly use) |
| marketing | advertising, promotions, packaging and marketing exposure |
| health_communication | warning labels, health messages, campaigns |
| policy_rules | policies, rules, laws, home/workplace restrictions |
| social_environment | household, peers, family use, social norms |
| health_conditions | physical health conditions, symptoms, biomarker-related items |
| mental_health_substance | mental health, substance-use problems |
| demographics | demographics, socioeconomic status, identity |
| administrative | interview administration, IDs, weights, flags, derived bookkeeping |
| other | none of the above |

