# Codebase Structure

This page describes the internal organization of the AI Assistant backend and the responsibility of each module.

---

## app/

The `app/` directory contains the core application logic.

- `annotation_graph/`  
  Graph schema definitions, entity typing, and annotation logic.

- `llm_handle/`  
  Abstraction layer for LLM providers, model routing, and invocation logic.

- `prompts/`  
  Prompt templates used to produce structured and constrained LLM outputs.

- `rag/`  
  Retrieval-Augmented Generation logic, including vector search and context assembly.

- `hypothesis_generation/`  
  Workflows for hypothesis generation and exploratory biological reasoning.

- `Galaxy_integration/`  
  Integration with Galaxy servers and Galaxy-related bioinformatics tools.

- `biogpt_agent/`  
  Fine-tuned BioGPT agent for common biology grounding and domain-specific questions.

- `storage/`  
  Persistence layer and intermediate data storage.

- `lib/`  
  Authentication helpers and shared utility functions.

- `routes.py`  
  API route definitions and request entry points.

- `main.py`  
  Application bootstrap and wiring of core components and agents.

---

## config/

Configuration files, including schema configuration for annotation and graph structures.

---

## helper/

Helper scripts for user authentication and access token generation.

---

## tests/

Unit and integration test files.

---

## Top-Level Files

- `run.py`  
  Application entry point used to start the server.

- `Dockerfile`  
  Defines the container image for the AI Assistant service.

- `docker-compose.yml`  
  Orchestrates the AI Assistant and its dependent services.

- `pyproject.toml`  
  Dependency and project configuration.

- `sample_data.json`, `faq_sample_data.json`  
  Example input data for testing and development.

---
## Execution Flow (High Level)

1. A request enters the system via `routes.py`.

2. The request is parsed and routed through `main.py`, which orchestrates agent selection and execution.

3. Language models are invoked through the `llm_handle/` module for intent detection, structured request generation, and response synthesis.

4. Based on the question type, one or more of the following components may be invoked **in parallel**:

   - **Graph and vector retrieval**  
     Requests requiring structured biological data are handled via `annotation_graph/` and `rag/`.

   - **General biological knowledge**  
     Broad domain questions may be handled by the `biogpt_agent/`.

   - **Galaxy tool recommendations**  
     Questions involving bioinformatics workflows or tooling trigger `Galaxy_integration/`.

   - **Hypothesis generation**  
     Exploratory or speculative questions invoke the `hypothesis_generation/` module.

   - **Platform or documentation questions**  
     Queries about the platform itself are handled through RAG-based retrieval.

   Multiple components may be executed for the same query, and their outputs are combined as needed.

5. Results from all executed components are synthesized into a final response and returned to the client.

---