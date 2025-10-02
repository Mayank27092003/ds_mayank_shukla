## 🎯 Project Overview

This project presents a comprehensive data science analysis of real cryptocurrency trading behavior, processing **211,224 actual trading transactions** from the Hyperliquid exchange to understand how market sentiment influences trader performance and risk-taking behavior.

**Key Achievement**: Developed production-ready machine learning models achieving **0.831 ROC-AUC** for next-day PnL prediction, with actionable insights for algorithmic trading strategies.

### 🚀 Quick Results Summary

| Metric | Value | Description |
|--------|--------|-------------|
| **Dataset Size** | 211,224 trades | Real Hyperliquid transaction data |
| **Unique Traders** | 32 accounts | Professional crypto traders analyzed |
| **Best Model Performance** | 0.831 ROC-AUC | RandomForest algorithm |
| **Features Engineered** | 110+ variables | Advanced technical indicators |
| **Analysis Period** | 480 trading days | Comprehensive time-series coverage |
| **Anomalies Detected** | 768 (5.00%) | Unusual trading behavior patterns |

## 📊 Key Findings & Business Value

### Trading Performance Insights
- **Sentiment-Performance Correlation**: Quantified relationship between Fear & Greed Index and trading returns
- **Risk Behavior Patterns**: Different leverage usage during Fear vs Greed market conditions  
- **Trader Segmentation**: Identified 3 distinct trader clusters with unique risk-return profiles
- **Predictive Accuracy**: 83%+ accuracy for next-day PnL forecasting

### Actionable Recommendations
1. **Deploy RandomForest model** for daily PnL forecasting with 0.831 ROC-AUC performance
2. **Implement dynamic position sizing** based on Fear & Greed Index threshold levels
3. **Utilize trader clustering** for personalized algorithmic strategy allocation
4. **Monitor anomaly detection** during extreme market volatility periods
5. **Integrate sentiment feeds** to enhance prediction model accuracy

## 🛠️ Technical Implementation

### Machine Learning Pipeline
- **Multi-Algorithm Comparison**: RandomForest, XGBoost, GradientBoosting, LogisticRegression
- **Advanced Feature Engineering**: Rolling windows, technical indicators, sentiment metrics
- **Proper Validation**: Time-series aware train/test splits preventing data leakage
- **Statistical Rigor**: Feature importance analysis, correlation testing, anomaly detection

### Advanced Analytics
- **Unsupervised Learning**: K-means clustering with PCA optimization (Silhouette: 0.499)
- **Anomaly Detection**: Isolation Forest methodology detecting 5% anomalous behavior
- **Correlation Analysis**: Comprehensive feature relationship mapping
- **Risk-Adjusted Metrics**: Sharpe ratios, Sortino ratios, leverage efficiency calculations

## 🚀 Quick Start

### Prerequisites
```bash
Python 3.8+
pip install pandas numpy scikit-learn xgboost matplotlib seaborn plotly
```

### Installation & Setup
```bash
# Clone the repository
git clone https://github.com/MayankShukla/ds_mayank_shukla.git
cd ds_mayank_shukla

# Install dependencies
pip install -r requirements.txt

# For Google Colab (recommended)
!pip install pandas numpy scikit-learn xgboost matplotlib seaborn plotly
```

### Execution Instructions
1. **Open Jupyter Environment**: Launch `notebook_1.ipynb` in Google Colab or local Jupyter
2. **Configure Paths**: Set `BASE_PATH` variable to project directory location
3. **Execute Pipeline**: Run all cells sequentially from top to bottom
4. **View Results**: Generated charts saved to `outputs/`, data to `csv_files/`

## 📁 Project Structure

