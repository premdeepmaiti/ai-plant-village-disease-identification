# PlantVillage AI — Plant Disease Identification & Advisor

A web application for identifying common plant-leaf diseases from photos and presenting visual explanations and follow-up treatment guidance. The project pairs a Vue 3 frontend with a FastAPI backend that runs a PyTorch image classifier, Grad-CAM visualizations, and optional OpenAI-powered advisory and voice services.

> **Important:** This is an informational project, not a substitute for a qualified agronomist or a laboratory diagnosis. Image predictions and generated treatment suggestions may be incorrect. Follow local agricultural guidance and all product labels.

## Features

- Upload a leaf photo and receive the model's top three predictions across 38 PlantVillage classes (diseased and healthy leaves).
- View a Grad-CAM overlay and heatmap highlighting image regions that contributed to the classification.
- Request a treatment plan using crop, disease, growth stage, severity, irrigation, fungicide access, and weather details.
- Use speech-to-text and text-to-speech endpoints for voice interactions and audio reports.
- Store diagnosis and feedback records in SQLite; use a local Chroma collection for retrieval-augmented treatment advice.
- Explore a multilingual Vue interface and responsive diagnosis and advisor views.

## Architecture

1. The Vue frontend sends a photo to the FastAPI `/api/v1/diagnose` endpoint.
2. With an OpenAI API key configured, the backend first asks the configured model to check whether the image contains a leaf. Without a key, that check is skipped.
3. The PyTorch classifier predicts the top three classes; Grad-CAM produces an overlay and heatmap for the leading class.
4. The treatment endpoint retrieves local handbook documents from Chroma and asks an OpenAI model to form a structured plan. If the advisor is unavailable, static fallback content is returned.

The classifier weights are not committed to this repository. On startup, the backend attempts to download them if they are absent. If weights cannot be initialized, `/api/v1/diagnose` currently returns a **mock example prediction**, not an image-derived result. Check the backend logs and the response before relying on a diagnosis.

## Repository layout

```text
.
├── backend/
│   ├── main.py                 # FastAPI application and API routes
│   ├── vision/                 # Classifier, leaf validation, and Grad-CAM
│   ├── rag/                    # Handbook ingestion and treatment advisor
│   │   └── raw_docs/           # Markdown plant-disease references
│   ├── stt_tts/                # Speech-to-text and text-to-speech services
│   ├── test_suite.py           # Backend integration checks
│   ├── pyproject.toml          # Python dependencies and version requirement
│   ├── uv.lock
│   └── Dockerfile
├── frontend/
│   ├── src/                    # Vue views, components, and Pinia stores
│   ├── package.json
│   └── pnpm-lock.yaml
└── data/
    └── vector_store/           # Existing tracked Chroma database
```

## Requirements

- Python **3.14 or later** for the backend (declared in `backend/pyproject.toml` and `backend/uv.lock`).
- [`uv`](https://docs.astral.sh/uv/) for Python dependency management.
- Node.js **20.19+** or **22.12+**, and pnpm (the frontend uses a pnpm lockfile).
- Docker, if using the container workflow.
- An OpenAI API key for live leaf validation, retrieval embeddings, generated treatment plans, and speech services. The key is optional for local startup; those features use skip/fallback behavior without it.

## Local development

### 1. Configure and start the backend

From the repository root:

```bash
cd backend
uv sync --frozen
```

Create `backend/.env` (or create `.env` from inside `backend/`) with the settings you need:

```dotenv
# Optional; enables OpenAI-backed validation, advisory, and voice services
OPENAI_API_KEY=
LLM_MODEL=gpt-5.4-nano

# Optional; paths are relative to the backend working directory
VISION_MODEL_PATH=./models/plant_disease.pt
CHROMA_PERSIST_DIR=./data/vector_store
DATABASE_URL=sqlite:///./plant_disease.db

# Used when starting the app with `python main.py`
API_HOST=0.0.0.0
API_PORT=8000
```

Start the API server:

```bash
uv run uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

The API is available at `http://127.0.0.1:8000`; interactive OpenAPI documentation is at `http://127.0.0.1:8000/docs`. The first startup may download the model and, when `OPENAI_API_KEY` is set and the Chroma store is empty, create embeddings for the handbook documents. Both operations require network access.

### 2. Install and start the frontend

In a second terminal, from the repository root:

```bash
cd frontend
corepack enable
pnpm install --frozen-lockfile
pnpm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`). The backend URL is currently set as `window.VITE_API_BASE_URL` in `frontend/index.html`, defaulting to `http://127.0.0.1:8000`. Change that value if your API is hosted elsewhere; it is not read from a standard Vite `.env` variable.

## Docker

The backend Dockerfile uses Python 3.14 and `uv` 0.9.27 to match the declared Python requirement and lockfile. Build the image from the backend directory so the Dockerfile's relative copy paths resolve correctly:

