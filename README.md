# California vehicle sales and use tax rates by city and county (effective October 1, 2026)

The sales or use tax rate that applies to a car bought in each of 541 California cities, towns and unincorporated county areas, as published by the California Department of Tax and Fee Administration (CDTFA) for October 1, 2026. The rate that applies is the one for the address where the car is registered.

- **Dataset page:** https://www.irvineautosales.com/tools/california-vehicle-sales-tax-rates/
- **Publisher:** Irvine Used Cars (irvineautosales.com), Irvine, California
- **Source:** California Department of Tax and Fee Administration (CDTFA), California City & County Sales & Use Tax Rates - https://cdtfa.ca.gov/taxes-and-fees/sales-use-tax-rates.htm
- **Source data as of / retrieved:** rates effective 2026-10-01 / retrieved 2026-11-28
- **Coverage:** All of California: 541 places (483 cities/towns, 58 unincorporated county areas)
- **License of this processed dataset:** CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) - please credit "Irvine Used Cars, irvineautosales.com" and link to the dataset page.
- **License of the source:** California state government public information (CDTFA)

## Files

- `california-vehicle-sales-tax-rates-2026-10.csv` - 541 rows, 28 KB
- `california-vehicle-sales-tax-rates-2026-10.json` - 541 rows, 83 KB
- `build_dataset.py` + `common.py` - the scripts that download the official source files and rebuilds everything (Python 3, standard library only).

## Data dictionary

### `california-vehicle-sales-tax-rates-2026-10.csv` / `.json`

| Column | Description |
|---|---|
| `location` | City/town name, or "<Name> County" for unincorporated areas. |
| `county` | County the place is in. |
| `type` | "City" or "County (unincorporated)". |
| `rate_percent` | Total sales and use tax rate in percent (state + local + district taxes). |
| `effective_date` | Date the rate took effect (YYYY-MM-DD). |
| `tax_on_10000_usd` | Tax on a $10,000 taxable price at this rate, in USD (illustration). |

## Method and caveats

- Rates come from the CDTFA city and county rate table effective October 1, 2026. Some areas inside a city can have different district taxes; CDTFA's address lookup (maps.cdtfa.ca.gov) is the final word for an exact address.
- For a car, the rate for the buyer's registration address applies - not the seller's. On a private-party purchase the buyer pays use tax to the DMV at registration.
- tax_on_10000_usd is a simple illustration (rate x $10,000); it ignores trade-in credits, exemptions and DMV fees.
- The build script reads the rate table already parsed for our calculator (tools/data/ca-rates.json); re-run it after the CDTFA table changes.

## Key findings (computed from this release)

1. The dataset covers 541 places: 483 cities/towns and 58 other entries (unincorporated county areas).
2. Rates range from 7.25% (the statewide base, used in 44 places) to 11.75% (Lancaster, Palmdale).
3. On a $30,000 used car the difference between the lowest and highest rate is $1,350 in tax.
4. The median rate across all places is 8.75%.
5. In Orange County 35 places are listed; 24 of them use 7.75%, and the highest OC rate is 9.25% (Los Alamitos, Santa Ana, Seal Beach, Westminster).
6. Los Angeles County places range from 10.25% to 11.75%.

## How to cite

Irvine Used Cars (2026). *California vehicle sales and use tax rates by city and county (effective October 1, 2026)* (release 2026-11-28). Based on California Department of Tax and Fee Administration (CDTFA), California City & County Sales & Use Tax Rates. https://www.irvineautosales.com/tools/california-vehicle-sales-tax-rates/

This dataset is provided as-is for information; it is not legal, tax or safety advice. Always confirm with the official source.

## API description

The JSON file is a static, read-only endpoint (no key, no parameters). An OpenAPI 3.0 description is in [`openapi.json`](openapi.json).
