# 🏠 Saudi Real Estate Price Prediction  
Machine Learning Regression Model using Real Estate Transactions Data (البورصة العقارية السعودية)

## 📌 Overview  
This project builds a machine learning model to predict real estate transaction prices in Saudi Arabia using a dataset sourced from the real-estate registry (البورصة العقارية).  

The workflow includes:
- Data cleaning  
- Feature preprocessing  
- One-hot encoding for Arabic categorical values  
- Splitting the dataset into training/testing  
- Training two models (Random Forest & Linear Regression)  
- Evaluating accuracy using MAE, RMSE, and R²  
- Saving the best model using `joblib`

---

## 📂 Dataset  
**File:** `Transactions sale for real estate CSV.csv`

### Sample Columns:
- المنطقة  
- المدينة  
- المدينة / الحي  
- تاريخ الصفقة ميلادي  
- تصنيف العقار  
- عدد العقارات  
- السعر  
- المساحة  

### Dropped Columns:
- `تاريخ الصفقة هجري`  
- `الرقم المرجعي للصفقة`

### Sample Size  
To speed up experimentation, the dataset is randomly sampled to **5,000 rows**:

```python
df = df.sample(5000, random_state=42)
