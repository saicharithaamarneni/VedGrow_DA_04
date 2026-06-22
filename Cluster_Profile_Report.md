# Customer Segmentation with Clustering - Cluster Profile Report

## Project Objective

The objective of this project is to segment customers based on their purchasing behavior using RFM (Recency, Frequency, Monetary) analysis and clustering algorithms. Customer segmentation helps businesses identify different customer groups and design targeted marketing strategies.

---

## Dataset

- Dataset: Online Retail II
- Features Used:
  - Customer ID
  - Invoice
  - Invoice Date
  - Quantity
  - Price

---

## Feature Engineering

The following RFM features were created:

### Recency
Number of days since the customer's last purchase.

### Frequency
Number of unique purchases made by the customer.

### Monetary
Total amount spent by the customer.

---

## Clustering Algorithms

### K-Means Clustering

- Used Elbow Method to determine the optimal number of clusters.
- Validated using Silhouette Score.
- Segmented customers into meaningful groups.

### DBSCAN Clustering

- Identified dense customer groups.
- Detected noise and outlier customers.

---

# Cluster Profiles

## Cluster 0 – Loyal Customers

Characteristics:
- High purchase frequency
- High spending
- Recent purchases

Marketing Strategy:
- Loyalty rewards
- VIP membership
- Exclusive product launches

---

## Cluster 1 – Regular Customers

Characteristics:
- Moderate spending
- Moderate purchase frequency

Marketing Strategy:
- Personalized recommendations
- Bundle offers
- Seasonal discounts

---

## Cluster 2 – At-Risk Customers

Characteristics:
- Long time since last purchase
- Low engagement

Marketing Strategy:
- Win-back campaigns
- Email reminders
- Limited-time offers

---

## Cluster 3 – High-Value Customers *(if your model created a fourth cluster)*

Characteristics:
- Very high spending
- Premium purchasing behavior

Marketing Strategy:
- Premium membership
- Early product access
- Personalized customer support

---

## Business Insights

- RFM analysis effectively differentiated customer behavior.
- K-Means created clear customer segments.
- DBSCAN helped identify unusual customer behavior and outliers.
- Loyal customers contribute significantly to overall revenue.
- At-risk customers can be re-engaged through targeted marketing campaigns.

---

## Conclusion

Customer segmentation enables businesses to understand customer behavior, improve customer retention, and optimize marketing efforts. Combining RFM analysis with clustering algorithms provides valuable insights for data-driven decision-making.