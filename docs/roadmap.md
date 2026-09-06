# sulf-curate — GitHub Milestones, MVPs, and Detailed Issue Breakdown

## Project Vision

sulf-curate is a self-curating AI system that:

* Ingests raw information from multiple sources
* Evaluates relevance, quality, novelty, and trustworthiness
* Organizes and stores curated knowledge
* Continuously improves its own dataset and retrieval quality
* Builds feedback loops for autonomous refinement

The long-term goal is to create an AI-powered knowledge curation engine capable of semi-autonomous research, filtering, tagging, summarization, ranking, and continuous dataset maintenance.

---

# Recommended Repository Structure

```text
sulf-curate/
│
├── apps/
│   ├── api/
│   ├── worker/
│   └── dashboard/
│
├── data/
│   ├── raw/
│   ├── processed/
│   ├── curated/
│   └── evaluations/
│
├── models/
│   ├── embeddings/
│   ├── rerankers/
│   └── classifiers/
│
├── pipelines/
│   ├── ingestion/
│   ├── cleaning/
│   ├── scoring/
│   ├── curation/
│   └── evaluation/
│
├── infra/
│   ├── docker/
│   ├── terraform/
│   └── scripts/
│
├── notebooks/
├── tests/
├── configs/
├── docs/
└── .github/
    └── workflows/
```

---

# Branching Strategy

## Main Branches

```text
main        -> production-ready code
staging     -> integrated testing branch
dev         -> active development
```

## Feature Branch Naming

```text
feature/ingestion-engine
feature/vector-search
feature/auto-tagging
feature/ranking-model
feature/source-deduplication
feature/dashboard-ui
```

## Hotfix Branches

```text
hotfix/fix-memory-leak
hotfix/api-timeout
```

---

# Labels to Create in GitHub

## Priority Labels

* priority:critical
* priority:high
* priority:medium
* priority:low

## Type Labels

* feature
* bug
* infra
* ml
* backend
* frontend
* data
* testing
* documentation
* security
* performance

## Status Labels

* blocked
* ready
* in-progress
* review-needed
* completed

---

# MVP 1 — Foundational Curation Pipeline

## Goal

Build the first working end-to-end system:

* ingest data
* clean data
* generate embeddings
* store documents
* search/retrieve curated information

This MVP proves the core pipeline works.

---

# Milestone: MVP 1 — Core Pipeline

## Deliverables

* Functional ingestion system
* Local vector database
* Embedding generation
* Basic ranking
* Search API
* Initial evaluation metrics

---

# Epic 1 — Project Initialization

## Issue: Initialize Monorepo Structure

### Tasks

* Create repository layout
* Add README
* Configure .gitignore
* Configure pre-commit hooks
* Configure environment variables
* Add requirements.txt or pyproject.toml
* Create Docker base setup

### Acceptance Criteria

* Repo structure finalized
* Development environment reproducible
* Project runs locally

---

## Issue: Configure Development Tooling

### Tasks

* Install Ruff
* Install Black
* Install MyPy
* Configure pytest
* Configure coverage reporting
* Add Makefile commands

### Acceptance Criteria

* Linting passes
* Formatting standardized
* Tests runnable with one command

---

# Epic 2 — Data Ingestion Pipeline

## Issue: Build Raw Document Ingestion Service

### Tasks

* Create ingestion interface
* Support JSON input
* Support TXT input
* Support Markdown input
* Create metadata schema
* Create ingestion logging

### Acceptance Criteria

* Documents load into raw storage
* Metadata preserved
* Failed ingestions logged

---

## Issue: Add Web Source Connector

### Tasks

* Build web scraper abstraction
* Add robots.txt handling
* Add retry handling
* Add timeout handling
* Add rate limiting
* Save raw HTML snapshots

### Acceptance Criteria

* Pages ingest successfully
* Errors handled gracefully
* Raw data reproducible

---

## Issue: Add PDF Parsing Pipeline

### Tasks

* Extract text from PDFs
* Handle OCR fallback
* Preserve section structure
* Store parsing metadata
* Detect malformed PDFs

