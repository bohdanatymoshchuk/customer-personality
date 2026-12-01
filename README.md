# Customer Personality Analysis

Data Science project (Open-Ended Project, *Introduction to Data Science*): who are the customers of a food retailer, how can they be grouped, and who is most likely to respond to a marketing campaign?

## Dataset

[Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis) (Kaggle): 2,240 customers, 29 columns (demographics, spending by product category, purchase channels, response to marketing campaigns). The file `marketing_campaign.csv` is tab-separated.

## What was done

1. **Data cleaning**: filled 24 missing incomes with the median, removed unrealistic records (age over 120, income of 666,666) and junk categories in marital status, merged similar categories, dropped constant columns.
2. **Feature engineering**: age, total spending, number of children, days as a customer, total purchases, number of accepted campaigns.
3. **Visualization**: distributions, spending by category, income vs. spending, purchase channels, correlation heatmap, response rate by group.
4. **Modeling**
   - **Clustering (K-Means, k = 4)** to segment customers.
   - **Classification (Logistic Regression, Random Forest)** to predict response to the last campaign.
5. **Storytelling**: business conclusions and recommendations (see the notebook and the presentation).

## Key findings

- Wine and meat make up about 78% of all spending.
- Income and spending are strongly correlated (0.79); children reduce spending at the same income.
- Four customer segments: *Wealthy Gourmets*, *Steady Middle*, *Deal Hunters*, *Thrifty*.
- Random Forest reaches ROC-AUC of about 0.90. Contacting only the top 20% of customers by predicted score gives a ~52% response rate (15% on average) and reaches ~70% of all customers who respond.

## Project structure

```
.
├── customer_personality_analysis.ipynb   # full analysis
├── marketing_campaign.csv                # dataset
├── presentation_en.pptx                  # presentation for a non-technical audience
├── requirements.txt
└── README.md
```

## How to run

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
python -m venv .venv
.venv\Scripts\activate        # Windows (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
jupyter notebook customer_personality_analysis.ipynb
```

Then choose **Run All**. Charts are also saved as `fig_*.png` next to the notebook.

## Tech stack

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter.

## Limitations

The data covers 2012–2014, only about 15% of customers responded to the campaign, and the model was tested on a single train/test split, so it should be validated on fresh data. The dataset does not specify the currency, so amounts are treated as currency units.

## Author

[Your name], [group], [university]
