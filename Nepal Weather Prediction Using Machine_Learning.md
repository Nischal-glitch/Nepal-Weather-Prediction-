# **Nepal Weather Prediction Using Machine Learning**



## \->Overview

This project explores historical weather data from 77 districts of Nepal (2020–2025) to predict temperature for the next recorded observation. It was completed as an academic machine learning project.



\->Objective

To preprocess the weather data, build and compare regression models, and evaluate their performance on a chronological test set.



\->Dataset

\- Dataset: Nepal Multi-District Weather Dataset (2020–2025)

\- Source: \[Add the original Kaggle dataset URL]

\- Target: `Temp\_2m\_tomorrow`

\- Note: The target represents the next recorded observation, not necessarily exactly 24 hours later.



\->Models

\- Random Forest Regressor

\- Gradient Boosting Regressor



**->**Results

| Model             | MAE (°C) | RMSE (°C) | R²     | 

\-----------------------------------------------------

| Random Forest     | 0.7065   | 0.9369    | 0.9874 |

| Gradient Boosting | 0.7013   | 0.9356    | 0.9874 |



Gradient Boosting had slightly lower MAE and RMSE on the chronological test set.



**->**Tools

Python, pandas, NumPy, Matplotlib, Seaborn, and scikit-learn.



\->How to Run

1\. Clone or download this repository.

2\. Install the required libraries: `pip install -r requirements.txt`

3\. Open `notebook.ipynb` in Jupyter Notebook or Google Colab.

4\. Download the dataset from the source above and place it in the location specified in the notebook.



**->**Limitations

This is an academic prototype evaluated on a held-out portion of the same dataset. It has not been independently validated or deployed as an operational weather forecasting service.



**->**Author

Nischal Giri



\->References

See the project report for the full references.

