# Day-80-Clustering

###  Overview

**Clustering** is an **unsupervised machine learning technique** used to group similar data points together.

Unlike supervised learning, clustering does not use labeled data — it discovers patterns **automatically**.

---

##  What is Clustering?

Clustering divides data into groups (**clusters**) such that:

* Data points in the same cluster are **similar**
* Data points in different clusters are **different**

---

##  Common Clustering Algorithms

### 1️ K-Means Clustering

* Divides data into **K clusters**
* Based on distance from cluster centroids

### 2️ Hierarchical Clustering

* Builds clusters in a **tree-like structure**
* No need to specify K initially

### 3️ DBSCAN

* Groups data based on **density**
* Can detect outliers

---

##  Implementation (K-Means in Python)

```python id="j7k2sd"
from sklearn.cluster import KMeans
import numpy as np

X = np.array([[1], [2], [8], [9]])

model = KMeans(n_clusters=2)
model.fit(X)

print(model.labels_)
```

---

##  Advantages

- No labeled data required
- Useful for pattern discovery
- Works well for exploratory analysis

---

##  Disadvantages

* Choosing correct number of clusters can be difficult
* Sensitive to noise and outliers

---

##  Use Cases

* Customer segmentation
* Market analysis
* Image segmentation
* Anomaly detection

---

##  Key Takeaways

- Unsupervised learning technique
- Groups similar data points
- Useful for discovering hidden patterns
