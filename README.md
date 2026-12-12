# Student Productivity Prediction API

A Machine Learning-powered REST API developed using **FastAPI** to predict student productivity scores based on academic habits, daily routines, and lifestyle factors.

## Features

- Student productivity score prediction
- Machine Learning model integration
- Input validation using Pydantic
- REST API development with FastAPI
- SQLite database integration
- Prediction history management
- Interactive API documentation using Swagger UI

## Technologies Used

- Python
- FastAPI
- Scikit-learn
- Pandas
- NumPy
- SQLite
- Pydantic
- Uvicorn

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/predict` | Predict productivity score |
| GET | `/prediction-history` | Retrieve prediction history |
| GET | `/prediction-history/{prediction_id}` | Retrieve a specific prediction |

## Run Locally

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

Open the interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

## Project Purpose

The goal of this project is to demonstrate how a trained Machine Learning model can be integrated into a backend REST API to provide productivity predictions.

## Author

**Aamir Raza**
