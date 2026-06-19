# Zomato Restaurant Analysis — Bangalore

Exploratory data analysis of ~51,000 restaurants listed on Zomato in Bangalore, looking at how ratings relate to votes, cost, online ordering, table booking, location, and restaurant type.

## Dataset

51,042 restaurants with columns: `name`, `online_order`, `book_table`, `rate`, `votes`, `location`, `rest_type`, `cuisines`, `costfor2`, `type`.

## Tools used

- **Python** — Pandas for data handling, Matplotlib & Seaborn for visualization
- **Jupyter Notebook**

## What I did

1. **Explored the relationship between votes and rating** to see if more customer engagement tracks with quality.
2. **Compared cost-for-two against rating** to check whether higher prices mean better-rated experiences.
3. **Looked at votes vs. cost** to see if pricier restaurants attract more engagement.
4. **Compared rating distributions** across online ordering and table booking availability.
5. **Identified the top restaurant locations** by listing count across Bangalore.
6. **Ranked restaurant types by average rating** (Quick Bites, Casual Dining, Cafe, etc.) for formats with a meaningful sample size.

## Key findings

- **Votes and rating show a mild positive relationship** — high-vote restaurants cluster at higher ratings, but plenty of low-vote restaurants rate well too, so popularity isn't a requirement for quality.
- **Cost for two doesn't strongly predict rating** — price and perceived quality appear fairly decoupled in this market.
- **Restaurants with online ordering and table booking skew slightly higher-rated**, likely reflecting that these tend to be more established, professionally run restaurants.
- **A handful of central Bangalore neighborhoods** (BTM, HSR, Koramangala 5th Block, JP Nagar) account for a disproportionate share of total listings.
- **Restaurant type meaningfully affects average rating** — some formats consistently outperform others.

## Visuals

**Votes vs. Rating**
![Votes vs rating](images/votes_vs_rating.png)

**Cost for Two vs. Rating**
![Cost vs rating](images/cost_vs_rating.png)

**Votes vs. Cost for Two**
![Votes vs cost](images/votes_vs_cost.png)

**Online Order vs. Rating**
![Online order vs rating](images/online_order_vs_rating.png)

**Table Booking Availability**
![Table booking](images/table_booking.png)

**Top 10 Locations by Restaurant Count**
![Top locations](images/top_locations.png)

**Average Rating by Restaurant Type**
![Average rating by type](images/avg_rating_by_type.png)

## Project structure

```
zomato-restaurant-analysis/
├── README.md
├── requirements.txt
├── data/
│   └── zomato_cleaned_data.csv
├── notebooks/
│   └── zomato_analysis.ipynb
└── images/
    ├── votes_vs_rating.png
    ├── cost_vs_rating.png
    ├── votes_vs_cost.png
    ├── online_order_vs_rating.png
    ├── table_booking.png
    ├── top_locations.png
    └── avg_rating_by_type.png
```

## How to run it yourself

```bash
git clone https://github.com/YOUR_USERNAME/zomato-restaurant-analysis.git
cd zomato-restaurant-analysis
pip install -r requirements.txt
jupyter notebook notebooks/zomato_analysis.ipynb
```

## Possible next steps

- Add cuisine-level analysis — which cuisines rate highest/lowest, and which are most common per location.
- Build this dataset into an interactive Power BI dashboard, filterable by location, cuisine, and restaurant type.
- Load the data into SQL and practice aggregate queries (avg rating by location, top restaurants per cuisine) as part of a full Python → SQL → Power BI pipeline.
