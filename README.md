# 🍷 Wine Quality Prediction App

An interactive web application that predicts wine quality using Machine Learning!

## ✨ Features

- 🎯 **Real-time Predictions**: Instant wine quality predictions based on 11 features
- 📊 **Interactive Visualizations**: Beautiful charts and graphs using Plotly
- 🔍 **Data Insights**: Explore the dataset with correlation matrices and distributions
- 🎨 **Modern UI**: Clean, responsive design with gradient effects
- 📈 **Feature Importance**: See which features matter most for predictions

## 🚀 Quick Start

### Prerequisites

- Python 3.7 or higher
- pip (Python package manager)

### Installation

1. Install required packages:
```bash
pip install -r requirements.txt
```

2. Make sure you have trained the models by running all cells in `winequality.ipynb`. This will create:
   - `scaler_model.sav` - The StandardScaler for preprocessing
   - `dtc_model.sav` - The trained Decision Tree Classifier model

### Run the App

```bash
streamlit run app.py
```

The app will open automatically in your default browser at `http://localhost:8501`

## 📱 How to Use

### 1. Predict Quality Page
- Adjust the sliders to input wine characteristics
- Click "🎯 Predict Wine Quality" button
- View the predicted quality score with visual gauge
- See feature importance for your prediction

### 2. Data Insights Page
- View dataset statistics and overview
- Explore wine quality distribution
- Analyze feature correlations
- Visualize individual feature distributions

### 3. About Page
- Learn about the model and features
- Understand the prediction methodology
- View technology stack information

## 🧪 Input Features

| Feature | Description | Range |
|---------|-------------|-------|
| Fixed Acidity | Most acids involved with wine | 4.0 - 16.0 g/dm³ |
| Volatile Acidity | Amount of acetic acid | 0.1 - 1.6 g/dm³ |
| Citric Acid | Adds freshness and flavor | 0.0 - 1.0 g/dm³ |
| Residual Sugar | Sugar remaining after fermentation | 0.9 - 15.5 g/dm³ |
| Chlorides | Amount of salt | 0.01 - 0.61 g/dm³ |
| Free Sulfur Dioxide | Free form of SO2 | 1 - 72 mg/dm³ |
| Total Sulfur Dioxide | Total amount of SO2 | 6 - 289 mg/dm³ |
| Density | Density of wine | 0.990 - 1.004 g/cm³ |
| pH | Acidity level | 2.7 - 4.0 |
| Sulphates | Wine additive | 0.3 - 2.0 g/dm³ |
| Alcohol | Alcohol percentage | 8.0 - 15.0 % |

## 🎯 Quality Scale

- **3-4**: Poor Quality 😞
- **5**: Below Average 😐
- **6**: Average Quality 🙂
- **7**: Good Quality 😊
- **8**: Excellent Quality 🤩

## 🛠️ Technology Stack

- **Python** - Programming language
- **Streamlit** - Web framework
- **Scikit-learn** - Machine learning
- **Plotly** - Interactive visualizations
- **Pandas** - Data manipulation
- **NumPy** - Numerical computing

## 📊 Model Details

- **Algorithm**: Decision Tree Classifier
- **Preprocessing**: 
  - StandardScaler for feature normalization
  - Log transformation for skewed features
  - SMOTE for handling imbalanced data
- **Training Data**: Red Wine Quality Dataset
- **Features**: 11 physicochemical properties

## 📝 Project Structure

```
classification/
├── app.py                  # Streamlit application
├── winequality.ipynb       # Model training notebook
├── winequality-red.csv     # Dataset
├── scaler_model.sav        # Saved scaler model
├── dtc_model.sav          # Saved classifier model
├── requirements.txt        # Python dependencies
└── README.md              # This file
```

## 🤝 Contributing

Feel free to fork this project and make improvements!

## 📄 License

This project is open source and available for educational purposes.

## 🎓 Acknowledgments

- Dataset: UCI Machine Learning Repository - Wine Quality Dataset
- Built with ❤️ for wine enthusiasts and data science learners

---

**Note**: This application is for educational and entertainment purposes. Professional wine evaluation requires expert tasting and analysis.

## 🐛 Troubleshooting

### Model files not found
Make sure you've run all cells in `winequality.ipynb` to train and save the models.

### Import errors
Run `pip install -r requirements.txt` to install all dependencies.

### Port already in use
If port 8501 is busy, run: `streamlit run app.py --server.port 8502`

## 📞 Support

For issues or questions, please check the code comments or create an issue in the repository.

Happy Wine Predicting! 🍷✨
