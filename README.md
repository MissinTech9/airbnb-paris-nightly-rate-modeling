# airbnb-paris-nightly-rate-modeling

What determines the price of an Airbnb listing in Paris?

That was the question behind this project. As part of the AnalystLab Africa Internship Programme (Week 1, Track C), I explored Airbnb listing data to understand pricing patterns and build a machine learning model that predicts nightly prices.

### What I Did
- Explored and cleaned Airbnb listings and reviews data using Python.
- Checked for missing values, duplicates, and data inconsistencies.
- Focused on Paris listings to maintain currency consistency.
- Built a preprocessing pipeline using Scikit-learn.
- Trained and compared Linear Regression and Random Forest models.

### Model Results

The Random Forest model recorded the best test performance among the models evaluated.

- **MAE:** 49.06
- **RMSE:** 209.51
- **R² Score:** 0.0806

The results showed that listing features alone could not fully explain Airbnb prices. The model also struggled to predict some high-priced listings, highlighting the need for additional features.

### Tools & Technologies
Python | Pandas | NumPy | Scikit-learn | Matplotlib | Seaborn | Jupyter Notebook

### Key Takeaway
This project taught me that building a machine learning model goes beyond achieving good predictions. Understanding the data, identifying its limitations, and interpreting model errors are equally important.

### How to Run
1. Clone this repository.
2. Add `Listings.csv` and `Reviews.csv` to the project folder.
3. Install the required libraries:
   `pip install pandas numpy scikit-learn matplotlib seaborn`
4. Open and run `ANALYISTLAB WEEK1 .ipynb` from top to bottom.

*Note: The dataset contains advertised nightly prices, not actual booking or revenue records. Raw datasets are excluded from this repository.*