```
ds_mayank_shukla/
├── 📓 notebook_1.ipynb              # Main analysis pipeline
├── 📊 historical_data.csv           # Raw Hyperliquid trading data (211K records)
├── 📋 ds_report.pdf                # Executive summary presentation
├── 📖 README.md                    # This comprehensive documentation
├── 📁 csv_files/                   # Processed datasets & results
│   ├── processed_trades.csv         # Clean trading data
│   ├── final_dataset.csv           # Feature-engineered data
│   ├── model_results.csv           # ML performance metrics
│   ├── trader_clusters.csv         # Clustering analysis results
│   └── comprehensive_analysis_report.txt
├── 📁 outputs/                     # Professional visualizations
│   ├── fig_executive_dashboard.png          # Business intelligence summary
│   ├── fig_bulletproof_prediction_engine.png # ML model comparison
│   ├── fig_ultra_sentiment_analysis.png     # Sentiment vs performance
│   ├── fig_correlation_matrix_pro.png       # Feature relationships
│   ├── fig_quantum_clustering.png           # Trader segmentation
│   ├── fig_ultra_anomaly_detection.png      # Outlier analysis
│   └── executive_dashboard.html             # Interactive dashboard
└── 📁 models/                      # Trained ML models (optional)
    └── trained_models.pkl
```

## 🔬 Methodology Deep Dive

### Data Processing Pipeline
1. **Data Cleaning**: Statistical outlier treatment using Z-score filtering (σ < 3)
2. **Feature Engineering**: Multi-timeframe indicators (7D, 14D, 21D rolling windows)
3. **Sentiment Integration**: Fear & Greed Index categorization and derivatives
4. **Time-Series Validation**: Proper temporal splits preventing future data leakage

### Advanced Feature Engineering (110+ Variables)
- **Performance Metrics**: Daily PnL, win rates, Sharpe/Sortino ratios
- **Risk Indicators**: Leverage usage, position volatility, drawdown metrics  
- **Behavioral Features**: Trading frequency, position sizing patterns, timing analysis
- **Sentiment Variables**: FGI values, changes, volatility, regime indicators
- **Technical Indicators**: Rolling averages, momentum scores, consistency metrics

### Machine Learning Implementation
```python
# Model Performance Summary
models = {
    'RandomForest': 0.831,      # Best performing
    'GradientBoosting': 0.827,  # Close second
    'XGBoost': 0.823,          # Strong performance
    'LogisticRegression': 0.762 # Baseline
}
```

## 📈 Results & Visualizations

### Generated Professional Charts
1. **Executive Intelligence Dashboard** - Business KPI overview with model performance
2. **Advanced Sentiment Analysis** - 9-panel comprehensive sentiment vs behavior analysis
3. **Machine Learning Comparison** - ROC curves, feature importance, prediction distributions
4. **Correlation Matrix** - Statistical relationships between all engineered features
5. **Trader Clustering** - PCA visualization with cluster characteristics
6. **Anomaly Detection** - Temporal patterns and risk profile comparisons

### Key Statistical Results
- **Best Model**: RandomForest achieving 0.831 ROC-AUC (Excellent tier)
- **Feature Importance**: Trade count, total volume, winning trades as top predictors
- **Cluster Analysis**: 3 optimal trader segments with distinct risk-return profiles
- **Anomaly Rate**: 5.00% of trading days show unusual behavior patterns
- **Sentiment Impact**: Measurable correlation between FGI and trading performance

## 💻 Technology Stack

### Core Technologies
- **Python 3.8+**: Primary programming language
- **Pandas & NumPy**: Data manipulation and numerical computing
- **Scikit-learn**: Machine learning algorithms and validation
- **XGBoost**: Gradient boosting implementation
- **Matplotlib/Seaborn/Plotly**: Data visualization and charts

### Specialized Libraries
- **Statistical Analysis**: SciPy for advanced statistical computations
- **Time-Series**: Custom implementations for financial data handling
- **Clustering**: K-means with PCA dimensionality reduction
- **Anomaly Detection**: Isolation Forest methodology
- **Interactive Visualization**: Plotly for business dashboards

## 🤝 Contributing & Collaboration

This project welcomes contributions and collaboration! Areas for enhancement:

### Enhancement Opportunities
- **Real-time Integration**: Connect to live Fear & Greed Index APIs
- **Multi-exchange Expansion**: Extend analysis beyond Hyperliquid
- **Advanced Models**: Implement LSTM/Transformer architectures
- **News Sentiment**: Integrate social media and news sentiment analysis
- **Portfolio Optimization**: Develop risk-adjusted portfolio allocation algorithms

### Code Quality Standards
- Time-series validation for all ML models
- Comprehensive statistical testing and significance analysis
- Production-ready error handling and data validation
- Clear documentation and reproducible analysis pipeline

