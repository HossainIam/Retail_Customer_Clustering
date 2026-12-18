# Retail Customer Segmentation with K-means and K-means++ (from scratch)

Course project for **Big Data** at **HNU (Neu-Ulm University of Applied Sciences)**.
The task was to implement the **k-means++** algorithm described in a research paper
and compare it with standard **K-means**, both written **from scratch in NumPy**
(no scikit-learn), on real online retail data.

**Paper:** Arthur, D. & Vassilvitskii, S. (2007). *k-means++: The Advantages of Careful
Seeding.* Proceedings of the 18th Annual ACM-SIAM Symposium on Discrete Algorithms (SODA),
pp. 1027–1035.

---

## Dataset
**Online Retail** dataset (UK-based online store, transactions 2010–2011), from
[Kaggle](https://www.kaggle.com/datasets/hellbuoy/online-retail-customer-clustering).

| | Rows |
|---|---|
| Raw transactions | 541,909 |
| After cleaning (no missing CustomerID/Description, no duplicates) | 401,604 |
| Customers | 4,372 |

The dataset is not stored in this repository: the notebook downloads it automatically
from Kaggle with `kagglehub`.

---

## Method

### 1. RFM features
Each customer is described by three marketing and finance metrics:

| Feature | Meaning |
|---|---|
| **Recency** | Days since the customer's last purchase |
| **Frequency** | Number of unique invoices (purchases) |
| **Monetary** | Total amount spent (quantity × unit price) |

### 2. Algorithms (implemented from scratch)
- **K-means:** picks the `k` starting centroids at random, then repeats
  "assign each customer to the nearest centroid → move each centroid to the mean of its
  customers" until the centroids stop changing.
- **K-means++:** picks only the first centroid at random. Each next centroid is chosen
  with a probability proportional to its squared distance from the nearest existing
  centroid, so the starting centroids are spread out. This is the seeding method from the paper.

### 3. Choosing k
The **elbow method** (inertia / within-cluster sum of squares for k = 1–10) was used for
both algorithms; **k = 3** was selected.

### 4. Evaluation metrics (implemented from scratch)
- **Dunn index:** separation between clusters vs. their size (higher is better)
- **Silhouette score:** how well each customer fits its own cluster vs. the nearest other cluster (−1 to 1)
- **Purity:** agreement between clusters and a rule-based segment label
  (Low / Medium / High spending, split by thirds of the Monetary range)

---

## Results (k = 3)

| Metric | K-means | K-means++ |
|---|---|---|
| Dunn index | 0.236 | **0.688** |
| Silhouette score | 0.950 | **0.968** |
| Purity | 0.999 | 0.999 |
| Time for elbow (k = 1–10) | 50.8 s | **12.9 s** |
| Time for final clustering | 1.4 s | **0.5 s** |

**K-means++** converged faster and produced better-separated clusters (Dunn index about
3× higher), which matches the main claim of the paper: careful seeding improves both
speed and clustering quality.

| Elbow method: K-means++ | Elbow method: K-means |
|---|---|
| ![K-means++ elbow](images/elbow_kmeanspp.png) | ![K-means elbow](images/elbow_kmeans.png) |

![K-means++ clusters](images/clusters_kmeanspp.png)

### Customer clusters (K-means++)

| Cluster | Customers | Avg. recency (days) | Avg. frequency | Avg. monetary (£) |
|---|---|---|---|---|
| 0 | 4,352 | 92 | 5 | 1,472 |
| 1 | 3 | 4 | 65 | 241,083 |
| 2 | 17 | 7 | 74 | 67,606 |

Almost all customers fall into one large group, while the two small clusters contain the
few very high-value, very active customers.

---

## Limitations
- **No feature scaling:** Monetary values (up to several hundred thousand) are far larger
  than Recency and Frequency, so distances, and therefore the clusters, are driven almost
  entirely by spending. This also explains the very unbalanced clusters.
- **Outliers dominate:** a handful of extreme customers form their own clusters, which
  makes the silhouette score look very high.
- **Purity is not very informative here:** the rule-based segments put 4,366 of 4,372
  customers into "Low", so almost any clustering reaches a purity close to 1.
- **Returns and cancellations** (negative quantities) were not removed; 50 customers have
  a total spend of zero or less.

## Possible Improvements
- Log-transform and standardise the RFM features before clustering
- Remove cancelled invoices and treat outliers separately
- Compare the results with scikit-learn's `KMeans` to validate the implementation

---

## Project Structure
```
Retail_Customer_Clustering/
├── images/                                  # elbow and cluster charts
├── retail_customer_kmeans_clustering.ipynb  # full analysis
├── requirements.txt
├── LICENSE
└── README.md
```

## How to Run
```bash
git clone https://github.com/HossainIam/Retail_Customer_Clustering.git
cd Retail_Customer_Clustering
pip install -r requirements.txt
jupyter notebook retail_customer_kmeans_clustering.ipynb
```
The notebook downloads the dataset from Kaggle automatically on the first run.

## Tools
Python · NumPy · pandas · Matplotlib · Jupyter · kagglehub

## Author
**Md Farhad Hossain**, MSc AI & Data Analytics (HNU)
GitHub: [HossainIam](https://github.com/HossainIam) · LinkedIn: [mdfarhad-hossain](https://www.linkedin.com/in/mdfarhad-hossain/)
