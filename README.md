# Insurance Premium Prediction — FastAPI

A FastAPI service that predicts an individual's **insurance premium category** (`Low`, `Medium`, or `High`) from basic health, financial, and demographic inputs. The model is a scikit-learn classifier wrapped behind a REST API with Pydantic-validated request/response schemas and Docker support for easy deployment.

## Features

- **`POST /predict`** — Takes raw user attributes (age, height, weight, income, smoker status, city, occupation) and returns:
  - Predicted premium category
  - Model confidence score
  - Full class probability distribution
- **Derived features computed automatically** from raw input via Pydantic `computed_field`s:
  - `bmi` — calculated from height and weight
  - `lifestyle_risk` — `low` / `medium` / `high`, based on smoking status and BMI
  - `age_group` — `young` / `adult` / `middle_aged` / `senior`
  - `city_tier` — `1`, `2`, or `3`, based on an internal Indian city-tier mapping
- **`GET /health`** — Machine-readable health check that reports model version and load status
- **Input validation** — Strict type/range validation via Pydantic (e.g. age between 0–120, valid occupation categories)
- **Dockerized** — Ready to build and run as a container, or deploy to any cloud platform that accepts a Docker image (e.g. AWS EC2, Google Cloud Run)

## Architecture

![Insurance Premium Prediction API architecture](docs/architecture.png)

FastAPI service that validates raw user inputs, engineers features and serves a scikit-learn classifier.

## Project Structure

```
.
├── app.py                      # FastAPI application and route definitions
├── config/
│   └── city_tier.py            # Tier 1 / Tier 2 city mappings
├── model/
│   ├── model.pkl                # Trained scikit-learn classifier
│   └── predict.py               # Model loading and prediction logic
├── schema/
│   ├── user_input.py            # Request schema + derived feature logic
│   └── prediction_response.py   # Response schema
├── Dockerfile
├── requirements.txt
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.11+
- pip

### Installation

```bash
git clone https://github.com/DevaChaudhari/insurance-premium-prediction-fastapi.git
cd insurance-premium-prediction-fastapi
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Running Locally

```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```

The API will be available at `http://localhost:8000`, with interactive Swagger docs at `http://localhost:8000/docs`.

### Running with Docker

```bash
docker build -t insurance-premium-api .
docker run -p 8000:8000 insurance-premium-api
```

## API Reference

### `GET /`

Returns a simple human-readable service message.

**Response**
```json
{
  "message": "Insurance Premium Prediction API"
}
```

### `GET /health`

Machine-readable health check.

**Response**
```json
{
  "status": "OK",
  "version": "1.0.0",
  "model_loaded": true
}
```

### `POST /predict`

Predicts the insurance premium category for a given individual.

**Request Body**

| Field         | Type    | Constraints                                                                                          | Description                          |
|---------------|---------|-------------------------------------------------------------------------------------------------------|---------------------------------------|
| `age`         | int     | `0 < age < 120`                                                                                        | Age of the user                       |
| `weight`      | float   | `> 0`                                                                                                  | Weight in kg                          |
| `height`      | float   | `0 < height < 2.5`                                                                                      | Height in meters                      |
| `income_lpa`  | float   | `> 0`                                                                                                  | Annual income (lakhs per annum)       |
| `smoker`      | bool    | —                                                                                                      | Whether the user smokes               |
| `city`        | string  | —                                                                                                      | City of residence                     |
| `occupation`  | string  | One of: `retired`, `freelancer`, `student`, `government_job`, `business_owner`, `unemployed`, `private_job` | Occupation category                   |

**Example Request**
```json
{
  "age": 34,
  "weight": 78,
  "height": 1.75,
  "income_lpa": 12,
  "smoker": false,
  "city": "Pune",
  "occupation": "private_job"
}
```

**Example Response**
```json
{
  "response": {
    "predicted_category": "Medium",
    "confidence": 0.7821,
    "class_probabilities": {
      "Low": 0.0512,
      "Medium": 0.7821,
      "High": 0.1667
    }
  }
}
```

## Tech Stack

- **FastAPI** — API framework
- **Pydantic v2** — request/response validation and computed fields
- **scikit-learn** — trained classification model
- **pandas** — data handling for inference
- **Uvicorn** — ASGI server
- **Docker** — containerized deployment

## License

This project is open source and available for personal and educational use.
