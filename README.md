# MSCS_634_Lab_5 – Clustering Analysis on the Wine Dataset

## Purpose

The purpose of this lab is to explore and implement clustering techniques using the Wine dataset available in the `sklearn.datasets` library. Clustering is an unsupervised machine learning technique that groups similar data points based on patterns in the data.

In this lab, two clustering algorithms were implemented:

1. **Agglomerative Hierarchical Clustering**
2. **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**

The goal was to analyze how these algorithms group similar wine samples based on their chemical properties and to evaluate the effectiveness of each clustering method using visualization techniques and clustering evaluation metrics.



## Key Insights from Clustering Results

### Hierarchical Clustering
Hierarchical clustering was applied using the Agglomerative Clustering method. The results showed clear grouping patterns in the dataset when the number of clusters was set to three. A dendrogram was generated to visualize how clusters are formed by progressively merging similar data points. The dendrogram helped identify natural separations in the dataset and provided insight into the hierarchical relationships between clusters.

The scatter plot visualization showed that hierarchical clustering produced relatively well-separated clusters for the Wine dataset.

### DBSCAN Clustering
DBSCAN clustering was applied to detect clusters based on density. Unlike hierarchical clustering, DBSCAN does not require specifying the number of clusters beforehand. Instead, it uses parameters such as `eps` and `min_samples` to determine cluster density.

By experimenting with different parameter values, clusters were formed along with some noise points. DBSCAN was able to identify dense regions and highlight outliers that did not belong to any cluster.

### Evaluation Metrics
To assess the quality of the clusters produced by DBSCAN, several evaluation metrics were used:

- **Silhouette Score** to measure cluster separation
- **Homogeneity Score** to evaluate whether clusters contain only members of a single class
- **Completeness Score** to measure whether members of a class are assigned to the same cluster

These metrics helped evaluate how effectively the clustering algorithm grouped similar wine samples.



## Challenges and Decisions During the Lab

One of the challenges encountered during this lab was selecting appropriate parameters for the DBSCAN algorithm. Since DBSCAN is sensitive to the `eps` and `min_samples` parameters, several experiments were conducted to determine values that produced meaningful clusters.

Another challenge was ensuring that the dataset was properly standardized before applying clustering algorithms. Feature scaling was necessary because clustering methods rely on distance calculations, and features with larger numerical ranges could otherwise dominate the clustering process.

Additionally, interpreting clustering results required the use of visualization tools such as scatter plots and dendrograms to better understand the cluster structures.



## Repository Contents

This repository contains the following files:

- **Wine_Clustering_Lab.ipynb** – Jupyter Notebook containing the implementation of clustering algorithms, visualizations, and analysis.
- **README.md** – Documentation describing the purpose of the lab, insights gained, and challenges encountered.



## Conclusion

This lab provided practical experience with clustering techniques and demonstrated how different algorithms behave when applied to the same dataset. Hierarchical clustering provided a clear hierarchical structure through the dendrogram, while DBSCAN offered flexibility in detecting dense regions and identifying noise points. Both approaches provided valuable insights into the structure of the Wine dataset.