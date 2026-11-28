Student Performance EDA

I have completed an assignment on exploratory data analysis of student performance. The entire work was carried out in Google Colab with Python. I used a notebook to examine students scores and discover factors that influence their grade.

About the data

The dataset contains 75 students. Because I did not have a file, I created sample data directly in the notebook, making the script run without any uploads. The columns are:

* gender

* study_hours

* attendance

* previous_score

* math_score

* reading_score

* final_grade

I inserted a strange values intentionally to test outlier detection. To use data, simply replace the data creation cell with `pd.read_csv("your_file.csv")`.

What I did

* I calculated the median, standard deviation, variance and skewness for each column.

* I plotted histograms and box plots to observe how the grades are distributed.

* I produced a correlation heatmap and scatter plots to examine relationships between the columns.

* I identified outliers with the IQR rule. Assessed their impact on the results.

* I created a pass/ label from the final grade, treating 60 or higher as a pass and trained a logistic regression model.

* I evaluated accuracy, precision, recall and F1 score on the test set.

* I added noise to the test data at three levels to observe changes in the metrics.

What I found

Most scores follow a bell‑shaped distribution. The final grade distribution leans slightly to the left due to a very low scores.

Math and reading scores show the correlation with final grade. Study hours follow, while attendance exhibits the correlation.

I identified two outliers in grade, one in study hours, one in attendance and four in reading score.

Outliers had effect on the average grade, yet they reduced the correlation between study hours and final grade. The correlation increased from 0.43 to 0.52 after removing the outliers.

Outliers should not be removed outright without inspection. A typographical error can be corrected,. Genuine extreme scores should remain.

Given the sample size of 75 students, the correlations are less stable and the findings should be considered provisional.

Model results

Test set of 23 students

| Noise level | Accuracy | Precision | Recall | F1 score |

|-------------|----------|-----------|--------|----------|

None | 0.826 | 0.824 | 0.933 | 0.875 |

| 0.25 | 0.806 | 0.805 | 0.928 | 0.862 |

| 0.50 | 0.783 | 0.801 | 0.892 | 0.843 |

| 1.00 | 0.748 | 0.785 | 0.849 | 0.814 |

As the noise level increases, all metrics decline. This demonstrates that data quality is as important as the model itself. Because the test set is small, a single student can influence the numbers significantly.

Output screenshots

All the plots below were taken from my Google Colab run.

* Histograms

* Box plots

* Correlation heatmap

* Scatter plots

Links

* Google Colab: <https://colab.research.google.com/drive/1AoSS_vFfo84HPGOiSIsL6NvMaKyZclJn?usp=sharing>

How to run it

1. Open Google Colab.

2. Go to File → Upload notebook. Pick `Student_PerformanceGoogleColab.ipynb`.

3. Click Runtime → Run all.

Files

* `ColabHistograms ColabBoxplots ColabCorrelation ColabScatter ColabConfusionMatrix ColabNoiseMetrics` – screenshots of the plots from Colab

* `Student_PerformanceGoogleColab.ipynb` – the notebook with code and plots

* `studentPerformance.csv` – the dataset

Libraries

pandas, numpy, matplotlib, seaborn, scikit-learn

Author

Utkarsh Sawarn
