🎓 Student Performance Analytics

A Streamlit web app that estimates a student’s final marks using a trained Machine Learning model.

Live demo: https://student-performance-dr8bznsfvqujtd7goqj7rr.streamlit.app

Features
Predicts estimated final marks
Shows a rule-based category: Excellent (85+), Good (70+), Average (50+), Needs Improvement (below 50)
Gives rule-based study recommendations
Downloads the student report as a CSV file
Inputs

Attendance, study hours, previous marks, assignment score, sleep hours, revision hours, class participation, internet access, extracurricular activities, and stress level.

How the Project Was Built
Data: Used a synthetic student performance dataset, kept as CSV files (raw, cleaned, and advanced versions).
Model building: Worked in Google Colab. A scikit-learn Pipeline with a ColumnTransformer handles preprocessing and prediction together.
Saving the model: Saved it as student_performance_model_v2.pkl, which the app loads with Joblib.
App: Built the input form, results, recommendations, and report download in Streamlit (app.py).
Deployment: Uploaded the files to GitHub and deployed on Streamlit Community Cloud.
Challenges Solved
Missing library: Added requirements.txt.
Model loading error: Matched the scikit-learn version (1.6.1) used in Colab.
Missing columns error: Matched the app’s column names with the model’s feature names.
Tech Stack

Python 3.13, Streamlit, Pandas, NumPy, scikit-learn 1.6.1, Joblib

Main Files
File	Purpose
app.py	Streamlit application
student_performance_model_v2.pkl	Trained model used by the app
requirements.txt	Required libraries
*.csv	Raw, cleaned, and advanced datasets
Run Locally
git clone https://github.com/Njoshi2029/Students_Performance_Analysis.git
cd Students_Performance_Analysis
pip install -r requirements.txt
streamlit run app.py
Note

This is an educational project using a synthetic dataset. Predictions are estimates, not guaranteed academic outcomes.

Author

Shraddha Satish Khare, M.Sc. (Computer Applications)
