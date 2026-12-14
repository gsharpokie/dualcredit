# Who Depends on Dual Credit?

A lookup tool showing how much each U.S. college and university relies on dual credit students (high school students taking college courses for credit) and how much its state’s public high school junior and senior population is projected to change. Built for the session *Who Depends on Dual Credit? Mapping Institutional Exposure as High School Cohorts Shrink* at the WICHE Academic Partnerships Annual Meeting, Denver, April 2027.

**Live page:** https://gsharpokie.github.io/dualcredit/

## What it shows

For each of the 2,391 colleges and universities that reported dual credit students in 2024–25:

- Dual credit students and their share of all undergraduates, with the institution’s percentile and its rank in its state.
- The state’s projected change in public 11th- and 12th-grade enrollment to 2030–31 and 2035–36.
- How many dual credit students the institution would gain or lose by then if participation holds steady.
- Dual credit counts reported in 2022–23, 2023–24 and 2024–25.

A state table shows dual credit students as a share of all enrollment in each state.

The page explains what the numbers can and can’t tell you. They show exposure, not a forecast.

## Data

- U.S. Department of Education, NCES, IPEDS 12-month enrollment (dual enrolled students; 2024–25 is a provisional release) and institutional characteristics.
- Source: Western Interstate Commission for Higher Education, Knocking at the College Door: Projections of High School Graduates, 2024, www.wiche.edu/knocking.
- NCES Common Core of Data, used to check the projections.

`data.csv` has every institution’s figures, and `states.csv` has state totals: dual credit students as a share of undergraduate and of all 12-month enrollment, and the projected change in public juniors and seniors.

## Accessibility

The page is built to meet WCAG 2.1 AA. The search, state list and results work with a keyboard, screen readers announce results, and warnings don’t rely on color alone. It was checked with automated testing (axe-core) plus keyboard and small-screen checks, but it hasn’t yet been tested by people who use screen readers every day. If something doesn’t work for you, please [open an issue](https://github.com/gsharpokie/dualcredit/issues).

## Corrections

Spot a mistake? [Open an issue](https://github.com/gsharpokie/dualcredit/issues) (needs a free GitHub account).

## How to cite

Sharp, Gwen. 2026. “Who Depends on Dual Credit?” Interactive web page. https://gsharpokie.github.io/dualcredit/

## License

The page’s text and code are licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). See [LICENSE](LICENSE) for the data attribution.