### Acceptance Criteria

* PDFs parsed with >90% success
* Structured text output available

---

# Epic 3 — Data Cleaning & Normalization

## Issue: Create Text Cleaning Pipeline

### Tasks

* Remove boilerplate
* Normalize whitespace
* Remove duplicate headers
* Strip navigation text
* Normalize unicode
* Remove corrupted text

### Acceptance Criteria

* Cleaned output significantly improved
* Cleaning configurable per source

---

## Issue: Implement Deduplication Engine

### Tasks

* Create exact hash deduplication
* Create fuzzy similarity matching
* Compare embedding similarity
* Add duplicate scoring threshold
* Store duplicate relationships

### Acceptance Criteria

* Duplicate documents flagged correctly
* Near-duplicates detected

---

# Epic 4 — Embeddings & Vector Storage

## Issue: Build Embedding Generation Service

### Tasks

* Add embedding model wrapper
* Batch embedding generation
* Chunk long documents
* Store chunk metadata
* Add retry logic
* Add GPU support option

### Acceptance Criteria

* Embeddings generated consistently
* Chunking strategy documented

---

## Issue: Integrate Vector Database

### Tasks

* Evaluate Chroma vs Qdrant vs Weaviate
* Build vector storage abstraction
* Store embeddings + metadata
* Implement vector indexing
* Add similarity search

### Acceptance Criteria

* Vector retrieval works end-to-end
* Search latency acceptable

---

# Epic 5 — Retrieval & Ranking

## Issue: Create Semantic Search API

### Tasks

* Build FastAPI endpoint
* Add query embedding generation
* Implement top-k retrieval
* Return metadata with results
* Add pagination
* Add filtering support

### Acceptance Criteria

* Semantic retrieval functional
* Results ranked correctly

---

## Issue: Build Initial Relevance Scorer

### Tasks

* Create heuristic ranking formula
* Include recency score
* Include source trust score
* Include semantic relevance score
* Include duplicate penalties

### Acceptance Criteria

* Results visibly improve over raw similarity

---

# Epic 6 — Evaluation

## Issue: Create Retrieval Evaluation Suite

### Tasks

* Build evaluation dataset
* Add precision@k metric
* Add recall@k metric
* Add MRR metric
* Add latency benchmarks

### Acceptance Criteria

* Evaluation reproducible
* Baselines documented

---

# MVP 1 Completion Criteria

## MVP 1 is complete when:

* Documents can be ingested automatically
* Data is cleaned and normalized
* Embeddings are generated
* Documents are searchable semantically
* Results are ranked reasonably
* Basic evaluation metrics exist

---

# MVP 2 — Self-Curation & Autonomous Scoring

## Goal

Transform sulf-curate from a searchable knowledge system into a self-improving curation engine.

This MVP introduces:

* autonomous scoring
* auto-tagging
* quality evaluation
* source reputation
* self-curation loops

---

# Milestone: MVP 2 — Autonomous Curation Engine

## Deliverables

* Auto-curation pipeline
* Content scoring engine
* Feedback loop system
* Topic clustering
* Source trust modeling
* Human review interface

---

# Epic 1 — Content Quality Scoring

## Issue: Design Multi-Factor Quality Scoring System

### Tasks

* Define scoring categories
* Create weighted scoring model
* Add factuality score
* Add novelty score
* Add readability score
* Add source authority score

### Acceptance Criteria

* Every document receives quality score
* Scores explainable and traceable

---

## Issue: Implement LLM-Based Evaluation Pipeline

### Tasks

* Build prompt templates
* Create structured evaluation schema
* Add hallucination detection heuristics
* Add contradiction checks
* Cache evaluations
* Track evaluation costs

### Acceptance Criteria

* LLM evaluations stable
* Structured outputs validated

---

# Epic 2 — Auto-Tagging & Classification

## Issue: Build Topic Classification System

### Tasks

* Define taxonomy structure
* Train zero-shot classifier
* Add hierarchical labels
* Add confidence scoring
* Add multi-label classification

