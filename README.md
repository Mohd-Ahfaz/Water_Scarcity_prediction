# Water Scarcity Prediction Using Machine Learning

## About the Project

Water scarcity is one of the major environmental challenges affecting countries around the world. This project uses Machine Learning techniques to analyze water-related parameters and predict water scarcity levels.

The project classifies water scarcity into three categories (Low, Moderate, and High) using environmental and water consumption factors. It also explores groundwater depletion prediction using regression algorithms.

## Objectives

- Analyze important factors contributing to water scarcity.
- Predict water scarcity levels using Machine Learning classification algorithms.
- Explore groundwater depletion prediction using regression models.
- Compare the performance of different ML algorithms.
- Visualize and evaluate model performance.

## Dataset

The project uses a dataset containing 500 records with the following parameters:

- Country
- Year
- Total Water Consumption
- Per Capita Water Use
- Agricultural Water Use
- Industrial Water Use
- Household Water Use
- Rainfall
- Groundwater Depletion
- Water Scarcity Level

## Machine Learning Algorithms

### Classification

The following algorithms are implemented:

- Decision Tree Classifier
- Bagging Classifier
- AdaBoost Classifier

The models classify water scarcity into three categories:

- Low
- Moderate
- High

### Regression

Regression models are explored to estimate groundwater depletion rates.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Model Evaluation

Classification models achieved approximately 99% test accuracy in the current experiment.

Evaluation techniques include:

- Accuracy Score
- Confusion Matrix
- Classification Report
- R² Score for regression models

**Note:** The regression models currently show poor predictive performance and require further improvement. Classification accuracy should also be interpreted carefully because the dataset is relatively small and class distribution is imbalanced.

## Project Structure

```text
Water-Scarcity-Prediction/
│
├── data/
│   └── water_scarcity_dataset.csv
│
├── water_scarcity_prediction.ipynb
│
├── README.md
└── requirements.txt
```

## How to Run

This project was developed using Google Colab.

1. Clone or download this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload `water_scarcity_prediction.ipynb` to Google Colab.
4. Upload the dataset when required by the notebook, or mount Google Drive if the notebook uses it.
5. Install any missing dependencies if required.
6. Run the notebook cells sequentially to reproduce the results.

## Future Improvements

- Improve groundwater depletion prediction.
- Incorporate larger and more reliable datasets.
- Implement time-series forecasting for future water scarcity estimation.
- Add country-wise water scarcity analysis.
- Develop an interactive dashboard for displaying predictions.

## Author

**Mohd Ahfaz**

B.Tech – Computer Science and Engineering  
Specialization: Artificial Intelligence and Data Science