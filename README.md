# Student Exam Performance Predictor

An end-to-end machine learning project that predicts a student's **maths score** from their background and their reading and writing scores. It covers the full workflow: data ingestion, transformation, model training and tuning, a reusable prediction pipeline, and a Flask web app.

## Overview

The model takes seven inputs and returns a predicted maths score out of 100:

| Input                                       | Type               |
| ------------------------------------------- | ------------------ |
| Gender                                      | Categorical        |
| Race or ethnicity (group A to E)            | Categorical        |
| Parental level of education                 | Categorical        |
| Lunch type (standard or free/reduced)       | Categorical        |
| Test preparation course (none or completed) | Categorical        |
| Reading score                               | Numeric (0 to 100) |
| Writing score                               | Numeric (0 to 100) |

The best model reached an R² of about **0.88** on the test set.

## Features

- Modular pipeline split into ingestion, transformation and training components
- Several regression models compared and tuned, with the best one saved automatically
- Custom logging and exception handling for easier debugging
- Saved preprocessor and model artifacts reused at prediction time
- Flask web app with a custom-designed form and a result panel
- Elastic Beanstalk configuration prepared for AWS deployment

## Tech stack

- **Language:** Python
- **Data and ML:** pandas, NumPy, scikit-learn, XGBoost, CatBoost
- **Web:** Flask, HTML and CSS
- **Tooling:** dill for saving objects, Git and GitHub

## Project structure

```
Cloud_deployment/
├── .ebextensions/         # Elastic Beanstalk configuration
├── artifacts/             # Generated data splits, model.pkl, preprocessor.pkl
├── logs/                  # Run logs
├── notebook/              # EDA and model experiments, plus the dataset
├── src/
│   ├── components/        # Data ingestion, transformation, model trainer
│   ├── pipeline/
│   │   └── predict_pipeline.py   # CustomData and PredictPipeline
│   ├── exception.py       # Custom exception handling
│   ├── logger.py          # Logging setup
│   └── utils.py           # Save/load objects, model evaluation
├── templates/             # index.html and home.html
├── app.py                 # Flask app for local development
├── application.py         # Entry point used by Elastic Beanstalk
├── requirements.txt
└── setup.py
```

## How it works

1. **Data ingestion** reads the raw CSV and splits it into train and test sets.
2. **Data transformation** builds a preprocessing pipeline for the numeric and categorical columns and saves it as `artifacts/preprocessor.pkl`.
3. **Model training** fits and compares several regressors (Linear Regression, K-Neighbors, Decision Tree, Random Forest, AdaBoost, Gradient Boosting, XGBoost and CatBoost), tunes them, and saves the best one as `artifacts/model.pkl`.
4. **Prediction pipeline** loads both saved objects, transforms new input and returns a prediction.
5. **Flask app** collects the form input, calls the prediction pipeline and shows the result.

## Getting started

**1. Clone the repository**

```bash
git clone https://github.com/BedantaMaharana/student-performance-predictor.git
cd Cloud_deoployment
```

**2. Create an environment and install dependencies**

```bash
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux
pip install -r requirements.txt
```

**3. Train the model** (creates the files in `artifacts/`)

```bash
python src/components/data_ingestion.py
```

**4. Run the app**

```bash
python app.py
```

Open `http://127.0.0.1:5500/predictdata`, fill in the form and click **Predict maths score**.

## Deployment status and learnings

The application is prepared for cloud deployment, but I have **not deployed it live yet**. AWS requires a payment method at sign-up, which I didn't have available, so I used the time to learn how deployment works and to make the project ready for it. That groundwork will make the real deployment much faster.

**What I prepared and learned**

- **Elastic Beanstalk setup:** added `application.py` as the entry point and an `.ebextensions` config with `WSGIPath: application:application`, which tells Beanstalk where the Flask object lives.
- **Reproducible environments:** why `requirements.txt` needs pinned versions, especially scikit-learn, so a pickled model loads on the server.
- **Shipping the artifacts:** the trained `model.pkl` and `preprocessor.pkl` must be part of the deployed package, or predictions fail at runtime.
- **Production settings:** turning off Flask debug mode and binding the host properly.
- **Cost control:** using a single-instance environment, small instance sizes, budget alerts, and terminating resources after testing.
- **Containers:** how Docker images are built and stored in a registry (Amazon ECR or Azure Container Registry), and how the same image can run on either cloud.

**Next steps**

- Deploy to AWS Elastic Beanstalk
- Containerize the app with Docker and deploy it to Azure using an Azure for Students account
- Add a CI/CD workflow with GitHub Actions

## Future improvements

- Load the model once at startup instead of on every request
- Input validation and clearer error messages in the web form
- Add unit tests for the pipeline components
- Track experiments and model versions

## Author

**Bedanta Maharana**
GitHub: [@BedantaMaharana](https://github.com/BedantaMaharana)

## Notes

Predictions are estimates based on past student data and shouldn't be used to judge or grade a student.
