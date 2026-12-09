#1 Hierarchical clustering ----
1. **Data Exploration & Inspection:** Loaded the dataset and checked data types, summary statistics, and null values (200 complete records)[cite: 1].
2. **Feature Selection & Scaling:** Selected `age` and `discovery_ratio` as primary clustering features and standardized them using `StandardScaler` to ensure equal weight during distance calculations[cite: 1].
3. **Hierarchical Clustering:** 
   * Computed linkage matrices using **Ward's method** (`method="ward"`)[cite: 1].
   * Visualized cluster hierarchies with a **Dendrogram** and determined the optimal cutoff threshold (`y=12`), yielding **3 distinct clusters**[cite: 1].
   * Applied `AgglomerativeClustering(n_clusters=3, linkage="ward")`[cite: 1].
4. **Model Comparison (K-Means vs. Hierarchical):**
   * Trained a **K-Means** model (`n_clusters=3`) on the same scaled feature space[cite: 1].
   * Evaluated both models side-by-side using **Silhouette Scores** and scatter plots[cite: 1].
   * Generated a cross-tabulation (`pd.crosstab`) to compare cluster label assignments between Hierarchical and K-Means clustering[cite: 1].
--------
----------
--------------

#2 project

1. **Data Inspection:** Loaded `customer_segmentation.csv` and verified structure, data types, and completeness (100 non-null records across 3 columns).
2. **Transaction Formatting:** Transformed row-wise customer attributes (`Age`, `Annual_Income_Lakh`, `Spending_Score`) into comma-separated string items and converted them into a list of transaction lists required by `apyori`.
3. **Association Rule Mining:**
   * Executed the **Apriori algorithm** with the following hyperparameters:
     * `min_support = 0.003`
     * `min_confidence = 0.01`
     * `min_lift = 3`
     * `min_length = 2`, `max_length = 2`
   * Generated **801 association rules**.
4. **Rule Extraction & Ranking:**
   * Built a custom `inspect()` helper function to unpack `RelationRecord` objects into a structured `pandas` DataFrame (`Left Hand Side`, `Right Hand Side`, `Support`, `Confidence`, `Lift`).
   * Ranked and displayed the top 10 rules sorted by **Support**.
