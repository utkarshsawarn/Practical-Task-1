Student Performance EDA

This is my assignment on exploratory data analysis of student performance. I completed the practical in Google Colab using Python. The notebook was. Run inside Colab and I used it to examine how students score and what factors influence their final grade.

About the data

The dataset contains 75 students. Because I did not have a file, I created sample data directly inside the notebook, so the notebook runs without any uploads. The columns are: gender, study_hours, attendance, previous_score, math_score, reading_score, final_grade.

I inserted a few values deliberately so I could test outlier detection. If you want to use data, replace the data creation cell with pd.read_csv("your_file.csv").

What I did

I found the median, standard deviation, variance and skew of each column. I plotted histograms and box plots to see how grades are distributed. I created a correlation heatmap and scatter plots to explore relationships between columns. I identified outliers using the IQR rule. Examined their effect on the results.

What I found

Most scores are close to a bell shape. The final grade distribution leans slightly to the left because a few students achieved low scores. Math and reading scores show the association with final grade. Study hours follow and attendance shows the association.

There were two outliers in grade, one in study hours, one in attendance and four in reading score. Outliers had impact on the average grade, but they reduced the correlation between study hours and final grade. The correlation changed from 0.43 to 0.52 after removing those outliers.

Outliers should not be removed without verification. A typing error can be corrected,. A real student with an exceptionally high or low score should remain. With 75 students, the correlations are less stable, so the results should not be treated as final.

Output screenshots

All the plots displayed below were captured from my Google Colab session.

Histograms Box plots Correlation heatmap Scatter plots

How to run it

Open Google Colab, go to File and then Upload notebook and select StudentPerformanceGoogleColab.ipynb. Click Runtime. Then Run all.

Files

colab_*.png screenshots of the plots from Colab StudentPerformanceGoogleColab.ipynb the notebook with code and plots studentperformance.py the same analysis as a normal Python script studentperformance.csv the dataset

Libraries

pandas, numpy, matplotlib and seaborn

Author

Utkarsh Sawarn # Practical-Task-1
