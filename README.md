# Final Year Project – Predictive Maintenance (Railway APU)

## 1. Overview
This repository contains the complete workflow for my MSc Data Science final year project on predictive maintenance using the MetroPT dataset.  
The project integrates:


- **Do take note, due to the large dataset, this code run through Google COLAB, and make use of GPU
- **Experimentation** with multiple machine learning and deep learning models.  
- **Result selection** where the best-performing models are identified.  
- **Dashboard implementation** for visualizing sensor data, anomaly detection, and Remaining Useful Life (RUL) predictions.

---

## 2. Repository Structure

```
Final_Year_Project/
│
├── Experiment/  
│   └── Final_Year_2025_Experiment_final_version.ipynb  
│   - Contains experiments with multiple models:
│       • Isolation Forest (IF)  
│       • Autoencoders (AE / LSTM-AE)  
│       • Gradient Boosting (XGBoost, GBM)  
│       • BiLSTM for RUL prediction  
│   - Includes feature engineering, preprocessing, and hyperparameter tuning.
│
├── Results/  
│   └── Final_Year_2025_Result.ipynb  
│   - Summarizes results from experiments.  
│   - Highlights best models:
│       • IF for anomaly detection  
│       • BiLSTM for RUL prediction (best performance vs XGBoost)  
│   - Includes preprocessing steps for the dashboard (e.g., RUL alignment, persistence rules).
│
├── Dashboard/  
│   └── FYP_Dashboard_Code.ipynb  
│   - Streamlit-based interactive dashboard.  
│   - Integrates:
│       • Live anomaly monitoring with a 6/60 persistence rule.  
│       • Drill-down into failure windows.  
│       • RUL triggered only when IF anomaly is confirmed.  
│   - Visualization of APU sensors (DV_pressure, Motor_current, Oil_temperature, TP2, TP3, etc.).  
│
└── README.md  ← (this file)
```

---

## 3. Usage

1. **Experiments**  
   Run `Final_Year_2025_Experiment_final_version.ipynb` to reproduce training and evaluation of models.  

2. **Results**  
   Use `Final_Year_2025_Result.ipynb` to view comparisons, metrics, and preprocessed outputs for dashboard integration.  

3. **Dashboard**  
   Run `FYP_Dashboard_Code.ipynb` with Streamlit to launch the interactive monitoring and RUL dashboard.  
   ```bash
   streamlit run FYP_Dashboard_Code.ipynb
   ```

---

## 4. Exported Folders for Submission
You should prepare the following folders and zip them:

- **Experiment/** → contains experiment notebook.  
- **Results/** → contains results notebook.  
- **Dashboard/** → contains dashboard notebook.  
- **README.md** → this documentation file.  

Optional (if included in project):  
- **data/** → sample CSVs or processed datasets for demonstration.  
- **models/** → saved `.pkl` or `.h5` files of best-performing models (IF, BiLSTM).  
- **figures/** → plots/diagrams exported from notebooks (if any).  

---

✅ With this structure zipped, assessors can clearly navigate from **experiments → results → dashboard**.
