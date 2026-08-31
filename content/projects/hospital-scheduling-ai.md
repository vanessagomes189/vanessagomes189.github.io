---
title: "Hospital Scheduling Agentic AI"
description: "Real-world Agentic AI project developed for orthopedic surgery scheduling at Hospital de Santo António in Porto, using real hospital scheduling data and combining a multi-agent architecture, retrieval-augmented generation and a metaheuristic-based optimization engine."
weight: 5

categories:
  - "Artificial Intelligence"

tags:
  - Agentic AI
  - Multi-Agent Systems
  - RAG
  - Supabase
  - Optimization
  - n8n
---

This real-world Agentic AI project was developed to support orthopedic surgery scheduling at Hospital de Santo António in Porto, using real hospital scheduling data.

The system combines a multi-agent architecture, retrieval-augmented generation and a metaheuristic-based optimization engine to support the generation of hospital schedules. Specialized agents were designed to handle different stages of the scheduling workflow, integrating contextual information retrieval with optimization.

## Models

- **LLM:** `llama3.3:latest` via Ollama
- **Embedding model:** `nomic-embed-text:latest`

## n8n Workflow Overview

The system was implemented as a multi-agent workflow in n8n, combining agent routing, contextual retrieval, memory, PostgreSQL/PGVector components and local models served through Ollama.

The workflow below shows part of the implemented orchestration, including the classifier agent, consultation agent and RAG components used to retrieve contextual scheduling information.

![Hospital Scheduling Agentic AI n8n workflow](/img/n8n-pcd.png)