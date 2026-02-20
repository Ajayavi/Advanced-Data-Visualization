Statistical Plot Interpretation

Statistical and Visual Analysis of Student Academic Performance Using R

Program Overview
This Program performs statistical analysis and visualization on the Student Performance (Mathematics) dataset from the UCI Machine Learning Repository.

The objective is to analyze how academic, behavioral, and demographic factors influence students’ final grade (G3) using statistical methods and graphical interpretation.

Dataset Information

Dataset Name: Student Performance Dataset (Mathematics)
Source: UCI Machine Learning Repository
File Used: student-mat.csv

The dataset contains academic attributes such as:

G1 (First Period Grade)

G2 (Second Period Grade)

G3 (Final Grade)

Study Time

Absences

Failures

Tasks Performed

Multivariate Visualization

Selected numerical variables including G1, G2, G3, studytime, absences, failures

Created scatter plot matrix (pairs plot)

Observed relationships between predictors and final grade

Correlation Analysis

Computed correlation matrix

Visualized using heatmap

Identified strongest positive and negative correlations with G3

Regression Analysis

Built multiple linear regression model:
G3 ~ G1 + G2 + studytime + absences + failures

Interpreted regression coefficients

Evaluated R-squared value

Plotted:

Actual vs Predicted values

Residual plot

ANOVA Analysis

Performed one-way ANOVA using studytime as grouping variable

Created boxplot to visualize differences

Interpreted statistical significance

Tools and Libraries Used:

R Programming

ggplot2

corrplot

dplyr

Conclusion

The analysis demonstrates that previous academic performance (G1 and G2) plays a dominant role in predicting final grades. While behavioral factors such as absences and failures influence performance, study time alone does not significantly differentiate student outcomes.