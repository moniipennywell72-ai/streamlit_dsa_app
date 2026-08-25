# streamlit_dsa_app
A small Streamlit application that demonstrates core Data Structures and Algorithms (DSA) concepts alongside a Hugging Face sentiment-analysis feature.

## Features

- Linear search demo
- Binary search demo
- Input validation for numeric arrays
- Sorted array summary
- Hugging Face sentiment analysis using a pre-trained model
- Docker support for easy local deployment

## Project structure

```text
streamlit_dsa_app/
├── app.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── README.md
└── .gitignore
```

## Run locally

1. Open a terminal in the project folder.
2. Create and activate a virtual environment if needed.
3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Start the app:

```bash
streamlit run app.py
```

5. Open the app in your browser at:

```text
http://localhost:8501
```

## Run with Docker

### Option 1: Docker Compose

```bash
docker compose up --build
```

Then open:

```text
http://localhost:8501
```

### Option 2: Direct Docker build

```bash
docker build -t dsa-streamlit-app .
docker run -p 8501:8501 dsa-streamlit-app
```

## Notes

- The Hugging Face sentiment model downloads automatically the first time the app runs.
- The app is designed as a simple portfolio/demo project and is intentionally lightweight.
- Docker Desktop must be running before using the container commands.

## Tech stack

- Python 3.12
- Streamlit
- Hugging Face Transformers
- PyTorch
- Docker
