# Anime Recommender System (LLMOps)

An AI-powered anime recommender that suggests titles based on what you describe in plain English, like *"light-hearted anime with a strong friendship theme"* or *"dark sci-fi with a mystery plot"*. It uses **Retrieval-Augmented Generation (RAG)**: anime synopses and genres are embedded into a **Chroma** vector store, the closest matches are retrieved for your query, and an LLM served by **Groq** writes three tailored recommendations.

The project also covers the **LLMOps** side: it is containerized with **Docker** and deployable to **Kubernetes**.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-red)
![LangChain](https://img.shields.io/badge/LangChain-RAG-green)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED)
![Kubernetes](https://img.shields.io/badge/Kubernetes-deployable-326CE5)

---

## Features

-  **Natural-language preferences**: describe what you're in the mood for and get matching anime
-  **Grounded answers**: recommendations come from a real anime dataset (titles, genres, synopses)
-  **Structured output**: exactly three picks, each with a short plot summary and why it fits your request
-  **Fast inference**: generated with `openai/gpt-oss-20b` on Groq
-  **Simple web UI**: built with Streamlit
-  **Production-ready setup**: Dockerfile and Kubernetes manifest included
-  **Logging & error handling**: daily log files and detailed custom exceptions

## How It Works

```
                ┌──────────── Build pipeline (run once) ────────────┐
anime_with_synopsis.csv ─► AnimeDataLoader ─► combined text ─► Chroma vector store
                           (Title + Overview + Genres)    (all-MiniLM-L6-v2 embeddings)
                └────────────────────────────────────────────────────┘

User preference ─► Retriever (Chroma) ─► relevant anime ─► Groq LLM ─► 3 recommendations
```

1. **Data processing**: `AnimeDataLoader` reads the raw CSV and merges each anime's name, synopsis and genres into one text field.
2. **Embedding & storage**: `VectorStoreBuilder` embeds that text with `all-MiniLM-L6-v2` and saves it to a local `chroma_db/` directory.
3. **Retrieval & generation**: `AnimeRecommender` retrieves the most relevant entries and passes them to the LLM with a prompt that asks for three recommendations.

## Project Structure

```
Anime-Recommender-System-LLMOPS/
├── app/
│   └── app.py                  # Streamlit UI
├── config/
│   └── config.py               # API key & model name
├── src/
│   ├── data_loader.py          # Cleans CSV & builds combined text
│   ├── vector_store.py         # Builds / loads the Chroma vector store
│   ├── prompt_template.py      # Recommendation prompt
│   └── recommender.py          # RetrievalQA chain with Groq
├── pipeline/
│   ├── build_pipline.py        # One-time pipeline: process data + build vector store
│   └── pipeline.py             # Runtime recommendation pipeline
├── utils/
│   ├── logger.py               # Daily file logger (logs/)
│   └── custom_exception.py     # Exception with file/line details
├── data/
│   ├── anime_with_synopsis.csv # Raw dataset (MAL_ID, Name, Score, Genres, sypnopsis)
│   └── anime_updated*.csv      # Processed output
├── dockerfile
├── llmops-k8s.yaml             # Kubernetes Deployment + LoadBalancer Service
├── requirements.txt
└── setup.py
```

## Getting Started

### 1. Prerequisites

- Python 3.10+
- A [Groq](https://console.groq.com/) API key

### 2. Clone and install

```bash
git clone https://github.com/kariiim001/Anime-Recommender-System-LLMOPS.git
cd Anime-Recommender-System-LLMOPS

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -e .
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

### 4. Build the vector store (first run only)

Run this from the project root:

```bash
python -m pipeline.build_pipline
```

It processes `data/anime_with_synopsis.csv` and creates the `chroma_db/` directory.

### 5. Run the app

```bash
streamlit run app/app.py
```

Open **http://localhost:8501** and enter your preferences.

## Example Queries

- *"I want a dark psychological thriller with a smart main character"*
- *"Light-hearted comedy about school life"*
- *"Space adventure with bounty hunters"*
- *"Sports anime with lots of character growth"*

## Run with Docker

Build the vector store **before** building the image. The Dockerfile copies your local `chroma_db/` into the image, but it doesn't build the store itself.

```bash
python -m pipeline.build_pipline        # creates chroma_db/
docker build -t llmops-app:latest .
docker run -p 8501:8501 --env-file .env llmops-app:latest
```

Then open **http://localhost:8501**.

## Deploy to Kubernetes

`llmops-k8s.yaml` defines:

- a **Deployment** (`llmops-app`) that runs the `llmops-app:latest` image on port 8501
- a **LoadBalancer Service** (`llmops-service`) that exposes the app on port 80

Example with **Minikube**:

```bash
# Build the image inside Minikube's Docker daemon
eval $(minikube docker-env)
docker build -t llmops-app:latest .

# Store the API key as a Kubernetes secret
kubectl create secret generic llmops-secrets \
  --from-literal=GROQ_API_KEY=your_groq_api_key

# Deploy
kubectl apply -f llmops-k8s.yaml
kubectl get pods

# Access the app
kubectl port-forward svc/llmops-service 8501:80
```

Then open **http://localhost:8501**. Alternatively, run `minikube tunnel` to get an external IP for the LoadBalancer.

## Configuration

| Setting | Location | Default |
|---------|----------|---------|
| LLM model | `config/config.py` | `openai/gpt-oss-20b` |
| Embedding model | `src/vector_store.py` | `all-MiniLM-L6-v2` |
| Vector store directory | `src/vector_store.py` | `chroma_db/` |
| LLM temperature | `src/recommender.py` | `0` |
| Prompt | `src/prompt_template.py` | 3 recommendations, each with a summary and the reason it fits |

## Tech Stack

- **LLM orchestration:** LangChain
- **LLM:** Groq (`gpt-oss-20b`)
- **Embeddings:** Hugging Face Sentence Transformers (`all-MiniLM-L6-v2`)
- **Vector database:** ChromaDB
- **Frontend:** Streamlit
- **Containerization & deployment:** Docker, Kubernetes
