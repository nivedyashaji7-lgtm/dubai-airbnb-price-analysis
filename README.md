# Dubai Airbnb Price Analysis (Python)

## Business Question
**What affects Airbnb nightly prices in Dubai the most?**

## Key Findings
- The biggest drivers of price are **bedrooms, room type, area and guest capacity**.
- Median nightly price rises from **602 AED (1 bedroom)** to **1,065 AED (2 bedrooms)**.
- For 1-bedroom entire homes, **Marina/JBR/Palm (724 AED) costs about 53% more than Al Barsha/JVC/Hills (474 AED)**.
- **Star rating, superhost status and number of reviews had little effect** on price.
- A Random Forest model explains about **51% of price differences (R² = 0.51)** on unseen listings.

![Feature importance](feature_importance.png)

## Dataset
- **Source:** [Airbnb Data: Dubai 5-Year (2021-2026)](https://www.kaggle.com/datasets/jasonairroi/airbnb-short-term-rental-data-dubai) by AirROI on Kaggle
- **License:** CC BY-NC 4.0 (free for non-commercial use with attribution)
- **Content:** a 10% random sample of Dubai short-term rental listings (4,364 listings, 81 columns)
- **File used:** `listings.parquet` (one row per listing)

## Tools
Python, pandas, NumPy, matplotlib, scikit-learn, Google Colab

## Method
1. **Loaded and explored** the data (shape, data types, missing values).
2. **Checked the currency.** The `currency` column said AED, but `ttm_avg_rate` was in USD (AED price ÷ USD price ≈ 3.67). I used `ttm_avg_native_rate` (AED) as the price.
3. **Cleaned the price.** Removed listings with no price or a price of 0 (3,346 listings left).
4. **Handled outliers.** Removed the top 1% of prices (above about 5,371 AED).
5. **Fixed data types and missing values.** Converted text columns to numbers, dropped `instant_book` and `min_nights` (too many gaps), dropped rows missing core features, and filled missing cleaning fees with 0. Final dataset: **2,903 listings**.
6. **Explored price patterns** by bedrooms, room type, property type and superhost status.
7. **Created area groups** from latitude and longitude (Marina/JBR/Palm, Downtown/Business Bay, Deira/Bur Dubai, Al Barsha/JVC/Hills, Other).
8. **Compared areas for the same size** (1- and 2-bedroom entire homes).
9. **Built a Random Forest model** (80% train, 20% test, log of price) and ranked features with **permutation importance**.

## Results

| Rank | Driver | Importance |
|---|---|---|
| 1 | Bedrooms | 0.213 |
| 2 | Room type | 0.145 |
| 3 | Area | 0.115 |
| 4 | Guests | 0.106 |
| 5 | Cleaning fee | 0.058 |

Star rating, superhost, number of reviews and property type were close to zero.

## Limitations
- The data is a **10% sample**, so results describe the sample, not all of Dubai.
- **Area groups are rough boxes** drawn from coordinates, not official neighbourhood borders.
- **Bedrooms, guests, baths and beds are closely related**, so their importance is shared between them.
- **R² = 0.51:** factors such as view, building quality and furnishing are not in the data.
- The analysis shows what goes **with** price, not what **causes** it.
- Missing cleaning fees were assumed to be 0.
- The top 1% of prices were removed as outliers.

## Next Steps
- Study price changes over time with the monthly data (`past_rates.csv`).
- Use official neighbourhood boundaries instead of coordinate boxes.

## Files
- `dubai_airbnb_price_analysis.ipynb`: full analysis notebook
- `airbnb_dubai_clean.csv`: cleaned dataset
- `feature_importance.png`: feature importance chart

## Author
P S Nivedya | [LinkedIn](https://linkedin.com/in/p-s-nivedya-703236354)
