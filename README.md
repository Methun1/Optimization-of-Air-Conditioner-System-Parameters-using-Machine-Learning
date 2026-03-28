# 🔧 Optimization of Air Conditioner System Parameters using Machine Learning

## 📌 Introduction

The target of this programming is to find optimized compressor frequency, capillary diameter and length, and refrigerant amount for developing residential air conditioners.  

The dataset contains actual laboratory data for **12K, 18K, and 24K BTU/hr air conditioners**, collected during product development and performance testing.

This project applies machine learning techniques to predict optimal system parameters based on heat exchanger configuration and compressor characteristics.

---

## 🎯 Objective

To build a predictive model that can:

- Take **design parameters** as input  
- Predict:
  - Compressor Frequency  
  - Capillary Diameter  
  - Capillary Length  
  - Refrigerant Charge  

This helps reduce **trial-and-error in lab testing** and speeds up product development.

---

## 📊 Dataset Description

The dataset (`Cooling Development Database.csv`) contains real experimental data from air conditioner performance testing.

### 🔹 Input Features (Independent Variables)

| Feature | Description |
|--------|------------|
| Eva Tube Length | Length of evaporator tube |
| Eva Tube Qty | Number of evaporator tubes |
| Eva Tube Dia | Diameter of evaporator tube |
| Condenser Length | Length of condenser tube |
| Condenser Tube Qty | Number of condenser tubes |
| Condenser Tube Dia | Diameter of condenser tube |
| CC | Compressor displacement |
| RPM | Indoor blower speed |
| Capacity | Cooling capacity |

---

### 🔹 Target Variables (Dependent Variables)

| Feature | Description |
|--------|------------|
| Frequency | Compressor operating frequency |
| Cap Dia | Capillary tube diameter |
| Cap Length | Capillary tube length |
| Ref Charge | Refrigerant charge amount |

---

## ⚙️ Methodology

### 1. Data Preprocessing
- Dataset split into training and testing sets (80/20)
- Feature scaling using **StandardScaler**

---

### 2. Machine Learning Models Used

This project uses an **ensemble learning approach** combining:

- LightGBM
- CatBoost
- Random Forest

Each model is trained separately and final predictions are obtained by averaging outputs.

---

### 3. Model Evaluation

Model performance is evaluated using:

- **R² Score (Coefficient of Determination)**

Final Ensemble R²: ~0.7+

---

## 🔄 Workflow

1. Load dataset  
2. Select features  
3. Split data  
4. Scale features  
5. Train models  
6. Combine predictions  
7. Evaluate performance  

---

## 🔮 Prediction System

The model accepts **one design input** and predicts system parameters.

### 🧾 Input

- Evaporator details  
- Condenser details  
- Compressor specifications  
- Cooling capacity  

### 📤 Output

- Frequency  
- Capillary Diameter  
- Capillary Length  
- Refrigerant Charge  

---

## 📈 Key Advantages

- Reduces lab testing time  
- Minimizes trial-and-error in system design  
- Provides data-driven optimization for HVAC systems  
- Improves design efficiency and decision-making  
- Supports faster product development cycle  
- Scalable for larger and future datasets  
- Combines multiple ML models for better accuracy (ensemble learning)

## ⚠️ Limitations

- Accuracy depends on dataset size
- Limited data → moderate R²
- Model assumes similar operating conditions

## 🚀 Future Improvements

- Hyperparameter tuning
- SHAP explainability
- Optimization-based design suggestion
- Web or GUI interface

## 👨‍💻 Author

### Md. Makfidunnabi
