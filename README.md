# Seattle New Commercial Spaces

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24675920.svg)](https://doi.org/10.5281/zenodo.24675920)

Monthly counts of new commercial spaces in Seattle, Washington: tenant build-outs started and finished, and new businesses registered at commercial addresses. Built from City of Seattle permit and business license records, with building attributes from the King County Assessor.

- **Coverage:** December 2025 to October 2026, updated monthly around the 28th.
- **Latest month (October 2026):** 200 new or newly built-out spaces: 71 build-outs started, 45 finished, 84 new businesses.
- **Report with charts:** https://seattlecleanbook.com/reports/seattle-new-commercial-spaces/
- **DOI (all versions):** [10.5281/zenodo.24675920](https://doi.org/10.5281/zenodo.24675920), archived on Zenodo

The dataset holds totals only. It does not list individual businesses, people, addresses or permits.

## Files

| File | Rows | Contents |
|---|---|---|
| `monthly_totals.csv` | 11 | One row per month: counts by signal, the total, and the total by facility type. |
| `monthly_by_facility_type.csv` | 145 | One row per month, signal and facility type. |
| `monthly_by_neighborhood.csv` | 537 | One row per month, signal and neighborhood. |

### Columns

`monthly_totals.csv`

| Column | Meaning |
|---|---|
| `month` | Calendar month, `YYYY-MM` |
| `build_out_started` | Commercial tenant improvement or new commercial interior permits issued |
| `build_out_finished` | Such permits completed or passed final inspection |
| `new_business` | New Seattle business licenses starting in the month at a commercial address |
| `total` | Sum of the three signals |
| `type_office`, `type_medical`, `type_restaurant`, `type_retail`, `type_warehouse` | The total split by facility type |

`monthly_by_facility_type.csv` and `monthly_by_neighborhood.csv`

| Column | Meaning |
|---|---|
| `month` | Calendar month, `YYYY-MM` |
| `signal` | `build_out_started`, `build_out_finished` or `new_business` |
| `facility_type` / `neighborhood` | Group (see below); `unknown` when the record has no neighborhood |
| `count` | Number of records |

## Method

- **Build-out started:** a City of Seattle commercial building permit for a tenant improvement or new commercial interior was issued.
- **Build-out finished:** such a permit was completed or passed final inspection.
- **New business:** a new Seattle business license starting in the month at a commercial address. Home-based businesses on residential parcels are excluded.
- **Facility type** comes from the business or permit description and the King County Assessor's parcel use: office (offices and other commercial), medical (medical, dental and care), restaurant (restaurants and cafes), retail (retail and personal services), warehouse (warehouse and industrial).
- **Neighborhood** is grouped from city records into the areas the report uses: for example, Downtown includes Pioneer Square, and South Lake Union includes the part of Queen Anne grouped with it. A few records fall just outside the city line (White Center, Tukwila).

One space can be counted twice over time, when its build-out starts and when it finishes. Recent months can rise slightly as late records arrive, so each month is published four weeks after it ends, and earlier figures can be revised by a few records in later versions. January is high because many business licenses start on January 1.

## Sources

- City of Seattle building permits, [data.seattle.gov](https://data.seattle.gov/)
- City of Seattle Active Business License Tax Certificates, [data.seattle.gov](https://data.seattle.gov/City-Business/Active-Business-License-Tax-Certificate/wnbq-64tb)
- King County Assessor parcel and building data

## License and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free to use, chart and republish with credit and a link:

> Source: CleanBook Seattle, Seattle New Commercial Spaces report. https://seattlecleanbook.com/reports/seattle-new-commercial-spaces/

For academic use: CleanBook Seattle (2026). *Seattle New Commercial Spaces* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24675920

Questions, corrections or a custom breakdown: reports@seattlecleanbook.com
