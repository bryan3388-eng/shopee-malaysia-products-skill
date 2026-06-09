# Shopee Malaysia Product Data Field Guide

## Core Columns

Use these normalized columns when cleaning or creating Shopee Malaysia product datasets:

| Column | Meaning |
| --- | --- |
| collection_date | Date the data was collected, YYYY-MM-DD |
| source_type | CSV, XLSX, screenshot, public page, Firecrawl, API, manual |
| keyword | Search keyword or category query used |
| category | Shopee category or inferred product category |
| rank_position | Observed ranking position in the source, if known |
| product_title | Clean product title |
| brand | Brand if visible or confidently inferred |
| shop_name | Seller or shop name |
| shop_location | Location if visible |
| product_url | Source URL |
| item_id | Shopee item ID if available |
| price_myr | Current visible price in MYR |
| price_min_myr | Lowest variant price if a range is shown |
| price_max_myr | Highest variant price if a range is shown |
| discount_pct | Visible discount percentage |
| rating | 0-5 rating |
| review_count | Number of reviews |
| sold_count | Visible sold count or monthly sold count |
| stock_signal | Visible stock or availability signal |
| shipping_signal | Free shipping, local shipping, overseas, COD, or unknown |
| voucher_signal | Voucher, coins, bundle, cashback, or unknown |
| listing_quality | High, Medium, Low, Unknown |
| demand_signal | High, Medium, Low, Unknown |
| competition_signal | High, Medium, Low, Unknown |
| margin_proxy | High, Medium, Low, Unknown |
| risk_notes | IP, regulated item, fragile, heavy, seasonal, platform policy, data gap |
| recommended_action | Test, watch, avoid, source sample, improve listing, compare suppliers |

## Normalization Notes

- Convert RM strings such as `RM12.90` to `12.90`.
- For ranges like `RM9.90 - RM19.90`, set `price_min_myr` and `price_max_myr`; use the midpoint only if a single analysis price is required and label it as inferred.
- Convert `1.2k` to `1200` and `10k+` to at least `10000`; preserve the original value if exactness matters.
- Treat "sold" and "monthly sold" differently when labels are visible. Do not combine them without noting the assumption.
- Use `Unknown` instead of blank when the field matters but the source does not expose it.

## Scoring Heuristics

Demand signal:

- High: strong sold/review signal, multiple high-ranking listings, visible repeat demand, or cross-platform trend evidence.
- Medium: some sales/reviews or niche demand but weaker proof.
- Low: few reviews, weak visibility, low engagement, or mostly unproven listings.
- Unknown: source does not expose enough demand evidence.

Competition signal:

- High: many similar listings, price race, dominant official stores, or many listings with strong reviews.
- Medium: several sellers but room for differentiation.
- Low: few comparable listings or poor existing listing quality.
- Unknown: sample too small.

Margin proxy:

- High: lightweight item, low apparent sourcing cost, bundle potential, accessory/consumable, or premium positioning.
- Medium: normal retail spread or moderate shipping burden.
- Low: heavy, fragile, branded commodity, price-compressed, or regulated.
- Unknown: no sourcing or cost clues.

Listing quality:

- High: clear title, strong images, variants, ratings, reviews, vouchers, and complete attributes.
- Medium: acceptable listing with some gaps.
- Low: poor title/images, weak trust signals, confusing variants, or missing specs.

## Malaysia-Specific Checks

- Use Bahasa Melayu, English, and common mixed-language keywords when keyword research matters.
- Watch for local preferences and seasonal demand around Ramadan, Hari Raya, school reopening, 9.9, 10.10, 11.11, 12.12, payday sales, and free-shipping campaigns.
- Flag regulated or sensitive categories such as health claims, supplements, cosmetics, baby products, electrical goods, branded replicas, and food items.
- Separate local sellers from overseas sellers when shipping speed or trust is important.
