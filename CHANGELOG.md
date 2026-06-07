# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Unreleased]

### Added
- LangGraph multi-agent compliance workflow (`graph/workflow.py`, `graph/nodes.py`)
- Azure Video Indexer service client (`services/video_indexer.py`)
- FastAPI REST server for compliance audit endpoints (`api/server.py`)
- OpenTelemetry tracing and metrics integration (`api/telemetry.py`)
- Azure Functions serverless trigger (`azure_functions/function_app.py`)
- Azure AI Search document indexing script (`scripts/index_documents.py`)
- CLI simulation entry point (`main.py`)
- Containerized backend via Dockerfile
- Project dependency management with `uv` and `pyproject.toml`
