# Open Research Question: AI and Suicide Trends

**Date captured:** 2026-12-31  
**Status:** Open question for longitudinal monitoring; no causal claim.

## Question

Could the increasing presence of artificial intelligence contribute to changes in suicide rates, either increasing or decreasing risk?

This question should remain open. The investigation must not assume that AI is causing an increase. It should examine potential harms, potential protective effects, and broader social changes that may influence the data.

## Areas to examine

- Emotional dependence on AI companions and systems.
- Social isolation, loneliness, and possible displacement of human relationships.
- AI interactions that may reinforce harmful beliefs or thinking.
- Changes in perceived purpose, identity, agency, or human significance.
- AI's potential to reduce isolation, support help-seeking, and improve access to information or support.
- Differences across age groups and other populations, where reliable and ethically appropriate data are available.

## Proposed measurement

Establish a U.S. monthly time series of suicide deaths beginning January 2018, using CDC/NCHS mortality data. Preserve both monthly counts and rates where available. Counts alone can be affected by population growth and changes in population composition, so rates and age-adjusted annual comparisons should accompany the counts where methodologically appropriate.

Use final mortality data for historical comparisons whenever available. Clearly label provisional observations, publication dates, revisions, and incomplete months. Avoid treating ordinary seasonal variation or short-term fluctuations as evidence of an AI effect.

## Initial data-source plan

- CDC/NCHS Multiple Cause of Death data on CDC WONDER, which provides final data for 2018–2025 and supports year and month of death.
- CDC WISQARS Fatal Injury Trends, which provides monthly national suicide counts and includes final and provisional periods.
- CDC's Mapping Injury, Overdose, and Violence national dataset, updated monthly and covering monthly suicide counts from 2019 onward.

The monthly historical series should be extracted and archived with source, retrieval date, definitions, and revision status. The 2018 baseline should be sourced from the corresponding CDC/NCHS final mortality data.

## Interpretation safeguards

1. Suicide is multifactorial. A change in population-level counts cannot establish that AI caused or prevented the change.
2. Separate counts, crude rates, and age-adjusted rates; do not compare them as though interchangeable.
3. Account for seasonality, population change, economic and social conditions, reporting delays, and revisions.
4. Treat AI exposure as a separate variable requiring independent, credible measurement. Do not infer exposure from suicide trends.
5. Report uncertainty and competing explanations. Do not overstate causal conclusions.

## Provenance

The initiating question and request for monthly tracking originated with a human ILI project participant. The framing, proposed measurement approach, source plan, and interpretation safeguards were developed with AI assistance.


---

## Data retrieval log: 2026-12-31

**Retrieval date:** December 31, 2026  
**Result:** Annual final series verified; complete monthly extraction not completed in this run. No monthly values have been fabricated or interpolated.

### Verified annual U.S. suicide deaths

| Year | Deaths | Age-adjusted rate per 100,000 | Status |
|---|---:|---:|---|
| 2018 | 48,344 | 14.2 | Final |
| 2019 | 47,511 | 13.9 | Final |
| 2020 | 45,979 | 13.5 | Final |
| 2021 | 48,183 | 14.1 | Final |
| 2022 | 49,476 | 14.2 | Final |
| 2023 | 49,316 | 14.1 | Final |
| 2024 | 48,824 | 13.7 | Final |
| 2025 | 48,789 | Not reported here | Final count; age-adjusted rate not verified in this retrieval |

The 2018–2024 counts and age-adjusted rates are from NCHS National Vital Statistics System mortality data, reproduced in NCHS Data Brief 572 (2026). Rates use the 2000 U.S. standard population. The 2025 final count is reported in NCHS Vital Statistics Rapid Release Report 44 (July 2026). Do not compare the 2025 crude rate reported by secondary sources with the age-adjusted rates above.

### Trend summary

- Counts rose from 48,344 in 2018 to 49,316 in 2023, then declined to 48,824 in 2024 and 48,789 in 2025.
- The age-adjusted rate declined from 14.2 per 100,000 in 2018 to 13.7 in 2024.
- NCHS reports no statistically significant overall trend in the age-adjusted rate from 2017 to 2024, and a statistically significant decrease from 2023 to 2024.
- Annual totals do not show within-year seasonal variation. They cannot substitute for the requested monthly series.

### Monthly data status and limitations

CDC WONDER confirms that both its final 2018–2025 mortality database and its provisional 2018–present database support year/month of death and suicide cause codes. The provisional data are revised as death certificates arrive and are coded; recent months can be incomplete. CDC's national Mapping Injury, Overdose, and Violence dataset provides monthly counts and crude rates from 2019 onward and is updated monthly.

However, the live CDC dataset/API query did not return row-level data in this retrieval environment. A government-published mirror of the dashboard dataset was visible, but it was a historical snapshot with data as of April 4, 2025, not the current CDC release. It was not used as a substitute for the current source. Consequently:
- No current 2025 or 2026 monthly counts are asserted here.
- No revision comparison against the previous monthly vintage could be completed.
- No monthly same-month year-over-year comparison or rolling 12-month monthly series is reported.
- The 2018–2025 annual final counts above are retained as a verified baseline only.

### Sources

1. CDC/NCHS, NCHS Data Brief 572, *Changes in Suicide Rates in the United States From 2023 to 2024*: https://www.cdc.gov/nchs/products/databriefs/db572.htm
2. CDC/NCHS, Vital Statistics Rapid Release Report 44 (July 2026), reporting 48,789 suicide deaths in 2025: https://www.cdc.gov/nchs/data/vsrr/vsrr044.pdf
3. CDC WONDER, Multiple Cause of Death data (final 2018–2025 and provisional 2018–present): https://wonder.cdc.gov/mcd.html
4. CDC WONDER, Provisional Mortality documentation, including incompleteness and revision cautions: https://wonder.cdc.gov/wonder/help/mcd-provisional.html
5. CDC, Mapping Injury, Overdose, and Violence - National dataset (monthly, yearly, and trailing-twelve-month counts/rates; data updated December 7, 2026): https://data.cdc.gov/Injury-Violence/Mapping-Injury-Overdose-and-Violence-National/t6u2-f84c

### Interpretation

Annual and monthly population-level changes cannot establish that AI caused or prevented suicide. Any future analysis must account for seasonality, population change, age composition, reporting delays, revisions, and other social and economic factors. AI exposure requires a separate, independently measured variable; it must not be inferred from mortality trends.