### Acceptance Criteria

* Documents tagged automatically
* Confidence metrics stored

---

## Issue: Implement Entity Extraction Pipeline

### Tasks

* Extract organizations
* Extract people
* Extract technologies
* Extract dates
* Store extracted entities
* Link related entities

### Acceptance Criteria

* Entity graph generated successfully

---

# Epic 3 — Clustering & Knowledge Organization

## Issue: Build Semantic Clustering System

### Tasks

* Implement embedding clustering
* Evaluate clustering algorithms
* Create topic summaries
* Generate cluster labels
* Detect emerging topics

### Acceptance Criteria

* Documents grouped meaningfully
* Clusters explainable

---

## Issue: Create Knowledge Graph Relationships

### Tasks

* Define relationship schema
* Link similar concepts
* Link duplicate topics
* Build graph traversal utilities
* Store graph metadata

### Acceptance Criteria

* Relationship graph queryable

---

# Epic 4 — Feedback Loops

## Issue: Build Human Review Queue

### Tasks

* Create moderation interface
* Add approve/reject actions
* Store reviewer feedback
* Track corrections
* Add priority queue system

### Acceptance Criteria

* Human corrections persisted
* Review workflow functional

---

## Issue: Implement Continuous Re-Scoring Pipeline

### Tasks

* Detect stale documents
* Recompute scores periodically
* Detect outdated information
* Archive low-quality documents
* Refresh embeddings automatically

### Acceptance Criteria

* System continuously improves dataset quality

---

# Epic 5 — Observability & Monitoring

## Issue: Build Pipeline Monitoring Dashboard

### Tasks

* Track ingestion counts
* Track failure rates
* Track embedding latency
* Track LLM costs
* Track queue sizes
* Build Grafana dashboards

### Acceptance Criteria

* System health observable in real time

---

## Issue: Add Dataset Quality Analytics

### Tasks

* Track average quality score
* Track duplicate rates
* Track cluster diversity
* Track source distribution
* Track retrieval performance over time

### Acceptance Criteria

* Data quality trends measurable

---

# MVP 2 Completion Criteria

## MVP 2 is complete when:

* Documents are automatically scored
* Topics are automatically classified
* Low-quality data is filtered
* Human feedback improves results
* Clustering organizes knowledge automatically
* Continuous curation loop exists

---

# MVP 3 — Intelligent Research Agent & Autonomous Refinement

## Goal

Turn sulf-curate into an autonomous research assistant capable of:

* discovering new information
* refining its own datasets
* generating reports
* proactively identifying knowledge gaps

This is the transition from “curation system” to “research intelligence platform.”

---

# Milestone: MVP 3 — Autonomous Research System

## Deliverables

* Agentic workflows
* Multi-step reasoning
* Knowledge gap detection
* Autonomous discovery
* Report generation
* Reinforcement-style feedback loops

---

# Epic 1 — Autonomous Research Agents

## Issue: Build Multi-Step Research Agent

### Tasks

* Add planning module
* Add task decomposition
* Add retrieval augmentation
* Add memory/state tracking
* Add tool execution system
* Add retry/recovery logic

### Acceptance Criteria

* Agent completes multi-step research workflows

---

## Issue: Implement Autonomous Source Discovery

### Tasks

* Crawl trusted domains
* Discover related sources
* Rank new sources automatically
* Add source verification
* Add freshness tracking

### Acceptance Criteria

* New data sources discovered automatically

---

# Epic 2 — Knowledge Gap Detection

## Issue: Build Knowledge Coverage Analyzer

### Tasks

* Detect sparse topics
* Detect outdated clusters
* Identify missing relationships
* Score topic completeness
* Generate gap reports

### Acceptance Criteria

* System identifies missing knowledge areas

---

## Issue: Create Research Recommendation Engine

### Tasks

* Recommend new searches
* Recommend missing sources
* Recommend dataset improvements
* Prioritize high-impact gaps

### Acceptance Criteria

* Recommendations measurably improve coverage

---

# Epic 3 — Report Generation

