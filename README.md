Task 8: Clustering with K-Means
This repository contains the solution for Task 8 of the AI & ML Internship, which focuses on implementing and evaluating K-Means Clustering, a fundamental unsupervised learning algorithm.

🎯 Objective
The primary goal was to perform 

unsupervised learning using the K-Means algorithm, focusing on techniques for selecting the optimal number of clusters and evaluating the resulting clustering quality.


🛠️ Tools and Libraries
The project utilizes the following tools and Python libraries:

Scikit-learn (sklearn): For the KMeans algorithm, data scaling, dimensionality reduction (PCA), and evaluation metrics (silhouette_score).

Pandas: For loading and manipulating the dataset.

Matplotlib: For visualizing the Elbow Method and the final color-coded clusters.

📝 Implementation Steps
The solution followed these essential steps for effective clustering:


Dataset Loading and Preparation: Loaded a relevant dataset (e.g., Mall Customer Segmentation Dataset ) from a local file and scaled the features.


Optimal K Determination: Used the Elbow Method to plot the inertia (Within-Cluster Sum of Squares) against the number of clusters (K) and visually determine the optimal K.




Model Fitting: Applied the K-Means algorithm with the chosen optimal K and assigned cluster labels to the data.


Cluster Evaluation: Evaluated the clustering quality using the Silhouette Score, which measures how similar an object is to its own cluster compared to other clusters.



Visualization: Plotted the final clusters, color-coded by their assigned label, often using PCA to reduce high-dimensional data for a 2D view.


🧠 Key Concepts Covered
This task provided hands-on experience with core unsupervised learning concepts:

Clustering / Unsupervised Learning: Understanding how to group unlabeled data based on similarity.


Elbow Method: A technique for choosing the right number of clusters.



Inertia: The sum of squared distances of samples to their closest cluster center.


Silhouette Score: An internal metric used to evaluate the density and separation of clusters.



PCA (Principal Component Analysis): Used optionally to reduce features for effective visualization in 2D.
