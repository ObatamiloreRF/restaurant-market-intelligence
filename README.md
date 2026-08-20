# Restaurant Market Intelligence

An end-to-end analytics project using Yelp business and review data to support restaurant market-entry and investment decisions.
## Dashboard Preview

![Restaurant Market Intelligence Dashboard](images/restaurant-market-dashboard.png)
The project transforms raw restaurant data into a decision-support framework that helps explore four practical questions:

- **Where should you open?**
- **What restaurant concept should you pursue?**
- **How should you operate?**
- **Where might customer engagement be attractive relative to existing competition?**

> **Note:** Yelp review activity is used as a proxy for customer engagement. It should not be interpreted as revenue, profitability, ROI, or a guarantee of restaurant success.

## Project Overview

Restaurant investment decisions involve location, cuisine, pricing, service offerings, customer preferences, and competition. This project uses publicly available Yelp data to create a structured analytical framework that complements traditional market research with data-driven insights.

The analysis focuses on open restaurants in selected U.S. markets, with Edmonton included as an additional market.

### Project at a Glance

| Metric | Value |
| --- | ---: |
| Original Yelp business records | 150,346 |
| Restaurants identified | 52,268 |
| Restaurants in selected markets | 25,757 |
| Open restaurants retained | 16,457 |
| Review records processed | 475,504 |
| Restaurants with review-based information | 3,314 |

## Analytics Workflow

The project follows an end-to-end analytical process:

**Raw Yelp Data → Data Cleaning & Integration → Exploratory Analysis → Feature Engineering → Predictive Modelling → Market Opportunity Analysis → Tableau Dashboard**

### 1. Data Cleaning & Integration

The business dataset was assessed for structure, missing information, duplicates, categories, geography, and operating status. Restaurant attributes such as price range, delivery, takeout, reservations, and outdoor seating were standardized.

Review data was prepared separately because each restaurant can have multiple reviews. Relevant reviews were summarized at the restaurant level before integration so that each restaurant remained a single analytical record.

### 2. Exploratory Data Analysis

Restaurant markets were compared across city, cuisine, restaurant scale, customer engagement, ratings, review activity, and operating characteristics.

### 3. Feature Engineering

Features were created to make restaurants and markets more comparable, including:

- Primary cuisine classifications
- Standardized service attributes
- City-level benchmarks
- City × cuisine benchmarks
- Review-based engagement measures
- Market-level comparison features

### 4. Predictive Modelling

Two modelling perspectives were developed.

#### Model 1 — Restaurant-Level Engagement

The restaurant-level model examines relationships between observable restaurant characteristics and Yelp review activity.

Variables considered include location, cuisine, pricing, service characteristics, and market context. Model diagnostics were performed and robust results were used where appropriate.

#### Model 2 — City × Cuisine Market Analysis

The second model shifts the analysis from individual restaurants to city-cuisine combinations. This provides a broader market-screening perspective for evaluating where a restaurant concept may warrant further investigation.

### 5. Market Opportunity Analysis

Customer engagement was considered alongside existing restaurant supply. This provides a complementary way to identify city-cuisine combinations where relatively strong engagement may coexist with lower competitive supply.

### 6. Interactive Dashboard

The analytical outputs were translated into a Tableau dashboard designed for non-technical decision-makers.

The dashboard follows a natural decision sequence:

1. **Where should you open?** — compare geographic markets.
2. **What should you open?** — compare cuisine opportunities.
3. **How should you operate?** — explore controllable restaurant characteristics.
4. **Market Opportunity** — compare customer engagement with existing restaurant supply.

Dashboard outputs were validated against the prepared analytical datasets and Python results.

## Key Findings

### Location matters

Reno, New Orleans, and Santa Barbara showed strong adjusted predicted review activity, while Philadelphia offered the largest restaurant-market scale among the markets examined.

### Cuisine performance depends on the market

Thai, Vietnamese, and Breakfast & Brunch showed strong adjusted predicted review activity among the cuisines presented in the dashboard. The analysis supports evaluating cuisine and location together rather than assuming a cuisine performs similarly everywhere.

### Engagement and competition should be evaluated together

The market-opportunity analysis combines customer review activity with existing restaurant supply. This helps identify city-cuisine combinations that may deserve deeper investigation rather than relying on market size or engagement alone.

### Operating characteristics can provide additional context

Outdoor seating and takeout showed strong positive associations with review volume among the controllable characteristics examined. These relationships are associations and should not be interpreted as causal effects.

## Tools & Technologies

- Python
- Jupyter Notebook
- pandas
- NumPy
- statsmodels
- scikit-learn
- SciPy
- Matplotlib
- Tableau

## Repository Structure

```text
restaurant-market-intelligence/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── restaurant_market_intelligence_optimized.ipynb
│
└── images/
    └── restaurant-market-dashboard.png
```

The raw Yelp datasets are intentionally not included in this repository. They can be obtained from the Yelp Open Dataset source.

## Limitations

This project is intended as a **decision-support and market-screening tool**, not a prediction of restaurant profitability.

Important limitations include:

- Yelp activity represents Yelp users rather than the entire restaurant market.
- Review activity does not directly measure revenue, profitability, ROI, or restaurant survival.
- Some restaurant characteristics and review information are missing.
- Primary-cuisine classification simplifies restaurants that may belong to several categories.
- The analysis is observational and identifies associations rather than causal relationships.
- Rent, foot traffic, marketing, restaurant age, local operating costs, and detailed financial performance are not fully captured.

The results are therefore best used to prioritize markets and concepts for further financial and market research.

## Notebook

The notebook contains the technical workflow behind the project, including data preparation, feature engineering, exploratory analysis, modelling, diagnostics, market-opportunity analysis, and preparation of outputs for visualization.

The portfolio version preserves the original analytical code while improving the organization and Markdown presentation for easier review on GitHub.

## Author

**Tami Rotimi-Fadipe**

Data • Analytics • Strategy
