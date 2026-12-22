# Nexora-AI

Nexora-AI is an open-source agentic AI chatbot built with Python, FastAPI, LangGraph, LangChain, Google Gemini, Tavily, ChromaDB, and SQLite.

It supports real-time streaming chat, document uploads, retrieval-augmented generation (RAG), web search, conversation memory, voice dictation, and a modern web UI.

## Features

- Chat with an AI agent powered by Google Gemini (`gemini-3.5-flash-lite`)
- Stream responses in real time
- Upload documents such as PDF, DOCX, TXT, MD, PY, and CSV
- Use uploaded files as context through RAG
- Search the web with Tavily for current information
- Store and recall conversation history and long-term memory
- Modern FastAPI-based web interface with Markdown rendering and voice dictation
- Docker-ready deployment
- AWS CI/CD support using GitHub Actions, ECR, and EC2

## Project Overview

This project combines:

- **FastAPI** for the backend server and streaming API endpoints
- **Jinja2** for rendering the frontend UI
- **LangGraph** for agent orchestration
- **LangChain** for tools, messages, and RAG workflow
- **Google Gemini** as the LLM provider
- **Tavily** for web search
- **ChromaDB** for vector search over uploaded documents
- **SQLite** for conversation history and persistence
- **Docker** for containerized deployment

## Prerequisites

Make sure you have the following installed:

- Python 3.12
- `pip` or `conda`
- Git
- Google API key for Gemini
- Tavily API key for web search

Optional for deployment:

- Docker
- AWS account
- Amazon ECR repository
- EC2 instance
- GitHub Actions self-hosted runner

## Getting Started

### 1. Clone the repository
```bash
git clone [https://github.com/PriyanshuBisht15/Nexora-AI.git](https://github.com/PriyanshuBisht15/Nexora-AI.git)
```

### 2. Navigate to the project directory
```bash
cd Nexora-AI
```

### 3. Create a virtual environment
Using Conda:
```bash
conda create -n Nexora-AI python=3.12 -y
```

### 4. Activate the virtual environment
```bash
conda activate Nexora-AI
```

### 5. Install dependencies
```bash
python -m pip install -r requirements.txt -v
```

## Environment Variables

Create a `.env` file in the project root directory:

```env
GOOGLE_API_KEY=your_google_api_key
GOOGLE_MODEL=gemini-3.5-flash-lite
TAVILY_API_KEY=your_tavily_api_key
LANGSMITH_TRACING=false
LANGSMITH_ENDPOINT=[https://api.smith.langchain.com](https://api.smith.langchain.com)
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=Nexora-AI
```

If you do not want to use LangSmith tracing, keep:

```env
LANGSMITH_TRACING=false
```

## Run Locally

Start the FastAPI app:

```bash
python app.py
```

The app will be available at:

```text
[http://127.0.0.1:8080](http://127.0.0.1:8080)
```

## Project Structure

```text
Nexora-AI/
│
├── app.py                  # FastAPI app and streaming chat endpoints
├── agent.py                # LangGraph agent setup and tool orchestration
├── database.py             # Conversation and persistence logic
├── rag.py                  # Document ingestion and RAG logic
├── tools.py                # Agent tools such as web search, memory, and RAG
├── requirements.txt        # Python dependencies
├── Dockerfile              # Docker image configuration
├── .dockerignore           # Docker ignore rules
│
├── templates/
│   └── index.html          # Frontend UI
│
├── uploads/                # Uploaded documents
├── data/                   # SQLite database and app data
└── chroma_db/              # ChromaDB vector database storage
```

## Docker Deployment

### 1. Build the Docker image
```bash
docker build -t nexora-ai .
```

### 2. Run the Docker container
```bash
docker run -d \
  --name nexora-ai \
  --restart always \
  -p 8080:8080 \
  --env-file .env \
  nexora-ai
```

The app will be available at:

```text
http://localhost:8080
```

## AWS CI/CD Deployment with GitHub Actions

This project can be deployed to AWS using:

- GitHub Actions
- Amazon ECR
- Amazon EC2
- Docker
- GitHub self-hosted runner

### 1. Create an IAM User
Create an IAM user for deployment and attach the following policies:

- `AmazonEC2ContainerRegistryFullAccess`
- `AmazonEC2FullAccess`

You can also use a more restricted custom IAM policy for production.

### 2. Create an ECR Repository
Create an Amazon ECR repository.

Example full ECR image URI:
```text
<account-id>[.dkr.ecr.us-east-1.amazonaws.com/nexora-ai](https://.dkr.ecr.us-east-1.amazonaws.com/nexora-ai)
```

For GitHub Secrets, only save the repository name:
```env
ECR_REPO=nexora-ai
```

Do not save the full ECR URI as `ECR_REPO`.

### 3. Create an EC2 Instance
Create an Ubuntu EC2 instance.

Recommended inbound security group rule:
- **Type:** Custom TCP
- **Port:** 8080
- **Source:** `0.0.0.0/0`

### 4. Install Docker on EC2
Connect to your EC2 instance and run:

```bash
sudo apt-get update -y
sudo apt-get upgrade -y
curl -fsSL [https://get.docker.com](https://get.docker.com) -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker ubuntu
newgrp docker
docker --version
```

### 5. Configure EC2 as a GitHub Self-Hosted Runner
Go to your GitHub repository:

`Settings → Actions → Runners → New self-hosted runner`

Select **Linux** and follow the commands shown by GitHub.

After setup, start the runner:
```bash
./run.sh
```

For production, you can configure the runner as a service:
```bash
sudo ./svc.sh install
sudo ./svc.sh start
```

## GitHub Secrets

Add the following secrets in your GitHub repository:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_DEFAULT_REGION
ECR_REPO

GOOGLE_API_KEY
GOOGLE_MODEL
TAVILY_API_KEY
LANGSMITH_TRACING
LANGSMITH_ENDPOINT
LANGSMITH_API_KEY
LANGSMITH_PROJECT
```

Path:

`GitHub Repository → Settings → Secrets and variables → Actions → New repository secret`

Example:
```env
AWS_DEFAULT_REGION=us-east-1
ECR_REPO=nexora-ai
GOOGLE_MODEL=gemini-3.5-flash-lite
LANGSMITH_TRACING=false
LANGSMITH_ENDPOINT=[https://api.smith.langchain.com](https://api.smith.langchain.com)
LANGSMITH_PROJECT=Nexora-AI
```

## GitHub Actions Workflow

Create this file:

```text
.github/workflows/cicd.yaml
```

This workflow will:
1. Build your Docker image
2. Push the image to Amazon ECR
3. Pull the latest image on EC2
4. Stop the old container
5. Run the new container

## Usage

After running locally or deploying to AWS:

1. Open the app in your browser.
2. Start chatting with the AI assistant.
3. Upload documents to use them as context.
4. Ask questions about uploaded files.
5. Ask current-information questions to trigger web search.
6. Continue conversations with saved chat history.

## Example Questions

- Summarize the uploaded PDF.
- Search the web for the latest AI agent news.
- Based on my uploaded document, what are the key points?
- Calculate `125 * 48 / 6`.

## Notes

- Do not commit your `.env` file to GitHub.
- Keep API keys inside GitHub Secrets for deployment.
- For production, avoid using `reload=True` in Uvicorn.
- Make sure port `8080` is open in your EC2 security group.
- Rotate any API keys that were accidentally exposed publicly.

## Contributing

Contributions are welcome.

To contribute:
1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Submit a pull request.

## License

This project is open source under the Apache License 2.0. Check the `LICENSE` file in the repository for details.

![alt text](image.png)