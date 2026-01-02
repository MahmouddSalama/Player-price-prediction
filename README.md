# FIFA Player Analytics: Value Prediction & Classification

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression%20%26%20Classification-orange.svg)]()

A comprehensive machine learning project focused on analyzing professional football player data. This project leverages various data science techniques to predict player market values and classify players based on their attributes and performance levels.

---

## 📖 Table of Contents
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
  - [Milestone 1: Regression](#milestone-1-regression)
  - [Milestone 2: Classification](#milestone-2-classification)
- [Configuration](#-configuration)
- [Dependencies](#-dependencies)
- [Contributing](#-contributing)
- [License](#-license)
- [Acknowledgements](#-acknowledgements)

---

## ✨ Features

- **Data Preprocessing**: Comprehensive cleaning, handling missing values, and outlier detection.
- **Feature Engineering**: Splitting complex attributes (like `positions`), encoding categorical data, and scaling numerical features.
- **Market Value Prediction (Regression)**: Implements Polynomial Regression to estimate player value based on performance metrics.
- **Player Classification**: Utilizes multiple algorithms (Logistic Regression, Decision Trees, Naive Bayes) to categorize player levels.
- **Model Optimization**: Hyperparameter tuning via `GridSearchCV` to find the best performing models.
- **Model Persistence**: Saves trained models and transformers using `joblib` for easy deployment and prediction.

---

## 🛠 Tech Stack

- **Language**: Python
- **Data Manipulation**: `Pandas`, `NumPy`
- **Machine Learning**: `Scikit-learn`
- **Visualization**: `Matplotlib`, `SciPy`
- **Tools**: `Jupyter Notebooks`, `Joblib`

---

## 📁 Project Structure

```bash
machinlearningproject/
├── Milestone 1/              # Market Value Prediction (Regression)
│   ├── regression.ipynb      # Main analysis and training notebook
│   ├── regression.py         # Production-ready script
│   └── predect/              # Saved models and prediction tools
├── Milestone 2/              # Player Level Classification
│   ├── Milestone.ipynb       # Main analysis and tuning notebook
│   ├── classification.py     # Production-ready script
│   └── predect/              # Saved models and classification tools
├── ProjectTestSamples/       # Sample data for testing and validation
├── Machine Learning Project report.pdf  # Detailed technical report
└── requirements.txt          # Project dependencies
```

---

## 🚀 Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/MahmouddSalama/machinlearningproject.git
   cd machinlearningproject
   ```

2. **Set up a virtual environment** (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

---

## 💡 Usage

### Milestone 1: Regression
This module predicts the `value` of a player in Euros.
- **Training**: Run `Milestone 1/regression.py` or explore `Milestone 1/regression.ipynb` to train the Polynomial Regression model.
- **Prediction**: Use the saved models in `Milestone 1/predect/model/` with `Milestone 1/predect/predect.ipynb`.

### Milestone 2: Classification
This module classifies players into performance categories.
- **Training**: Run `Milestone 2/classification.py` to evaluate multiple classifiers (Logistic Regression, GaussianNB, etc.).
- **Prediction**: The best performing model (Decision Tree) is saved in `Milestone 2/predect/model/`.

---

## ⚙️ Configuration

The project expects dataset files in CSV format within their respective milestone directories:
- `Milestone 1/player-value-prediction.csv`
- `Milestone 2/player-classification.csv`

Model outputs and preprocessors are automatically saved to `predect/model/` directories for later use.

---

## 📦 Dependencies

The core external libraries required:
- `numpy`: Numerical computation
- `pandas`: Data analysis and manipulation
- `scikit-learn`: Machine learning algorithms and utilities
- `joblib`: Model serialization
- `matplotlib`: Data visualization
- `scipy`: Scientific computing

See [requirements.txt](requirements.txt) for the full list.

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:
1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

---

## 🏅 Acknowledgements

- Data provided by local datasets for FIFA player analytics.
- Inspired by modern machine learning practices in sports analytics.
- Project developed as part of the Machine Learning course curriculum.
