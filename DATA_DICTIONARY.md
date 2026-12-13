# Japan Building Starts by Municipality — Data Dictionary

Monthly floor area of construction starts for every Japanese municipality,
published by the Ministry of Land, Infrastructure, Transport and Tourism (MLIT)
as part of the *Building Starts Statistics* (建築着工統計調査) and distributed
through e-Stat, the official portal of Japanese government statistics.

**Files in the full dataset**

| File | Contents | Rows (current build) |
|---|---|---:|
| `municipalities.csv` | 1,747 municipalities (incl. Tokyo's 23 special wards) × month × 19 measures | 829,825 |
| `wards.csv` | 171 wards of the 20 designated cities × month × 19 measures | 81,225 |
| `prefectures.csv` | 47 prefecture totals × month × 19 measures | 22,325 |
| `changes.csv` | month-over-month and year-over-year change per geography × measure | 1,418,730 |
| `municipality_names.csv` | JIS codes + Japanese + English names for all geographies | 1,965 |
| `free_sample_100rows.csv` | 100-row sample (10 core cities × 2 months × 5 measures) | 100 |
| `RELEASES.md` | Release-by-release reconciliation against MLIT's national total | — |

**Coverage (current build): 25 monthly releases, Oct 2024 – Oct 2026.**

## Schema (all data files)

| Column | Type | Description | Example |
|---|---|---|---|
| `month` | string | Survey month (YYYY-MM) | `2026-10` |
| `prefecture_code` | string | ISO 3166-2:JP | `JP-27` |
| `prefecture_en` | string | Prefecture name (English) | `Osaka` |
| `prefecture_ja` | string | Prefecture name (Japanese) | `大阪府` |
| `municipality_code` | string | JIS local government code (6 digits, with check digit) | `271004` |
| `municipality_en` | string | Municipality / ward name (English) | `Osaka` |
| `municipality_ja` | string | Municipality / ward name (Japanese) | `大阪市` |
| `geo_level` | string | `municipality` / `ward` / `prefecture` | `municipality` |
| `use_category_code` | string | `ALL` or `A`–`R` | `A` |
| `use_category_en` | string | Building-use category (English) | `Residential (dwelling-only)` |
| `floor_area_sqm` | number | Total floor area of starts (m²). 0 means no starts | `145979` |

`changes.csv` adds: `comparison` (`mom` / `yoy`), `previous_month`,
`floor_area_sqm_prev`, `change_sqm`, `change_pct` (%), and `flag`
(`ok`, `zero`, `starts_began` [0 → positive], `no_more_starts` [positive → 0], `n/a`).

In `wards.csv`, `municipality_ja` is the full ward name (e.g. `札幌市中央区`);
join to the parent city via `municipality_names.csv` (`ward_of_ja`).

## Use categories (18 + total)

| Code | Japanese (source) | English |
|---|---|---|
| ALL | 全建築物計 | All uses |
| A | 居住専用住宅 | Residential (dwelling-only) |
| B | 居住専用準住宅 | Quasi-residential (dwelling-only) |
| C | 居住産業併用建築物 | Residential/commercial mixed-use |
| D | 農林水産業用建築物 | Agriculture, forestry and fisheries |
| E | 鉱業，採石業，砂利採取業，建設業用建築物 | Mining, quarrying, gravel extraction and construction |
| F | 製造業用建築物 | Manufacturing |
| G | 電気・ガス・熱供給・水道業用建築物 | Electricity, gas, heat supply and water |
| H | 情報通信業用建築物 | Information and communications |
| I | 運輸業用建築物 | Transport and postal activities |
| J | 卸売業，小売業用建築物 | Wholesale and retail trade |
| K | 金融業，保険業用建築物 | Finance and insurance |
| L | 不動産業用建築物 | Real estate |
| M | 宿泊業，飲食サービス業用建築物 | Accommodation and food services |
| N | 教育，学習支援業用建築物 | Education and learning support |
| O | 医療，福祉用建築物 | Health care and welfare |
| P | その他のサービス業用建築物 | Other services |
| Q | 公務用建築物 | Public administration |
| R | 他に分類されない建築物 | Unclassified |

English labels are this product's own translation based on the Japan Standard
Industrial Classification; they are not official MLIT translations.

## How the data was cleaned (the traps we removed)

1. **Designated-city double counting.** The source lists each designated city
   (e.g. Osaka) *and* its wards as separate rows. `municipalities.csv` keeps
   the city-level row; the ward rows live in `wards.csv`. **Never sum the two
   files.** (Verified: the 171 ward rows sum exactly to the 20 designated
   cities' totals.)
2. **County (郡) aggregates.** 307 county rows duplicate their towns and
   villages. Removed.
3. **Hokkaido subprefecture / Tokyo branch rows and the 特別区部 aggregate.**
   Removed (they duplicate their members).
4. **Merged Japanese headers, Japanese era dates, legacy .xls.** Parsed and
   normalized; `令和8年10月分` → `2026-10`.
5. **Missing municipalities before the Jan 2026 release.** Until the January
   2026 release the source omitted municipalities with no starts instead of
   printing zeros. Those municipality-months are included as `0` (documented
   per month in `RELEASES.md`, which shows every month's panel total equals
   the official national total).
6. **"ALL" is the published total, not a sum of categories.** When one building
   has several uses, MLIT allocates its floor area across categories, so the
   categories do not necessarily add up to ALL. We keep the published ALL.

## Naming conventions

- Municipality names: macron-free Hepburn-style romanization without the
  administrative suffix (`Sapporo`, not `Sapporo-shi`; `Taketomi`, not
  `Taketomi-cho`).
- Tokyo's 23 special wards are municipalities in `municipalities.csv`, named
  without a suffix (`Chiyoda`).
- Wards of designated cities are named with `-ku` (`Chuo-ku`) and are only in
  `wards.csv`.
- Names are conventional romanizations, **not official translations** — Japanese
  municipalities have no unified official English name. The join key is always
  `municipality_code`. Some names repeat (e.g. four `Miyoshi`, two `Ichikawa`,
  two `Date`); codes disambiguate.

## Quality assurance

Every release is reconciled to MLIT's official national total (Table 7-1,
same survey): for all 25 months in this build, the sum of the 1,747
municipality rows equals the published national total **exactly**, for ALL and
for every use category, and each of the 47 prefecture sums matches the official
prefecture values with zero deviation. See `RELEASES.md` for the month-by-month
numbers.

## Source and license

Source: Ministry of Land, Infrastructure, Transport and Tourism (MLIT),
"Building Starts Statistics" (Tables 7-2-1 and 7-1), via e-Stat
(https://www.e-stat.go.jp). e-Stat terms of use: Government Standard Terms of
Use 2.0 (compatible with CC BY 4.0); commercial use, processing and
redistribution are allowed with attribution and a note that the data was
processed.

```
Source: MLIT "Building Starts Statistics" (Tables 7-2-1 / 7-1), via e-Stat.
Processed and translated into English by this dataset's publisher.
This is not an official publication of MLIT or the Government of Japan.

出典：国土交通省「建築着工統計調査」（e-Stat）を加工して作成
```

Municipality name mapping additionally uses name data from Wikidata
(CC0) and the Ministry of Internal Affairs and Communications local
government code list (Government Standard Terms of Use).