```bash
cd backend
docker build -t plant-disease-advisor .
mkdir -p models data
```

Run the container, keeping downloaded model weights and application data on the host:

```bash
docker run --rm \
  -p 8000:8080 \
  --env-file .env \
  -v "$PWD/models:/app/models" \
  -v "$PWD/data:/app/data" \
  -e VISION_MODEL_PATH=/app/models/plant_disease.pt \
  -e CHROMA_PERSIST_DIR=/app/data/vector_store \
  -e DATABASE_URL=sqlite:////app/data/plant_disease.db \
  plant-disease-advisor
```

The container listens on port `8080` by default; the command maps it to port `8000` on the host. The backend `.env` is not copied into the image. Do not bake secrets into the image; supply them at runtime. For a hosted deployment, configure CORS, authentication, secrets, and persistent storage appropriately—the current API allows all CORS origins for local integration.

## API overview

All routes use the `/api/v1` prefix. Open `/docs` on the running backend for the generated schema and interactive requests.

| Method | Route | Input | Purpose |
| --- | --- | --- | --- |
| `GET` | `/health` | — | Return backend health and timestamp. |
| `POST` | `/diagnose` | Multipart `file`; optional `language` | Return top-three predictions, Grad-CAM images, and explanation fields. |
| `POST` | `/treatment` | JSON treatment request | Return immediate, this-week, and prevention guidance. |
| `POST` | `/voice/stt` | Multipart `file`; optional `language` | Transcribe uploaded audio. |
| `POST` | `/voice/tts` | Form fields `text`, optional `language` | Stream synthesized audio. |
| `GET` | `/voice/tts` | Query parameters `text`, optional `language` | Stream synthesized audio for browser audio clients. |
| `POST` | `/feedback` | JSON feedback request | Save helpfulness feedback for a diagnosis. |
| `GET`, `POST` | `/test` | — | Run the backend integration suite and return its logs. |

Example treatment request:

```json
{
  "crop": "tomato",
  "disease_name": "early blight",
  "language": "en",
  "growth_stage": "seedling",
  "severity": "few leaves",
  "irrigation": "drip",
  "fungicide_access": "organic only",
  "weather": "warm & humid"
}
```

Example diagnosis upload with `curl`:

```bash
curl -X POST http://127.0.0.1:8000/api/v1/diagnose \
  -F "file=@./leaf.jpg" \
  -F "language=en"
```

## Tests and builds

Run the backend integration suite from `backend/`:

```bash
uv run python test_suite.py
```

Without an OpenAI API key, the suite skips its live LLM, embeddings, and RAG checks and reports a partial offline verification. With a key, it makes live API requests. The model check also depends on local/downloadable model weights. The `/api/v1/test` route runs this same suite.

Run frontend type-checking and production build from `frontend/`:

```bash
pnpm run type-check
pnpm run build
```

`pnpm run build` runs both the Vue/TypeScript type-check and Vite production build.

## Configuration and data

- `OPENAI_API_KEY`: optional key for OpenAI-backed leaf validation, RAG embeddings and completion, speech transcription, and speech synthesis. When configured, uploaded images used for leaf validation and relevant text/audio requests are sent to the configured OpenAI services.
- `LLM_MODEL`: chat/vision model name; defaults to `gpt-5.4-nano`.
- `VISION_MODEL_PATH`: model checkpoint path; defaults to `./models/plant_disease.pt`.
- `CHROMA_PERSIST_DIR`: persistent Chroma store path; defaults to `./data/vector_store`.
- `DATABASE_URL`: SQLAlchemy database URL; defaults to `sqlite:///./plant_disease.db`.
- `API_HOST` and `API_PORT`: host/port used by `python main.py`; the documented Uvicorn command sets its host and port directly.

Paths are resolved relative to the backend process's working directory unless an absolute path is supplied. With the local commands above, the default Chroma path is `backend/data/vector_store`; the repository also contains a separate root-level `data/vector_store` database, which is not the backend's default path. SQLite stores diagnosis and feedback records; Chroma stores handbook embeddings. Avoid committing `.env` files, model weights, or local database data.

## Limitations

- The classifier is trained for PlantVillage leaf classes; results may not generalize to field photos, other crops, or unfamiliar conditions.
- If the model is missing or cannot load, the diagnosis endpoint returns a mock tomato prediction. That response is a fallback and must not be treated as a classification.
- Without `OPENAI_API_KEY`, leaf-image validation is skipped, treatment advice falls back to static sample plans, and speech services are offline/fallback implementations.
- Grad-CAM visualizations are explanations of model activation, not proof that a highlighted region is the true cause of disease.
- Treatment suggestions are generated or sample content and may not account for local regulations, product labels, or current field conditions. Verify guidance with a qualified local source.
- The API currently enables wildcard CORS and has no authentication; it is intended for development and requires security hardening before public deployment.
