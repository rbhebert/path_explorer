# PATH Study documentation explorer

An unofficial, searchable guide to the documentation of the Population Assessment of Tobacco and Health (PATH) Study. You can find survey items by topic, product type, flavor, wave and survey, see who was asked each question and how that changed between waves, and go straight to the codebook page.

**Open the site:** https://reginaldhebert.com/path_explorer/

## What it covers

It is built from the ICPSR "Documentation Only" bundles of six PATH Study releases: the public-use files (Waves 1-8) and special collections (Waves 4.5, 5.5, 7.5 and PATH-ATS), plus the codebooks of the restricted-use, biomarker and master linkage files. Those bundles hold 567 documentation PDFs (141,071 pages); the site is built from 407 of them (94,178 pages): the codebooks, annotated questionnaires, user guide and nonresponse reports.

The site contains **no PATH microdata**. The data are distributed by ICPSR: the public-use files to registered users, the restricted-use and biomarker files under a data use agreement.

## What is in this repository

The built site only: one self-contained `index.html` and a Markdown and HTML knowledge base in `kb/`. The pipeline that builds it (parsing the codebooks and questionnaires, tagging items, comparing skip patterns) is not public.

## Read before relying on it

- This site is not affiliated with or endorsed by NIDA, FDA CTP or ICPSR.
- Text taken from the documents (variable names, labels, question text, ASK text, page numbers) is shown with its file and page. Check the codebook before relying on anything.
- Topic, product type, flavor and skip-pattern-change tags were assigned by Anthropic's Claude models and are marked as model tags. Use them to find items, not as definitions.

## Citing

To cite this site, use GitHub's "Cite this repository" button (from `CITATION.cff`). Please also cite the PATH Study releases it documents:

- United States Department of Health and Human Services. National Institutes of Health. National Institute on Drug Abuse, and United States Department of Health and Human Services. Food and Drug Administration. Center for Tobacco Products. Population Assessment of Tobacco and Health (PATH) Study [United States] Public-Use Files. ICPSR36498-v25. Ann Arbor, MI: Inter-university Consortium for Political and Social Research [distributor], 2026-07-09. https://doi.org/10.3886/ICPSR36498.v25
- United States Department of Health and Human Services. National Institutes of Health. National Institute on Drug Abuse, and United States Department of Health and Human Services. Food and Drug Administration. Center for Tobacco Products. Population Assessment of Tobacco and Health (PATH) Study [United States] Special Collection Public-Use Files. ICPSR37786-v10. Ann Arbor, MI: Inter-university Consortium for Political and Social Research [distributor], 2026-07-08. https://doi.org/10.3886/ICPSR37786.v10
- United States Department of Health and Human Services. National Institutes of Health. National Institute on Drug Abuse, and United States Department of Health and Human Services. Food and Drug Administration. Center for Tobacco Products. Population Assessment of Tobacco and Health (PATH) Study [United States] Restricted-Use Files. ICPSR36231-v47. Ann Arbor, MI: Inter-university Consortium for Political and Social Research [distributor], 2026-07-09. https://doi.org/10.3886/ICPSR36231.v47
- United States Department of Health and Human Services. National Institutes of Health. National Institute on Drug Abuse, and United States Department of Health and Human Services. Food and Drug Administration. Center for Tobacco Products. Population Assessment of Tobacco and Health (PATH) Study [United States] Special Collection Restricted-Use Files. ICPSR37519-v14. Ann Arbor, MI: Inter-university Consortium for Political and Social Research [distributor], 2026-04-13. https://doi.org/10.3886/ICPSR37519.v14
- United States Department of Health and Human Services. National Institutes of Health. National Institute on Drug Abuse, and United States Department of Health and Human Services. Food and Drug Administration. Center for Tobacco Products. Population Assessment of Tobacco and Health (PATH) Study [United States] Biomarker Restricted-Use Files. ICPSR36840-v27. Ann Arbor, MI: Inter-university Consortium for Political and Social Research [distributor], 2025-12-10. https://doi.org/10.3886/ICPSR36840.v27
- United States Department of Health and Human Services. National Institutes of Health. National Institute on Drug Abuse, and United States Department of Health and Human Services. Food and Drug Administration. Center for Tobacco Products. Population Assessment of Tobacco and Health (PATH) Study [United States] Master Linkage Files. ICPSR38008-v21. Ann Arbor, MI: Inter-university Consortium for Political and Social Research [distributor], 2026-07-07. https://doi.org/10.3886/ICPSR38008.v21

Papers whose coding choices informed this site's coding:

- Friedman AS, Xu S. Associations of flavored e-cigarette uptake with subsequent smoking initiation and cessation. JAMA Network Open. 2020;3(6):e203826. https://doi.org/10.1001/jamanetworkopen.2020.3826
- Brouwer AF, Hartmann-Boyce J, Friedman AS. Potential policy targets to reduce vaping among youths. JAMA Network Open. 2024;7(12):e2451685. https://doi.org/10.1001/jamanetworkopen.2024.51685
- Friedman AS, Liber AC, Crippen A, Pesko MF. E-cigarette flavor restrictions' effects on tobacco product sales. American Journal of Health Economics. 2026;12(2):377-411. https://doi.org/10.1086/734689

## License

The site's own content (tables, tags, text and code) is licensed under [CC BY 4.0](LICENSE). Text quoted from the PATH Study documentation comes from the ICPSR releases above. ICPSR's terms say the documentation may be reproduced without permission and that citation of the source is appreciated.

## Contact

Built by Reginald Hebert (https://reginaldhebert.com/). Report errors in the tables, other issues and feature suggestions through the contact details on that website.
