# Predicting Hourly Capital Bikeshare Rentals

Benjamin Valenzuela | CS 430 Machine Learning | Dr. Sayani Sarkar

Research Question: How much does weather information improve predictions of hourly Capital Bikeshare rentals, and when are those predictions least reliable?

## To run my project files

1. Open `Capital_Bikeshare_Final_Project_Reviewed.ipynb` in Google Colab and select a Python 3 runtime.
2. Put `bike_sharing_hour.csv` in the `Colab Notebooks` folder in My Drive, or edit the path in the first code cell to point to your copy. The notebook expects `/content/drive/MyDrive/Colab Notebooks/bike_sharing_hour.csv`.
3. Run all cells from top to bottom and authorize the Google Drive mount when prompted. The notebook uses pandas, NumPy, Matplotlib, seaborn, and scikit-learn.

The outputs include exploratory plots, the model comparison table, random forest feature importance scores, and prediction errors grouped by hour and working-day status. The comparison table reports mean absolute error (MAE) in rentals per hour, root mean squared error (RMSE), and R2.

## AI-use statement

I used Claude code and Colab's gemini code assistant to help develop the Python code and organize the modeling workflow, including preprocessing pipelines, chronological cross-validation, random forest tuning, and comparisons of model errors. Grammarly was also used to check writeup-rubric aligment and revise portions of my writeup for reading clarity. 

