# Customer Segmentation Analysis — RFM + K-Means

A complete, ready-to-run customer segmentation notebook for e-commerce transaction data — built with Python, pandas, scikit-learn, matplotlib, and seaborn.

## What's in this folder

```
customer_segmentation/
├── Customer_Segmentation_Analysis.ipynb   ← the main notebook (open this)
├── data/
│   └── online_retail.csv                  ← the dataset the notebook reads
└── README.md                              ← this file
```

## The dataset

No dataset was provided, so this notebook ships with a **realistically simulated** transaction log (`data/online_retail.csv`, ~17,000 line items across ~900 customers) built in the same shape as the classic **UCI "Online Retail" dataset** that's commonly used for this exact kind of analysis. It has genuinely different customer archetypes baked in — loyal frequent buyers, big-but-infrequent spenders, steady regulars, lapsing customers, and one-time shoppers — so the clusters K-Means finds are real, distinct groups, not noise.

**Columns:**

| Column | Description |
|---|---|
| `InvoiceNo` | Order/invoice number (prefixed `C` for cancelled orders) |
| `StockCode` | Product code |
| `Description` | Product name (a few missing, realistically) |
| `Quantity` | Units purchased (negative = a return/cancellation) |
| `InvoiceDate` | Date and time of the order |
| `UnitPrice` | Price per unit ($) |
| `CustomerID` | Unique customer identifier (some missing — guest checkouts) |
| `Country` | Customer's country |

The data also includes realistic messiness on purpose — a few cancelled orders, missing customer IDs, some duplicate rows, and a couple of zero-price entries — so the "handle missing values and inconsistent data" step in Section 1 has real problems to solve, the same way it would with an actual company export.

### Using the real UCI dataset or your own data
This notebook's column names match the real [UCI Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail) (also mirrored on Kaggle), so you can download that and drop it in at `data/online_retail.csv` in place of the simulated file, and everything downstream should run unchanged. If your own export uses different column names, only the `pd.read_csv(...)` cell and the RFM aggregation cell in Section 3 need updating.

## How to run it

1. Install the required packages:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
2. From this folder, launch Jupyter:
   ```bash
   jupyter notebook Customer_Segmentation_Analysis.ipynb
   ```
3. Run all cells (`Kernel → Restart & Run All`).

The notebook has already been executed once and saved with its outputs, so you can also just open and read it without re-running anything.

## What the notebook covers

1. **Load & inspect** — structure, dtypes, missing values
2. **Clean inconsistent data** — drop rows with no `CustomerID`, remove duplicates, strip out cancelled orders and bad prices
3. **Descriptive statistics** — average order value, purchase frequency, customer lifetime value
4. **Feature selection (RFM)** — Recency, Frequency, Monetary computed per customer
5. **Standardisation** — `StandardScaler` so no single feature dominates distance calculations
6. **K-Means + Elbow Method** — testing K=1 through 10, choosing K=4 based on where inertia flattens out
7. **Cluster visualisation** — two scatter plot views (Frequency vs. Monetary, Recency vs. Monetary)
8. **Cluster profiling** — mean RFM values per cluster, translated into plain-English customer types
9. **Customers per cluster** — bar chart showing how big each segment actually is
10. **Insights & recommendations** — a specific marketing action for each of the 4 segments found

## The four segments this dataset produces

| Segment | RFM Pattern | Recommended Action |
|---|---|---|
| **Champions** | Recent, frequent, high spend | Protect the relationship — loyalty perks, early access, no discounting needed |
| **Big Spenders** | High spend, less frequent | Nudge frequency up — replenishment reminders, time-limited offers |
| **Regular Shoppers** | Moderate across the board | Gentle upsell/cross-sell to grow into bigger spenders |
| **At Risk / Lapsing** | Long time since last order, real historical value | Targeted win-back campaign before they're lost for good |

(Exact cluster sizes and boundaries will shift slightly if you swap in your own data — that's expected and correct, since the segments should reflect *your* customer base, not this simulated one.)

## Why RFM + K-Means specifically

RFM was chosen over raw transaction features because it compresses an entire, messy purchase history into three numbers that are directly tied to customer value and are easy for a non-technical stakeholder to understand ("this group hasn't bought in months" is immediately actionable in a way that a raw feature vector isn't). K-Means was chosen because it's fast, well-understood, works well on the modest number of standardized numeric features RFM produces, and — with the Elbow Method — gives a defensible, data-driven answer to "how many segments should we even have," rather than picking a cluster count arbitrarily.

## Extending this notebook

- Try a **silhouette score** alongside the elbow plot to double-check the K=4 choice from a second angle
- Add a **3D scatter plot** (Recency, Frequency, Monetary all at once) for a fuller picture than any single 2D pair can show
- Bring in `Country` to see whether segment composition differs by region
- Re-run this quarterly and track whether individual customers are moving between segments over time (e.g. a Champion sliding into At-Risk is an early-warning signal worth acting on immediately)
