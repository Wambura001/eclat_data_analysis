# eclat_data_analysis
# Market Basket Optimization using Eclat

An end-to-end data mining project that uncovers hidden patterns in customer purchasing behavior using Association Rule Mining. By applying the **Eclat (Equivalence Class Transformation)** approach, this project identifies frequent itemsets and product bundles from transaction logs to drive data-backed retail strategies.

---

## 🚀 Features

* **Efficient Itemset Mining**: Implements depth-first association mapping optimized for transaction pairs.
* **Automated Pipeline**: Streamlines the process from Google Drive data ingestion to tabular evaluation.
* **Business-Ready Output**: Automatically extracts and ranks the top 10 most critical product bundles based on statistical relevance.

---

## 📊 Methodology & Metrics

While the core underlying mechanism behaves similarly to the Apriori framework for rule generation, this implementation focuses strictly on **Support** to identify vertical itemset relationships across **7,501 transactions**:

* **Support Threshold ($0.003$)**: Filters for itemsets appearing in at least ~22 distinct transactions across the week ($0.003 \times 7501 \approx 22.5$).
* **Confidence ($0.2$)**: Ensures a minimum 20% chance that the secondary product is purchased alongside the base item.
* **Lift ($3$)**: Limits the output to rules where the item combination likelihood is at least 3x higher than random chance.
* **Size Constraint**: Maintained at exactly 2 items (`min_length=2`, `max_length=2`) to surface high-impact, actionable product pairs.

---

## 🛠️ Tech Stack & Dependencies

* **Python 3.x**
* **Pandas**: High-performance data manipulation and DataFrame structuring.
* **NumPy**: Numerical computations.
* **Apyori**: Association rule mining execution library.

---

## 📂 Project Structure

```bash
├── Eclat.ipynb                       # Main Jupyter/Colab notebook
└── Market_Basket_Optimisation.csv     # Transaction history dataset (7501 rows x 20 columns)

```

---

## 🚀 Getting Started

### 1. Installation

Clone this repository and install the required association mining library:

```bash
pip install apyori pandas numpy

```

### 2. Running the Code

1. Place your `Market_Basket_Optimisation.csv` inside your execution directory or link your Google Drive path.
2. Run the cells sequentially within `Eclat.ipynb`.

```python
from apyori import apriori

# Train the Eclat model
rules = apriori(
    transactions=transactions, 
    min_support=0.003, 
    min_confidence=0.2, 
    min_lift=3, 
    min_length=2, 
    max_length=2
)

```

---

## 📈 Key Insights & Results

The top item combinations sorted by descending **Support** include:

| Rank | Product 1 | Product 2 | Support | Key Takeaway |
| --- | --- | --- | --- | --- |
| **1** | herb & pepper | ground beef | `0.015998` | Appeared in ~1.6% of all transactions. Highly optimal for joint promotions. |
| **2** | whole wheat pasta | olive oil | `0.007999` | Strong thematic culinary affinity. |
| **3** | pasta | escalope | `0.005866` | Frequent combination bundle. |

### 💡 Business Applications

* **Cross-Selling & Product Bundling**: Create bundled discounts for high-support pairs like *herb & pepper* and *ground beef*.
* **Store Layout Optimization**: Physically position these "inseparable partners" either side-by-side to maximize convenience, or further apart to force high-intent traffic through other target aisles.
* **Inventory Management**: Predict surges in demand for secondary products when a primary item goes on promotion.
