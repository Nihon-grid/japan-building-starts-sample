# Japan Building Starts by Municipality — Free Sample

**Analysis-ready monthly construction-start floor area for every Japanese
municipality, in English.** A free 100-row sample of the full dataset published
by Nihon Grid.

| | |
|---|---|
| Source | Ministry of Land, Infrastructure, Transport and Tourism (MLIT), Japan — *Building Starts Statistics* (建築着工統計調査), Tables 7-2-1 and 7-1, via e-Stat |
| Geography | 1,747 municipalities — every city, town and village plus Tokyo's 23 special wards — identified by JIS local government code |
| Time | Monthly, 25 releases (survey months 2024-10 through 2026-10) |
| Measures | 19 per month — all uses plus 18 building-use categories, in m² |
| Format | CSV, long format, UTF-8 (with BOM) |
| QA | Every release sums exactly to MLIT's published national total (see `RELEASES.md`) |

## Files in this sample

| File | Contents |
|---|---|
| `free_sample_100rows.csv` | 100 rows — 10 municipalities × 2 survey months × 5 measures |
| `DATA_DICTIONARY.md` | Column definitions, use categories, naming rules, and the source's traps that were cleaned |
| `RELEASES.md` | Release by release: municipalities reported, panel total, MLIT national total, and whether they match |
| `LICENSE_AND_ATTRIBUTION.md` | Source attribution, the licence of the source data, and the attribution block to reuse |

## Quick start

```python
import pandas as pd

df = pd.read_csv("free_sample_100rows.csv", encoding="utf-8-sig")

# Wide panel: one row per municipality and month, one column per measure
wide = (df.pivot_table(index=["month", "prefecture_en", "municipality_en"],
                       columns="use_category_code",
                       values="floor_area_sqm")
          .reset_index())

print(wide[["month", "municipality_en", "ALL", "A"]].head(10))
```

Any SQL engine that reads CSV will load the file; if yours keeps the BOM in the
header, strip it first. The file is UTF-8 with a byte-order mark, so that Excel
opens the Japanese column values correctly. With pandas use
`encoding="utf-8-sig"`; with plain `encoding="utf-8"` the first column name will
carry the BOM.

## What the 100 rows contain

- **Municipalities (10):** Sapporo (Hokkaido), Sendai (Miyagi), Chiyoda (Tokyo),
  Yokohama (Kanagawa), Nagoya (Aichi), Kyoto (Kyoto), Osaka (Osaka), Kobe (Hyogo),
  Hiroshima (Hiroshima), Fukuoka (Fukuoka). Nine are designated cities and one,
  Chiyoda, is a special ward of Tokyo — the two kinds of geography that the
  source formats differently.
- **Months (2):** 2026-09 and 2026-10, the two most recent releases.
- **Measures (5):** `ALL` (all uses), `A` (residential, dwelling-only),
  `C` (residential/commercial mixed-use), `J` (wholesale and retail trade),
  `M` (accommodation and food services).

A slice of the data:

| month | municipality_en | use_category_en | floor_area_sqm |
|---|---|---|---:|
| 2026-10 | Osaka | All uses | 223,364 |
| 2026-10 | Nagoya | All uses | 177,207 |
| 2026-10 | Yokohama | All uses | 173,180 |
| 2026-10 | Fukuoka | All uses | 128,554 |
| 2026-10 | Sapporo | All uses | 92,105 |
| 2026-10 | Osaka | Accommodation and food services | 19,542 |
| 2026-10 | Chiyoda | All uses | 1,138 |
| 2026-10 | Chiyoda | Residential (dwelling-only) | 0 |

`0` means "no construction starts reported for that month", not missing data.
The panel keeps zeros so that every municipality has a row in every month.

## The full dataset

The sample is a slice of a panel built from 25 monthly releases of Table 7-2-1:

| File | Contents | Rows |
|---|---|---:|
| `municipalities.csv` | 1,747 municipalities × 25 months × 19 measures | 829,825 |
| `wards.csv` | 171 wards of the 20 designated cities × 25 months × 19 measures | 81,225 |
| `prefectures.csv` | 47 prefectures × 25 months × 19 measures | 22,325 |
| `changes.csv` | Month-over-month and year-over-year change per geography and measure | 1,418,730 |
| `municipality_names.csv` | JIS codes with Japanese and English names, and each ward's parent city | 1,965 |
| `DATA_DICTIONARY.md`, `RELEASES.md` | Schema, cleaning rules, reconciliation per release | — |

`wards.csv` is a separate file on purpose. The source lists a designated city
and its wards as separate rows, so summing the two files double-counts: in
2026-10 the 171 ward rows total 1,741,344 m², about 23% of the 7,629,577 m²
national total. Merge on `municipality_code`, never add the files together.

## Why this dataset exists

The source is public and free, but not usable as it stands: legacy `.xls` files,
merged Japanese headers, Japanese era dates (`令和8年10月分`), 18 Japanese use
labels, designated-city and county aggregates that duplicate their members,
and months in which municipalities with no starts are omitted instead of
printed as zero. The cleaning is documented in `DATA_DICTIONARY.md` so you can
audit what was done rather than trust it.

Each release is reconciled against MLIT's own national total for the same month:
the 1,747 municipality rows sum to the published national figure exactly, for
all uses and for every use category, and each of the 47 prefecture sums matches
the official prefecture values. `RELEASES.md` carries the numbers.

## Get the full dataset

The full 25-month panel (829,825 municipality rows, plus wards, prefectures and
the change files) is not part of this sample. For the full dataset, a custom
geography subset (a prefecture, a city, a set of use categories), or a format
you need — Parquet, SQLite, an API — write to **nihongrid.jp@gmail.com**.

## Related Nihon Grid projects

- **[Japan Inbound Tourism Monitor](https://nihon-grid-tourism.pages.dev)**:
  Monthly foreign guest nights by prefecture, hotel occupancy trends, and a
  2026–2027 Japanese public holiday planning calendar based on official
  Japan Tourism Agency statistics.

## Source, licence and attribution

The statistics are published by MLIT through e-Stat under the e-Stat Terms of
Use (based on the Government Standard Terms of Use, version 2.0, which are
compatible with CC BY 4.0). Commercial use, translation and redistribution are
permitted with attribution and a statement that the data was modified.

```
Source: Ministry of Land, Infrastructure, Transport and Tourism (MLIT), Japan,
"Building Starts Statistics" (建築着工統計調査), Tables 7-2-1 and 7-1, via e-Stat
(https://www.e-stat.go.jp/), accessed 13 December 2026.
Processed and translated into English by Nihon Grid.
This is not an official publication of MLIT or the Government of Japan.

出典：国土交通省「建築着工統計調査」（e-Stat）を加工して作成
```

**Nihon Grid is an independent publisher. It is not affiliated with,
endorsed by, or acting on behalf of MLIT, e-Stat, or the Government of Japan.**
English municipality names are conventional romanizations chosen by
Nihon Grid, not official translations; the join key is always
`municipality_code`. See `LICENSE_AND_ATTRIBUTION.md` for the full terms.

Source table index: https://www.e-stat.go.jp/stat-search/files?layout=dataset&page=1&toukei=00600120&tstat=000001016965
· Terms of use: https://www.e-stat.go.jp/terms-of-use

## Statistics at a glance

- National floor area of construction starts, 2026-10: **7,629,577 m²**
  (2026-09: 7,207,375 m², +5.9% month over month).
- 298 of 1,747 municipalities reported no starts in 2026-10.
- Longest single series in the panel: 25 consecutive months (2024-10 to 2026-10).

## Contact

nihongrid.jp@gmail.com
