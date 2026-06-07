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
