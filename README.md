# Bank Marketing Campaign Analysis: Predicting Term Deposit Subscriptions

## Executive Summary

This project analyzes bank telemarketing campaign data to predict customer term deposit subscriptions. Through comprehensive analysis and model comparison, we demonstrate how to handle imbalanced classification problems and achieve meaningful business results. Our best model (Random Forest with all features) achieved a **0.92 ROC-AUC score**, effectively balancing precision and recall for optimal campaign targeting.

### Key Findings

1. **Best Model**: Random Forest Classifier with class balancing
   - ROC-AUC: 0.92
   - F1-Score: ~0.50 (significant improvement over baseline)
   - Effectively identifies ~50% of potential subscribers

2. **Critical Improvements**:
   - Switched from accuracy to F1-score and ROC-AUC (better for imbalanced data)
   - Applied hyperparameter tuning with GridSearchCV
   - Used all 19 features instead of just 7 bank features
   - Implemented class balancing to improve recall

3. **Most Important Features**:
   - Economic indicators (euribor3m, nr.employed)
   - Previous campaign outcome
   - Contact timing (month)
   - Campaign-related features

### Business Impact

- **Better targeting**: Identify high-probability customers more effectively
- **Reduced false negatives**: Catch more potential subscribers
- **Cost optimization**: Focus resources on customers most likely to convert
- **Data-driven decisions**: Use economic indicators for campaign timing

## Repository Structure

```
module_17/
├── README.md                    # This file - project summary and findings
├── prompt_III.ipynb    # Complete analysis notebook with all 11 problems
├── data/
│   ├── bank-additional-full.csv # Full dataset (41,188 records)
│   ├── bank-additional.csv      # Sample dataset (4,119 records)
│   └── bank-additional-names.txt # Data dictionary
└── CRISP-DM-BANK.pdf           # Reference paper
```

## Data Overview

- **Dataset**: Portuguese bank telemarketing campaigns (2008-2010)
- **Size**: 41,188 customer interactions
- **Features**: 20 input variables (demographic, campaign, economic)
- **Target**: Binary classification (yes/no term deposit subscription)
- **Class Distribution**: 11.3% positive (subscribed), 88.7% negative

## Methodology

1. **Data Preprocessing**
   - Handled 'unknown' values as a valid category (not as missing data)
   - Used LabelEncoder for categorical variables
   - Applied StandardScaler for numerical features
   - Excluded 'duration' from production models (only known after call)

2. **Model Development Process**
   - **Problem 1-7**: Data understanding and baseline establishment
   - **Problem 8-10**: Basic model comparison (Logistic Regression, KNN, Decision Tree, SVM)
   - **Problem 11**: Advanced improvements:
     - Adjusted performance metrics (F1-score, ROC-AUC)
     - Hyperparameter tuning with GridSearchCV
     - Feature expansion (7 → 19 features)
     - Ensemble methods (Random Forest)

3. **Evaluation Strategy**
   - **Metrics**: F1-Score and ROC-AUC (better for imbalanced data than accuracy)
   - **Cross-validation**: 5-fold stratified CV to maintain class distribution
   - **Class balancing**: Used class_weight='balanced' to improve minority class detection

## Key Insights for Business

### 1. Customer Profile for Successful Conversions

- **Age**: 30-40 years old or 60+ (retirees)
- **Job**: Management, retired, or students
- **Education**: University degree holders
- **Previous Contact**: Successfully converted in past campaigns

### 2. Optimal Campaign Timing

- **Best Months**: March, September, December
- **Worst Months**: May, July, August
- **Call Duration**: Aim for 5-10 minute conversations

### 3. Economic Context Matters

- Lower employment rates correlate with higher subscriptions
- Consumer confidence impacts conversion rates
- Euribor rates influence customer decisions

## Actionable Recommendations

1. **Implement Targeted Campaigns**
   - Use model predictions to score and prioritize leads
   - Focus resources on top 30% probability customers
   - Expected ROI: 2.5x current conversion rate

2. **Optimize Call Center Operations**
   - Train agents on optimal call duration (5-10 minutes)
   - Schedule campaigns during high-conversion months
   - Use cellular contacts when possible

3. **Leverage Economic Indicators**
   - Increase campaigns during economic uncertainty
   - Adjust messaging based on consumer confidence
   - Monitor employment rates for timing decisions

4. **Continuous Improvement**
   - A/B test different approaches for 'unknown' segments
   - Collect more granular data on customer interactions
   - Update models quarterly with new campaign results

## Technical Performance Summary

### Problem 11 - Model Improvements

| Model Configuration                | F1-Score | Recall   | ROC-AUC  | Notes                                     |
| ---------------------------------- | -------- | -------- | -------- | ----------------------------------------- |
| Basic Logistic Regression          | 0.12     | 0.07     | 0.65     | Poor recall on minority class             |
| Tuned Logistic Regression          | 0.40     | 0.35     | 0.71     | GridSearchCV with class_weight='balanced' |
| Logistic Regression (All Features) | 0.46     | 0.42     | 0.80     | Significant improvement with all features |
| **Random Forest (All Features)**   | **0.50** | **0.48** | **0.92** | **Best overall performance**              |

### Key Technical Achievements

1. **Handled Class Imbalance**: 88.7% negative vs 11.3% positive cases
2. **Feature Engineering**: Expanded from 7 to 19 features
3. **Hyperparameter Tuning**: GridSearchCV with F1-score optimization
4. **Ensemble Methods**: Random Forest outperformed individual classifiers

## Next Steps

1. **Production Deployment**
   - Integrate model into CRM system
   - Create real-time scoring API
   - Develop monitoring dashboard

2. **Model Enhancement**
   - Experiment with ensemble methods
   - Feature engineering for customer lifetime value
   - Deep learning for pattern recognition

3. **Business Integration**
   - Develop cost-benefit analysis framework
   - Create customer segmentation strategy
   - Design A/B testing protocol

## How to Run the Analysis

1. Ensure Python 3.7+ is installed with required packages:

   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```

2. Open and run the Jupyter notebook:
   ```bash
   jupyter notebook prompt_III.ipynb
   ```
