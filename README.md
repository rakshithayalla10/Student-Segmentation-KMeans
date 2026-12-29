# Student Segmentation Using K-Means Clustering

## Project Overview
This project applies Unsupervised Machine Learning using the K-Means clustering algorithm to group students based on their study habits and academic performance.

## Objective
To identify groups of students with similar characteristics without using predefined labels.

## Dataset
- Dataset: `ml_student_scores_v1.csv`
- Records: 400 students
- Features:
  - Study hours per week
  - Attendance percentage
  - Sleep hours
  - Practice tests taken
  - Previous score
  - Final score

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Project Workflow
1. Load and explore the dataset.
2. Handle missing values using median imputation.
3. Scale numerical features using StandardScaler.
4. Test K-Means clustering for k = 2 to 8.
5. Analyze the Elbow Curve and Silhouette Scores.
6. Train the final K-Means model.
7. Assign cluster labels to students.
8. Analyze cluster averages and visualize the groups.
9. Suggest suitable actions for each student segment.

## Algorithm
**K-Means Clustering**

K-Means is an unsupervised learning algorithm that groups data points based on their similarity.

## Evaluation Methods
- Elbow Method
- Silhouette Score

## Key Deliverables
- Elbow curve
- Silhouette score plot
- Cluster assignment results
- Cluster summary table
- Student segmentation visualization
- Recommendations for each group

## Conclusion
This project helped me understand unsupervised machine learning, feature scaling, K-Means clustering and how to interpret discovered groups using real-world-style data.

## Author
**Rakshitha Yalla**

GitHub: [rakshithayalla10](https://github.com/rakshithayalla10)
