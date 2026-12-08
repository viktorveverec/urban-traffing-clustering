Spatio-Temporal Analysis of Urban Traffic Patterns Using Clustering Methods

Bachelor's thesis at the University of Zagreb, Faculty of Electrical Engineering and Computing (FER), 2026.

This project groups world cities by the similarity of their traffic patterns, using unsupervised machine learning on real traffic detector data. The cities are compared on how their traffic flow and detector occupancy behave across the day and the week, and the results are validated with two complementary clustering approaches.

**Dataset**

The analysis uses UTD19, a public dataset of urban traffic data published by the Institute for Transport Planning and Systems (IVT) at ETH Zürich.

About 134 million measurements
23,626 traffic detectors
40 cities, recorded between 2008 and 2018

**Methodology**

1. Exploratory analysis and cleaning

- Removed invalid measurements (negative flow, occupancy outside the 0–1 range, NaN and infinite values)
- Dropped the speed and error variables (96.6% and 44.1% missing)
- Excluded cities with more than 15% missing occupancy values, fewer than ten days of measurements, or no weekend data

2. Feature engineering

- Split measurements into four time categories: weekday day, weekday night, weekend day and weekend night
Calculated the mean and standard deviation of flow and occupancy for each category, plus the peak and off-peak hour, for every detector
- Processed the data in chunks to handle the size of the dataset
- Aggregated detector features to the city level, resulting in 18 features per city

3. Clustering

- Scaled features with RobustScaler after outliers caused by sensor errors distorted the results with standard scaling
- Applied K-means, choosing the number of clusters with the elbow method and silhouette analysis
- Iteratively removed cities whose values were driven by faulty measurements rather than real traffic behaviour, leaving a final set of 17 cities

4. Validation

- Projected the 18-dimensional feature space into 2D with UMAP to visually confirm the clusters
- Ran HDBSCAN on the UMAP coordinates as an independent, density-based check of the K-means results
- Compared clusters using heatmaps of the scaled features

**Results**

K-means with K = 3 gave the best balance between cluster quality and interpretability:

Cluster	Cities;	Traffic profile
1.	Bremen, Essen, Santander, Strasbourg, Taipei, Tokyo, Toulouse, Wolfsburg;	Average flow, low occupancy: free-flowing traffic without heavy congestion
2.	Augsburg, Darmstadt, Hamburg, Speyer, Torino, Toronto;	Low flow, high occupancy: dense, slow-moving traffic
3.	Cagliari, Marseille, Paris;	High and variable flow that stays high at weekends

HDBSCAN closely matched these results. It reproduced cluster 3 exactly and cluster 2 almost entirely, while splitting cluster 1 into smaller groups and marking two cities as noise.

Key finding: the clusters are not explained by geography or city size. Cities group by how their traffic networks actually behave over the day and the week.

**Limitations**
- Only 17 cities remained after cleaning, so the results are sensitive to individual cities and don't support broad generalisations
- Data quality issues, such as invalid values and short measurement periods, required excluding several cities
- City-level aggregation summarises the whole city with one profile and ignores differences between areas within a city

**Tech stack**

Python, Jupyter Notebook, pandas, scikit-learn, UMAP, HDBSCAN, Matplotlib

Repository structure
├── notebook.ipynb            # Full analysis: cleaning, features, clustering, visualisation
├── thesis_summary_en.pdf     # English summary of the thesis
└── README.md

Author: Viktor Veverec 
Mentor: doc. dr. sc. Nikolina Frid
