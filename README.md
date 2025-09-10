# Smoke Detection using Machine Learning

## 🔥 Project Overview

This project implements a comprehensive machine learning solution for smoke and fire detection using IoT sensor data. The system analyzes various environmental parameters to predict the presence of smoke or fire, achieving high accuracy rates across multiple classification algorithms.

## 📊 Dataset Description

The dataset contains **62,632 observations** with **16 features** collected from IoT sensors:

### Features:

- **UTC**: Unix timestamp
- **Temperature[°C]**: Temperature readings in Celsius
- **Humidity[%]**: Relative humidity percentage
- **TVOC[ppb]**: Total Volatile Organic Compounds in parts per billion
- **eCO2[ppm]**: Equivalent CO2 concentration in parts per million
- **Raw H2**: Raw hydrogen sensor readings
- **Raw Ethanol**: Raw ethanol sensor readings
- **Pressure[hPa]**: Atmospheric pressure in hectopascals
- **PM1.0**: Particulate matter concentration (1.0 µm)
- **PM2.5**: Particulate matter concentration (2.5 µm)
- **NC0.5**: Number concentration (0.5 µm particles)
- **NC1.0**: Number concentration (1.0 µm particles)
- **NC2.5**: Number concentration (2.5 µm particles)
- **CNT**: Particle count
- **Fire Alarm**: Target variable (0: No Fire, 1: Fire Detected)

## 🎯 Project Objectives

1. **Data Analysis**: Comprehensive exploratory data analysis of sensor readings
2. **Anomaly Detection**: Identify patterns indicating potential fire/smoke presence
3. **Machine Learning**: Implement and compare multiple classification algorithms
4. **Visualization**: Create insightful visualizations for data understanding
5. **Model Evaluation**: Assess model performance using various metrics

## 🛠️ Technologies Used

### Programming Languages:

- **Python 3.x**

### Libraries and Frameworks:

- **Data Manipulation**: pandas, numpy
- **Visualization**: matplotlib, seaborn, plotly
- **Machine Learning**: scikit-learn
- **Statistical Analysis**: scipy

### Machine Learning Algorithms Implemented:

1. **Logistic Regression**
2. **Random Forest Classifier**
3. **Gradient Boosting Classifier**
4. **AdaBoost Classifier**
5. **Support Vector Machine (SVM)**
6. **K-Nearest Neighbors (KNN)**
7. **Gaussian Naive Bayes**
8. **Extra Tree Classifier**
9. **Decision Tree Classifier**

## 📁 Project Structure

```
Smoke Detection using ML/
│
├── Copy of SMOKE_DETECTION.ipynb    # Main Jupyter notebook
├── smoke_detection.py               # Python script version
├── smoke_detection.csv             # Primary dataset
├── Copy of smoke_detection.csv     # Dataset backup
├── smoke_detection - Copy.csv      # Additional dataset copy
├── aiml ppt.pptx                   # Project presentation
├── aiml ppt[1].pdf                 # PDF presentation
├── aiml ppt[1].pptx                # Presentation backup
├── aiml_report.docx                # Project report (Word)
├── aiml_report.pdf                 # Project report (PDF)
└── README.md                       # Project documentation
```

## 🔍 Key Analysis and Findings

### Data Quality:

- ✅ No missing values detected
- ✅ No duplicate records found
- ✅ All features have appropriate data types

### Statistical Insights:

- Dataset spans continuous sensor readings over time
- Temperature ranges typically between 20-30°C
- Humidity levels vary from 30-80%
- Fire alarm activations represent rare events (imbalanced dataset)

### Anomaly Detection Methodology:

The project implements a statistical approach using **3-sigma rule**:

1. **Fire Detection**: Temperature > median + 3×standard_deviation
2. **Smoke Detection**:
   - TVOC/eCO2 levels > median + 3×standard_deviation
   - Particulate matter (PM1.0, PM2.5) > threshold
   - Gas sensor readings (H2, Ethanol) > threshold

## 🚀 Model Performance

| Model                       | Accuracy         | Time (seconds) | AUC Score | F1 Score |
| --------------------------- | ---------------- | -------------- | --------- | -------- |
| **Random Forest**     | **100.0%** | 4.99           | 1.000     | 1.000    |
| **Gradient Boosting** | **100.0%** | 17.46          | 1.000     | 1.000    |
| Extra Tree Classifier       | 99.97%           | 0.02           | 0.999     | 0.999    |
| KNN                         | 99.94%           | 1.44           | 0.999     | 0.999    |
| AdaBoost                    | 99.99%           | 3.97           | 1.000     | 1.000    |
| SVM                         | 99.93%           | 6.61           | 0.999     | 0.999    |
| Logistic Regression         | 98.92%           | 0.49           | 0.989     | 0.989    |
| Gaussian Naive Bayes        | 82.60%           | 0.02           | 0.826     | 0.826    |

