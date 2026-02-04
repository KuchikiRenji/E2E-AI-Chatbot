# E2E AI Chatbot – End-to-End RAG Chatbot with GPT4All & FastAPI

[![Flake8 lint](https://github.com/KuchikiRenji/E2E-AI-Chatbot/actions/workflows/lint.yml/badge.svg)](https://github.com/KuchikiRenji/E2E-AI-Chatbot/actions/workflows/lint.yml)
[![GitHub stars](https://img.shields.io/github/stars/KuchikiRenji/E2E-AI-Chatbot.svg?style=social)](https://github.com/KuchikiRenji/E2E-AI-Chatbot/stargazers)
[![MIT License](https://img.shields.io/github/license/KuchikiRenji/E2E-AI-Chatbot.svg)](https://github.com/KuchikiRenji/E2E-AI-Chatbot/blob/master/LICENSE.txt)

**End-to-end AI chatbot** for document Q&A: ask questions in natural language and get answers from your private documents. Built with **GPT4All** (local LLM), **FastAPI**, **Gradio**, **MongoDB**, **Elasticsearch**, and **Redis**—runs fully offline on your machine.

---

## Table of Contents

- [What is E2E AI Chatbot?](#what-is-e2e-ai-chatbot)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
- [Installation](#installation-requirements)
- [Pipeline & Architecture](#pipeline--architecture)
- [User Interface](#user-interface-app)
- [Model](#model)
- [Database & Ingest](#database)
- [Search (Elasticsearch)](#search)
- [Cache (Redis)](#cache-chat-history)
- [Credits & Contact](#credits--contact)

---

## What is E2E AI Chatbot?

**E2E AI Chatbot** is an open-source **document question-answering chatbot** that works in any domain. You upload PDFs (or use existing documents), and the bot answers questions using **GPT4All** running locally—no cloud API keys required. It uses **Retrieval-Augmented Generation (RAG)** with **Elasticsearch** for search and **MongoDB** for storage.

- **Gradio** – Build customizable UI around ML models (NLP, inputs/outputs).
- **GPT4All** – Train and run instruction-tuned LLMs locally on consumer CPUs (AVX/AVX2). Models are 3–8GB files you download and plug in; maintained by Nomic AI.

---

## Features

- **Local LLM** – GPT4All runs offline; no OpenAI or cloud dependency.
- **Document Q&A** – Ingest PDFs and ask questions over your private docs.
- **FastAPI + Gradio** – Modern backend and low-code UI.
- **Docker** – One-command run with `docker compose up`.
- **Redis** – Cached chat history (e.g. ~97s → ~0.5s per repeated question).
- **MongoDB** – Store and manage documents.
- **Elasticsearch + Kibana** – Full-text search and monitoring.
- **Logstash** – Data pipeline from MongoDB to Elasticsearch.
- **Pre-commit & lint** – Flake8, Black, isort for code quality.

---

## Tech Stack

| # | Technology | Role |
|:-:|:-----------|:-----|
| 1 | Python | Main language |
| 2 | FastAPI | Web backend |
| 3 | Gradio | UI (low-code) |
| 4 | Docker | Packaging & run |
| 5 | GPT4All | Local LLM |
| 6 | Redis | Chat history cache |
| 7 | MongoDB | Document store |
| 8 | Mongo Express | DB UI |
| 9 | Logstash | Data migration |
| 10 | Elasticsearch | Search engine |
| 11 | Kibana | Search/monitoring UI |
| 12 | Nginx | HTTP/reverse proxy (planned) |
| 13 | Kubernetes | Orchestration (planned) |
| 14 | AWS/Azure | Cloud (planned) |
| 15 | Pre-commit | Linting |

---

## Quick Start

**Prerequisites:** 8 GiB RAM minimum, CPU with AVX/AVX2.

```bash
# 1. Clone and setup (Poetry)
git clone https://github.com/KuchikiRenji/E2E-AI-Chatbot.git
cd E2E-AI-Chatbot
chmod u+x ./setup.sh
bash ./setup.sh

# 2. Start services (MongoDB, Redis, Elasticsearch, Kibana, Logstash)
docker compose -f docker-compose-service.yml up -d

# 3. Run the app
poetry run python app.py --host 0.0.0.0 --port 8071
# Or with Docker only:
# docker compose up
```

Open **http://localhost:8071**. Login: `admin` / `admin`.

---

## Installation Requirements

- **Minimum:** 8 GiB RAM, CPU with AVX or AVX2.
- For full internal package linting: uncomment line 8 in `pyproject.toml`:  
  `packages = [{include = "**"}]`.

**With Poetry:**

```bash
chmod u+x ./setup.sh
bash ./setup.sh
```

**With pip:**

```bash
pip install poetry
poetry shell
poetry install
```

**Run stack + app:**

```bash
docker compose -f docker-compose-service.yml up
poetry run python app.py --host 0.0.0.0 --port 8071
```

**Run with Docker only:**

```bash
docker compose up
```

---

## Pipeline & Architecture

**Current pipeline:**

![E2E AI Chatbot pipeline – FastAPI, Gradio, GPT4All, MongoDB, Elasticsearch, Redis](https://user-images.githubusercontent.com/78080480/241518928-57c61fef-f4fb-4c17-a095-4748d79c3b87.png)

**Roadmap:**

- [x] FastAPI & Gradio backend
- [x] Dockerized app
- [x] UI for file ingest
- [x] Login page
- [x] Pre-commit & docs
- [ ] Nginx (HTTP/HTTPS)
- [ ] Kubernetes
- [ ] CI/CD (AWS/Azure)

<p align="right"><a href="#e2e-ai-chatbot--end-to-end-rag-chatbot-with-gpt4all--fastapi">↑ Back to top</a></p>

---

## User Interface App

```bash
make run
```

**URL:** http://localhost:8071

**Login (default):**

- **Account:** `admin`
- **Password:** `admin`

**Login screen:**

![E2E AI Chatbot login page](https://user-images.githubusercontent.com/78080480/274474984-f9902c39-bc0a-42f0-95d0-3fe3c0ebefda.png)

**Chatbot UI:**

![E2E AI Chatbot chat interface](https://user-images.githubusercontent.com/78080480/241147184-0c3bea3e-e19f-4532-863d-d5ddd112dea6.png)

**New version:**

![E2E AI Chatbot updated UI](https://user-images.githubusercontent.com/78080480/274782483-431171ec-c311-4754-bd58-8fb8ec79afd7.png)

**Ingest PDF:**

![E2E AI Chatbot PDF ingest](https://user-images.githubusercontent.com/78080480/274973411-23083447-f653-4ff4-b03c-57e4c19ac3e5.png)

---

## Model

- **GPT4All** – Commercially licensable model based on GPT-J, trained by Nomic AI on the GPT4All dataset. Used as the local LLM for answers.

---

## Database

- **MongoDB** – http://localhost:27017

**Ingest documents into MongoDB:**

```bash
poetry run python src/ingest_database.py --mongodb-host "mongodb://localhost:27017/" --data-path "static/pdf/"
```

**Mongo Compass (Windows):**

![MongoDB Compass – E2E AI Chatbot](https://user-images.githubusercontent.com/78080480/240465436-6cd732a7-bfd7-41ea-8da5-f7d9e36908fc.png)

**Mongo Express:** http://localhost:8081

![Mongo Express – E2E AI Chatbot](https://user-images.githubusercontent.com/78080480/241128094-d9b4469b-9a1e-4b7f-a0fd-1037a1bdeda5.png)

---

## Data Migration

**Logstash:** http://localhost:9600

![Logstash pipeline – E2E AI Chatbot](https://user-images.githubusercontent.com/78080480/241519101-e22b955d-b072-4362-acb3-fe7ad8e7a746.png)

---

## Search

**Elasticsearch & Kibana** – Index documents for RAG search.

```bash
poetry run python src/ingest_search.py --mongodb-host "mongodb://localhost:27017/" --es-host "http://localhost:9200/" --index_name "document"
```

- **Elasticsearch:** http://localhost:9200  
- **Kibana:** http://localhost:5601

![Kibana – E2E AI Chatbot search](https://user-images.githubusercontent.com/78080480/240532984-f66cc3c3-a20b-4d93-a421-8553cec5dc46.png)

---

## Cache Chat History

Redis caches chat history so repeated questions are fast (~0.5 s vs ~97 s without cache).

**Without cache (~97 s/question):**

![Redis cache – before](https://user-images.githubusercontent.com/78080480/274635995-ebb24e0d-1038-47ec-b63e-3ea94eeb67a1.png)

**With cache (~0.5 s/question):**

![Redis cache – after](https://user-images.githubusercontent.com/78080480/274638446-c9d7037a-e295-4773-b08e-2bf3996fef2c.png)

---

## Credits & Contact

**Author & maintainer**

- **KuchikiRenji**
- **Email:** [KuchikiRenji@outlook.com](mailto:KuchikiRenji@outlook.com)
- **GitHub:** [github.com/KuchikiRenji](https://github.com/KuchikiRenji)
- **Discord:** `kuchiki_renji`

**Project**

- **Repository:** [github.com/KuchikiRenji/E2E-AI-Chatbot](https://github.com/KuchikiRenji/E2E-AI-Chatbot)

**Acknowledgments**

- [LangChain](https://github.com/hwchase17/langchain)
- [GPT4All (Nomic AI)](https://github.com/nomic-ai/gpt4all)

<p align="right"><a href="#e2e-ai-chatbot--end-to-end-rag-chatbot-with-gpt4all--fastapi">↑ Back to top</a></p>
