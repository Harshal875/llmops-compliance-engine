# LLMOps Compliance Engine

> AI-powered brand compliance auditing pipeline using LangGraph, Azure AI, and OpenTelemetry.

## Overview

The **LLMOps Compliance Engine** is an end-to-end automated system that audits video and document content against brand guidelines. It uses a multi-agent LangGraph workflow to analyze content, detect violations, and generate structured compliance reports.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Compliance Pipeline                      │
│                                                             │
│  Video URL ──► Video Indexer ──► Transcript Extraction      │
│                                          │                  │
│                                          ▼                  │
│                              Brand Guidelines (RAG)         │
│                                          │                  │
│                                          ▼                  │
│                              LangGraph Workflow             │
│                         ┌────────────────────────┐         │
│                         │  analyze_transcript     │         │
│                         │  check_brand_guidelines │         │
│                         │  generate_report        │         │
│                         └────────────────────────┘         │
│                                          │                  │
│                                          ▼                  │
│                              Compliance Report (JSON)       │
└─────────────────────────────────────────────────────────────┘
```

### Key Components

| Component | Description |
|-----------|-------------|
| `backend/src/graph/` | LangGraph nodes, state, and workflow |
| `backend/src/services/` | Azure Video Indexer client |
| `backend/src/api/` | FastAPI REST server |
| `azure_functions/` | Serverless Azure Function trigger |
| `backend/scripts/` | Azure AI Search indexing utilities |

## Prerequisites

- Python 3.11+
- [uv](https://docs.astral.sh/uv/) package manager
- Azure subscription with the following services:
  - Azure OpenAI (GPT-4o deployment)
  - Azure AI Search
  - Azure Video Indexer
  - Azure Application Insights (optional, for telemetry)

## Setup

```bash
# Clone the repository
git clone git@github.com:Harshal875/llmops-compliance-engine.git
cd llmops-compliance-engine

# Install dependencies
uv sync

# Copy and fill in environment variables
cp .env.example .env
# Edit .env with your Azure credentials

# Index brand guideline documents
uv run python backend/scripts/index_documents.py

# Run the CLI simulation
uv run python main.py
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `AZURE_OPENAI_ENDPOINT` | Azure OpenAI service endpoint |
| `AZURE_OPENAI_API_KEY` | Azure OpenAI API key |
| `AZURE_OPENAI_DEPLOYMENT` | GPT-4o model deployment name |
| `AZURE_SEARCH_ENDPOINT` | Azure AI Search endpoint |
| `AZURE_SEARCH_KEY` | Azure AI Search admin key |
| `AZURE_SEARCH_INDEX_NAME` | Name of the brand guidelines index |
| `VIDEO_INDEXER_ACCOUNT_ID` | Azure Video Indexer account ID |
| `VIDEO_INDEXER_SUBSCRIPTION_KEY` | Video Indexer subscription key |
