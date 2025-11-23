# week-7-assignment
ethics and compass biasness
# COMPAS Recidivism Dataset - Racial Bias Analysis

This project analyzes racial bias in the COMPAS recidivism risk assessment tool using IBM's AI Fairness 360 (AIF360) toolkit.

## Files

- `compas_bias_analysis.py` - Main analysis script
- `bias_analysis_report.md` - 300-word report summarizing findings and remediation steps
- `requirements.txt` - Python dependencies
- `bias_analysis_visualizations.png` - Generated visualizations (created after running the script)

## Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Run the analysis:
```bash
python compas_bias_analysis.py
```

## What the Script Does

1. **Loads COMPAS Dataset**: Attempts to download the real COMPAS dataset from ProPublica's GitHub repository. Falls back to synthetic data if download fails.

2. **Prepares Data**: Converts the dataset to AIF360's BinaryLabelDataset format for bias analysis.

3. **Calculates Bias Metrics**: Uses AIF360 to compute various fairness metrics including:
   - Statistical Parity Difference
   - Disparate Impact
   - False Positive Rate Difference
   - False Negative Rate Difference
   - Average Odds Difference
   - Equal Opportunity Difference

4. **Generates Visualizations**: Creates four charts showing:
   - Risk Score Distribution by Race
   - False Positive Rate by Race
   - False Negative Rate by Race
   - High Risk Classification Rate by Race

5. **Outputs Results**: Prints detailed metrics and saves visualizations to `bias_analysis_visualizations.png`

## Dataset

The COMPAS dataset is available from ProPublica:
https://github.com/propublica/compas-analysis

The script will automatically download it if internet access is available.

## Requirements

- Python 3.7+
- aif360==0.5.0
- pandas==2.0.3
- numpy==1.24.3
- matplotlib==3.7.2
- seaborn==0.12.2
- scikit-learn==1.3.0


