# License and Attribution

This file explains where the data comes from, what the source's terms require,
and the terms Nihon Grid offers for this compilation. It is written for
practical reuse: copy the attribution block where you use the data.

## 1. The source data

The statistics are published by the **Ministry of Land, Infrastructure,
Transport and Tourism (MLIT) of Japan** as part of the *Building Starts
Statistics* (建築着工統計調査, *Kenchiku Chakko Tokei Chosa*) and distributed
through **e-Stat**, the official portal for Japanese government statistics.

| | |
|---|---|
| Statistics | Building Starts Statistics / 建築物着工統計 |
| Table used | Table 7-2-1 市区町村別、用途別（大分類）／床面積 (floor area by municipality and use) |
| Table used for reconciliation | Table 7-1 都道府県別、用途別（大分類）／建築物の数、床面積、工事費予定額 (prefecture totals by use) |
| Portal | e-Stat — https://www.e-stat.go.jp/ |
| Table index | https://www.e-stat.go.jp/stat-search/files?layout=dataset&page=1&toukei=00600120&tstat=000001016965 |
| Accessed | 13 December 2026 (survey months 2024-10 to 2026-10) |
| Source terms | e-Stat Terms of Use — https://www.e-stat.go.jp/terms-of-use |

The e-Stat Terms of Use state that the content may be freely copied,
transmitted publicly, translated, adapted and used commercially. They are
based on the **Government Standard Terms of Use (version 2.0)**, which are
compatible with **Creative Commons Attribution 4.0 (CC BY 4.0)**. (The earlier
version of these terms was published as the Public Data License, version 1.0;
the version 2.0 terms are what e-Stat applies today.) In practice the terms
require three things:

1. **Attribution** — state the source.
2. **A statement that the data was modified** — the processing must be
   disclosed separately from the attribution.
3. **No official appearance** — processed data must not be published in a way
   that suggests the government (or a ministry) produced or endorsed it.

The terms also state that the government accepts no responsibility for any use
of the content, and that content may be changed or removed without notice.

## 2. What Nihon Grid added

This dataset is not a copy of the source files. For each of the 25 monthly
releases we:

- parsed the legacy `.xls` workbooks with merged Japanese headers;
- converted Japanese era dates to `YYYY-MM` (`令和8年10月分` → `2026-10`);
- separated municipality rows, designated-city ward rows, and county,
  subprefecture and branch-office aggregates, and removed the aggregates that
  duplicate their members;
- mapped JIS local government codes and added English municipality names and
  English use-category labels (our own translations, not official ones);
- filled municipality-months that the source omitted as `0` ("no starts") and
  documented which months were affected;
- joined the panel to MLIT's official national and prefecture totals and
  published the reconciliation in `RELEASES.md`.

Those decisions, and the schema, are documented in `DATA_DICTIONARY.md`.

## 3. Attribution: copy this

Any use, including a chart, a table, a model, an application or a
redistribution, should carry:

```
Source: Ministry of Land, Infrastructure, Transport and Tourism (MLIT), Japan,
"Building Starts Statistics" (建築着工統計調査), Tables 7-2-1 and 7-1, via e-Stat
(https://www.e-stat.go.jp/), accessed 13 December 2026.
Processed and translated into English by Nihon Grid.
This is not an official publication of MLIT or the Government of Japan.

出典：国土交通省「建築着工統計調査」（e-Stat）を加工して作成
```

The Japanese line is the wording the e-Stat terms suggest for processed content
(出典 + 加工して作成). Keeping it makes the attribution valid in the source's own
language. If space is tight, keep at least: source name, table number, e-Stat,
"Nihon Grid" as processor, and the "not an official publication" sentence.

## 4. Terms for this compilation

Nihon Grid grants you a worldwide, royalty-free, non-exclusive permission to
use, copy, analyse and adapt this dataset, including for commercial purposes,
provided that:

- you keep the attribution above, and
- if you redistribute the data or a derived version of it, you state the changes
  you made and do not present the result as an official government publication.

You may not:

- resell or redistribute the files, unchanged or lightly reformatted, as a
  stand-alone dataset or data product that substitutes for this one;
- suggest that Nihon Grid, MLIT, e-Stat or the Government of Japan endorses
  you or your use.

These terms cover the compilation, the cleaning, the English labels and the
documentation produced by Nihon Grid. They do not limit any right you already
have under the source's terms (section 1), and they do not grant rights in
third-party material (section 5).

## 5. Third-party material

- **Local government codes** — the Ministry of Internal Affairs and
  Communications' national local government code list, used under the
  Government Standard Terms of Use.
- **Municipality name references** — Wikidata (CC0 1.0 public domain
  dedication), used to check romanizations.

No other third-party data is included. The dataset contains no personal
information: the source is an aggregate statistical table and does not name
builders, owners or individuals.

## 6. No warranty, no advice

The data is provided "as is", without warranty of any kind. Although every
release is reconciled to MLIT's published totals (see `RELEASES.md`), the
publisher does not warrant that the data is complete, current or fit for a
particular purpose, and accepts no liability for decisions made using it.
Nothing in this file is legal, tax or investment advice.

The statistics are published by MLIT and may be revised by MLIT after
publication; the panel reflects the files as accessed on the date above.

## 7. Trademarks

"e-Stat" is a service of the Government of Japan. MLIT and e-Stat are referred
to here only to identify the source of the data. Nihon Grid is an independent
publisher and is not affiliated with, endorsed by, or acting on behalf of MLIT,
e-Stat or the Government of Japan.

## 8. Questions

nihongrid.jp@gmail.com
