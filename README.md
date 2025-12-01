# Hierarchial_Clustering

### Project Title: Nutritional Value Segmentation using Hierarchical Clustering

This project aims to group different food products into distinct clusters based on their nutritional composition (Protein, Fat, Vitamin C, and Fibre) using Agglomerative Hierarchical Clustering.

-----

### 1. Code Line Descriptions

Here are the explanations for the critical segments of your code.

A. Importing Libraries & Data Loading

```python
import pandas as pd
import numpy as np
from scipy.cluster.hierarchy import dendrogram, linkage, fcluster

df = pd.read_excel("Nutrient_Composition_Dataset.csv.xlsx")
```

Description: This section imports the necessary tools. `pandas` is used for data manipulation, while `scipy.cluster.hierarchy` provides the specific functions needed to build the clustering tree (dendrogram) and calculate distances between data points. The dataset is loaded into a dataframe `df`.

B. Feature Selection

```python
data = df.iloc[:,1:5]
```

Description:This line isolates the specific numerical features required for clustering. It selects columns 1 through 4 (Protein, Fat, Vitamin C, Fibre), excluding the "S.No" (index) and "Product" (name) columns, as clustering algorithms require numerical input.

C. Generating the Linkage Matrix

```python
wardlink = linkage(data, method='ward')
```

Description: This is the core calculation of the model. The `linkage` function calculates the distances between all data points. The `method='ward'` argument specifies that the algorithm should minimize the variance within clusters when merging them (Ward's minimum variance method).

D. Visualizing the Dendrogram

```python
dend = dendrogram(wardlink)
dends = dendrogram(wardlink, truncate_mode='lastp', p=10)
```

  * **Description:** The `dendrogram` function creates a tree-like diagram that visualizes how clusters are merged.
      * The first line plots the full tree, showing every data point.
      * The second line uses `truncate_mode='lastp'`, which simplifies the visualization to show only the last $p=10$ merged clusters, making the chart readable for large datasets.

**E. Forming Clusters**

```python
clusters = fcluster(wardlink, 3, criterion='maxclust')
clusters = fcluster(wardlink, 23, criterion='distance')
```

  * **Description:** The `fcluster` function flattens the dendrogram to assign specific cluster labels to data points.
      * **Criterion 'maxclust':** Forces the algorithm to find a cut in the tree that results in exactly $k=3$ clusters.
      * **Criterion 'distance':** Cuts the tree at a distance threshold of $t=23$. Any clusters formed below this distance are kept separate.

**F. Exporting Results**

```python
df['clusternumber'] = clusters
df.to_excel("Nutrient_Clusters.csv", index=False)
```

  * **Description:** The calculated cluster labels are appended as a new column, `clusternumber`, to the original dataframe so that each food product is identified by its group. Finally, the labeled dataset is saved to an external file.

-----

### 2. Structured Project Description

#### I. Introduction and Objective

The objective of this project is to analyze a dataset of food products and categorize them into meaningful groups based on their nutritional profile. By utilizing unsupervised machine learning—specifically **Hierarchical Clustering**—the project seeks to identify patterns in protein, fat, vitamin C, and fibre content without identifying the groups beforehand.

#### II. Data Preprocessing and Exploration

The project begins by loading the `Nutrient_Composition_Dataset`.

  * **Exploration:** Functions like `df.describe()` are used to understand the statistical distribution (mean, standard deviation, quartiles) of the nutrients.
  * **Feature Selection:** To ensure the model focuses solely on nutritional content, categorical variables (Product Name) and identifiers (Serial Number) are excluded. The subset data consisting of **Protein, Fat, Vitamin C, and Fibre** is prepared for the algorithm.

#### III. Model Implementation (Agglomerative Clustering)

The project employs Agglomerative Hierarchical Clustering. This "bottom-up" approach treats each food item as its own cluster and merges them pair by pair.

  * Linkage Calculation: The project uses **Ward’s Method** to calculate the distance between clusters. This method is chosen because it effectively minimizes the variance within clusters, tending to create compact, even-sized groups.

#### IV. Visualization and Thresholding

To determine the optimal number of clusters, the project generates a **Dendrogram**.

  * The visualization displays the hierarchical relationship between points.
  * A truncated dendrogram (showing the top 10 merges) is used to inspect the structure at a high level.
  * Based on the vertical distances in the dendrogram, a decision is made to "cut" the tree. The code explores cutting the tree to achieve exactly 3 clusters, or cutting it at a specific distance (23).

#### V. Conclusion and Output

The final step involves assigning the cluster labels back to the original dataset.

  * The food items are now tagged with a `clusternumber` (e.g., 1, 2, or 3).
  * This enables the identification of specific groups, such as "High Protein/High Fat" foods versus "High Fibre/High Vitamin" foods.
  * The results are exported to a file named `Nutrient_Clusters.csv` for further analysis or reporting.

-----

**Next Step:** Would you like me to generate Python code to visualize these final clusters using a scatter plot (e.g., Protein vs. Fat colored by cluster) to visually interpret the results?