## Issue: Build Automated Report Generator

### Tasks

* Generate topic summaries
* Create citation pipeline
* Build markdown export
* Build PDF export
* Add source references
* Add confidence scoring

### Acceptance Criteria

* Reports generated automatically from curated data

---

## Issue: Add Comparative Analysis Engine

### Tasks

* Compare conflicting sources
* Highlight contradictions
* Summarize consensus
* Detect controversial claims
* Generate evidence tables

### Acceptance Criteria

* Comparative summaries accurate and useful

---

# Epic 4 — Reinforcement & Optimization

## Issue: Create Feedback Reward System

### Tasks

* Define reward signals
* Measure retrieval usefulness
* Measure report usefulness
* Track human preferences
* Store reward history

### Acceptance Criteria

* System collects optimization signals continuously

---

## Issue: Implement Adaptive Ranking Optimization

### Tasks

* Learn from user interactions
* Reweight scoring signals
* Optimize retrieval ordering
* Track ranking improvements
* Add offline evaluation

### Acceptance Criteria

* Rankings improve measurably over time

---

# Epic 5 — Productionization

## Issue: Build Distributed Worker Architecture

### Tasks

* Add task queue
* Add async workers
* Add horizontal scaling
* Add job retries
* Add failure recovery
* Add workload prioritization

### Acceptance Criteria

* System handles large-scale workloads reliably

---

## Issue: Deploy Full Cloud Infrastructure

### Tasks

* Create Terraform configs
* Deploy Kubernetes cluster
* Configure object storage
* Configure secrets management
* Add CI/CD pipelines
* Add autoscaling

### Acceptance Criteria

* Production deployment reproducible

---

# MVP 3 Completion Criteria

## MVP 3 is complete when:

* AI agents autonomously discover information
* Knowledge gaps are detected automatically
* Reports generated from curated knowledge
* Ranking adapts based on feedback
* System scales reliably in production

---

# Recommended Tech Stack

## Backend

* Python
* FastAPI
* Celery / Temporal
* PostgreSQL
* Redis

## ML/AI

* SentenceTransformers
* Hugging Face Transformers
* vLLM
* LangChain or LlamaIndex
* PyTorch

## Vector Databases

* Qdrant
* Weaviate
* Chroma

## Infrastructure

* Docker
* Kubernetes
* Terraform
* GitHub Actions

## Observability

* Grafana
* Prometheus
* OpenTelemetry

---

# Suggested GitHub Project Boards

## Board 1 — MVP 1

Columns:

* Backlog
* Ready
* In Progress
* Testing
* Done

---

## Board 2 — Data Quality & Evaluation

Columns:

* Data Issues
* Evaluation Tasks
* Benchmarking
* Improvements
* Completed

---

## Board 3 — Research Agent System

Columns:

* Agent Planning
* Retrieval
* Memory
* Evaluation
* Optimization
* Done

---

# Recommended Development Order

## Phase 1

1. Repo setup
2. Ingestion
3. Cleaning
4. Embeddings
5. Search

## Phase 2

6. Scoring
7. Classification
8. Clustering
9. Human feedback
10. Monitoring

## Phase 3

11. Autonomous agents
12. Knowledge gaps
13. Report generation
14. Reinforcement optimization
15. Distributed scaling

---

# Stretch Goals (Post-MVP)

## Future Ideas

* Multi-modal ingestion (images/audio/video)
* Scientific paper ingestion
* Agent collaboration framework
* Federated knowledge systems
* Self-improving prompt optimization
* Automatic benchmark generation
* Long-term memory compression
* Retrieval distillation
* Fine-tuned domain-specific rerankers
* Personal knowledge graph generation

---

# Final Advice

Treat each MVP as a fully shippable product.

Do not jump into autonomous agents immediately.

The biggest risk in projects like sulf-curate is building complexity before reliability.

Focus on:

1. Stable ingestion
2. High-quality retrieval
3. Good evaluation
4. Strong observability
5. Reliable feedback loops

Once those are stable, the “self-curating” aspects become significantly easier to build correctly.
