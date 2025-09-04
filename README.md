

## Bangalore House Price Prediction

This project aims to build a machine learning model to predict house prices in Bangalore, India. 🏘️ The model is trained on a dataset of real estate listings and uses features like location, size (BHK), total square feet, and number of bathrooms to estimate the price.

-----

## Features

  - **Data Cleaning and Preprocessing:** Handles missing values, cleans inconsistent data entries (like 'total\_sqft' ranges), and performs feature engineering.
  - **Outlier Removal:** Implements statistical methods to identify and remove outliers based on business logic, such as filtering properties with an unusual price per square foot or an impractical bathroom-to-bedroom ratio.
  - **Feature Engineering:** Creates new features like 'price\_per\_sqft' for better analysis and extracts a numerical 'BHK' value from the 'size' column.
  - **Categorical Data Handling:** Uses one-hot encoding to convert categorical location data into a numerical format for the model.
  - **Model Training:** Utilizes a **Linear Regression** model from Scikit-learn to train on the processed data.
  - **Model Evaluation:** Employs **K-Fold cross-validation** to ensure the model's performance is robust and consistent.
  - **Prediction Function:** Includes a function to predict the price for any given location, square footage, number of bathrooms, and BHK.
  - **Model Export:** Saves the trained model (`BHOUSE_MODEL.pickle`) and column information (`columns.json`) for easy deployment in a web application.

-----

## Dataset

[cite\_start]The project uses the **Bangalore House Price dataset** (`BHP.csv`)[cite: 1], which contains **13,320 rows** and **9 columns** including:

  - `area_type`
  - `availability`
  - `location`
  - `size` (e.g., '2 BHK')
  - `society`
  - `total_sqft`
  - `bath`
  - `balcony`
  - `price` (in Lakhs INR)

-----

## Workflow & Methodology

1.  [cite\_start]**Data Loading and Exploration:** The dataset is loaded into a pandas DataFrame[cite: 1]. [cite\_start]Initial exploration is done to understand the data's shape, columns, and data types[cite: 3, 4, 5].

2.  **Data Cleaning:**

      - [cite\_start]**Handling Missing Values:** Rows with null values are dropped to create a clean dataset of **7,496 rows**[cite: 9, 10, 11].
      - [cite\_start]**Feature Engineering ('BHK'):** A new numerical column 'BHK' is created by extracting the number from the 'size' column (e.g., '2 BHK' becomes 2)[cite: 13].
      - [cite\_start]**Cleaning 'total\_sqft':** The `total_sqft` column is cleaned by converting ranges (e.g., '2100 - 2850') into their average numerical value[cite: 20]. Any non-numeric or invalid entries are handled.

3.  **Outlier Removal:**

      - [cite\_start]A new feature, `priceperft` (price per square foot), is created to help identify outliers[cite: 26].
      - [cite\_start]**Business Logic Outliers:** Properties with a `total_sqft`/`BHK` ratio of less than 250 are considered outliers and removed[cite: 37].
      - [cite\_start]**Statistical Outliers:** A function is created to remove properties with a `priceperft` that is more than one standard deviation away from the mean for each location[cite: 41].
      - [cite\_start]**Bathroom Outliers:** Properties where the number of bathrooms is more than the number of bedrooms + 2 are removed as outliers[cite: 48].

4.  **One-Hot Encoding:**

      - [cite\_start]The categorical `location` feature is converted into numerical data using one-hot encoding (`pd.get_dummies`)[cite: 52].
      - To reduce dimensionality, locations with 10 or fewer data points are grouped into an 'other' category. [cite\_start]This reduces the number of unique locations from **634** to **144**[cite: 28, 32, 33, 34].

5.  **Model Training and Evaluation:**

      - [cite\_start]The data is split into features (X) and the target variable (Y = price)[cite: 55, 57].
      - [cite\_start]The dataset is then split into training and testing sets with a **20% test size**[cite: 58].
      - [cite\_start]A **Linear Regression** model is trained on the training data[cite: 59].
      - [cite\_start]The model's performance is evaluated using the `.score()` method and further validated with **5-fold cross-validation** to ensure stability[cite: 60].

6.  **Model Exporting:**

      - [cite\_start]The trained Linear Regression model is saved as a pickle file (`BHOUSE_MODEL.pickle`)[cite: 63].
      - [cite\_start]The column names are saved in a JSON file (`columns.json`) to be used by the prediction function during deployment[cite: 64].

-----

## Technologies Used

  - **Python**
  - **Pandas:** For data manipulation and analysis.
  - **NumPy:** For numerical operations.
  - **Matplotlib:** For data visualization.
  - **Scikit-learn:** For model training, evaluation, and splitting data.
  - **Pickle:** For saving the trained model.
  - **JSON:** For saving column information.
  - **Jupyter Notebook:** For development and experimentation.

-----

## How to Run the Project

1.  **Prerequisites:**

      - Ensure you have Python 3 installed.
      - Install the required libraries:
        ```bash
        pip install numpy pandas matplotlib scikit-learn jupyter
        ```

2.  **Dataset:**

      - Download the `BHP.csv` file and place it in the same directory as the notebook.

3.  **Execution:**

      - Open and run the Jupyter Notebook (`BHOUSE.ipynb`) from top to bottom.
      - The notebook will perform all preprocessing steps, train the model, and save the necessary files (`BHOUSE_MODEL.pickle` and `columns.json`).
      - You can use the `predictprice()` function in the final cells to get a price prediction.

-----

## Example Prediction

Here's how to predict the price for a 1000 sqft, 3 BHK apartment with 2 bathrooms in Thubarahalli:

```python
predictprice('Thubarahalli', 1000, 2, 3)
```

[cite\_start]**Predicted Price:** Approximately **61.97 Lakhs**[cite: 62].
