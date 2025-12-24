# Red Wine Quality Prediction 

## 📌 Project Overview
What makes a wine "Good"? Is it the alcohol content, the acidity, or the sugar level? 
This project uses **Machine Learning** to classify red wines into "Good" (High Quality) and "Average" categories based on their physicochemical properties.

The dataset contains 1,599 red wine samples. By using **Random Forest Classifier**, we achieved a high accuracy in identifying premium wines.

## 📂 Dataset
- **Source:** Kaggle / UCI Machine Learning Repository (Red Wine Quality Dataset)
- **Features:** 11 physicochemical inputs (Fixed Acidity, Volatile Acidity, Citric Acid, Residual Sugar, Chlorides, Sulfur Dioxide levels, Density, pH, Sulphates, Alcohol).
- **Target:** `quality` (Score between 0-10).

## ⚙️ Methodology

### 1. Exploratory Data Analysis (EDA)
- Analyzed the correlation between chemical properties and quality.
- **Key Insight:** Higher alcohol and sulphate levels are strongly correlated with higher quality ratings, while volatile acidity has a negative impact.

### 2. Data Preprocessing & Strategy Change 🔄
Initially, the dataset had quality scores ranging from 3 to 8.
- **Problem:** The classes were highly imbalanced (very few 3s or 8s), leading to poor multi-class classification performance (~66%).
- **Solution:** Converted the problem into **Binary Classification**.
  - **1 (Good):** Score >= 7
  - **0 (Average):** Score < 7

### 3. Model Training
We compared two models:
- **Logistic Regression:** ~87% Accuracy
- **Random Forest Classifier:** **~91% Accuracy** 🏆

## 📊 Key Findings (Feature Importance)
The Random Forest model revealed the most critical factors for wine quality:
1.  **Alcohol:** The most dominant factor.
2.  **Sulphates:** Contributes significantly to preservation and flavor.
3.  **Volatile Acidity:** High levels correlate with lower quality (spoilage).

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/MehmethanUral/wine_quality_prediction.git](https://github.com/MehmethanUral/wine_quality_prediction.git)

2. Install dependencies:

    '''bash
    pip install -r requirements.txt

3. Run the Jupyter Notebook:

    '''bash
    jupyter notebook wine_quality_predict.ipynb
    
👤 Author

Mehmethan Ural

GitHub: https://github.com/MehmethanUral

LinkedIn: https://www.linkedin.com/in/mehmethan-ural-8b4529295/