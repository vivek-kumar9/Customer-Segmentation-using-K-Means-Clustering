# Customer Segmentation using K-Means Clustering

Grouping the customers of an online retailer by how they buy, using RFM features (recency, frequency, monetary value) and K-Means. The groups can be used to target marketing and to spot customers who may be leaving.

## Dataset

Online Retail, from the UCI Machine Learning Repository: 500,000+ transactions from about 4,000 customers. The columns used are CustomerID, InvoiceNo, InvoiceDate, Quantity, UnitPrice and Country.

The transactions are cleaned and summed up per customer before clustering.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## What I did

1. Cleaned the data: removed rows with no CustomerID, cancelled or returned orders, and invalid quantities and prices
2. Built the RFM features for each customer
    * Recency: days since the last purchase
    * Frequency: number of transactions
    * Monetary: total spend
3. Looked at the distributions, which are heavily skewed, and scaled the features
4. Ran K-Means and compared cluster counts with the elbow method and silhouette score
5. Used PCA to plot the clusters in 2D

## Results

Four customer groups:

* High-value loyal customers
* Frequent low-spend customers
* At-risk customers who may be leaving
* Occasional buyers

A shop could put its best offers in front of the first group and try to win back the third.

## Limitations

* K-Means is sensitive to outliers
* There are no labels to check the clusters against
* The result depends on the features chosen

## Next steps

* Try DBSCAN and hierarchical clustering
* Add features that change over time
* Check whether the clusters stay stable over time
