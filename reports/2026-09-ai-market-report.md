# Harpd AI Market Report — 2026-09

**Question.** How is the Harpd product catalog composed across categories, and how much paid placement does it actually carry?

> **Domain caveat.** Rank Points are promotional placement bought with Credits — NOT an editorial quality score. Any ordering below is a promotional placement ordering, not a ranking of product quality.

## Data timestamp

- Dataset `generatedAt`: `2026-12-05T18:08:22.228Z`
- Dataset `lastUpdated`: `2026-12-05T18:08:23.997Z`
- Snapshot date used for this report: `2026-12-05`

The snapshot date is taken from the dataset itself, not from the clock at
render time. Re-running the generator against an unchanged snapshot
reproduces this file byte for byte.

## Sample size

- Records analysed: **1,114**

## Methodology

- Load `data/products/products.json` and `data/rankings/categories.json` from the public raw dataset URL (or `HARPD_DATA_BASE` when set).
- `analysis.market_composition` groups products by category and computes each category's share of total listings.
- `analysis.placement_concentration` counts products with `rankPoints > 0` and sums total points across the catalog.
- `analysis.category_boards` reports each board's listing count and publisher-declared state.
- All arithmetic is integer counting and share division over the loaded records. No value is imputed, smoothed or modelled.
- The published `manifest.json` recordCount is cross-checked against the number of rows actually parsed.

## Analysis

### Catalog composition by category (count ordering, not quality)

| category     | categoryName   |   productCount |   sharePct |
|:-------------|:---------------|---------------:|-----------:|
| other        | Other          |            231 |      20.74 |
| ai-media     | AI Media       |            162 |      14.54 |
| developer    | Developer      |            118 |      10.59 |
| agents       | Agents         |             67 |       6.01 |
| audio        | Audio          |             55 |       4.94 |
| marketing    | Marketing      |             55 |       4.94 |
| productivity | Productivity   |             51 |       4.58 |
| seo          | SEO            |             48 |       4.31 |
| design       | Design         |             40 |       3.59 |
| education    | Education      |             34 |       3.05 |
| business     | Business       |             33 |       2.96 |
| games        | Games          |             33 |       2.96 |
| health       | Health         |             24 |       2.15 |
| hiring       | Hiring         |             23 |       2.06 |
| writing      | Writing        |             23 |       2.06 |

### Category board state

| state        |   categories |   products |
|:-------------|-------------:|-----------:|
| LISTED_NO_RP |           27 |        952 |
| ACTIVE       |            1 |        162 |

### Largest category boards

| slug         | name         |   productCount |   rankedProductCount |   totalRankPoints | state        | topRankOpen   |
|:-------------|:-------------|---------------:|---------------------:|------------------:|:-------------|:--------------|
| other        | Other        |            231 |                    0 |                 0 | LISTED_NO_RP | True          |
| ai-media     | AI Media     |            162 |                    1 |               368 | ACTIVE       | False         |
| developer    | Developer    |            118 |                    0 |                 0 | LISTED_NO_RP | True          |
| agents       | Agents       |             67 |                    0 |                 0 | LISTED_NO_RP | True          |
| audio        | Audio        |             55 |                    0 |                 0 | LISTED_NO_RP | True          |
| marketing    | Marketing    |             55 |                    0 |                 0 | LISTED_NO_RP | True          |
| productivity | Productivity |             51 |                    0 |                 0 | LISTED_NO_RP | True          |
| seo          | SEO          |             48 |                    0 |                 0 | LISTED_NO_RP | True          |
| design       | Design       |             40 |                    0 |                 0 | LISTED_NO_RP | True          |
| education    | Education    |             34 |                    0 |                 0 | LISTED_NO_RP | True          |
| business     | Business     |             33 |                    0 |                 0 | LISTED_NO_RP | True          |
| games        | Games        |             33 |                    0 |                 0 | LISTED_NO_RP | True          |

## Findings

- The catalog contains 1,114 products across 28 categories.
- The largest category by listing count is 'Other' with 231 products (20.74% of the catalog).
- Only 1 of 1,114 products (0.0898%) carry any Rank Points at all; 1,113 carry zero.
- Total Rank Points across the whole catalog is 368, and 2 distinct point values exist.
- Category board states: LISTED_NO_RP = 27 categories / 952 products; ACTIVE = 1 categories / 162 products.
- Because placement coverage is near zero, this report deliberately does not compute a placement distribution, a placement leaderboard, or any concentration statistic beyond the raw counts shown above — the data cannot support them.

## Notes

- Manifest declares version `2026.12` with `updatedAt` 2026-12-05T18:08:23.997Z.
- Manifest lists 11 published datasets.
- The market index file independently reports 1,114 products across 28 categories, consistent with the catalog count.

## Limitations

- Rank Points are promotional placement bought with Credits. Nothing in this report measures product quality, and no ordering here is a quality ranking.
- Harpd holds no first-party measurement of third-party traffic, revenue or user reviews; such figures are not present in this dataset and are not estimated here.
- 24 product records have no description; category composition counts listings, not active or maintained products.
- A category with a large listing count is not a large market — it is a large number of discovered listings.
- This snapshot is a single point in time. No trend, growth rate or period-over-period change is computed, because one snapshot cannot support one.

## Dataset link

- `data/products/products.json, data/rankings/categories.json`
- <https://harpd.com/data/>
- Registry: <https://github.com/harpd-dev/harpd-ai-datasets>

## Source

- Publisher: https://harpd.com
- Data home: <https://harpd.com/data/>
- Raw base: `https://github.com/harpd-dev/harpd-ai-datasets` (branch `main`)
- Licence: CC BY 4.0

## Reproduction instructions

```bash
git clone https://github.com/harpd-dev/harpd-ai-research-notebooks
cd harpd-ai-research-notebooks
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python scripts/generate_reports.py
```

To reproduce offline against a local clone of the datasets:

```bash
HARPD_DATA_BASE=/path/to/harpd-ai-datasets/ python scripts/generate_reports.py
```

## Citation

If you use this report, cite the underlying datasets:

### BibTeX

```bibtex
@misc{harpd-ai-datasets-products,
  author       = {Harpd},
  title        = {Harpd AI Datasets — Products & Category Boards},
  year         = {2026},
  howpublished = {\url{https://harpd.com/data/}},
  note         = {Open data, licensed CC BY 4.0}
  url          = {https://harpd.com/data/}
}
```

### APA

Harpd. (2026). *Harpd AI Datasets — Products & Category Boards*. https://harpd.com/data/ (Accessed: 2026-12-05)

### Licence

Dataset content is published under CC BY 4.0. Attribution: Harpd (https://harpd.com).

Canonical data home: <https://harpd.com/data/>
