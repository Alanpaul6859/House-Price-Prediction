
# 🏠 House Price Prediction using Machine Learning

## 📌 Project Overview
This project builds a machine learning model to **predict house prices** based on features such as:
- Area
- Number of Bedrooms
- Location

The goal is to demonstrate the **complete ML workflow** including data exploration, preprocessing, model training, evaluation, and visualization.

---

## 🚀 Project Workflow

### 1️⃣ Data Understanding
- Load dataset
- Inspect structure
- Check missing values
- Visualize feature relationships

### 2️⃣ Data Preparation
- Handle missing values
- Encode categorical variables
- Feature selection
- Train-test split

### 3️⃣ Model Building
- Linear Regression (baseline)
- Polynomial Regression
- Decision Tree Regressor
- Random Forest Regressor

### 4️⃣ Model Evaluation
We evaluate models using:

- **MAE (Mean Absolute Error)**
- **MSE (Mean Squared Error)**
- **R² Score (Coefficient of Determination)**

### 5️⃣ Visualization
- Predicted vs Actual price comparison
- Feature importance visualization

---

## 🛠️ Technologies Used

| Tool | Purpose |
|-----|------|
Python | Programming Language |
Pandas | Data manipulation |
NumPy | Numerical operations |
Scikit-learn | Machine learning |
Matplotlib | Visualization |
Seaborn | Data visualization |
Jupyter Notebook | Development environment |

---

## 📂 Project Structure

```
house-price-prediction/
│
├── house_price_prediction.ipynb
├── house_data.csv
├── model_evaluation_report.md
├── requirements.txt
├── predictions_vs_actual.png
└── README.md
```

---

## 📊 Sample Output

```
HOUSE PRICE PREDICTION MODEL

MAE: $45,200
MSE: 3.2e9
R² Score: 0.78

Important Features:
- Area
- Location
- Bedrooms
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/house-price-prediction.git
cd house-price-prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook
```

---

## 📈 Future Improvements

- Add more features (age of house, bathrooms, amenities)
- Hyperparameter tuning
- Deploy model using Flask / FastAPI
- Build interactive dashboard

---

## 👨‍💻 Author
Machine Learning Project for practice and portfolio development.
