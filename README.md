# Diabetes Prediction Using Machine Learning

## Project Overview

The **Diabetes Prediction System** is a machine learning-based web application that predicts whether a person is likely to have diabetes based on the health-related input values provided by the user.

The project uses a trained Random Forest classification model and a Flask web application to generate predictions through a simple user interface.

## Features

- Predicts the likelihood of diabetes based on user-provided health information.
- Uses a trained Random Forest machine learning model.
- Applies preprocessing using a saved imputer and scaler.
- Provides a simple and user-friendly web interface.
- Displays prediction results through the web application.

## Technologies Used

- **Programming Language:** Python
- **Machine Learning:** Scikit-learn
- **Web Framework:** Flask
- **Frontend:** HTML, CSS
- **Model Storage:** Pickle

## Project Structure

```text
Diabetes-Prediction-Using-Machine-Learning/
│
├── app.py
├── imputer.pkl
├── rf_model.pkl
├── scaler.pkl
├── .gitignore
│
└── templates/
    └── index.html
```

## Machine Learning Workflow

1. **Data Preprocessing:** Handles missing values and prepares input data.
2. **Feature Scaling:** Uses a saved scaler to transform input values.
3. **Model Prediction:** Uses the trained Random Forest model to generate predictions.
4. **Web Integration:** Integrates the machine learning model with Flask.
5. **Result Display:** Displays the prediction on the web interface.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Diabetes-Prediction-Using-Machine-Learning.git
```

### 2. Navigate to the Project Directory

```bash
cd Diabetes-Prediction-Using-Machine-Learning
```

### 3. Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install flask numpy pandas scikit-learn
```

### 5. Run the Application

```bash
python app.py
```

Open the local URL displayed in the terminal in your web browser.

## Model Files

| File | Description |
|---|---|
| `rf_model.pkl` | Trained Random Forest model |
| `imputer.pkl` | Saved missing-value imputer |
| `scaler.pkl` | Saved feature scaler |

## Future Enhancements

- Improve model performance through hyperparameter tuning.
- Add visualizations for prediction results.
- Enhance the user interface.
- Deploy the application online.

## Disclaimer

This project is developed for educational purposes. Its predictions are not a substitute for professional medical advice, diagnosis, or treatment.

## Author

**Shivani Kudtarkar**

Computer Science Engineering Graduate

