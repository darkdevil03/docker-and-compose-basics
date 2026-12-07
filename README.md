<div align="center">

<h1>🐳 Container Learning Lab</h1>

<h3>A hands-on journey through Docker &amp; Docker Compose</h3>

<p>
  <a href="https://www.docker.com/"><img alt="Docker: Containerization" src="https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&amp;logoColor=white"></a>
  <a href="https://docs.docker.com/compose/"><img alt="Docker Compose: Multi-container" src="https://img.shields.io/badge/Docker%20Compose-Multi--container-1D63ED?logo=docker&amp;logoColor=white"></a>
  <a href="https://www.python.org/"><img alt="Python and FastAPI" src="https://img.shields.io/badge/Python-FastAPI-3776AB?logo=python&amp;logoColor=white"></a>
</p>

<p><strong>From your first API container to a complete, multi-service RAG application.</strong></p>

<p><a href="#learning-path">Learning path</a> · <a href="#windows-setup-wsl-2--docker-desktop">Windows setup</a> · <a href="#run-the-chapters">Run the chapters</a></p>

</div>

Learn Docker by building up from a small FastAPI service to a multi-container retrieval-augmented generation (RAG) application. Each numbered chapter focuses on a practical container concept; the final project combines **FastAPI**, **Redis**, **Streamlit**, **ChromaDB**, **Sentence Transformers**, and **Groq**.

> **Learning path:** start with the local API, containerize it, improve its build and persistence, then compose services into complete applications.

---

## Contents

