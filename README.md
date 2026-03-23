# Medical Cost Prediction with Machine Learning

Machine Learning project to predict individual medical costs using regression techniques.

## 📋 Project Description

This project implements and compares two regression models to predict medical costs (`charges`) based on demographic and lifestyle characteristics of patients. The objective is to identify the main factors that influence health costs and develop an accurate predictive model.

## 🎯 Objectives

- Explore and analyze medical cost data
- Identify determining factors in health costs
- Implement and compare regression models
- Evaluate model performance using appropriate metrics

## 📊 Dataset

The dataset contains **1,338 records** with the following variables:

### Independent Variables (Features)
- **age**: Beneficiary's age
- **sex**: Beneficiary's gender (female/male)
- **bmi**: Body Mass Index
- **children**: Number of children/dependents covered by insurance
- **smoker**: Smoking status (yes/no)
- **region**: Residential region in the US (northeast, northwest, southeast, southwest)

### Dependent Variable (Target)
- **charges**: Individual medical costs billed by health insurance

## 🔧 Technologies Used

- **Python 3.x**
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numeric computing
- **Matplotlib & Seaborn**: Data visualization
- **Scikit-learn**: Machine learning modeling and evaluation

## 📁 Project Structure

```
Machine_Learning - project_2/
│
├── data/
│   └── custo_medico.csv          # Original dataset
│
├── project_2_medical_cost.ipynb  # Main notebook with complete analysis
└── README.md                      # This file
```

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd "Machine_Learning - project_2"
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy seaborn matplotlib scikit-learn
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook project_2_medical_cost.ipynb
   ```

## 📈 Methodology

### 1. Initial Exploration
- Data loading and inspection
- Identification of numeric and categorical variables
- Descriptive statistics analysis

### 2. Exploratory Analysis (EDA)
- Visualization of relationship between age and costs
- Analysis of BMI influence on costs
- Cost comparison between smokers and non-smokers
- Pattern and correlation identification

### 3. Preprocessing
- **Encoding**: Transformation of categorical variables using One-Hot Encoding
- **Data split**: 80% train / 20% test
- **Standardization**: Normalization of numeric variables (age, bmi, children)

### 4. Modeling
Two models were implemented and compared:

#### 4.1 Linear Regression
- Baseline model to establish minimum performance
- Assumes linear relationships between features and target

#### 4.2 Random Forest Regressor
- Ensemble model based on decision trees
- Capable of capturing non-linear relationships

### 5. Evaluation
Metrics used:
- **MAE** (Mean Absolute Error): Mean absolute error
- **RMSE** (Root Mean Squared Error): Root mean squared error
- **R²** (Coefficient of Determination): Proportion of explained variance

## 📊 Results

| Model              | MAE      | RMSE     | R²     |
|---------------------|----------|----------|--------|
| Linear Regression   | 4181.19  | 5796.28  | 0.7836 |
| **Random Forest**   | **2543.98** | **4567.78** | **0.8656** |

### Main Findings

1. **Smoking is the most determining factor**: Smokers have significantly higher medical costs
2. **Age influences positively**: Costs tend to increase with age, especially for smokers
3. **BMI has moderate impact**: Body mass index shows correlation with costs
4. **Random Forest outperforms Linear Regression**: The ensemble model better captured non-linear relationships, explaining 86.5% of cost variance

### Feature Importance (Random Forest)
The model identified the following features as most important (in descending order):
1. Smoker
2. Age
3. BMI
4. Children (Number of children)
5. Other regional and gender variables

## ⚠️ Limitations

- **Dataset size**: Relatively small set (1,338 records) may limit generalization
- **Limited features**: Does not consider factors like family history, pre-existing conditions, or other lifestyle habits
- **Geographic granularity**: The `region` variable is very broad and does not capture local cost differences
- **Temporal data**: No information about when costs were incurred (medical inflation)

## 🔮 Future Improvements

- [ ] Include more clinical features (blood pressure, cholesterol, blood glucose)
- [ ] Add lifestyle data (exercise, diet, alcohol consumption)
- [ ] Implement feature engineering techniques
- [ ] Test other algorithms (XGBoost, LightGBM, Neural Networks)
- [ ] Perform hyperparameter tuning with GridSearch/RandomSearch
- [ ] Implement cross-validation for more robust evaluation
- [ ] Create an API to serve the model in production

## 👨‍💻 Author

Project developed by Lucas for study and learning purposes.

## 📄 License

This project is open source and available for educational purposes.

---

**Note**: This project was developed for educational purposes and should not be used for real medical or insurance decisions.
