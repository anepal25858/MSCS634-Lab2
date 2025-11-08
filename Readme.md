Lab Summary

Purpose:
The purpose of this lab was to apply and compare two classification algorithms, K-Nearest Neighbors (KNN) and Radius Neighbors (RNN) on the Wine dataset. The goal was to understand how parameter tuning (number of neighbors for KNN and radius for RNN) impacts model performance and accuracy.

Key Insights:
The results showed that KNN achieved strong and consistent accuracy with moderate k values (e.g., between 5 and 11), while very small or large values caused slight performance fluctuations. RNN’s performance varied more significantly with different radius values, showing that it is more sensitive to parameter selection. Overall, KNN demonstrated more stable results on this dataset.

Challenges and Decisions:
One challenge was selecting appropriate parameter ranges for both algorithms, as extreme values led to underfitting or overfitting. Standardizing the data was an important decision that improved the model’s accuracy and fairness in comparison. Additionally, tuning RNN’s radius required experimentation since it depends on data density.

