
# Student Performance Clustering using K-Means

## Project Overview

This mini-project implements the K-Means Clustering algorithm to identify patterns in student academic performance.

The objective is to group students based on their midterm and final examination marks using unsupervised machine learning.

## Dataset

- **Dataset:** Student Performance and Clustering Dataset
- **Source:** [Kaggle – Student Performance and Clustering Dataset](https://www.kaggle.com/datasets/muhammadkhubaibahmad/student-performance-and-clustering-dataset)
- **Number of records:** 300
- **Number of features:** 16

The dataset contains information about students, including examination scores, attendance, and academic performance.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Methodology

The project follows these steps:

1. **Data Loading and Exploration:** Load the CSV dataset using Pandas and examine its structure.
2. **Data Cleaning:** Remove irrelevant identifiers, empty columns, and constant-value columns.
3. **Feature Selection:** Select `midterm_marks` and `final_marks` for clustering.
4. **Data Visualization:** Create a scatter plot to examine the distribution of student performance.
5. **Feature Scaling:** Apply MinMaxScaler to normalize the selected features.
6. **Elbow Method:** Calculate inertia for values of k ranging from 1 to 10 to determine a suitable number of clusters.
7. **K-Means Clustering:** Train the model using k = 3 and assign students to clusters.
8. **Cluster Visualization:** Visualize the resulting clusters and their centroids.
9. **Model Evaluation:** Calculate the Silhouette Score to evaluate clustering quality.

## Results

The K-Means model identified three clusters representing different academic performance patterns:

- **Cluster 0 – High Performance:** Students with consistently high midterm and final examination scores.
- **Cluster 1 – Improving Performance:** Students with lower midterm scores but higher final examination scores.
- **Cluster 2 – Declining Performance:** Students with higher midterm scores but lower final examination scores.

**Silhouette Score:** 0.4095

## Visualizations

### 1. Elbow Method

![Elbow Method](visualizations/elbow_method.png)

### 2. K-Means Clustering Results

![K-Means Clustering](visualizations/K_Means.png)

## Repository Contents

| File | Description |
|---|---|
| `Student_Performance_KMeans.ipynb` | Complete implementation of the K-Means clustering model |
| `student_dropout_behavior_dataset.csv` | Dataset used for the analysis |

## How to Run

1. Clone or download this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload the notebook and CSV dataset.
4. Run the notebook cells sequentially.
5. Explore the resulting visualizations and clustering results.

## Conclusion

This project demonstrates how unsupervised machine learning can be used to identify patterns in student academic performance. K-Means clustering helps group students with similar examination performance, providing insights into different academic performance patterns.
