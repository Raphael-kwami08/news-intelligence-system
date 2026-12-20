# Automated News Aggregation & Intelligence System

A modular news aggregation and intelligence system built with n8n, JavaScript and Docker. The system collects articles from multiple independent news providers, normalizes heterogeneous data and combines it into a unified processing pipeline.

## Project Objectives

- Automate news collection from multiple sources.
- Integrate REST APIs and RSS feeds.
- Standardize structured and unstructured source data.
- Implement article validation, deduplication and classification.
- Generate automated intelligence reports.
- Introduce AI-powered content analysis and semantic similarity.

## Technology Stack

### Currently Implemented

- n8n
- JavaScript
- Docker and Docker Compose
- REST APIs
- JSON
- RSS and XML
- Git

### Planned Integrations

- PostgreSQL
- Large language models
- Vector embeddings
- Automated report delivery
- Linux VPS deployment

## Data Sources

| Provider              | Integration Method           |
| --------------------- | ---------------------------- |
| NewsAPI               | REST API                     |
| BBC Technology        | RSS                          |
| TechCrunch            | HTTP Request and XML parsing |
| MIT Technology Review | RSS                          |
| Ars Technica          | RSS                          |

## System Architecture

```mermaid
flowchart TD
    A[Trigger] --> B[NewsAPI]
    A --> C[BBC Technology]
    A --> D[TechCrunch]
    A --> E[MIT Technology Review]
    A --> F[Ars Technica]
    B --> G[Normalize API Data]
    C --> H[Normalize BBC]
    D --> I[Parse XML and Normalize]
    E --> J[Normalize MIT]
    F --> K[Normalize Ars Technica]
    G --> L[Merge All Articles]
    H --> L
    I --> L
    J --> L
    K --> L
```

## Standardized Data Schema

Every article is normalized into seven fields:

| Field          | Type                 |
| -------------- | -------------------- |
| title          | String               |
| description    | String               |
| source         | String               |
| author         | String               |
| published_date | ISO 8601 date string |
| article_url    | String               |
| category       | String               |

## Getting Started

### Prerequisites

- Docker
- Docker Compose
- Git
- NewsAPI account and API key

### Start the Environment

```bash
docker compose up -d
```

Access n8n at:

```text
http://localhost:5678
```

Import the workflow located at `workflows/news-aggregation.json` and configure your NewsAPI credentials inside n8n.

## Development Roadmap

- [x] Docker environment setup
- [x] REST API integration
- [x] RSS feed integration
- [x] XML parsing
- [x] Data normalization
- [x] Multi-source aggregation
- [ ] Data validation
- [ ] Article deduplication
- [ ] Persistent database storage
- [ ] Automated scheduling
- [ ] Report generation and delivery
- [ ] AI-powered classification
- [ ] Semantic deduplication
- [ ] Error handling and testing
- [ ] Production deployment

## Project Status

Under active development. The multi-source data ingestion pipeline is currently operational.
