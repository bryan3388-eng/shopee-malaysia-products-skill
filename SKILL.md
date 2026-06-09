---
name: shopee-malaysia-products
description: Analyze Shopee Malaysia popular, trending, search-result, category, or competitor product data. Use when the user asks to collect, clean, compare, rank, enrich, or report on Shopee Malaysia product opportunities, hot-selling items, prices, ratings, reviews, sales signals, shops, categories, keywords, or marketplace niches from CSV/XLSX/JSON exports, screenshots, pasted tables, public web pages, Firecrawl/API results, or manually supplied product lists.
---

# Shopee Malaysia Products

## Overview

Use this skill to turn Shopee Malaysia product data into a decision-ready table or report: clean the inputs, normalize Malaysian marketplace fields, score demand versus competition, and highlight practical product opportunities.

Keep claims traceable. Prefer user-provided exports, authorized APIs, Firecrawl/REST results, public pages, or search evidence. Do not bypass login walls, CAPTCHA, rate limits, robots restrictions, or platform protections.

## Workflow

1. Clarify the target only when it is missing: category, keyword, competitor shop, price range, language, output format, and whether the user wants sourcing ideas, competitor analysis, or trend research.
2. Gather data from the safest available source:
   - user-provided files or pasted tables first
   - public Shopee Malaysia pages or search results when browsing/scraping is allowed
   - Firecrawl REST/CLI if configured and suitable
   - other current public sources for validation, such as Google results, TikTok Shop trend mentions, Lazada Malaysia comparisons, or brand sites
3. Preserve source URLs, collection date, keyword/category, and any filtering assumptions.
4. Normalize the dataset using `references/field-guide.md`.
5. Deduplicate products by product URL, item ID, normalized title, shop name, and variant signals.
6. Score each item for demand, competition, margin proxy, listing quality, and risk.
7. Produce the requested artifact: ranked table, CSV/XLSX-ready data, niche brief, competitor matrix, keyword list, or action plan.

## Data Handling

When files are supplied, inspect the columns before transforming them. Preserve original fields in a raw sheet or raw columns when creating a workbook. For messy exports, create normalized columns rather than overwriting the raw values.

For live/current research, include exact collection dates because Shopee rankings, prices, stock, vouchers, and sales badges change frequently. Treat "sold" counts, ranking position, and badges as observed signals, not permanent facts.

If scraping fails or the page is incomplete, explain the missing fields and continue with the available evidence instead of inventing values.

## Analysis Rules

Use MYR as the default currency. Normalize prices to numeric MYR values, review counts to integers, rating to a 0-5 scale, and sales signals to comparable units when visible.

Segment products by category, price band, shop type, fulfillment clues, and product type. Common price bands:

- Budget: under RM20
- Mid: RM20-RM80
- Higher-ticket: RM80-RM250
- Premium: above RM250

Score opportunity qualitatively when data is incomplete. Use transparent labels: `High`, `Medium`, `Low`, or `Unknown`. Avoid false precision if Shopee only exposes partial signals.

Read `references/field-guide.md` when defining columns, scoring, or output tables.

## Output Patterns

For a ranked opportunity table, include:

- rank
- product title
- category or keyword
- price MYR
- rating
- review count
- sales signal, if available
- shop name
- source URL
- demand signal
- competition signal
- margin or sourcing proxy
- risk notes
- recommended action

For a brief, keep it practical:

- top opportunities
- crowded products to avoid
- pricing gaps
- listing/content patterns that perform well
- keywords to test
- sourcing or differentiation angles
- limitations and data freshness

For spreadsheets, create separate tabs or sections for `Raw Data`, `Normalized Data`, `Scored Opportunities`, and `Summary` when the task is broad enough.

## Quality Checks

Before finalizing:

- Confirm all monetary values are MYR unless explicitly stated otherwise.
- Check duplicate or variant-heavy listings are not over-counted.
- Separate observed facts from inferred opportunity notes.
- Cite or retain URLs for live web claims.
- Flag missing fields, sample bias, and collection date.
