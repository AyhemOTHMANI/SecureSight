# SecureSight — AI-Powered SOC Platform

A Security Operations Center (SOC) platform built with Wazuh,
Shuffle SOAR, and Docker. Developed as a PFE project at ISET Radès.

## Stack
- **Wazuh** — SIEM: log collection, detection, indexing, dashboard
- **Shuffle** — SOAR: workflow automation and alert orchestration  
- **Docker Compose** — containerized deployment (single-node)
- **Python** — AlertFetcher, contextual scoring engine, chatbot
- **n8n / Shuffle** — automated remediation workflows

## Project Structure
```
wazuh-docker/
├── single-node/          # Main deployment
│   ├── docker-compose.yml
│   ├── config/           # Wazuh configuration
│   └── scoring/          # Python scoring engine
└── wazuh-agent/          # Agent configuration

Shuffle/
└── docker-compose.yml    # Shuffle SOAR deployment
```

## Quick Start
1. Clone the repo
2. Copy `single-node/.env.example` to `.env` and fill in your values
3. Generate SSL certs: `docker compose -f generate-indexer-certs.yml run --rm generator`
4. Start: `docker compose up -d`

## Authors
PFE — RSI 2025/2026 | ISET Radès  
Jlassi Feriel & Othmani Ayhem
