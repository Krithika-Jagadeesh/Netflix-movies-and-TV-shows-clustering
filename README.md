# Netflix-movies-and-TV-shows-clustering

📝 Project Overview:

This project applies unsupervised machine learning techniques to cluster Netflix movies and TV shows based on features such as genre, rating, duration, and release year. The goal is to uncover hidden patterns and group similar content to enhance recommendation systems, identify niche categories, and support strategic decisions in entertainment analytics.

🎯 Objectives:

•	Discover content clusters using K-Means, Hierarchical, and DBSCAN algorithms.
•	Enable personalized recommendations based on content similarity.
•	Visualize genre and rating distributions across clusters.
•	Provide actionable insights for content strategy and production planning.

🧠 Skills Demonstrated:

•	Data Cleaning and Preprocessing
•	Feature Engineering (including NLP-based genre extraction)
•	Dimensionality Reduction (PCA, t-SNE)
•	Clustering Algorithms (K-Means, Hierarchical, DBSCAN)
•	Model Evaluation (Silhouette Score, Davies-Bouldin Index, Inertia)
•	Data Visualization (Matplotlib, Seaborn)
•	Python Programming (Pandas, NumPy, Scikit-Learn)

🧪 Methodology:

1. Data Exploration & Cleaning:
   
•	Inspected 7787 entries with 12 metadata columns.
•	Handled missing values in director, cast, and country.
•	Removed duplicates and standardized formats.

2. Feature Engineering:

•	Created content_age from release_year.
•	Extracted genre counts and encoded categorical variables.
•	Applied TF-IDF vectorization on listed_in and description.

3. Clustering Techniques:
   
•	K-Means: Optimal clusters selected via Elbow Method and Silhouette Score.
•	Hierarchical Clustering: Used dendrograms and linkage criteria for structure.
•	DBSCAN: Identified noise and dense regions for anomaly detection.

4. Dimensionality Reduction:
   
•	Applied PCA for 2D visualization of clusters.

5. Evaluation Metrics:
   
•	Silhouette Score: Assessed cluster cohesion.
•	Davies-Bouldin Index: Measured separation between clusters.
•	Inertia: Evaluated compactness in K-Means.

📈 Results & Insights:

•	Successfully grouped content into meaningful clusters based on genre and rating.
•	Identified dominant genres and content types within each cluster.
•	Visualizations revealed trends in content duration, age, and popularity.
•	Provided a foundation for personalized recommendations and content strategy.

📦 Deliverables:

•	Python notebook with modular clustering code.
•	Cleaned and transformed dataset.
•	Visualizations of cluster distributions and feature correlations.
•	Final report documenting methodology, results, and business implications.

🔗 Tools & Technologies:

•	Python, Pandas, NumPy, Scikit-Learn
•	Matplotlib, Seaborn
•	Unsupervised ML, NLP, Clustering
•	Visualizations revealed trends in content duration, age, and popularity.
•	Provided a foundation for personalized recommendations and content strategy.


