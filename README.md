***Deep Learning-Based Cuffless Blood Pressure Estimation Hybrid CNN–BiLSTM–XGBoost Architecture Using PPG & ECG Signals***

**1. Project Overview**

This project presents a hybrid deep learning framework for cuffless blood pressure (BP) estimation using physiological signals such as Photoplethysmography (PPG) and Electrocardiogram (ECG), with Arterial Blood Pressure (ABP) used as ground truth.

The proposed system integrates:

1. Convolutional Neural Networks (CNN) for spatial feature extraction

2. Bidirectional Long Short-Term Memory (BiLSTM) for temporal modeling

3. XGBoost for boosted regression refinement

The model predicts:

1. Systolic Blood Pressure (SBP)

2. Diastolic Blood Pressure (DBP)

This approach aims to enable continuous, non-invasive, cuffless blood pressure monitoring suitable for wearable healthcare systems.

**2.  Motivation**

Traditional cuff-based BP monitors:

1. Provide only intermittent measurements

2. Are uncomfortable with frequent monitoring

3. Cannot support continuous real-time tracking

Physiological signals like PPG and ECG offer a non-invasive alternative for continuous BP estimation. However, modeling their nonlinear and temporal relationship with BP remains challenging.

This project addresses these challenges using a hybrid deep learning + boosting architecture.

**3. Proposed Architecture**

PPG/ECG Signals → Signal Preprocessing  →  CNN (Spatial Feature Extraction) → BiLSTM (Temporal Dependency Learning) → Deep Feature Vector → XGBoost (Boosted Regression) → SBP & DBP Prediction


1. CNN - Extracts waveform morphology and local features
2. BiLSTM	- Captures forward & backward temporal dependencies
3. XGBoost	- Minimizes residual regression errors

This layered design improves both representation learning and prediction accuracy.

****4. Implemented Models****

The following models were implemented and compared:

      1. CNN
      
      2. LSTM
      
      3. CNN + LSTM
      
      4. CNN + BiLSTM
      
      5. Deep CNN
      
      6. CNN + BiLSTM + XGBoost (Proposed Model)
      
      7. Random Forest
      
      8. Support Vector Regression (SVR)

**5. Dataset Description**
Input Files

⨀ MAT Files

1. Raw PPG waveform

2. Raw ECG signal

3. ABP waveform

⨀ CSV Files

1. Preprocessed feature sets

2. SBP and DBP target values

⨀ Ground Truth

SBP and DBP values are extracted from ABP waveform peaks and used as supervised targets.

⨀ Segmentation

1. Signals segmented into 5-second windows

2. Normalization applied before training

3. Train-test split used for evaluation

**6. Signal Preprocessing**

         • Bandpass filtering

         • Noise removal

         • Baseline correction

         • Min-Max normalization

         • 5-second window segmentation

         • Preprocessing improves convergence stability and model generalization.

7. 📈 Evaluation Metrics

The model performance is evaluated using:

Mean Absolute Error (MAE)

<img width="215" height="69" alt="image" src="https://github.com/user-attachments/assets/17960874-b860-4db1-9383-eae816b32b78" />

Root Mean Square Error (RMSE)

<img width="254" height="78" alt="image" src="https://github.com/user-attachments/assets/f0748443-5959-49f5-a88b-d42fb0542b00" />

R² Score

<img width="163" height="77" alt="image" src="https://github.com/user-attachments/assets/affbb77a-bf43-4ba6-8c55-c53a8bb8daec" />

Pearson Correlation Coefficient

  <img width="152" height="90" alt="image" src="https://github.com/user-attachments/assets/bd2d5383-f9a5-4966-8428-c735a0d379c4" />
  
​
Lower MAE and RMSE indicate better regression performance.

**8. Key Results**

  1. CNN + BiLSTM significantly outperformed standalone CNN and LSTM models

  2. Integration of XGBoost reduced residual prediction errors

  3. Hybrid model achieved:

       • Lowest MAE
        
       • Lowest RMSE
        
       • Highest R²
        
       • Strongest correlation

The boosted architecture demonstrated improved generalization and robustness to moderate signal noise.

Visualization

Matplotlib
