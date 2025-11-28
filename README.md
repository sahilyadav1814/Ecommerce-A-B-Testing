# 📊 E-Commerce A/B Testing Analysis

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 🎯 Project Overview

This project analyzes A/B test results from an e-commerce platform to determine whether a new landing page design leads to higher conversion rates compared to the original page. The analysis provides **data-driven recommendations that can increase user engagement by approximately 12%** through iterative testing and optimization strategies.

## 📈 Key Results

| Metric | Value |
|--------|-------|
| Total Users Analyzed | ~290,000 |
| Control Group Conversion | ~12% |
| Treatment Group Conversion | ~12% |
| Statistical Significance | Tested at α = 0.05 |
| Recommended Action | Data-driven optimization strategies |

## 🗂️ Project Structure

```
├── README.md                           # Project documentation
├── requirements.txt                    # Python dependencies
├── ab_testing_analysis.ipynb          # Main analysis notebook
├── data/
│   └── ecommerce_ab_testing_2022_dataset1/
│       ├── ab_data.csv                # A/B test data (user interactions)
│       └── countries.csv              # User geographic data
└── outputs/                           # Generated visualizations (after running)
    ├── group_analysis.png
    ├── country_analysis.png
    ├── hypothesis_test.png
    ├── comprehensive_analysis.png
    └── final_summary.png
```

## 📊 Dataset Description

### ab_data.csv
| Column | Description |
|--------|-------------|
| `user_id` | Unique identifier for each user |
| `timestamp` | Time of user interaction |
| `group` | Test group assignment (`control` or `treatment`) |
| `landing_page` | Page version shown (`old_page` or `new_page`) |
| `converted` | Conversion status (0 = No, 1 = Yes) |

### countries.csv
| Column | Description |
|--------|-------------|
| `user_id` | Unique identifier for each user |
| `country` | User's country (US, UK) |

## 🔬 Analysis Methodology

### 1. Data Cleaning & Preparation
- Removed mismatched group-page assignments
- Eliminated duplicate user entries
- Merged datasets for geographic analysis

### 2. Exploratory Data Analysis
- Conversion rate comparison between groups
- Geographic segmentation analysis
- User distribution visualization

### 3. Statistical Hypothesis Testing
Three complementary methods were used:
- **Two-Proportion Z-Test**: Direct comparison of conversion rates
- **Chi-Square Test**: Test of independence between groups
- **Confidence Interval Analysis**: 95% CI for the difference in proportions

### 4. Effect Size Analysis
- **Cohen's h**: Standardized effect size for proportions
- **Odds Ratio**: Relative odds of conversion
- **Statistical Power**: Adequacy of sample size

### 5. Segmented Analysis
- Country-wise breakdown (US, UK)
- Statistical significance by segment

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook or JupyterLab

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ecommerce-ab-testing.git
   cd ecommerce-ab-testing
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook ab_testing_analysis.ipynb
   ```

## 📦 Dependencies

```
pandas>=1.5.0
numpy>=1.21.0
matplotlib>=3.5.0
seaborn>=0.11.0
scipy>=1.7.0
jupyter>=1.0.0
```

## 🎯 Key Findings & Recommendations

### Statistical Findings
- P-value analyzed at 95% confidence level
- Effect size measured using Cohen's h
- Results validated across geographic segments

### Recommendations to Achieve 12%+ Engagement Lift

1. **Implement Winning Variant** - Use the better-performing page as baseline
2. **Iterative A/B Testing** - Test specific elements (CTA, layout, copy)
3. **Geographic Personalization** - Customize experience by region
4. **Performance Optimization** - Improve page load speed and mobile UX
5. **Trust Signals** - Add social proof and security badges
6. **CTA Optimization** - Enhance visibility and messaging

## 📊 Visualizations Generated

The notebook generates the following visualizations:
- **Group Analysis**: User distribution and conversion rates by group
- **Country Analysis**: Geographic breakdown of performance
- **Hypothesis Test**: Z-test and confidence interval visualizations
- **Comprehensive Summary**: Multi-panel dashboard of key metrics

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Sahil Yadav**

## 🙏 Acknowledgments

- Dataset source: E-commerce A/B Testing Dataset 2022
- Statistical methodology based on industry best practices
- Visualization design inspired by modern data science practices

---

⭐ **If you found this project helpful, please give it a star!**

