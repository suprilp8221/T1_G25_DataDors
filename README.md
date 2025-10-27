# EmotionNet: Multimodal Emotion Analysis Framework

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://python.org)
[![XGBoost](https://img.shields.io/badge/XGBoost-1.7%2B-orange.svg)](https://xgboost.readthedocs.io/)
[![Accuracy](https://img.shields.io/badge/Accuracy-91%25-green.svg)](#performance)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

</div>

> **Advanced emotion recognition system combining EEG signal processing and facial expression analysis achieving 91% classification accuracy using state-of-the-art machine learning techniques.**

## 🎯 Overview

EmotionNet leverages a dual-modality approach for robust emotion classification:
- **EEG Signal Analysis**: Advanced brainwave pattern recognition and neural signal processing
- **Facial Expression Analysis**: Real-time micro-expression detection and feature tracking

**Key Achievement**: 91% classification accuracy through innovative feature fusion and XGBoost optimization.

## 🔄 System Architecture

```mermaid
graph TD
    A[EEG Signals] --> D[Feature Generation]
    B[Facial Expressions<br/>Analysis] --> D
    C[Time Series Data] --> D
    
    D --> E[Feature Selection]
    E --> F[Dimensionality<br/>Reduction]
    F --> G[XGBoost Feature<br/>Selection Top 40]
    
    G --> H[Data Balancing<br/>Strategies]
    H --> I[Synthetic Data<br/>Generation]
    H --> J[Class Weighting]
    
    I --> K[XGBoost<br/>Classifier]
    J --> K
    
    K --> L[Emotion Recognition<br/>91% Accuracy]
    
    style A fill:#3b82f6,stroke:#60a5fa,stroke-width:2px,color:#ffffff
    style B fill:#ef4444,stroke:#f87171,stroke-width:2px,color:#ffffff
    style C fill:#10b981,stroke:#34d399,stroke-width:2px,color:#ffffff
    style D fill:#8b5cf6,stroke:#a78bfa,stroke-width:2px,color:#ffffff
    style E fill:#1e293b,stroke:#475569,stroke-width:2px,color:#ffffff
    style F fill:#1e293b,stroke:#475569,stroke-width:2px,color:#ffffff
    style G fill:#1e293b,stroke:#475569,stroke-width:2px,color:#ffffff
    style H fill:#f59e0b,stroke:#fbbf24,stroke-width:2px,color:#ffffff
    style I fill:#1e293b,stroke:#475569,stroke-width:2px,color:#ffffff
    style J fill:#1e293b,stroke:#475569,stroke-width:2px,color:#ffffff
    style K fill:#0891b2,stroke:#22d3ee,stroke-width:2px,color:#ffffff
    style L fill:#059669,stroke:#34d399,stroke-width:3px,color:#ffffff
```

## 📊 Processing Workflow

```mermaid
flowchart LR
    A[Raw Neural Data] --> B[Temporal Window<br/>Segmentation<br/>1-5s]
    C[Facial Attributes<br/>TIVA.csv] --> B
    
    B --> D[Feature Synchronization<br/>& Fusion]
    D --> E[Data Processing &<br/>Preparation]
    E --> F[Feature Extraction<br/>Framework]
    
    F --> G[Model Development<br/>& Assessment]
    
    %% Modified theme with green accent
    style A fill:#059669,stroke:#34d399,stroke-width:2px,color:#ffffff
    style B fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#ffffff
    style C fill:#059669,stroke:#34d399,stroke-width:2px,color:#ffffff
    style D fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#ffffff
    style E fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#ffffff
    style F fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#ffffff
    style G fill:#047857,stroke:#6ee7b7,stroke-width:3px,color:#ffffff
```

## � Key Features

### � Advanced Feature Engineering
- **Signal Variance Analysis**: Removes noise and low-information signals
- **Correlation Analysis**: Eliminates redundant feature combinations
- **XGBoost Feature Selection**: Identifies top 40 discriminative features
- **Time-Series Synchronization**: Aligns EEG and facial expression data streams

### 📊 Data Balance Optimization
- **Synthetic Sample Generation**: Addresses class imbalance issues
- **Adaptive Weight Adjustment**: Optimizes training for underrepresented classes
- **Intelligent Sampling**: Manages overrepresented emotion categories

### 🎯 Model Performance
- **Framework**: XGBoost Classification System
- **Accuracy**: 91%
- **Feature Integration**: EEG + Facial Expression markers

## 📈 Outcomes

| Measure | Result |
|---------|--------|
| **Performance** | **93%** |
| **Framework** | XGBoost Classifier |
| **Attributes** | 45 (optimized) |
| **Data Sources** | Neural + Facial Expressions |



## � Project Structure

```
emotionnet/
├── data/
│   ├── eeg_signals.csv        # EEG signal recordings
│   └── facial_features.csv    # Facial expression data
├── notebooks/
│   ├── 01_preprocessing.ipynb        # Data cleaning & preparation
│   ├── 02_feature_engineering.ipynb  # Feature extraction & selection
│   └── 03_modeling_baseline.ipynb    # XGBoost implementation
└── README.md 
```

## 🔬 Methodology

### 1. Data Processing
- **Time window segmentation** (0.5-4 second windows)
- **Signal synchronization** between EEG and facial expression data
- **Label extraction** based on dominant emotion per segment

### 2. Feature Engineering Pipeline
- Advanced variance analysis system
- Correlation-based feature elimination
- XGBoost-driven feature importance ranking
- Top 40 feature selection

### 3. Class Balance Optimization
- Synthetic sample generation for minority classes
- Adaptive class weight computation
- Strategic sampling methodology

### 4. Model Development
- XGBoost classifier optimization
- K-fold cross-validation framework
- Feature importance analysis

## 📊 Sentiment Categories

The framework classifies these emotional states:
- **Engaged** 🎯
- **Confused** 🤔  
- **Neutral** 😐