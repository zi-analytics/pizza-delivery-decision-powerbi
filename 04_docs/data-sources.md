# Data sources

## orders.csv, order_details.csv, pizzas.csv, pizza_types.csv
- Source: Kaggle, Pizza Place Sales, uploaded by mysar ahmad bhat
- Link: https://www.kaggle.com/datasets/mysarahmadbhat/pizza-place-sales
- Downloaded on: 26 November 2026 (the date the files were saved to my computer)
- Licence / terms: CC0 (public domain)
- Real or synthetic: not stated on the Kaggle page. Other sources (DataCamp, R package `gt` documentation) describe a fictional or synthetic pizza place. Not confirmed to match these exact files.
- Origin credit on Kaggle: Vincent Arel-Bundock (Rdatasets). The Authors field is empty.
- Covers: pizza orders in 2015, about 60 orders a day (59.64 per trading day in the model)
- Notes: no delivery orders in the data. Delivery share (30%) is my assumption.

## fuelprice.csv
- Source: data.gov.my (Malaysian government open data portal), fuel prices
- Link: https://storage.data.gov.my/commodities/fuelprice.csv
- Downloaded on: 16 December 2026 (the date the file was saved to my computer). The prices were first read on 13 December 2026.
- Licence / terms: Creative Commons Attribution 4.0 International (CC BY 4.0). Credit data.gov.my as the source.
- Real or synthetic: real prices
- Covers: weekly prices in ringgit. Columns: series_type, date, ron95, ron97, diesel, diesel_eastmsia, ron95_budi95, ron95_skps. Used: ron95 (RM 2.60), ron95_skps (RM 2.05), ron95_budi95 (RM 1.99), as listed on 13 December 2026.
- Notes: only the latest prices are used (from when BUDI95 started). Earlier years are not applicable. `series_type` mixes price levels and weekly changes, so only levels are kept in Power Query. BUDI95 is for eligible individuals with a monthly cap, so company riders may not qualify.

## Assumption source
- 30-minute delivery promise: Domino's Malaysia FAQ. The 15 + 15 minute split is my assumption.
