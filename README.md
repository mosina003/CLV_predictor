# 🛒 Customer Lifetime Value (CLV) Predictor

This project predicts the **Customer Lifetime Value** (`total_sales`) for customers based on historical grocery purchase data.  
It includes:
- **Data preprocessing pipeline** with scaling and one-hot encoding.
- **Multiple ML model training** (Linear Regression, Random Forest, Gradient Boosting).
- **Hyperparameter tuning** for Gradient Boosting.
- **Engineered features** for improved accuracy.
- **Interactive HTML dashboard** to predict CLV for any customer in the dataset.

---

## 📂 Project Structure
├── cleaned_clv_data.csv # Cleaned raw data
├── engineered_clv_data.csv # Dataset with engineered features
├── model_ready_clv_data.csv # Preprocessed dataset for ML models
├── Grocery_Customer_Churn_Data.csv # Original raw dataset
├── best_clv_model.pkl # Best model from base training
├── best_clv_model_tuned_randomized.pkl # Best tuned model
├── best_clv_model_with_features.pkl # Final model with engineered features
├── clv_preprocessor.pkl # Preprocessing pipeline
├── train_model.ipynb # Notebook for experimentation
├── dashboard.html # Interactive prediction dashboard
├── README.md # Project documentation


---

## ⚙️ How It Works

### 1️⃣ Data Preprocessing
- Identifies categorical & numeric columns.
- Applies **`StandardScaler`** to numeric features.
- Applies **`OneHotEncoder`** to categorical features.
- Saves the fitted preprocessing pipeline as `clv_preprocessor.pkl`.

### 2️⃣ Model Training
- Trains **Linear Regression**, **Random Forest**, and **Gradient Boosting**.
- Selects the best model based on **Test R² score**.
- Saves the best model as `best_clv_model.pkl`.

### 3️⃣ Hyperparameter Tuning
- Uses **RandomizedSearchCV** to tune Gradient Boosting.
- Saves the tuned model as `best_clv_model_tuned_randomized.pkl`.

### 4️⃣ Engineered Features Model
- Adds custom engineered features for better accuracy.
- Trains a final Gradient Boosting model inside a **Pipeline**.
- Saves it as `best_clv_model_with_features.pkl`.

### 5️⃣ Interactive Dashboard
- **`dashboard.html`** loads `engineered_clv_data.csv`.
- Lets you search by **Customer ID** and view predicted CLV instantly.

---

## 🚀 Running the Project in GitHub Codespaces

1. **Start a server**  
   In the terminal:
   ```bash
   python3 -m http.server
