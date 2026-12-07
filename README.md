
# Wine Quality Classification Using Machine Learning

## Project Overview

This project is a Wine Quality Classification web application developed using Machine Learning and Flask.

The application predicts wine quality based on different physicochemical properties of wine. Users can enter the required input values through a web interface and get the predicted wine quality.

## Project Objectives

- Predict wine quality using a trained classification model.
- Build a simple web application using Flask.
- Connect the HTML frontend with the Python backend.
- Understand how to use GET and POST methods in Flask.
- Display prediction results through a web interface.

## Technologies Used

- Python
- Flask
- HTML
- CSS
- Pandas
- Scikit-learn
- Joblib

## Input Features

The model uses the following 11 independent variables:

1. Fixed Acidity
2. Volatile Acidity
3. Citric Acid
4. Residual Sugar
5. Chlorides
6. Free Sulfur Dioxide
7. Total Sulfur Dioxide
8. Density
9. pH
10. Sulphates
11. Alcohol

## Target Variable

- Quality

The ID column is excluded from the prediction process.

## Project Structure

```text
Wine_Quality_Classification/
│
├── app.py
├── Classification.pkl
│
└── templates/
    └── index.html
```

## Model Information

The application uses a pre-trained classification model stored in `Classification.pkl`.

The model is loaded using Joblib and used to predict wine quality based on the user-provided input values.

No database or Excel file is used in this application.

## Installation

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
```

### Step 2: Navigate to the Project Folder

```bash
cd Wine_Quality_Classification
```

### Step 3: Install Required Libraries

```bash
pip install flask pandas scikit-learn joblib
```

### Step 4: Run the Application

```bash
python app.py
```

### Step 5: Open in Browser

```text
http://127.0.0.1:5000/
```

## Application Workflow

1. The user opens the Flask web application.
2. The user enters the 11 independent variable values.
3. The frontend sends the input values to the Flask backend using the POST method.
4. Flask processes the input data and converts it into a Pandas DataFrame.
5. The trained classification model predicts wine quality.
6. The prediction result is displayed on the webpage.

## Key Features

- Simple and user-friendly interface.
- Machine Learning-based wine quality prediction.
- Flask-based frontend and backend integration.
- Uses a pre-trained classification model.
- No database or Excel file required.

## Conclusion

This project demonstrates how a trained Machine Learning classification model can be integrated into a Flask web application. It provides a simple interface for users to enter wine properties and obtain predicted wine quality.

