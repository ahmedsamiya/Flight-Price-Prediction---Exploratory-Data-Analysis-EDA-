# Flight-Price-Prediction---Exploratory-Data-Analysis-EDA-
This project performs **Exploratory Data Analysis (EDA)** on the Flight Price dataset to understand the factors affecting flight ticket prices. The analysis includes data cleaning, feature engineering, visualization, and insights that prepare the dataset for machine learning models.
The dataset contains flight booking information such as:

- Airline
- Date of Journey
- Source
- Destination
- Route
- Departure Time
- Arrival Time
- Duration
- Total Stops
- Additional Information
- Price (Target Variable)

---

## 🎯 Objectives

- Understand the structure of the dataset
- Clean missing and inconsistent data
- Perform feature engineering
- Analyze relationships between variables
- Detect outliers
- Visualize important trends
- Prepare data for machine learning

---

## 🛠 Technologies Used

- Python
- Jupyter Notebook

### Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn

---

## 📊 Exploratory Data Analysis

### Data Cleaning

- Checked dataset shape
- Removed duplicate records
- Handled missing values
- Converted date columns into datetime format
- Corrected data types

---

### Feature Engineering

Created new features including:

- Journey Day
- Journey Month
- Departure Hour
- Departure Minute
- Arrival Hour
- Arrival Minute
- Duration (Hours & Minutes)
- Total Stops (Numerical Encoding)

Dropped unnecessary columns after feature extraction.

---

### Univariate Analysis

Performed analysis on:

- Airlines
- Source airports
- Destination airports
- Total Stops
- Ticket Price Distribution
- Journey Month

Visualizations used:

- Count Plot
- Histogram
- Box Plot
- Pie Chart

---

### Bivariate Analysis

Studied relationships between:

- Airline vs Price
- Source vs Price
- Destination vs Price
- Total Stops vs Price
- Journey Month vs Price
- Duration vs Price

Visualizations:

- Box Plot
- Violin Plot
- Scatter Plot
- Bar Plot

---

### Correlation Analysis

- Correlation Matrix
- Heatmap
- Numerical Feature Relationships

---

### Outlier Detection

Detected outliers using:

- Box Plot
- IQR Method

---

## 📈 Key Insights

- Flight prices vary significantly across different airlines.
- Flights with more stops generally cost less than direct flights.
- Journey month influences ticket prices due to seasonal demand.
- Longer flight durations often result in higher ticket prices.
- Departure and arrival times also affect pricing patterns.

---

## 🔄 Data Preprocessing

Performed the following preprocessing steps:

- Missing value handling
- Feature extraction
- Label Encoding
- Duplicate removal
- Data type conversion
- Outlier detection
- Feature selection
