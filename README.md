# California Housing Price Estimator

### AI Model Deployment | Week 11 Laboratory

A machine learning web application developed to predict California district housing prices using Scikit-learn, FastAPI and Docker.

The project demonstrates the complete AI deployment lifecycle, from model training and API development to automated testing, containerisation and cloud deployment.

## Live Application

**[Launch the Housing Price Estimator](https://house-price-app-v1-ffsx.onrender.com)**

**[API Documentation](https://house-price-app-v1-ffsx.onrender.com/docs)**

**[Health Check](https://house-price-app-v1-ffsx.onrender.com/health)**

*The live service currently uses Model v2 (Gradient Boosting). The URL retains its original v1 name.*

## Technologies Used

- Python 3.11
- Scikit-learn
- FastAPI and Pydantic
- NumPy and Joblib
- Docker and Docker Compose
- Pytest
- GitHub Codespaces
- Docker Hub
- Render Cloud

## Machine Learning Models

Two regression models were developed and deployed:

| Model | Version | Predicted Price |
|---|---|---:|
| Random Forest Regressor | v1 | $422,249.06 |
| Gradient Boosting Regressor | v2 | $421,756.81 |

**Prediction difference:** $492.25

Both predictions were generated using the same Berkeley, California sample input. The difference does not establish which model is more accurate.

See [MODEL_COMPARISON.md](MODEL_COMPARISON.md) for further details.

## API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Housing estimator web interface |
| `/health` | GET | Model availability check |
| `/predict` | POST | Predict housing prices |
| `/docs` | GET | Interactive Swagger API documentation |

## Testing and Security

The following checks were completed:

- 9 automated API tests passed on Model v1.
- Invalid housing age input returned HTTP 422.
- Pydantic validation rejects missing and unexpected fields.
- Docker runs the application as the non-root user `appuser`.
- The application was deployed successfully using an HTTPS endpoint.

## Running the Project

Clone the repository:

```bash
git clone https://github.com/oraln21/house-price-app.git
cd house-price-app
```

Build and start the application:

```bash
docker compose up -d --build
```

Open:

```text
http://localhost:8000
```

Run automated tests:

```bash
docker compose exec web python -m pytest -v
```

**Note:** The repository's current training configuration uses Gradient Boosting (v2). The Docker build downloads the California Housing dataset and trains the model.

## Docker Hub

[View Published Docker Images](https://hub.docker.com/r/nilayoral/house-price-app)

Available image tags: `v1` and `v2`.

## Educational Disclaimer

This application is intended for educational and experimental use. Its estimates are not professional property valuations.

## Author

Nilay Oral

BSc Computer Science (Software Engineering)

University of Roehampton

**Academic Project — Week 11: AI Model Deployment**
