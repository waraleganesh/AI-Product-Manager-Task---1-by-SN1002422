# AI-Product-Manager-Task---1-by-SN1002422

Student Performance Predictor Using Machine Learning

This project builds a beginner machine-learning model that estimates a student's final grade (scale 0–20) from study-related information such as study time, past failures, absences and support. It uses the UCI Student Performance dataset (395 students) and compares a mean baseline, Linear Regression and a Decision Tree.

The honest result is that study-related inputs alone are weak predictors. The best model, the Decision Tree, reached an MAE of 3.42 grade points and an R² of 0.127, and Linear Regression did not beat the baseline. Earlier grades (G1 and G2) carry most of the predictive signal. The model also tends to pull predictions toward the average.

From a product view, the project proposes an advisor review screen that shows a grade range, the main inputs and a suggested human follow-up. It is meant as decision support only, not for decisions about promotion, admission, scholarships or discipline.

Tools: Python, Pandas, Scikit-learn, Matplotlib, Seaborn, Jupyter
