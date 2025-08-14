# Stock Similarity Search Report

This project explores unsupervised learning techniques to develop a stock similarity search engine for S&P 500 companies. The analysis is conducted across three time horizons—short term (30-day), medium term (1-year), and long term (5-year)—to group companies based on financial behavior and market dynamics.

## Objective

To build a similarity search engine that identifies stocks with similar characteristics using engineered financial features, clustering algorithms, and dimensionality reduction techniques.

## Techniques Used

### Feature Engineering
- **Log Return**: Captures directionality
- **Positive Return % (15d)**: Measures consistency of positive returns
- **Cumulative Return**: Total price appreciation
- **Sharpe Ratio (15d)**: Risk-adjusted performance
- **Price to MA5**: Short-term momentum signal
- **Daily Turnover**: Investor interest and liquidity
- **Beta (15d)**: Market sensitivity

### Labeling
- **Net Positive**: Binary label based on cumulative return > 0

### Preprocessing
- Aggregation at the ticker level
- Null value handling
- Feature standardization via `StandardScaler`
- Dimensionality reduction via PCA (2 components for visualization)

### Clustering & Evaluation
- **K-Means Clustering**: Primary clustering algorithm
- **DBSCAN**: Explored for density-based grouping
- **Model Evaluation**:
  - WCSS (Within-Cluster Sum of Squares)
  - BCSS (Between-Cluster Sum of Squares)
  - Silhouette Score
  - Calinski-Harabasz Index

### Visualization
- PCA-projected cluster plots across all time horizons
- Net-positive vs. net-negative company count bar charts
- Elbow and silhouette plots to assist in optimal K selection

## Libraries Used

- `pandas`: Data manipulation
- `numpy`: Numerical computations
- `matplotlib`: Data visualization
- `seaborn`: Cluster plots and visual aesthetics
- `scikit-learn`:
  - `KMeans`, `DBSCAN`: Clustering methods
  - `StandardScaler`: Normalization
  - `PCA`: Dimensionality reduction
  - `silhouette_score`, `calinski_harabasz_score`: Clustering quality metrics


