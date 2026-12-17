# ModSignal 2025 OSHA Form 300A frequency benchmarks

The rate comparisons cover 318,981 establishment filings in the 50 states and District of Columbia. They contain 872,530 DART cases and 1,375,574 recordable cases over 78,961,105,089 hours. The pooled DART rate is **2.21** and the pooled total recordable incident rate is **3.48** per 200,000 hours. These are ModSignal estimates for the included filings. A company may operate several establishments.

## Free downloads and peer comparisons

Open the [six-digit industry CSV](https://modsignaldata.com/data/modsignal-2025-osha-benchmarks-by-naics6.csv?v=20261217&via=github&place=github), [four-digit industry CSV](https://modsignaldata.com/data/modsignal-2025-osha-benchmarks-by-naics4.csv?v=20261215&via=github&place=github) or [state CSV](https://modsignaldata.com/data/modsignal-2025-osha-benchmarks-by-state.csv?v=20261215&via=github&place=github). The same three files remain in this repository under CC BY 4.0. No sign-in or email required.

[View a free industry and state comparison](https://modsignaldata.com/peer-report/?via=github&place=github) and print it, or request an email copy. A single follow-up is optional. The industry rate covers the U.S. and the state rate covers all industries.

The December 15 update appends two optional URL columns. The first, `peer_report_url`, opens the comparison with the row’s industry or state selected. The second, `facility_brief_url`, links to the [paid one-facility meeting brief](https://modsignaldata.com/?via=github#pricing). All prior fields, their order and their values are preserved. Imports with a fixed column count should select fields by name.

## Six-digit industry names

Earlier downloads used descriptions entered by filers. For example, code 336212 showed a used-car label. The correct title is Truck Trailer Manufacturing. Code 441120 is Used Car Dealers. Code 424420 is Packaged Frozen Food Merchant Wholesalers.

We now display the newest [Census NAICS title](https://www.census.gov/naics/) available for each exact code in the [2012, 2017 and 2022 editions accepted by OSHA](https://www.osha.gov/injuryreporting/faqs). The display title does not establish which edition a filer used. Match rows by code. Different codes can share a title. The correction changes only `industry_title` in the six-digit CSV. Codes, counts, rates, percentiles and links remain unchanged.

## Source and coverage

The [OSHA Injury Tracking Application](https://www.osha.gov/itadata) [2025 summary CSV](https://www.osha.gov/sites/default/largefiles/ITA_300A_Summary_Data_2025_through_08-31-2026.csv) covers submissions through August 31, 2026. The 88,383,913-byte download has SHA-256 `9ea2ee5d7265cddf753d22633af17d4aaba4ab81629341462a8c9912d19a99fc`.

1. Start with 400,288 rows for calendar year 2025.
2. Keep 398,337 rows with a U.S. state or DC and at least four NAICS digits. For six-digit groups, use the first six digits and pad shorter codes with trailing zeros.
3. Keep filings with 10 through 75,000 annual average employees, 10,000 through 150 million hours and 400 through 4,000 hours per employee. Require DART at most 60 and TRIR at most 90. Bounds are inclusive. These are analytical filters selected by ModSignal.
4. The 318,981 remaining filings have distinct establishment IDs. Participation and coverage vary by size and industry. A missing filing cannot establish a site's safety record.

## Reading the comparisons

DART uses case columns H and I. TRIR uses G through J. For pooled rates, sum the cases, multiply by 200,000 and divide by the sum of hours. Percentiles describe the distribution of individual establishment rates. The 2023 and 2024 columns come from separate annual cohorts. Changes can reflect a different mix of filers.

The state table has 51 rows. The four-digit table retains the original set of 100 selected commercial groups to support comparisons across versions. The six-digit table covers 922 groups with at least ten qualifying filings. Size bands use the number of employees. A blank size-band rate indicates fewer than five filings.

## Correction to the earlier method

The earlier version described an incorrect hours-per-employee interval and omitted the upper limits on DART and TRIR. The rules above reflect the actual calculations. Counts of cases and hours are unaffected by the day-count issue.

A case classified as involving time away can also have restricted duty or transfer days. The old method capped restricted days using only the count of restriction-only cases and could discard reported days. Both columns count calendar days. A day on modified duty may include hours worked. Summary filings cannot reconstruct individual case durations. See [OSHA's example](https://www.osha.gov/sites/default/files/OSHA-RK-Forms-Package.pdf#page=6), [FAQ 7-18](https://www.osha.gov/faq/7-18) and [recordkeeping guidance](https://www.osha.gov/laws-regs/regulations/standardnumber/1904/1904.7).

Use the rates for benchmarking and questions about work mix and hours. OSHA data alone cannot show a claim cost, an experience modification or its effective date.

## Changes to the CSV schema

The day totals, days-per-case averages and mid-market screening counts are withdrawn for review. The remaining columns and the establishment rate calculations are unchanged. Consumers of the earlier files should use column names and remove dependencies on the withdrawn fields.

## License and citation

Creative Commons Attribution 4.0 International. See [LICENSE](LICENSE).

Cite ModSignal, 2025 OSHA Form 300A frequency benchmarks, 2026. Source data from the U.S. Department of Labor, OSHA.
