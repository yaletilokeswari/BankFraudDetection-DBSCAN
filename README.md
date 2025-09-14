# BankFraudDetection-DBSCAN
<img src="https://i.postimg.cc/VL17FcP8/Bank.jpg" width="800" height="600"><br>
This project applies DBSCAN (Density-Based Spatial Clustering of Applications with Noise) to detect fraudulent bank transactions. DBSCAN is an unsupervised clustering algorithm that groups similar transactions together and labels unusual ones as outliers (noise), which can potentially indicate fraud.

Fraud detection in the banking sector is a critical challenge due to the rapid increase in digital transactions. Traditional rule-based systems often fail to detect new and evolving fraud patterns, making unsupervised machine learning algorithms highly effective in identifying suspicious activities.
In this project, we leverage DBSCAN (Density-Based Spatial Clustering of Applications with Noise), an unsupervised clustering algorithm, to detect fraudulent bank transactions. DBSCAN identifies clusters of normal transactions and marks anomalies (outliers) as potential frauds.
Advantages of DBSCAN
Can find clusters of arbitrary shape (not just circular clusters).
Effectively handles noise/outliers (critical for fraud detection).
No need to specify the number of clusters beforehand.
Detects dense regions of transactions, separating them from isolated anomalies.