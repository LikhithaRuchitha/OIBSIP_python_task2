# BMI Calculator

## Overview
This is a simple Python-based BMI Calculator application built using Tkinter.  
It allows users to calculate their Body Mass Index (BMI), identify their health category, and store BMI records for future reference.

The application supports multiple users and maintains BMI history using an SQLite database.

## Objective
- Calculate BMI using height and weight
- Display BMI category
- Store BMI records for users
- View BMI history
- Visualize BMI trends

## Technologies Used
- Python 3
- Tkinter
- SQLite3
- Matplotlib

## Features
- Add multiple users
- Calculate BMI
- Health category display
- Automatic data storage
- BMI history view
- BMI trend graph

## BMI Formula
BMI = Weight (kg) / Height (m)²

### BMI Categories
- Underweight: Less than 18.5  
- Normal: 18.5 – 24.9  
- Overweight: 25 – 29.9  
- Obese: 30 and above  

## How to Run
1. Install Python (version 3.x)
2. Install required library:

pip install matplotlib

3. Run the application:


python bmi.py

## Project Structure


OIBSIP_python_task2/
│
├── bmi.py
├── bmi_data.db
└── README.md

## Output
- Displays BMI value and health category
- Stores BMI data in database
- Shows BMI history
- Displays BMI trend graph


## Conclusion
This project demonstrates a simple and practical implementation of a BMI Calculator using Python GUI, database storage, and data visualization.

