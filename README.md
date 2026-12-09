# CSCN8000 Assignment 3

**Artificial Intelligence Algorithms and Mathematics**  
**Senay Teweldebrhan**

[Open the completed notebook](Senay_Teweldebrhan_CSCN8000_Assignment_3_Final.ipynb)

## Run the notebook

1. Put `heart.csv` and `apriori_dataset.csv` beside the notebook or in a `Resources/` folder beside it. If the notebook is in a repository's `notebooks/` folder, it also checks `../data/`.
2. Install the Python dependencies and launch JupyterLab from the notebook's folder.

   ```bash
   python -m pip install jupyterlab numpy pandas matplotlib scipy "scikit-learn>=1.2"
   python -m jupyterlab
   ```

3. Open the notebook, select the Python 3 kernel, and run all cells from top to bottom. The notebook includes saved tables and plots for review.

## Assignment overview

| Question | Dataset | Work completed |
| --- | --- | --- |
| 1 | [Heart Failure Prediction](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction) (`heart.csv`) | Checked missing values and duplicates, flagged outliers using the interquartile range, and plotted numeric predictors before and after removal. |
| 2 | `heart.csv` | Converted five categorical predictors into 14 one-hot indicators. |
| 3 | `heart.csv` | Compared standalone and bagged logistic regression and random forest on the same five stratified folds using `cross_val_score()`. Outlier thresholds and preprocessing were learned from each training fold. |
| 4 | `apriori_dataset.csv` | Mined association rules from 2,000 transactions and ranked the top 10 by lift. The output includes antecedent, consequent, support, confidence, and lift. |
| 5 | Iris, bundled with scikit-learn | Standardized petal length and width, used the elbow plot to choose three K-means clusters, and plotted their centroids. |
| 6 | Iris, bundled with scikit-learn | Plotted a Ward dendrogram, formed agglomerative clusters, and compared cluster assignments and silhouette scores with K-means. |

## Results

### Heart disease classification

The full-dataset outlier analysis removed 64 of 918 rows. For model evaluation, removal was performed separately within each training fold and every validation row was scored.

| Model | Mean five-fold accuracy |
| --- | ---: |
| Logistic regression | 86.0590% |
| Bagged logistic regression | 85.8411% |
| Random forest | 86.3810% |
| Bagged random forest | **86.3822%** |

Bagged random forest had the highest mean by **0.0012 percentage points**, and both forests made the same total number of correct validation predictions.

### Apriori association rules

With minimum support of **2%** and minimum confidence of **20%**, 526 rules qualified. Avocado → yams ranked first with **4.90% support**, **27.15% confidence**, and **1.475 lift**. The reverse rule had the same lift and **26.63% confidence**.

### Iris clustering

Both methods grouped all 50 setosa flowers together. At three clusters, K-means separated versicolor and virginica more clearly in the species comparison tables.

| Number of clusters | K-means silhouette | Ward silhouette |
| --- | ---: | ---: |
| 2 | 0.743 | 0.743 |
| 3 | 0.674 | 0.610 |

The two-cluster solution gave stronger overall separation. The three-cluster solution showed a finer split within the combined versicolor and virginica group.