### 🏆 Best Performing Models:

1. **Random Forest Classifier** - Perfect accuracy with reasonable training time
2. **Gradient Boosting Classifier** - Perfect accuracy but longer training time
3. **AdaBoost Classifier** - Near-perfect performance with good efficiency

## 📈 Visualizations

The project includes comprehensive visualizations:

### Data Distribution:

- Histograms for all continuous variables
- Box plots for outlier detection
- Correlation heatmaps

### Time Series Analysis:

- Temperature, humidity, and pressure trends over time
- TVOC and eCO2 concentration patterns
- Particulate matter level variations

### Feature Relationships:

- Scatter plots showing feature correlations
- Area plots for temporal analysis
- Bar charts for categorical distributions

### Model Analysis:

- Feature importance rankings
- Confusion matrices
- ROC curves and performance metrics

## 🔧 Installation and Setup

### Prerequisites:

```bash
pip install numpy pandas matplotlib seaborn plotly scikit-learn
```

### Running the Project:

1. **Jupyter Notebook**: Open `Copy of SMOKE_DETECTION.ipynb`
2. **Python Script**: Run `python smoke_detection.py`

### Data Requirements:

- Ensure CSV files are in the same directory
- Update file paths if necessary

## 💡 Key Insights

### Feature Importance:

Based on model analysis, the most important features for smoke/fire detection are:

1. **Temperature readings**
2. **TVOC levels**
3. **Particulate matter concentrations**
4. **Gas sensor readings (H2, Ethanol)**
5. **Humidity levels**

### Practical Applications:

- **Smart Home Systems**: Integration with IoT devices
- **Industrial Monitoring**: Factory and warehouse safety
- **Public Safety**: Early warning systems
- **Environmental Monitoring**: Air quality assessment

## 📊 Statistical Analysis

### Mathematical Procedure for Fire/Smoke Detection:

1. **Reference Calculation**: Compute median and standard deviation for all continuous variables
2. **Fire Detection**: Flag when temperature > median + 3×std
3. **Smoke Detection**: Flag when gas sensors or particulate matter > median + 3×std
4. **Alarm Validation**: Cross-reference with actual fire_alarm values
5. **Model Training**: Use flagged instances for supervised learning

## 🎯 Future Enhancements

### Potential Improvements:

- [ ] **Real-time Processing**: Implement streaming data analysis
- [ ] **Deep Learning**: Explore neural network architectures
- [ ] **Edge Computing**: Deploy models on IoT devices
- [ ] **Multi-sensor Fusion**: Integrate additional sensor types
- [ ] **Anomaly Detection**: Implement unsupervised learning approaches

### Model Optimization:

- [ ] **Hyperparameter Tuning**: Grid search optimization
- [ ] **Cross-validation**: K-fold validation for robust evaluation
- [ ] **Ensemble Methods**: Combine multiple models
- [ ] **Feature Engineering**: Create derived features

## 📝 Documentation

### Available Documents:

- **Technical Report**: `aiml_report.pdf` - Detailed analysis and methodology
- **Presentation**: `aiml ppt.pdf` - Project overview and results
- **Source Code**: `Copy of SMOKE_DETECTION.ipynb` - Complete implementation

## 🤝 Contributing

Contributions are welcome! Please feel free to submit:

- Bug reports
- Feature requests
- Code improvements
- Documentation updates

## 📄 License

This project is developed for educational and research purposes.

## 👥 Team

**AI/ML Project Team**

- Data Analysis and Preprocessing
- Machine Learning Model Development
- Visualization and Reporting

## 📞 Contact

For questions or collaboration opportunities, please refer to the project documentation or reach out through the repository.

---

**Note**: This project demonstrates the application of machine learning techniques for safety-critical applications. Always validate results with domain experts before deployment in production environments.

## 🔗 Repository Structure

```
📦 Smoke Detection using ML
 ┣ 📊 Data Files
 ┃ ┣ 📄 smoke_detection.csv
 ┃ ┣ 📄 Copy of smoke_detection.csv
 ┃ ┗ 📄 smoke_detection - Copy.csv
 ┣ 💻 Code Files
 ┃ ┣ 📓 Copy of SMOKE_DETECTION.ipynb
 ┃ ┗ 🐍 smoke_detection.py
 ┣ 📋 Documentation
 ┃ ┣ 📊 aiml ppt.pptx
 ┃ ┣ 📄 aiml ppt[1].pdf
 ┃ ┣ 📊 aiml ppt[1].pptx
 ┃ ┣ 📝 aiml_report.docx
 ┃ ┗ 📄 aiml_report.pdf
 ┗ 📖 README.md
```

---

*This README provides a comprehensive overview of the Smoke Detection ML project. For detailed implementation, please refer to the Jupyter notebook and associated documentation.*