- [Learning path](#learning-path)
- [Windows setup: WSL 2 + Docker Desktop](#windows-setup-wsl-2--docker-desktop)
- [Prerequisites](#prerequisites)
- [Run the chapters](#run-the-chapters)
- [Capstone: Telecom RAG chatbot](#capstone-telecom-rag-chatbot)
- [Architecture](#architecture)
- [Docker concepts](#docker-concepts)
- [Useful commands](#useful-commands)

---

## Learning path

| Chapter | Directory | Focus | Outcome |
|---:|---|---|---|
| 0 | `00-api-baseline` | Baseline | A minimal FastAPI app to run locally; this chapter has no `Dockerfile`. |
| 1 | `01-container-basics` | Dockerfile fundamentals | Build and run an API image using `FROM`, `WORKDIR`, `COPY`, `RUN`, and `CMD`. |
| 2 | `02-build-cache` | Build cache | Order Dockerfile instructions to reuse the dependency-install layer. |
| 3 | `03-volume-persistence` | Persistent data | Keep a file-backed request counter in a named volume. |
| 4 | `04-multi-stage-build` | Multi-stage builds | Run tests in a build stage and copy only runtime dependencies into the final image. |
| 5 | `05-compose-services` | Compose | Connect a FastAPI API to Redis with service discovery and a persistent volume. |
| 6 | `06-rag-capstone` | Capstone | Run a Streamlit RAG app, embedding API, and ChromaDB; optionally use GPU embeddings. |

---

## Windows setup: WSL 2 + Docker Desktop

On Windows, install and configure **WSL 2 with Ubuntu first**, then install Docker Desktop and enable its WSL integration. The commands below are run in **PowerShell** unless noted.

***

### 1. Install WSL 2 and Ubuntu

Check that your Windows version meets the [Docker Desktop system requirements](https://docs.docker.com/desktop/setup/install/windows-install/#system-requirements) and that hardware virtualization is enabled in your PC's BIOS/UEFI. Open PowerShell **as Administrator** and install WSL with Ubuntu:

```powershell
wsl --install -d Ubuntu
```

Restart Windows if prompted. Launch **Ubuntu** from the Start menu and create your Linux username and password when asked. Then, in PowerShell, update WSL, make WSL 2 the default for future distributions, and check Ubuntu's version:

```powershell
wsl --update
wsl --set-default-version 2
wsl --list --verbose
```

Confirm that the `Ubuntu` row shows version `2`. If it shows version `1`, convert it with `wsl --set-version Ubuntu 2` and check again.

***

### 2. Install and configure Docker Desktop

1. Download and install [Docker Desktop for Windows](https://docs.docker.com/desktop/setup/install/windows-install/). Use the WSL 2 backend if the installer asks which backend to use.
2. Start Docker Desktop from the Windows Start menu. In **Settings → General**, enable **Use the WSL 2 based engine** if it is not already enabled, then select **Apply**.
3. In **Settings → Resources → WSL Integration**, enable **Ubuntu** and select **Apply**. If WSL Integration is not shown, switch Docker Desktop to **Linux containers**.

When using Docker Desktop's WSL integration, do not separately install Docker Engine inside Ubuntu; the Desktop-managed engine provides the Docker CLI and daemon connection.

***

### 3. Verify the installation

Wait until Docker Desktop reports that it is running, then run these commands in PowerShell:

```powershell
docker --version
docker compose version
docker run --rm hello-world
```

To verify that Ubuntu can use Docker too, open Ubuntu (or run `wsl -d Ubuntu`) and run `docker --version` and `docker compose version` there. For troubleshooting and additional setup details, see Microsoft's [WSL installation guide](https://learn.microsoft.com/en-us/windows/wsl/install) and Docker's [WSL 2 integration guide](https://docs.docker.com/desktop/features/wsl/).

---

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) on Windows or macOS, or Docker Engine with the Compose v2 plugin on Linux.
- Python 3.12 or later only to run chapter 0 locally. The containerized chapters build their runtime images with Docker.
- A [Groq API key](https://console.groq.com/keys) to generate answers in the chapter 6 chatbot.
- An NVIDIA GPU and [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/) only for the optional GPU embedding service.

---

## Run the chapters

Run the following commands from the repository root unless a step says otherwise. Stop a foreground server with `Ctrl+C` before starting another chapter that uses the same host port. Directory-change commands use shell-neutral paths; activate the Python environment with the command for your platform.

***

### Chapter 0 — Run the API locally

This baseline is not containerized. Create and activate a virtual environment in `00-api-baseline`, then install the requirements and launch the app:

```powershell
cd 00-api-baseline
python -m venv .venv
```

Activate the environment using the command for your shell.

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```sh
# macOS/Linux
source .venv/bin/activate
```

Then start the API:

```powershell
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

***

### Chapters 1–4 — Build and run single-container examples

Each chapter has its own build context. From the repository root, enter the chapter directory before building.

**Chapter 1 — Dockerfile fundamentals**

```powershell
cd 01-container-basics
docker build -t container-lab:chapter-1 .
docker run --rm -p 8000:8000 container-lab:chapter-1
```

**Chapter 2 — Layer caching**

```powershell
cd 02-build-cache
docker build -t container-lab:chapter-2 .
docker run --rm -p 8000:8000 container-lab:chapter-2
```

**Chapter 3 — Persistent volume**

```powershell
cd 03-volume-persistence
docker build -t container-lab:chapter-3 .
docker run --rm -p 8000:8000 -v counter-data:/data container-lab:chapter-3
```

Call `http://localhost:8000/count` to increment the counter. The `counter-data` volume keeps the counter when the container is removed and recreated.

**Chapter 4 — Multi-stage build and test gate**

```powershell
cd 04-multi-stage-build
docker build -t container-lab:chapter-4 .
docker run --rm -p 8000:8000 container-lab:chapter-4
```

The image build runs `test_main.py`; a failed test fails the build. After a successful build, the command above starts the runtime image.

The APIs expose `/` and `/health`; chapters 3 and 5 also expose `/count`. Open [http://localhost:8000/docs](http://localhost:8000/docs) for the interactive FastAPI documentation when a chapter's API is running.

***

### Chapter 5 — FastAPI and Redis with Compose

```powershell
cd 05-compose-services
docker compose up --build
```

In another terminal or browser, visit [http://localhost:8000/count](http://localhost:8000/count) to increment the Redis-backed counter.

Stop the stack with `Ctrl+C`, then run `docker compose down` and `docker compose up` from `05-compose-services` to confirm that the Redis data survives container recreation. Compose builds the API image as `container-lab:chapter-5`; Redis data is stored in the `redis-data` named volume. The default host port is `8000`; set `API_PORT` before starting Compose to change it:

```powershell
# Windows PowerShell
$env:API_PORT = "9000"
```

```sh
# macOS/Linux
export API_PORT=9000
```

***

### Chapter 6 — Telecom RAG chatbot

From the repository root, create the local environment file and add your Groq key. Do not commit the populated `.env` file.

```powershell
cd 06-rag-capstone
cp rag-app/.env.example rag-app/.env
```

Edit `rag-app/.env` and replace the example value with your key:

```dotenv
GROQ_API_KEY=your_groq_api_key
```

Build and start all three services:

```powershell
docker compose up --build
```

In a second terminal opened in `06-rag-capstone`, ingest the sample FAQ, support tickets, and guide PDF into ChromaDB. Run these once after starting the services, and again if the source data changes:

```powershell
docker compose run --rm rag-app python -m src.ingest.faq
docker compose run --rm rag-app python -m src.ingest.tickets
docker compose run --rm rag-app python -m src.ingest.pdf
```

Open [http://localhost:8501](http://localhost:8501) and ask a question after ingestion completes. The app uses the local embedding service and ChromaDB for retrieval, and the Groq API to generate responses.

***

#### Optional: GPU embeddings

The GPU override configures only the embeddings service to use CUDA. It requires a working NVIDIA container runtime and a compatible GPU.

```powershell
docker compose -f compose.yaml -f compose.gpu.yaml up --build
```

Use the same combined Compose files when running ingestion commands in GPU mode, for example:

```powershell
docker compose -f compose.yaml -f compose.gpu.yaml run --rm rag-app python -m src.ingest.faq
```

---

## Architecture

The chapter 6 services communicate over the Compose network using service names. The Streamlit app is published on port `8501`; ChromaDB data persists in the `chroma-data` named volume.

| Service | Image | Responsibility |
|---|---|---|
| `rag-app` | `telecom-rag-app:v1` (built from `rag-app/`) | Streamlit interface, retrieval pipeline, and response generation. |
| `embeddings` | `telecom-embeddings:cpu` or `telecom-embeddings:gpu` | FastAPI service exposing `/embed` and `/health`; loads `all-MiniLM-L6-v2`. |
| `chroma` | `chromadb/chroma:latest` | Vector database storing the ingested document chunks. |

The ingestion scripts create three Chroma collections: `faq` from `faq.csv`, `tickets` from `tickets.db`, and `guides` from the telecom guide PDF. The retriever combines these collections when answering questions.

---

## Docker concepts

- Dockerfile instructions and image build contexts.
- Dependency-first layer ordering and `.dockerignore`.
- Named volumes for data that must outlive a container.
- Multi-stage builds with tests as a build gate.
- BuildKit cache mounts and frozen `uv` dependency syncs.
- Compose service-name networking, environment configuration, startup dependencies, and resource limits.
- Compose override files and NVIDIA GPU device reservations.

---

## Useful commands

Run these commands from the relevant chapter directory:

```powershell
docker compose ps                 # List services
docker compose logs -f rag-app    # Follow the RAG app logs (chapter 6)
docker compose down               # Stop and remove containers; keep named volumes
docker compose down -v            # Also remove named volumes and their data
docker image ls                   # List local images
```

> **Data warning:** `docker compose down -v` permanently removes the Compose-managed Redis or ChromaDB volume data for that project.

Follow the chapters in order for a progressive path, or explore a chapter independently when you need a specific Docker example.


